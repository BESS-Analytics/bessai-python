# Changelog

All notable changes to the BESS AI Python SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2026-12-12

### Fixed

- `agent.create()` / `agent.update()` now send `analytics_mcp_config` (the MCP tools
  for the post-call analyst). The field was missing from `AgentCreateParams` /
  `AgentUpdateParams`, so it was accepted and **silently dropped** — agents ended up
  with an `analytics_prompt` but no post-call tools. It is also on the `AgentVersion`
  response type now, and the API returns it (it used to answer `null` regardless).
- Six more fields the API accepts were missing the same way and are now sent:
  `skill_ids`, `channels`, `live_instructions`, `noise_cancellation`,
  `silence_duration_ms`, `allow_interruptions`.
- `name=` works as an alias for `agent_name=` on create and update. `update(name=...)`
  used to be dropped silently; `create(name=...)` (as the README shows) was rejected.

### Changed

- **Unknown fields now raise.** `AgentCreateParams` / `AgentUpdateParams` reject a
  keyword they do not declare with a `pydantic.ValidationError`, before any request is
  sent, instead of ignoring it. A typo or a field this SDK version does not know yet
  fails loudly. If an upgrade starts raising for you, the field was never reaching the
  API.

## [0.2.0] - 2026-07-22

### Fixed

- `phone_number.update_agents()` no longer raises `AttributeError` — the HTTP
  clients were missing the `put` verb needed for `PUT /v1/phone-numbers/{id}/agents`.
  (The documented workaround, `phone_number.update(...)`, keeps working.)

### Removed

- The `streaming` resource (`AsyncBessAI.streaming.batch_call_status`). It targeted
  a WebSocket endpoint that does not exist on the platform, so it never worked.
  Poll `batch_call.retrieve()` / `batch_call.list_items()` for campaign progress.

### Added

- New `chat` resource module — text chat sessions over the same agent brain as voice
  (`docs/CHAT_AGENTS_SPEC.md`):
  - `create(agent_id=..., transport="rest"|"livekit", channel_type=..., dynamic_variables=..., external_user_key=...)` — `POST /v1/chat/sessions`
  - `create_test_session(agent_id=..., temp_config=..., dynamic_variables=...)` — `POST /v1/chat/test` (mirrors `call.create_test_call`; accepts draft agents)
  - `send_message(session_id, content)` — `POST /v1/chat/sessions/{id}/messages` (REST transport only)
  - `retrieve(session_id, skip=0, limit=50)` — `GET /v1/chat/sessions/{id}` (detail + paginated messages)
  - `list(skip=0, limit=20, agent_id=None, status=None, channel_type=None, from_date=None, to_date=None)` — `GET /v1/chat/sessions`
  - `close(session_id)` — `POST /v1/chat/sessions/{id}/close`
- New types: `ChatSession`, `ChatSessionDetail`, `ChatMessage`, `ChatTurnResult`,
  `ChatSessionCloseResult`, `ChatSessionCreateParams`, `ChatMessageCreateParams`,
  `ChatTestSessionCreateParams`.
- Both `BessAI` and `AsyncBessAI` expose the namespace as `client.chat`.
- `config.get_chat_pricing()` — `GET /v1/config/chat-pricing`.
- `config.get_pricing(provider_type, provider_name)` — `GET /v1/config/pricing/{type}/{name}`.
- New `widget` resource module — the embeddable voice/chat widget, fully scriptable:
  - `create`, `list`, `retrieve`/`get`, `update`, `delete`, `rotate` — `/v1/widgets` CRUD
  - `get_entitlement()` — read the one-time unlock state (unlocking happens in the console)
  - Widget responses include **`embed_code`** — the ready-to-paste `<script>` install
    snippet, built server-side from the widget's branding (no dashboard copy-paste;
    requires a backend with the `embed_code` field, released alongside this SDK).
- New types: `Widget`, `WidgetCreateParams`, `WidgetEntitlement`.

## [0.1.0] - 2026-03-07

### Added

- Initial release of the BESS AI Python SDK
- Sync (`BessAI`) and async (`AsyncBessAI`) clients
- Resource modules:
  - `agent` — Create, list, retrieve, update, delete, publish agents
  - `call` — Create phone/web/test calls, list, retrieve, end, delete
  - `phone_number` — CRUD for phone numbers with SIP connections
  - `batch_call` — Create and manage batch call campaigns
  - `workflow` — Generate, deploy, execute, and manage workflows
  - `analytic` — Get call analytics summaries, latency, daily breakdowns
  - `billing` — Credit balance, usage tracking, pricing, transactions
  - `config` — Provider configurations, defaults, supported languages
  - `knowledge_bases` — CRUD for knowledge bases and document uploads
  - `api_keys` — Create, rotate, revoke, and manage API keys
- Automatic retry with exponential backoff for transient errors (429, 5xx)
- Typed request parameters and Pydantic response models
- Exception hierarchy: `AuthenticationError`, `RateLimitError`, `NotFoundError`, etc.
- WebSocket streaming for real-time batch call status updates
- Environment variable support (`BESSAI_API_KEY`, `BESSAI_BASE_URL`)
- `py.typed` marker for PEP 561 type-checking support
