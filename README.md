# Owl Health Member Outreach — Node.js / TypeScript

A care outreach demo using **AWS AgentCore** (Strands Agent) with **Twilio Agent Connect (TAC)** for voice, memory, and conversation intelligence.

---

## Overview

This app powers a care team portal where agents can trigger outbound voice calls and SMS messages to members. Key capabilities:

- **Outbound voice calls** — care team dials a member, agent greets them by name with their follow-up topic, and conducts a personalized care conversation
- **Inbound voice calls** — caller is identified by phone; agent has full context from past interactions
- **Automatic Flex escalation** — if caller asks for a human (or safety-risk language is detected), active call is transferred to Twilio Flex
- **Outreach SMS** — send a personalized follow-up message from the dashboard
- **Live member dashboard** — browser UI that loads member profiles, statuses, and last call summaries from TAC Memory Store
- **Emergency care command center** — simulated ED workflow with one live memory-backed patient plus local demo patients
- **Post-call summary** — Conversation Intelligence extracts a summary and writes it back to the member's profile automatically

### How it works

Two servers run in parallel — a **Python TAC server** for all Twilio-facing traffic, and a **Node.js app server** for the dashboard and APIs.

```
Browser Dashboard (port 8001)
  │  GET  /api/members            → load profiles from TAC Memory Store
  │  GET  /emergency-care.html    → emergency care simulation UI
  │  POST /api/outbound-call      → POST context to Python TAC server, place call via Twilio
  │  POST /api/discharge          → writes discharge follow-up traits to TAC Memory Store
  │  POST /api/send-sms           → send SMS via Twilio SMS API
  │  POST /ci-webhook             → receive CI post-call summary → write to member profile
  │
  └── src/apps/healthcare/server/api.ts  (Fastify, port 8001)


Python TAC Server — single Twilio-facing gateway (port 8000, ngrok exposes this)
  │
  ├── POST /twiml                       → TwiML for inbound calls
  ├── POST /twiml-outbound              → TwiML for outbound calls (ConversationRelay)
  │
  ├── WS   /ws                          → ConversationRelay WebSocket
  │     │
  │     ├── setup event                 → map outbound conv_id, populate caller phone,
  │     │     └── _prewarm()            → open AgentCore WS + fetch TAC memory IN PARALLEL
  │     │                                  (runs during greeting — turn 1 latency eliminated)
  │     ├── prompt turn 1               → enriched context already cached → send to agent instantly
  │     ├── prompt turn 2+              → reuse pooled AgentCore WebSocket, Strands Agent
  │     │                                  in-memory history — no API calls mid-call
  │     └── interrupt                   → cancel in-flight stream, send sentinel
  │
  ├── POST /conversation-relay-callback → close Maestro conversation
  ├── POST /set-outbound-context        → IPC: stores outbound ctx before dial
  ├── GET  /get-outbound-phone/{id}     → IPC: Node.js CI webhook resolves member phone
  ├── POST /ci-webhook                  → proxy to Node.js app server (port 8001)
  └── GET  /health                      → health check
  │
  └── src/tac/server.py  (FastAPI + uvicorn)


AgentCore Runtime — Python agent (deployed to AWS)
  │  Receives WebSocket messages: {"type":"prompt","voicePrompt":"...","systemPrompt":"...","memoryContext":"..."}
  │  Sends token stream:          {"type":"text","token":"...","last":false/true}
  └── src/apps/healthcare/agent/src/main.py
```

### Memory strategy

Two memory layers work together across and within calls:

| Layer | Provider | Scope | Content |
|---|---|---|---|
| Long-term | TAC Memory Store | Across calls | Member observations, past call summaries |
| In-memory | Strands Agent object | Within a single call | Full conversation history — no STM API calls |

TAC Memory is fetched during call setup (before the member speaks) via `_prewarm()`, which runs the AgentCore WebSocket open and the memory fetch in parallel while the greeting plays. The Strands `Agent` object stays alive for the lifetime of the WebSocket connection — all turns share in-memory history.

---

## Project Structure

```
signal-dotorg-hls-demo/
├── src/
│   ├── index.ts                         # Entry point — starts Node.js app server (port 8001)
│   │
│   ├── tac/
│   │   ├── server.py                    # Python TAC server (FastAPI + uvicorn, port 8000)
│   │   └── requirements.txt             # Python deps (twilio-agent-connect, bedrock-agentcore, …)
│   │
│   ├── apps/
│   │   └── healthcare/
│   │       ├── client/                  # Browser dashboard
│   │       │   ├── members.html         # Member list + actions
│   │       │   ├── emergency-care.html  # Emergency care simulation UI
│   │       │   └── owl-health-logo-*.svg
│   │       ├── server/                  # Node.js app logic
│   │       │   ├── api.ts               # Fastify routes — /api/*, /ci-webhook, dashboard
│   │       │   └── memory.ts            # TAC Memory Store helpers
│   │       └── agent/                   # Python AgentCore Runtime agent
│   │           ├── src/
│   │           │   ├── main.py          # @app.entrypoint (HTTP) + @app.websocket (voice WS)
│   │           │   └── model/load.py    # Bedrock model config (claude-opus-4-6)
│   │           ├── pyproject.toml       # Python dependencies (managed by uv)
│   │           └── .bedrock_agentcore.yaml
│   │
│   ├── prompts.ts                       # Greeting + system prompt builders
│   └── types.ts                         # Shared TypeScript interfaces
│
├── scripts/
│   ├── add-outbound-capture-rule.ts     # Configure Conversation Orchestrator for outbound calls
│   └── grant-agentcore-memory-permissions.ts  # Grant STM access to AgentCore execution role
│
├── .env.example             # All required environment variables
├── package.json
├── tsconfig.json
├── Dockerfile
└── README.md
```

---

## Prerequisites

- Node.js 20+
- Python 3.10+ and `pip` (for the TAC server); [uv](https://github.com/astral-sh/uv) is used by the AgentCore agent (`agentcore dev` manages it automatically)
- An active Twilio account with:
  - TAC Memory Store
  - Conversation Orchestrator configuration (see [Orchestrator Setup](#conversation-orchestrator-setup) below)
  - Conversation Intelligence configuration with a summary operator
  - A Twilio phone number
- AWS account with Bedrock access (Claude Opus 4 enabled in your region)
- [ngrok](https://ngrok.com) (for local development — exposes the TAC server to Twilio)
- `bedrock-agentcore-starter-toolkit` CLI (`pip install bedrock-agentcore-starter-toolkit`)

---

## Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

**Shared — used by both servers:**

| Variable | Description |
|---|---|
| `TWILIO_ACCOUNT_SID` | Twilio Account SID (`ACxxx`) |
| `TWILIO_AUTH_TOKEN` | Twilio Auth Token |
| `TWILIO_PHONE_NUMBER` | Twilio phone number for calls/SMS |
| `TWILIO_API_KEY` | Twilio API Key (`SKxxx`) — for Memory Store access |
| `TWILIO_API_TOKEN` | Twilio API Key Secret |
| `MEMORY_STORE_ID` | TAC Memory Store ID |

**Node.js app server** (read by `api.ts`):

| Variable | Description |
|---|---|
| `VOICE_PUBLIC_DOMAIN` | ngrok domain with `https://` (e.g. `https://abc.ngrok.io`) |
| `OUTBOUND_CALL_TO` | Override number for all outbound calls (testing) |
| `TWILIO_TAC_CI_SUMMARY_OPERATOR_SID` | Conversation Intelligence summary operator SID |
| `TAC_PORT` | Python TAC server port (default: `8000`) |
| `APP_PORT` | Node.js app server port (default: `8001`) |

**Python TAC server** (read by `server.py`):

| Variable | Description |
|---|---|
| `TWILIO_TAC_ACCOUNT_SID` | Same value as `TWILIO_ACCOUNT_SID` |
| `TWILIO_TAC_AUTH_TOKEN` | Same value as `TWILIO_AUTH_TOKEN` |
| `TWILIO_TAC_PHONE_NUMBER` | Same value as `TWILIO_PHONE_NUMBER` |
| `TWILIO_TAC_API_KEY` | Same value as `TWILIO_API_KEY` |
| `TWILIO_TAC_API_TOKEN` | Same value as `TWILIO_API_TOKEN` |
| `TWILIO_TAC_ENVIRONMENT` | TAC environment — use `prod` |
| `TWILIO_TAC_CONVERSATION_SERVICE_SID` | Conversation Configuration ID (`conv_configuration_*`) |
| `TWILIO_TAC_MEMORY_STORE_ID` | Same value as `MEMORY_STORE_ID` |
| `VOICE_CONCIERGE_RUNTIME_ARN` | AgentCore Runtime ARN (from `agentcore status`) |
| `AWS_REGION` | AWS region (e.g. `us-east-1`) |
| `AWS_PROFILE` | AWS CLI profile name (alternative to access key/secret) |
| `AWS_ACCESS_KEY_ID` | AWS access key (not needed when using `AWS_PROFILE` or an IAM role) |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key (not needed when using `AWS_PROFILE` or an IAM role) |
| `AGENT_LOCAL_URL` | Local dev only — set to `http://localhost:<port>` to bypass presigned URL and connect directly to `agentcore dev` |
| `ESCALATION_ENABLED` | Enable automatic escalation to Flex (`true`/`false`) |
| `TWILIO_FLEX_HANDOFF_APPLICATION_SID` | TwiML Application SID (`AP...`) used for handoff into Studio/Flex |
| `TWILIO_FLEX_DEFAULT_QUEUE` | Optional queue label included in escalation logs/metadata |
| `TWILIO_FLEX_ESCALATION_ANNOUNCEMENT` | Spoken prompt before call transfer |

### Automatic escalation to Flex

During live calls, the AgentCore runtime can emit an escalation control message to the TAC server. In Phase 1, this trigger is deterministic based on the caller utterance (for example: "I want a human" or safety-risk phrases like "chest pain").

When triggered:

1. The TAC server resolves the active call SID for the ConversationRelay conversation.
2. The TAC server updates the live call via Twilio Calls API with transfer TwiML.
3. Twilio dials `TWILIO_FLEX_HANDOFF_APPLICATION_SID` via `<Dial><Application ...></Application></Dial>`, and the mapped Studio Flow creates the Flex task.

Implementation locations:

- Agent signal: `src/apps/healthcare/agent/src/main.py`
- Transfer execution: `src/tac/server.py`

---

## Running Locally

### 1. Expose the TAC server with ngrok

Twilio needs a public HTTPS URL for TwiML and the WebSocket. In a dedicated terminal:

```bash
ngrok http 8000
```

Copy the forwarding URL (e.g. `https://abc123.ngrok-free.app`) and set it in `.env`:

```
VOICE_PUBLIC_DOMAIN=https://abc123.ngrok-free.app
```

Configure your Twilio phone number's **Voice webhook** to:
```
https://abc123.ngrok-free.app/twiml
```

### 2. Start the Python TAC server (port 8000)

```bash
cd src/tac
python3 -m venv .venv          # first time only
source .venv/bin/activate
# Install TAC SDK separately (https://github.com/twilio/twilio-agent-connect-python), then install shared deps
pip install -r requirements.txt  # first time only
uvicorn server:app --port 8000 --reload
```

### 3. Start the Node.js app server (port 8001)

In a second terminal:

```bash
npm install        # first time only
npm run dev
```

| Server | Port | Purpose |
|---|---|---|
| Python TAC server | 8000 | Always running — Twilio webhooks, ConversationRelay gateway |
| Node.js app server | 8001 | Dashboard, member APIs, CI webhook |

Open the care team dashboard at:
```
http://localhost:8001/members.html
```

### Production build (Node.js only)

```bash
npm run build        # compiles TypeScript → dist/
npm start            # runs node dist/index.js
```

### Docker

The Docker container runs both servers — Python TAC server (port 8000) and Node.js app server (port 8001) — from a single image.

#### 1. Vendor the TAC Python SDK (one-time per machine)

The TAC SDK is not on PyPI. Copy it into `vendor/` so Docker can find it:

```bash
cp -r ~/.claude/cache/twilio-agent-connect-python vendor/twilio-agent-connect
```

> `vendor/` is gitignored. Repeat this after cloning on a new machine.

#### 2. Build the image

```bash
docker build -t signal-dotorg-hls-demo .
```

#### 3. Run

**With AWS profile** (local dev — mounts your `~/.aws` credentials read-only):

```bash
docker run -p 8000:8000 -p 8001:8001 \
  --env-file .env \
  -v ~/.aws:/root/.aws:ro \
  signal-dotorg-hls-demo
```

**On EC2 with an IAM role** (no credential files needed):

```bash
docker run -p 8000:8000 -p 8001:8001 \
  --env-file .env \
  signal-dotorg-hls-demo
```

Open the dashboard at `http://localhost:8001/members.html`.

| Port | Server |
|---|---|
| 8000 | Python TAC server (Twilio webhooks, ConversationRelay) |
| 8001 | Node.js app server (dashboard, member APIs) |

---

## Conversation Orchestrator Setup

The Conversation Orchestrator must have an outbound VOICE capture rule so that outbound calls create a `conv_conversation_*` in Sierra (required for Conversation Intelligence to write post-call summaries to the Memory Store).

By default, new Conversation Configurations only capture **inbound** calls (`from=*, to=<your-twilio-number>`). You need to add the reverse rule for outbound calls.

### Option A — Script (recommended)

```bash
npx ts-node scripts/add-outbound-capture-rule.ts
```

This script:
- Fetches the current configuration so no existing settings are lost
- Checks if the outbound rule already exists (idempotent)
- Adds `from=<TWILIO_TAC_PHONE_NUMBER>, to=*` to the VOICE capture rules

### Option B — Twilio Console

1. Go to **Conversations → Conversation Orchestrator → Configurations → your config → Channels → Voice**
2. Add a capture rule: `from: <your-twilio-number>`, `to: *`

### Option C — curl

```bash
source .env && \
CONFIG=$(curl -s "https://conversations.twilio.com/v2/ControlPlane/Configurations/${TWILIO_TAC_CONVERSATION_SERVICE_SID}" \
  -u "${TWILIO_TAC_API_KEY}:${TWILIO_TAC_API_TOKEN}") && \
curl -s -X PUT "https://conversations.twilio.com/v2/ControlPlane/Configurations/${TWILIO_TAC_CONVERSATION_SERVICE_SID}" \
  -u "${TWILIO_TAC_API_KEY}:${TWILIO_TAC_API_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "$(echo $CONFIG | python3 -c "
import sys, json
c = json.load(sys.stdin)
rules = c['channelSettings']['VOICE']['captureRules']
new_rule = {'from': '${TWILIO_TAC_PHONE_NUMBER}', 'to': '*', 'metadata': {'callType': 'PSTN'}}
if not any(r['from'] == new_rule['from'] and r['to'] == '*' for r in rules):
    rules.append(new_rule)
c['channelSettings']['VOICE']['captureRules'] = rules
print(json.dumps(c))
")"
```

> **Note:** The Conversation Configuration `PUT` endpoint replaces the entire config. Always fetch first and merge — never construct the body from scratch.

---

## API Endpoints

**Python TAC server (port 8000) — Twilio-facing gateway**

| Method | Path | Description |
|---|---|---|
| `POST` | `/twiml` | TwiML for inbound calls |
| `POST` | `/twiml-outbound` | TwiML for outbound calls (ConversationRelay) |
| `WS` | `/ws` | ConversationRelay WebSocket |
| `POST` | `/conversation-relay-callback` | Call-end webhook — closes Maestro conversation |
| `POST` | `/set-outbound-context` | IPC: stores outbound call context before dial |
| `GET` | `/get-outbound-phone/{conv_id}` | IPC: Node.js CI webhook resolves member phone number |
| `POST` | `/ci-webhook` | Proxy to Node.js app server (port 8001) |
| `POST` | `/flex-direct-twiml` | Direct test TwiML: immediately enqueues the answered call into Flex |
| `GET` | `/health` | Health check |

**Node.js app server (port 8001) — dashboard and application APIs**

| Method | Path | Description |
|---|---|---|
| `GET` | `/members.html` | Care team member list dashboard (static) |
| `GET` | `/emergency-care.html` | Emergency care simulation dashboard (static) |
| `GET` | `/api/members` | All member profiles from TAC Memory Store |
| `POST` | `/api/outbound-call` | Initiate outbound voice call |
| `POST` | `/api/outbound-call-flex` | Initiate outbound test call that routes directly to Flex enqueue |
| `POST` | `/api/discharge` | Persist discharge follow-up traits for a selected profile |
| `POST` | `/api/send-sms` | Send outreach SMS |
| `POST` | `/api/reset-member` | Clear call history for a member |
| `POST` | `/ci-webhook` | CI operator result → write to member profile |

### Emergency care demo

Open:

```
http://localhost:8001/emergency-care.html
```

Current demo behavior:

- The first table row is loaded from the first profile returned by `/api/members` (live memory-backed patient).
- Five additional rows are local dummy patients for presentation purposes only.
- The first row is labeled with primary care practice `Owl Health Consortium`; other rows use randomized practice names.
- On successful discharge, the row is removed from the table immediately and returns only after refresh.

When discharging a memory-backed patient, `/api/discharge` updates the profile's `outreach` trait group with:

- `nextFollowUp`: `Post-ED follow-up call (attended emergency medicine at Owl Health Consortium Emergency Department)`
- `nextFollowUpReason`: `<discharge notes> Medication prescribed: <selected medication>.`
- `status`: `pending`

### Direct-to-Flex outbound test

Use this when you want to validate Flex routing without waiting for AI escalation.

1. Ensure Flex config env vars are set (`TWILIO_FLEX_HANDOFF_APPLICATION_SID`, optional announcement).
2. For Flex-only testing (no voice agent), leave `VOICE_CONCIERGE_RUNTIME_ARN` empty and do not set `AWS_PROFILE`/AWS keys.
2. Use the **Flex** action button in `members.html`, or call:

```bash
curl -X POST http://localhost:8001/api/outbound-call-flex \
  -H 'Content-Type: application/json' \
  -d '{"name":"Test Member","phone":"+15551234567","reason":"manual_flex_test","urgency":"normal","targetQueue":"default"}'
```

This places an outbound call to the member and, on answer, Twilio immediately enqueues the call into Flex.

---

## AgentCore Runtime Agent

The Python agent under `src/apps/healthcare/agent/` is built with [Strands Agents](https://github.com/strands-agents/sdk-python) and deployed via the `agentcore` CLI. It exposes two entrypoints:

- `@app.entrypoint` — HTTP invocation (used by `agentcore invoke` for testing)
- `@app.websocket` — persistent WebSocket per call, used by the TAC server for streaming voice turns

The Strands `Agent` object is created once per WebSocket connection and kept alive for the full call — no STM round-trips between turns.

### Prerequisites

```bash
pip install bedrock-agentcore-starter-toolkit
```

### Project structure

```
src/apps/healthcare/agent/
├── src/
│   ├── main.py              # @app.entrypoint + @app.websocket handlers
│   ├── model/load.py        # Bedrock model config (claude-opus-4-6)
│   └── mcp_client/client.py # MCP client stub (unused)
├── pyproject.toml           # Python dependencies (managed by uv)
└── .bedrock_agentcore.yaml  # CLI config — agent name, ARN, memory ID
```

### Local development

`agentcore dev` uses `uv` to manage the virtual environment — no manual `venv` needed.

```bash
cd src/apps/healthcare/agent

# Start local dev server (defaults to port 8080; shifts to 8081 if 8080 is taken)
AWS_PROFILE=<your-profile> AWS_ACCESS_KEY_ID= AWS_SECRET_ACCESS_KEY= agentcore dev
```

> **Note:** Clear `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` explicitly if your shell has them set for a different AWS account — they override `AWS_PROFILE`.

To connect the TAC server to the local agent instead of the deployed one, set in `.env`:
```
AGENT_LOCAL_URL=http://localhost:8081   # match the port agentcore dev is using
```

Remove or comment out `AGENT_LOCAL_URL` to switch back to the deployed AgentCore agent.

Test the HTTP entrypoint directly:
```bash
# In a second terminal
AWS_PROFILE=<your-profile> agentcore invoke --dev --port 8081 '{"prompt": "Hi, how are you?"}'
```

### Deploy to AWS

```bash
cd src/apps/healthcare/agent
AWS_PROFILE=<your-profile> AWS_ACCESS_KEY_ID= AWS_SECRET_ACCESS_KEY= agentcore deploy
```

The CLI builds and deploys the Python code directly to AgentCore Runtime (no Docker required). After deploy:

```bash
AWS_PROFILE=<your-profile> agentcore status   # confirms ARN and memory_id
```

Set `VOICE_CONCIERGE_RUNTIME_ARN` in `.env` to the ARN shown in `agentcore status`, then restart the TAC server.

### Post-deploy: grant memory permissions to the execution role

The execution role does **not** have STM memory access by default. Run this once after each deploy into a new environment:

```bash
npx ts-node scripts/grant-agentcore-memory-permissions.ts
```

Set these in `.env` first (values from `agentcore status`):
```
AGENTCORE_EXECUTION_ROLE_NAME=AmazonBedrockAgentCoreSDKRuntime-<region>-<suffix>
AGENTCORE_MEMORY_ARN=arn:aws:bedrock-agentcore:<region>:<account>:memory/<memory-id>
```

Without this step, the `@app.entrypoint` HTTP handler will silently fail STM reads/writes. The `@app.websocket` voice handler is unaffected (it uses Strands in-memory history, not STM).

### Tear down

```bash
AWS_PROFILE=<your-profile> agentcore destroy
```

---

## Latency Profile

| Event | What's happening | Latency impact |
|---|---|---|
| Call setup (greeting playing) | AgentCore WS open + TAC memory fetch run in parallel | Zero — hidden behind greeting |
| Turn 1 first token | Prompt sent on pre-opened WS → Bedrock inference → first token | Model TTFT only |
| Turn 2+ first token | Same WS reused, Strands in-memory history, no API calls | Model TTFT only |
| Interrupt | In-flight stream cancelled, sentinel sent immediately | <10ms |
