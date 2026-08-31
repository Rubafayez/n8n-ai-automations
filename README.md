# n8n AI Automations

A collection of production-style [n8n](https://n8n.io) workflows that put large language
models to work inside real business processes — conversational bots, autonomous lead
generation, content pipelines, and outreach automation.

Every workflow is exported as JSON and can be imported directly into any n8n instance.

---

## What's inside

### 🤖 Chatbots — `chatbots/`

Conversational agents that hold context, answer from a knowledge base, and log every
conversation to a spreadsheet for review.

| Workflow | Description |
|---|---|
| `althuraya-telegram-bot-designers.json` | Telegram assistant for a design team. Routes incoming requests, answers with an LLM grounded in a project knowledge base, and records each interaction to Google Sheets. |
| `althuraya-whatsapp-bot-customer.json` | Customer-facing WhatsApp bot. Handles enquiries, captures lead details, and hands off to a human when the model is not confident. |
| `openai-telegram-bot.json` | Minimal OpenAI-powered Telegram bot — a clean starting point for conversational workflows. |

### 🎯 Lead Generation — `lead-generation/`

End-to-end pipelines that discover prospects, enrich them, and qualify them without manual work.

| Workflow | Description |
|---|---|
| `master-autonomous-recruiter.json` | The full pipeline: source candidates, enrich profiles, score fit with an LLM, and write qualified results back to a sheet. |
| `pro-autonomous-recruiter.json` | A leaner variant of the pipeline tuned for speed over breadth. |
| `google-maps-lead-recruiter.json` | Scrapes business listings from Google Maps, deduplicates them, and enriches each record with contact details. |
| `autonomous-tech-lead-gen.json` | Lead generation aimed at technology companies, with LLM-driven qualification. |
| `apify-lead-scraper.json` | Apify actor integration for structured web scraping into a normalised lead schema. |
| `linkedin-ai-hunter.json` | Finds LinkedIn profiles matching a role brief and enriches them with AI-generated summaries. |
| `hunter-email-finder.json` | Resolves verified email addresses via the Hunter.io API. |
| `custom-hunter-lead-gen.json` | Configurable search-and-enrich flow built on top of Hunter.io. |

### 🎬 Content Automation — `content-automation/`

| Workflow | Description |
|---|---|
| `ai-video-automator.json` | Turns a topic prompt into a finished short video — script, voiceover, visuals, and assembly. |
| `ai-video-automator-ffmpeg.json` | The same pipeline using FFmpeg for local rendering instead of a hosted service. |
| `ai-video-script-generator.json` | Generates structured video scripts (hook, body, call to action) from a brief. |

### 📬 Outreach — `outreach/`

| Workflow | Description |
|---|---|
| `sheets-to-gmail-outreach.json` | Reads a prospect list from Google Sheets and sends personalised Gmail outreach, tracking status per row. |
| `auto-job-application-email.json` | Watches a sheet for new job listings and drafts a tailored application email for each one. |
| `upwork-proposal-automation.json` | Monitors Upwork listings and generates targeted proposals from a project brief. |
| `mostaql-proposal-automation.json` | The same idea for Mostaql, the Arabic freelancing platform, with Arabic-language proposal generation. |
| `linkedin-post-scheduler.json` | Schedules and publishes LinkedIn content on a recurring cadence. |
| `facebook-lead-ads-sync.json` | Syncs Facebook Lead Ads submissions into a spreadsheet in real time. |
| `lead-form-to-sheets.json` | Webhook endpoint that captures web form submissions and appends them to Google Sheets. |

---

## Tools & Integrations

**Automation** — n8n (webhooks, schedule triggers, sub-workflows, error handling)

**AI / LLM** — OpenAI, Google Gemini, Groq

**Messaging** — Telegram Bot API, WhatsApp Business API, Gmail

**Data & Enrichment** — Google Sheets, Google Drive, Apify, Hunter.io, Tavily

**Media** — FFmpeg, text-to-speech and image generation APIs

**Social** — LinkedIn, Facebook Lead Ads

---

## Using these workflows

1. In n8n, open **Workflows → Import from File** and select any `.json` in this repository.
2. Open each node that shows a credential warning and connect your own account.
3. Replace the placeholder values with your own resources:

   | Placeholder | Replace with |
   |---|---|
   | `YOUR_OPENAI_API_KEY` | Your OpenAI API key |
   | `YOUR_GOOGLE_API_KEY` | Your Google AI / Gemini key |
   | `YOUR_APIFY_API_TOKEN` | Your Apify token |
   | `YOUR_TELEGRAM_BOT_TOKEN` | Your Telegram bot token from @BotFather |
   | `YOUR_GOOGLE_SHEET_ID` | The ID of your own Google Sheet or Drive folder |

4. Run the workflow once manually to verify the connections, then activate it.

> **Note on credentials.** All API keys, tokens, and document IDs in this repository have been
> replaced with placeholders. Nothing here contains live credentials. Store real secrets in n8n's
> credential manager rather than inline in workflow JSON.

---

## Notes

These workflows were built against n8n's cloud and self-hosted editions. Node names and
parameters follow the schema in use at the time of export; importing into a much newer or older
n8n version may require reconnecting a few nodes.
