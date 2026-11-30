# AI Lead Automation (n8n)

An n8n workflow that takes a lead from a website form, lets AI qualify it, saves it to a CRM and a Google Sheet, asks a manager in Telegram whether to reply, sends the reply and follows up automatically after 2 days of silence.

> Demo / pet project for a fictional digital agency "Pixel & Flow". Built and tested on a self-hosted n8n (Docker).

![Workflow](screenshots/workflow.png)

## What it does

```mermaid
flowchart LR
    A[Website form<br/>Webhook] --> B[Clean up data]
    B --> C[AI: qualify lead<br/>Gemini + JSON]
    C --> D[Zoho CRM<br/>create lead]
    D --> E[Google Sheets<br/>save row]
    E --> F{Telegram:<br/>Accept / Reject}
    F -- Reject --> G[Status: rejected]
    F -- Accept --> H[Gmail: send reply]
    H --> I[Wait 2 days]
    I --> J{Client answered?}
    J -- yes --> K[Status: client answered]
    J -- no --> L[Gmail: follow-up]
```

1. A visitor fills in the contact form → the site sends `POST /webhook/lead-intake` with `name, email, phone, message`.
2. **AI (Gemini)** reads the message and returns strict JSON: a one-line summary, `hot / warm / cold`, a 0–10 score, an email reply in the **client's language** and a short follow-up text.
3. The lead is created in **Zoho CRM** and added to **Google Sheets** (status `new`).
4. The manager gets a **Telegram** card with the AI summary and the reply draft and two buttons: ✅ Accept / ❌ Reject (human-in-the-loop — nothing is sent without a person).
5. Accept → the reply is sent from **Gmail**, status `replied`.
6. The workflow **waits 2 days**, checks the Gmail thread: if the client answered → `client answered`, if not → sends the follow-up → `follow-up sent`.

## Screenshots

| Telegram card | Google Sheets | Zoho CRM | Email to client |
|---|---|---|---|
| ![](screenshots/telegram.png) | ![](screenshots/sheets.png) | ![](screenshots/zoho.png) | ![](screenshots/email.png) |

## Nodes

| # | Node | Type | Why |
|---|---|---|---|
| 1 | New lead (website form) | Webhook (POST) | Entry point. Answers the site immediately with 200 OK |
| 2 | Clean up lead | Edit Fields (Set) | Trims spaces, lower-cases email, keeps only 4 fields |
| 3 | AI: analyze lead | Basic LLM Chain + Gemini + Structured Output Parser | Classification and drafts in one call; the parser guarantees valid JSON fields |
| 4 | Create lead in Zoho CRM | Zoho CRM | Lead with AI summary in Description |
| 5 | Save to Google Sheets | Google Sheets (append) | One row per lead, `id` = n8n execution id |
| 6 | Ask manager in Telegram | Telegram (Send and Wait for Response) | Approval buttons; waits up to 3 days |
| 7 | Accepted? | IF | Accept / Reject branches |
| 8 | Send reply to client | Gmail (send) | AI draft approved by the manager |
| 9 | Wait 2 days | Wait | The execution sleeps and resumes by itself |
| 10 | Check the email thread | Gmail (get thread) | Reads the conversation |
| 11 | Client answered? | IF | Any message in the thread from the client's address? |
| 12 | Send follow-up | Gmail (send) | Short reminder written by AI in step 3 |
| – | Status: … | Google Sheets (update) | Matches the row by `id` and updates `status` |

## Tech

n8n (self-hosted, Docker) · Webhook / REST / JSON · Google Gemini (LLM) · Structured Output · Zoho CRM API (OAuth2) · Google Sheets · Gmail · Telegram Bot API · human-in-the-loop · Cloudflare Tunnel

## How to run

1. Import `workflow.json` into n8n (**Workflows → Import from file**).
2. Create credentials and select them in the nodes: Google Gemini (API key), Zoho CRM (OAuth2), Google Sheets + Gmail (OAuth2), Telegram (bot token).
3. Create a Google Sheet with a `Leads` tab and the header row:
   `id, date, name, email, phone, message, summary, temperature, score, status, zoho_id`
   and put its ID instead of `YOUR_GOOGLE_SHEET_ID`.
4. In node 6 replace `YOUR_TELEGRAM_CHAT_ID` with your chat id (ask @userinfobot) and press **Start** in your bot.
5. n8n must be reachable over public HTTPS (Telegram buttons and the website form): set `WEBHOOK_URL` (a domain or a tunnel).
6. Publish the workflow and send a test lead:
   ```bash
   curl -X POST https://YOUR_N8N/webhook/lead-intake \
     -H "Content-Type: application/json" \
     -d '{"name":"Maria Lopez","email":"maria@example.com","message":"I need an online store, budget 2500 EUR, by March"}'
   ```

## Test results

| Lead | AI result | Reply language |
|---|---|---|
| Bakery wants an online store, €2500, before Christmas | 🔥 hot 9/10 | Spanish |
| Dental clinic wants a booking chatbot, €4000 | 🔥 hot 10/10 | German |
| Logistics company, "just exploring", no budget | 🌤 warm 6/10 | English |
| Student asking for free information | ❄️ cold 1/10 | Italian (polite decline) |

## What I would improve next

- Protect the webhook (header key / captcha) and validate the email format.
- Skip duplicates (same email within 24 h).
- Error workflow: alert in Telegram if Zoho/Gmail/Gemini fails, retry Gemini.
- Permanent domain instead of a quick tunnel; GDPR note in the form (consent, data retention).
- Reply in the same email thread for the follow-up.
