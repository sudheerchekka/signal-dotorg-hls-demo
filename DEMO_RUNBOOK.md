# Demo Runbook (Local)

This runbook is optimized for a presenter who did not build the project.
Follow each step in order.

## Goal

Run the local demo with:
- Voice Concierge outbound calls
- Flex handoff via TwiML Application SID
- Dashboard at `http://localhost:8001/members.html`

## 0. Prerequisites

Install these once on the machine, if you don't already have them available:
- Node.js 20 (recommended via nvm)
- Python 3.10+
- ngrok

Quick checks:

```bash
node -v
python3 -V
ngrok version
```

If Node is not 20+: (suggested 20.20 as that's what I tested with)

```bash
nvm install 20.20
nvm use 20.20
```

## 1. Get dependencies installed

From repo root:

```bash
npm install
```

Create TAC virtual environment and install Python deps:

```bash
cd src/tac
python3 -m venv tac-venv
source ./tac-venv/bin/activate
pip3 install "twilio-agent-connect @ git+https://github.com/twilio/twilio-agent-connect-python.git"
pip3 install --upgrade pip setuptools wheel
pip3 install -r requirements.txt
```

## 2. Configure `.env`

From repo root:

```bash
cp .env.example .env
```

Set required values:
- Twilio core (Node + TAC):
	- `TWILIO_ACCOUNT_SID`
	- `TWILIO_AUTH_TOKEN`
	- `TWILIO_API_KEY`
	- `TWILIO_API_TOKEN`
	- `TWILIO_PHONE_NUMBER`
- TAC-prefixed Twilio values (set equal to core values above):
	- `TWILIO_TAC_ACCOUNT_SID`
	- `TWILIO_TAC_AUTH_TOKEN`
	- `TWILIO_TAC_API_KEY`
	- `TWILIO_TAC_API_TOKEN`
	- `TWILIO_TAC_PHONE_NUMBER`
	- `TWILIO_TAC_ENVIRONMENT=prod`
- Conversation Orchestrator:
	- `CONVERSATION_SERVICE_ID`
	- `TWILIO_TAC_CONVERSATION_SERVICE_SID` (same as `CONVERSATION_SERVICE_ID`)
- Voice/webhooks:
	- `VOICE_PUBLIC_DOMAIN` (set in Step 3)
	- `OUTBOUND_CALL_TO` (recommended for safer test routing)
- Memory Store:
	- `MEMORY_STORE_ID`
	- `TWILIO_TAC_MEMORY_STORE_ID` (same as `MEMORY_STORE_ID`)
	- `TWILIO_TAC_MEMORY_API_KEY` (same as `TWILIO_API_KEY`)
	- `TWILIO_TAC_MEMORY_API_TOKEN` (same as `TWILIO_API_TOKEN`)
- Conversation Intelligence (used by post-call writeback):
	- `TWILIO_TAC_CI_SUMMARY_OPERATOR_SID`
	- `TWILIO_TAC_CI_OUTREACH_OPERATOR_SID`
- Flex handoff:
	- `ESCALATION_ENABLED=true`
	- `TWILIO_FLEX_HANDOFF_APPLICATION_SID`
	- `TWILIO_FLEX_DEFAULT_QUEUE`
	- `TWILIO_FLEX_ESCALATION_ANNOUNCEMENT`
- Voice Concierge / AgentCore:
	- `AWS_REGION`
	- `VOICE_CONCIERGE_RUNTIME_ARN`
	- AWS auth method: either `AWS_PROFILE` or (`AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY`)
- App ports:
	- `TAC_PORT=8000`
	- `APP_PORT=8001`

Important: for this full demo handoff, treat every value in `.env.example` as required unless explicitly commented as optional.

## 3. Start ngrok first

In Terminal A:

```bash
ngrok http 8000
```

Copy the HTTPS forwarding URL and put it in `.env` as:

```env
VOICE_PUBLIC_DOMAIN=https://your-ngrok-domain.ngrok.app
```

## 4. Start TAC server

In Terminal B:

```bash
cd src/tac
```

If you don't have the venv activated, run the next step, otherwise skip it (If you do, you should have (tac-venv) at the start of the line in terminal)

```bash
source ./tac-venv/bin/activate 
```
Start up the server 

```bash
uvicorn server:app --port 8000 --reload
```

Expected:
- Server listening on 8000
- No import errors

## 5. Start Node app server

In Terminal C (repo root):

```bash
nvm use 20.20
npm run dev
```

Expected:
- Node app listening on 8001
- No Fastify startup error

## 6. Open the dashboard

- Normal UI: `http://localhost:8001/members.html`
- Debug UI (shows Flex button): `http://localhost:8001/members.html?debug=true`

## 7. Presenter quick checks before going live

Run these 5-10 minutes before demo:

```bash
# Terminal B should still show TAC running
# Terminal C should still show Node dev server running
```

Checklist:
- ngrok still active (domain unchanged)
- TAC server healthy
- Node server healthy
- Flex worker is `Available`
- Test member has valid `Contact.memberId` and `Contact.phone`

## 10. Fast troubleshooting

### Node crashes with `diagnostics.tracingChannel is not a function`
Cause: Node version too old.
Fix:

```bash
nvm use 20
npm install
npm run dev
```

### TAC fails with missing Python modules
Cause: wrong venv or incomplete install.
Fix:

```bash
cd src/tac
source tac-venv/bin/activate
pip install -r requirements.txt
```


### Outbound call does not start
Check:
- Twilio credentials in `.env`
- `TWILIO_TAC_PHONE_NUMBER`
- `VOICE_PUBLIC_DOMAIN`
- ngrok is running and reachable

## 11. Hard fallback if Voice Concierge is unstable

Use the Flex-only path and continue demo:
- Open `http://localhost:8001/members.html?debug=true`
- Use `Flex` button
- Proceed with Studio/Flex demonstration

---

Owner note:
- Keep this file as the single source of truth for presenter setup.
- Avoid ad-hoc terminal steps outside this checklist during a live demo.
