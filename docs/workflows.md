# Workflow Reference

Per-workflow detail: trigger, inputs, key nodes, downstream calls.

## 01 — Main Dispatcher

**Triggers**
- `Telegram Trigger` — every message + callback from the bot.
- `1C Connect Webhook` — events from the 1C-Connect platform.

**Key sub-flows**
- `/start` branch — onboards a new user via `Call Workflow: User Search`.
- Verified-answer fast path — embeds the user's message and searches Qdrant; if a high-confidence match exists, replies immediately.
- LLM routing path — calls `Call Workflow: Routing` to classify intent (rule 1/2/7/9) and dispatches:
  - Rule 1 (general) → `Call Workflow: RAG Agent` → `Call Workflow: Send AI Response`
  - Rule 2 (action) → forwards to a human via `Call Workflow: Send To Employee (Action)`
  - Rule 7 (noise) → returns the LLM's `direct_reply`
  - Rule 9 (business assist) → high-priority handoff
- 1C-Connect path — `Route By 1C Message Type` → specialised Postgres updates → `Call Workflow: Send …`

**Calls**: `02-routing`, `03-rag-agent`, `04-send-message` (indirectly via several `Call Workflow: Send …` nodes), `05-chat-aggregation`, `06-help-feedback`, `07-user-search`.

## 02 — Routing

**Trigger**: `When Executed by Another Workflow`. Inputs: `message`, `prompt` (the routing system prompt), user metadata.

**Logic**
1. `Yandex LLM: Classify Intent` returns `{rule, triggers, comment, direct_reply}`.
2. `Parse LLM Routing Response` extracts the JSON.
3. `Route By Rule` branches into `Rule 1: Main`, `Rule 5: Action`, `Rule 7: Auto AI Response`, `Rule 9: Business Assist`.
4. Side branches handle help-with-sign-in, username lookup, and a `Filter Active Sessions` step.

**Calls**: `04-send-message` (via `Send To User`, `Send To Employee`).

## 03 — RAG Agent

**Trigger**: `When Executed by Another Workflow`. Inputs: `qwery` (the user question), prompts, upsell flag.

**Logic**
1. `Yandex: Compute Embedding` embeds the question.
2. `Qdrant: Query Points` retrieves top-K chunks from the main knowledge collection.
3. `Filter By Score` drops low-relevance hits; `Build LLM Context` glues neighbouring chunks per parent document.
4. (Parallel) `Qdrant: Search Upsell Vectors` + `Build Upsell Context` for the optional upsell block.
5. `OpenAI: RAG Answer` (or alternative) produces the answer JSON: `{reasoning, answer, has_upsale, upsale_parent_id, success, source_ids}`.
6. `Calculate RAG Metrics` returns average score, chunks count, etc., for downstream session-statistics logging.

**Calls**: none (leaf workflow).

## 04 — Send Message

**Trigger**: `When Executed by Another Workflow`. Inputs: `chat_id`, `text`, optional file metadata, channel selector.

**Logic**
1. `Route By Channel` branches Telegram vs 1C-Connect.
2. **Telegram path**: builds the Bot-API URL, sends the message, optionally attaches inline keyboards (Helpful / Not helpful, Connect / Submit request).
3. **1C-Connect path**: posts to the appropriate line endpoint, splits files via `Loop Over Files`, sends caption + file pairs.
4. Error fallback: on Telegram error → `1C: Send Error Message`.

**Calls**: none (leaf workflow).

## 05 — Chat Aggregation

**Trigger**: `When Executed by Another Workflow`. Input: `session_id`.

**Logic**
1. `Get User Chat History` (Postgres) returns the full session history as JSON.
2. `Build Aggregation Context` formats it for the LLM.
3. `Yandex LLM: Aggregate Chat` extracts a depersonalized `client_question`/`answer` pair.
4. `Parse LLM Response` parses the LLM JSON; `If Validation Required` branches based on the `send_to_validation` flag.
5. Returns the parsed pair upstream so the dispatcher can persist it via `INSERT INTO knowledge_verification`.

**Calls**: none (leaf workflow).

## 06 — Help Feedback

**Trigger**: `When Executed by Another Workflow`. Input: callback data from a "Helpful / Not helpful" button.

**Logic**
1. `Open Gateway`, `Create Feedback Session` — Postgres housekeeping.
2. `Get Conversation History` — pull the chat for the relevant session.
3. `If Marked Helpful` →
   - **Yes** → log statistic + send confirmation reply (AI or Human variant).
   - **No** → log statistic + send fallback reply + forward to employee + (for AI replies) call `Send Task to Employee` to enqueue verification.

**Calls**: `04-send-message` indirectly via `Reply Helpful (AI/Human)`, `Reply Not Helpful (AI/Human)`, `Send Task to Employee` workflows.

## 07 — User Search

**Trigger**: `When Executed by Another Workflow`. Input: Telegram user ID + chat ID.

**Logic**
1. `DB: Search User By Telegram ID` — Postgres lookup.
2. `If New User` → branches to `Greet New User` (asks for e-mail) or `Greet Returning User` (welcome back).
3. `Set Status: Existing User` updates the user's row.

**Calls**: `04-send-message` indirectly via the greeting sub-workflows.
