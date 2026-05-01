# n8n Customer-Support Bot Workflows

A set of 7 [n8n](https://n8n.io) workflows that implement a Telegram + 1C-Connect customer-support bot with LLM routing, Yandex GPT for classification and answer generation, and a Qdrant vector database for retrieval-augmented answers.

## Architecture

```
                             ┌────────────────┐
                             │ Telegram User  │
                             └───────┬────────┘
                                     │
                                     ▼
                          ┌─────────────────────┐
                          │ 01-main-dispatcher  │ ◄── 1C Connect webhook
                          │    (entry point)    │
                          └──┬───────────────┬──┘
                             │               │
                  ┌──────────┘               └────────────┐
                  ▼                                       ▼
        ┌──────────────────┐                    ┌──────────────────┐
        │   02-routing     │                    │  07-user-search  │
        │  (intent class.) │                    │ (DB user lookup) │
        └────┬─────────┬───┘                    └──────────────────┘
             │         │
             ▼         ▼
   ┌──────────────┐  ┌──────────────────┐
   │ 03-rag-agent │  │ 05-chat-          │
   │ (Qdrant+LLM) │  │ aggregation       │
   └──────┬───────┘  └─────────┬────────┘
          │                    │
          ▼                    ▼
   ┌──────────────┐    ┌──────────────────┐
   │ 04-send-     │    │ 06-help-feedback │
   │ message      │    │ (yes/no buttons) │
   └──────────────┘    └──────────────────┘
```

## Workflows

| File | Workflow | Purpose | External Systems |
|---|---|---|---|
| `workflows/01-main-dispatcher.json` | Main Dispatcher | Entry point. Receives Telegram updates and 1C-Connect webhooks, classifies the source, and dispatches to downstream workflows. | Telegram, 1C-Connect, Postgres, Qdrant, Google Sheets |
| `workflows/02-routing.json` | Routing | Classifies user intent (general question / action request / business assist / noise) using Yandex GPT and looks up the user in 1C. | Yandex Cloud LLM, 1C-Connect SOAP, Postgres |
| `workflows/03-rag-agent.json` | RAG Agent | Embeds the query, searches Qdrant, builds context, and generates an answer with Yandex GPT (with optional upsell context). | Yandex Cloud LLM (embeddings + completion), Qdrant, OpenAI |
| `workflows/04-send-message.json` | Send Message | Unified message sender — routes between Telegram and 1C-Connect channels, handles file uploads, captions, and error fallbacks. | Telegram Bot API, 1C-Connect HTTP API |
| `workflows/05-chat-aggregation.json` | Chat Aggregation | Pulls the full chat history for a session and asks Yandex GPT to extract a depersonalized question/answer pair for knowledge-base verification. | Yandex Cloud LLM, Postgres |
| `workflows/06-help-feedback.json` | Help Feedback | Handles the "Helpful / Not helpful" feedback buttons — opens the gateway, records statistics, and routes to the chat-aggregation flow. | Postgres |
| `workflows/07-user-search.json` | User Search | Looks up an incoming Telegram user by ID, sets their session status, and greets them as a new or returning user. | Postgres |

## Before You Import

This repository contains **placeholders** in place of every secret. Replace them with your own values via n8n credentials and environment variables before running.

1. **Copy the env template** and fill in real values (do not commit `.env`):

   ```bash
   cp .env.example .env
   ```

2. **Create n8n credentials** referenced by the workflows (see [docs/credentials-setup.md](docs/credentials-setup.md) for a step-by-step guide):
   - Postgres connection
   - Telegram Bot
   - Yandex Cloud LLM API key (as Header Auth)
   - 1C-Connect Basic Auth
   - Google Sheets OAuth

3. **Replace placeholders** in the workflow JSONs (or set them via n8n's expression `={{$env.NAME}}`):

   | Placeholder | Where it appears |
   |---|---|
   | `<TELEGRAM_BOT_TOKEN>` | Telegram message URLs |
   | `<YANDEX_LLM_API_KEY>` | `Authorization: Api-Key …` headers |
   | `<YANDEX_FOLDER_ID>` | `gpt://<id>/yandexgpt/...` model URIs |
   | `<ONEC_CONNECT_BASIC_AUTH_BASE64>` | 1C-Connect HTTP requests |
   | `<QDRANT_HOST>:<QDRANT_PORT>` | Qdrant URLs |
   | `<N8N_HOST>` | Webhook host |
   | `<WEBHOOK_ID>` | 1C-Connect webhook path |
   | `<ONEC_CONNECT_LINE_ID_OPERATIVE>` | 1C-Connect line UUID |
   | `<ONEC_CONNECT_VERIFICATION_USER_ID>` | Verification bot user UUID |
   | `<GOOGLE_SHEET_ID>` | Google Sheets append node |
   | `<CLIENT_IP>` | (legacy debug header) |

4. **Import workflows into n8n**: open n8n → *Workflows* → *Import from File* → select each `workflows/*.json` (recommended order: 07 → 06 → 05 → 02 → 04 → 03 → 01, since later ones reference earlier ones by name).

5. **Wire up your database schema**. The workflows expect tables `chat_sessions`, `chat_messages`, `user_status`, `session_statistics`, `session_transfers`, `knowledge_verification`. The relevant SQL is embedded in the Postgres nodes — extract a schema from those statements before first run.

## Security

- The workflow files committed here have been sanitized: every secret value (Telegram bot token, Yandex API key, 1C-Connect Basic Auth, internal Qdrant IP, webhook URL, Google Sheets ID) was replaced with a `<PLACEHOLDER>`.
- The previously committed Telegram bot token and Yandex API key have been **revoked** by the owner.
- Do not commit `.env`. The provided `.gitignore` excludes it.

## Repository layout

```
.
├── README.md
├── .env.example
├── .gitignore
├── workflows/
│   ├── 01-main-dispatcher.json
│   ├── 02-routing.json
│   ├── 03-rag-agent.json
│   ├── 04-send-message.json
│   ├── 05-chat-aggregation.json
│   ├── 06-help-feedback.json
│   └── 07-user-search.json
└── docs/
    ├── architecture.md
    ├── credentials-setup.md
    └── workflows.md
```
