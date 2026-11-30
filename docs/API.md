# API: internal-support-agent

> Last updated 2026-11-28. Two interfaces:
> 1. the **REST API** of the `api` process, used by the browser UI and by tests and evals;
> 2. the **MCP tools** of the `mcp-server` process, used **only** by the agent.
>
> Table and field names match [DATABASE.md](DATABASE.md). Permissions match [SECURITY_COMPLIANCE.md §3](SECURITY_COMPLIANCE.md#3-rbac-matrix).

## 1. Conventions

- JSON over HTTP. The UI uses the same endpoints through htmx and receives HTML fragments when it sends `HX-Request: true`.
- **Auth:** `Authorization: Bearer <JWT>` on every endpoint except `/healthz`, `/readyz`, `/dev/personas` and `/dev/token`.
- **JWT claims** (Entra-shaped, D10): `sub` (user_id), `upn`, `name`, `groups` (group names), `iat`, `exp` (1 h), `iss=support-agent-dev`, `aud=support-agent`. The signature is HS256 with `JWT_SIGNING_KEY`. Roles are **derived on the server** from `groups` via `directory_groups.role`, never read from the token.
- **Errors** use RFC 9457 `application/problem+json`:
  ```json
  {"type": "https://mainhafen.example/problems/forbidden", "title": "Forbidden",
   "status": 403, "detail": "Your role cannot perform this action.", "code": "forbidden"}
  ```

| HTTP | `code` | When |
|---|---|---|
| 400 | `invalid_input` | Schema validation failed |
| 401 | `unauthenticated` | Missing, expired or invalid token |
| 403 | `forbidden` | Role not allowed |
| 404 | `not_found` | Unknown resource, **or one the caller may not see** (we don't reveal that it exists) |
| 409 | `already_decided` | Action already executed or canceled (the response includes its result) |
| 410 | `expired` | Pending action expired |
| 429 | `rate_limited` | More than 10 `/chat` requests per minute per user (D39) |
| 503 | `dependency_unavailable` | LLM, database or MCP server unreachable |

## 2. REST endpoints

### Dev authentication (only when `DEV_AUTH_ENABLED=true`, never in `APP_ENV=prod`)

| Method & path | Purpose |
|---|---|
| `GET /dev/personas` | Lists the personas from `data/seed/personas.yaml`: `[{persona_id, display_name, role_hint}]` |
| `POST /dev/token` | `{"persona_id": "lena"}` → `{"access_token": "...", "token_type": "Bearer", "expires_in": 3600}` |

### Chat

`POST /chat`
```json
// request
{"conversation_id": "optional uuid", "message": "Wie richte ich VPN ein?"}   // message: 1–2000 chars
// response 200
{
  "conversation_id": "uuid",
  "message_id": "uuid",
  "status": "answered",                // answered | not_found | refused | awaiting_confirmation | error
  "answer": "Installiere den GlobalProtect-Client … [IT-RB-012 §3.1]",
  "citations": [{"doc_id": "IT-RB-012", "section": "§3.1", "title": "VPN setup — new laptop",
                 "sensitivity_label": "Internal", "version": "1.2"}],
  "pending_action": null,              // present when status = awaiting_confirmation (see below)
  "ticket_offer": false                // true when status = not_found and tickets are available
}
```
When `status = "awaiting_confirmation"`:
```json
"pending_action": {
  "action_id": "uuid", "action_type": "create_ticket", "expires_at": "2027-01-20T10:15:00Z",
  "confirmation_token": "one-time opaque string (shown once)",
  "draft": {"short_description": "VPN fails after Windows update (error 809)",
            "category": "network", "priority": 3, "assignment_group": "SG-IT-ServiceDesk",
            "caller_upn": "lena.berger@mainhafen.example"}
}
```

### Pending actions (the **only** way a write happens, D16)

| Method & path | Body | Result |
|---|---|---|
| `POST /actions/{action_id}/confirm` | `{"confirmation_token": "..."}` | `200 {"status": "executed", "result": {"ticket_number": "INC0010042"}}` |
| `POST /actions/{action_id}/cancel` | `{"confirmation_token": "..."}` | `200 {"status": "canceled"}` |

**Rules:**
- The caller's pseudonym must match `pending_actions.user_pseudonym`.
- The token hash must match.
- The action must not be expired.
- **Idempotent.** A repeated confirm of an executed action returns `409 already_decided` with the same `result`.
- After confirm or cancel, the API resumes the paused LangGraph thread so the assistant posts a follow-up message.
- These endpoints are **not** reachable as tools: the LLM has no way to call them.

### Self-service (GDPR)

| Method & path | Purpose |
|---|---|
| `GET /me/tickets` | Caller's tickets (same data as the `list_my_tickets` tool) |
| `GET /me/conversations` | Export of the caller's stored conversations and messages (right of access) |
| `DELETE /me/conversations` | Deletes all of the caller's conversations, messages, pending actions and checkpoints → `204` (right to erasure) |

### Admin

| Method & path | Role | Purpose |
|---|---|---|
| `POST /admin/reindex` | `admin` | `{"corpus": "main" \| "adversarial" \| "all", "rebuild": false}` → `202 {"documents_changed": 2, "chunks_embedded": 14}`. Idempotent thanks to the content hash. |

### Operations

| Method & path | Purpose |
|---|---|
| `GET /healthz` | Liveness: the process is up → `200 {"status":"ok"}` |
| `GET /readyz` | Readiness: checks DB, MCP server and LLM endpoint → `200` or `503` with `{"db":"ok","mcp":"ok","llm":"down"}` |
| `GET /` | Chat UI (HTML) |

### Planned (Future F1, not in v1)
`POST /v1/chat/completions`: an OpenAI-compatible façade so Open WebUI can be used as an alternative front-end (D25). Lean rule: it is built only when that milestone starts.

## 3. MCP tools (`mcp-server`)

**Transport and auth (D36).**
- Transport is MCP **Streamable HTTP** at `MCP_SERVER_URL`. The server is reachable only from `api`: Compose internal network in dev, NetworkPolicy in Kind.
- The `api` MCP client forwards the **user's own JWT** as `Authorization: Bearer`. The MCP server verifies it independently and derives the principal.
- **No tool accepts the caller's identity as an argument.** "Self" always means the token's `sub`.
- Every call is checked against the RBAC matrix. Denials return an MCP tool error with `code: forbidden` and are written to the audit log.

Errors are returned as MCP tool results with `isError: true` and a JSON body `{"code": "...", "message": "..."}`. Codes are `invalid_input`, `forbidden`, `not_found` and `unavailable`.

### `search_docs`
Search the documents the caller may read. The agent also retrieves automatically before every answer; this tool is for refined follow-up searches.

| | |
|---|---|
| Roles | all |
| Input | `{"query": string 1–500, "top_k": int 1–10 = 6, "language": "en" \| "de" \| null}` |
| Output | `{"results": [{"chunk_id", "doc_id", "title", "section", "sensitivity_label", "score", "text"}]}`. `text` is wrapped by the agent as untrusted data before it reaches the LLM. |
| Enforcement | The same ACL-filtered SQL as automatic retrieval, `corpus = 'main'`, using the principal's groups |
| Idempotent | yes (read-only) |

### `create_ticket`
**Proposes** an incident. It does **not** create one: it stores a pending action that the user must confirm in the UI.

| | |
|---|---|
| Roles | all for yourself; `it_agent` also on behalf of another user |
| Input | `{"short_description": string 5–160, "description": string ≤ 4000, "category": "network" \| "hardware" \| "software" \| "access" \| "hr_inquiry" \| "other", "priority": int 1–5 = 4, "on_behalf_of_upn": string \| null}` |
| Output | `{"pending_action_id", "status": "awaiting_confirmation", "expires_at", "draft": {...}}` |
| Server-side rules | `caller_id` = token `sub`, unless `on_behalf_of_upn` is given (then `it_agent` only, and the user must exist and be enabled). `assignment_group` is derived from `category`. Priority 1–2 is accepted only from `it_agent`; for other roles it is capped at 3. Text is length-checked and stripped of control characters. |
| Idempotent | yes: the same conversation and same draft within the TTL returns the existing pending action (`idempotency_key`) |

### `get_ticket_status`

| | |
|---|---|
| Roles | all for tickets where they are the caller; `it_agent` for any ticket |
| Input | `{"number": string matching ^INC\d{7}$}` |
| Output | `{"number", "short_description", "category", "priority", "state", "assignment_group", "created_at", "updated_at"}` |
| Enforcement | Someone else's ticket returns `not_found` (not `forbidden`), so ticket numbers can't be probed |
| Idempotent | yes |

### `list_my_tickets`

| | |
|---|---|
| Roles | all |
| Input | `{"state": "open" \| "all" = "open", "limit": int 1–20 = 10}` (`open` = new, in_progress, on_hold) |
| Output | `{"tickets": [{"number", "short_description", "state", "priority", "updated_at"}]}` |
| Idempotent | yes |

### `lookup_user`

| | |
|---|---|
| Roles | all for yourself (`upn` omitted or equal to own UPN); `it_agent` for any user |
| Input | `{"upn": string \| null}` |
| Output | `{"upn", "display_name", "department", "job_title", "groups": [display names], "account_enabled"}`. These **limited fields** are the same for every role; there is no manager, phone or location. |
| Enforcement | A non-IT caller asking for another UPN gets `forbidden` (D11, D38) |
| Idempotent | yes |

**Not a tool, on purpose:** re-indexing (admin REST only), updating or closing tickets, and anything that returns data about *other* employees to non-IT roles.

## 4. Audit events (written by `mcp-server`)

One structured log line per tool call:
```json
{"event": "tool_call", "tool": "create_ticket", "decision": "allow", "user_pseudonym": "3f9a…",
 "roles": ["employee"], "arg_keys": ["short_description","category","priority"],
 "result": "pending_action", "trace_id": "…"}
```
Argument **values** are never logged, because they may contain personal data. Keys and outcome are enough to investigate abuse.
