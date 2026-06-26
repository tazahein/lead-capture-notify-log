# Lead Capture → Notify + Log

An n8n automation that turns a hosted web form into a complete inbound-lead pipeline: it captures the lead, uses Claude to score it (**hot / warm / cold**) with a reason, logs every submission to Google Sheets, and sends an instant Telegram alert — all from a single form submission.

---

## What it does

1. A visitor submits the hosted **"Get in touch"** form (name, email, company, message, budget).
2. An **AI Agent** (Claude Sonnet 4.6) reads the lead and returns structured JSON: a `score` (hot/warm/cold) and a one-sentence `reason`.
3. The lead + score is appended as a new row in a **Google Sheet** (`Leads`).
4. An instant **Telegram** alert is sent with the lead details and the AI's verdict.

All four steps fire automatically from one submission.

---

## Architecture

```
On form submission (n8n Form Trigger)
        │
        ▼
    AI Agent ──◄── Anthropic Chat Model (Claude Sonnet 4.6)
        │      ──◄── Structured Output Parser ({ score, reason })
        ▼
Append row in sheet (Google Sheets)
        │
        ▼
Send a text message (Telegram)
```

---

## Nodes

| Node | Type | Role |
|---|---|---|
| On form submission | n8n Form Trigger | Hosted form; collects the lead |
| AI Agent | LangChain Agent | Scores the lead |
| Anthropic Chat Model | Claude Sonnet 4.6 | LLM powering the agent |
| Structured Output Parser | Output Parser | Forces clean `{ score, reason }` JSON |
| Append row in sheet | Google Sheets | Logs the lead |
| Send a text message | Telegram | Instant alert |

---

## Lead scoring logic

The AI Agent is prompted with a scoring rubric:

- **hot** — clear, specific need AND budget ≥ $5,000, or an urgent / well-defined project
- **warm** — real interest but smaller or unclear budget, or still exploring
- **cold** — vague, no real project, tiny / no budget, or looks like spam

The Structured Output Parser guarantees the agent returns parseable JSON, so downstream nodes can use `score` and `reason` as separate fields instead of free-form text.

In testing, the agent correctly down-scored a fake `@example.com` test submission to **cold**, and flagged a vague-but-funded lead as **warm** rather than hot — judgment, not keyword matching.

---

## Form fields

| Field | Type |
|---|---|
| Full Name | Text |
| Email | Email |
| Company | Text |
| What can we help you with? | Textarea |
| Budget | Dropdown — `Under $1,000` / `$1,000 – $5,000` / `$5,000 – $20,000` / `$20,000+` / `Not sure yet` |

---

## Google Sheet setup

Create a sheet named **`Leads`** with these headers in row 1:

```
timestamp | score | reason | name | email | company | message | budget
```

---

## How to use

1. Import `lead-capture-notify-log.json` into n8n.
2. Set credentials: **Anthropic API**, **Google Sheets OAuth2**, **Telegram**.
3. Create the `Leads` Google Sheet (headers above) and select it in the *Append row in sheet* node.
4. Set your own **Telegram Chat ID** in the Telegram node.
5. **Publish** the workflow and share the form's **Production URL**.

> Note: the exported JSON contains credential *references* (IDs/names) only — no API keys or bot tokens. You must re-attach your own credentials after import.

---

## Tech

- n8n Cloud
- Claude Sonnet 4.6 (Anthropic API)
- Google Sheets API
- Telegram Bot API

---

## Key concepts learned

- **Form Trigger** — first workflow that *listens* for incoming data via a hosted form (instead of polling), producing a real, shareable Production URL.
- **Structured output** — using a Structured Output Parser to force clean JSON out of an AI agent, so its result can be split into separate fields.
- **Multi-source data mapping** — referencing two different upstream nodes by name (`$('On form submission')` and `$('AI Agent')`) when a node sits several steps downstream and `$json` alone isn't enough.
