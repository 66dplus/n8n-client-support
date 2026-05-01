# Architecture

## Entry points

There are two ways a request enters the system:

1. **Telegram Trigger** (in `01-main-dispatcher`) — fires on every message and callback query from the bot.
2. **1C-Connect Webhook** (also in `01-main-dispatcher`) — receives events from the 1C-Connect helpdesk platform: new client messages, employee assignments, line transfers, file uploads, and request closures.

`01-main-dispatcher` is the single entry workflow; everything else is invoked via `Execute Workflow` nodes.

## Request flow (Telegram side)

1. **Parse Telegram Update** — turns the raw Telegram payload into a flat object (`chat_id`, `username`, `user_message`, `media_group_id`, file metadata).
2. **Open Gateway** (Postgres) — upserts a row in `user_status` and returns the user's current status, 1C-Connect IDs, and any active session.
3. **Route By Status** — branches by `status_id`:
   - new user → `Call Workflow: User Search` to greet and onboard
   - registered user → embed the message and search the verified-answers Qdrant collection (`Yandex: Compute Embedding` → `Qdrant: Search Verified Answers`)
4. **Routing** — if no verified answer matches, calls `02-routing` to classify the message (rule = 1/2/7/9). The dispatcher branches on the rule.
5. **RAG Agent** — for general questions (rule 1), calls `03-rag-agent`, which embeds the query, searches Qdrant, builds context, and asks Yandex GPT for an answer (with optional upsell).
6. **Send Message** — every outgoing message goes through `04-send-message`, which picks Telegram or 1C-Connect based on the user's current line.
7. **Help Feedback** — when the bot replies, it includes "Helpful / Not helpful" buttons. Pressing them re-enters `01-main-dispatcher` as a callback, which routes to `06-help-feedback`. If "not helpful", `06-help-feedback` calls `05-chat-aggregation` to extract a depersonalized question/answer pair for knowledge-base verification.

## Request flow (1C-Connect side)

1. **1C Connect Webhook** — receives the platform event.
2. **Parse 1C Connect Text** — extracts the bare message body, stripping decorations.
3. **Route By 1C Message Type** — branches by `message_type`: line transfer, employee assignment, request transfer, file received, request closed, ordinary message.
4. **Specialised Postgres operations** record the event (`SESSION TRANSFER`, `LINE TRANSFER`, `SET EMPLOYEE`, etc.) and update the active session.
5. **Send Message** delivers any reply back to the client (Telegram or 1C-Connect line).

## External systems

| System | Purpose | Connection style |
|---|---|---|
| Telegram Bot API | Inbound updates + outbound messages/files | HTTP Bot Token in URL |
| 1C-Connect | Helpdesk platform (lines, sessions, employees) | HTTP Basic Auth + SOAP for user metadata |
| Yandex Cloud LLM | Intent routing, query enrichment, answer generation, chat aggregation | API Key Header Auth |
| Qdrant | Vector search over knowledge-base chunks and verified Q&A | HTTP, two collections (chunks + verified answers) |
| OpenAI | Alternate RAG answer model (used in `03-rag-agent`) | OpenAI API key |
| Postgres | Sessions, messages, user statuses, verification queue, statistics | n8n credential |
| Google Sheets | Knowledge-base verification audit log | OAuth credential |

## Database tables (referenced by SQL in the workflows)

- `user_status` — Telegram user ↔ 1C-Connect user mapping, current support line, status ID
- `chat_sessions` — one row per active conversation, with `session_type` (main, action, business_assist, triggers, upsale, verification, …)
- `chat_messages` — every message in a session, with `author_type` ∈ {client, bot, employee}
- `session_statistics` — RAG metrics per session (average score, chunk count, rule used, etc.)
- `session_transfers` — log of line transfers
- `knowledge_verification` — queue of question/answer drafts pending employee approval
