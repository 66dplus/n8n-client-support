# Credentials Setup

Each workflow uses n8n credentials by ID. After importing, n8n will mark some nodes as "credentials missing" — open them and pick the credential you create here.

## 1. Postgres

`Settings → Credentials → New → Postgres`

- Host: `<your-postgres-host>`
- Database: from `.env` (`POSTGRES_DB`)
- User / Password: from `.env`
- Port: `5432`
- SSL: depends on your provider

Used by every Postgres node across every workflow.

## 2. Telegram Bot

`Settings → Credentials → New → Telegram API`

- Access Token: paste `TELEGRAM_BOT_TOKEN` from `.env`

Used by `Telegram Trigger`, `Telegram: Get File`, `Telegram: Forward File` in `01-main-dispatcher` and `04-send-message`.

The `Telegram: Send Message` HTTP nodes in `04-send-message` build the Bot API URL by hand. Replace `<TELEGRAM_BOT_TOKEN>` in those URLs with the same token, or replace the URL with `={{$env.TELEGRAM_BOT_TOKEN}}` interpolation.

## 3. Yandex Cloud LLM (Header Auth)

`Settings → Credentials → New → Header Auth`

- Name: `Yandex Cloud LLM`
- Header name: `Authorization`
- Header value: `Api-Key <YANDEX_LLM_API_KEY>`

Used by Yandex LLM HTTP nodes (`Yandex: Compute Embedding`, `Yandex LLM: Classify Intent`, `Yandex LLM: Aggregate Chat`, `Yandex LLM: Enrich Query`).

After binding the credential, replace the inline `Api-Key <YANDEX_LLM_API_KEY>` placeholder in `parameters.jsonHeaders` of each node with the credential reference, or simply leave the placeholder and let n8n's credential merge handle it.

You also need to replace `<YANDEX_FOLDER_ID>` inside every `modelUri` string (e.g., `gpt://<YANDEX_FOLDER_ID>/yandexgpt/latest`).

## 4. 1C-Connect Basic Auth

`Settings → Credentials → New → HTTP Basic Auth`

- Name: `1C-Connect Push API`
- User: your 1C-Connect bot login
- Password: your 1C-Connect bot password

Used by `Get All 1C Subscribers`, `1C: Send Log`, `1C: Send Message To Action Line`, `1C: Send AI Answer`, etc.

For the `1C SOAP: Update User Status` node (which uses a separate basic-auth credential), create a second `HTTP Basic Auth` credential with the SOAP-API user/password and bind it to that node.

## 5. OpenAI

`Settings → Credentials → New → OpenAI API`

- API Key: your OpenAI key

Used by `OpenAI: RAG Answer` in `03-rag-agent`.

## 6. Google Sheets

`Settings → Credentials → New → Google Sheets OAuth2 API`

Follow the OAuth flow. After authorizing, edit `Google Sheets: Append Knowledge Base Row` in `01-main-dispatcher` and pick this credential. Replace `<GOOGLE_SHEET_ID>` in the node's `documentId` with your spreadsheet ID.

## 7. Qdrant

`Settings → Credentials → New → Qdrant API`

- URL: `http://<QDRANT_HOST>:<QDRANT_PORT>`
- API Key: your Qdrant key (if any)

Used by the `Qdrant: Query Points` and `Qdrant: Search Upsell Vectors` nodes in `03-rag-agent`.

For the raw HTTP Qdrant calls (`Qdrant: Fetch Parent Chunks`, `Qdrant: Search Verified Answers`), edit the URL and replace `<QDRANT_HOST>:<QDRANT_PORT>` with your real host:port.
