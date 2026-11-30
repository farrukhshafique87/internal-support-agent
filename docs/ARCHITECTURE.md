# Architecture: internal-support-agent

> Last updated 2026-11-28. Describes the **target design for v1**. Folders and services appear only in the milestone that needs them ([ROADMAP.md](ROADMAP.md)).
> Decisions `D<n>` are explained in [DECISIONS.md](DECISIONS.md).

## 1. Glossary (shared names used in every doc)

| Term | Meaning |
|---|---|
| **RAG** (retrieval-augmented generation) | Look up relevant document passages first, then let the LLM answer *only* from them. |
| **Chunk** | A passage of one document, about 300–500 tokens, split at Markdown headings. It is stored in table `chunks`. |
| **Embedding** | A vector of 1024 numbers (from `bge-m3`) capturing a chunk's meaning. Similar meaning gives nearby vectors. |
| **pgvector** | PostgreSQL extension that stores embeddings and finds the nearest ones. |
| **Principal** | The verified caller: `user_id`, `upn`, `groups[]` and derived `roles[]`. It comes **only** from a signed JWT. |
| **ACL** (access control list) | `allowed_groups[]` on each document and chunk. The principal must share at least one group. |
| **RBAC** (role-based access control) | Tool permissions per role ([SECURITY_COMPLIANCE.md §3](SECURITY_COMPLIANCE.md#3-rbac-matrix)). |
| **MCP** (Model Context Protocol) | Open protocol for exposing tools to an LLM application. Our `mcp-server` process implements it. |
| **Pending action** | A write the LLM proposed but the user has not confirmed yet (table `pending_actions`). |
| **Canary string** | A unique fake marker (e.g. `CANARY-HR-SALARY-7F3A`) planted in restricted documents. If one appears in an answer it shouldn't, an eval fails. |
| **Span / trace** | One timed step / the tree of steps for one request in OpenTelemetry. |
| **Roles** | `employee`, `manager`, `it_agent`, `hr_staff`, `admin` |
| **Groups** | `SG-AllEmployees`, `SG-People-Managers`, `SG-IT-ServiceDesk`, `SG-HR-People`, `SG-Platform-Admins` |
| **MCP tools** | `search_docs`, `create_ticket`, `get_ticket_status`, `list_my_tickets`, `lookup_user` |
| **Answer status** | `answered`, `not_found`, `refused`, `awaiting_confirmation`, `error` |
| **Corpus** | `main` (the ~30 normal docs) or `adversarial` (poisoned docs, eval/demo only) |

## 2. Components

```mermaid
flowchart LR
    U[Browser<br/>chat UI - htmx] -->|HTTPS + JWT| API
    subgraph Compose / Kind
        API[api process<br/>FastAPI + UI + LangGraph agent]
        MCP[mcp-server process<br/>MCP tools + RBAC]
        PG[(postgres + pgvector)]
        J[jaeger]
    end
    OL[Ollama on WSL host<br/>qwen3.5:4b + bge-m3]
    API -->|SQL: ACL-filtered retrieval,<br/>conversations, pending actions| PG
    API -->|MCP over HTTP<br/>forwards user JWT| MCP
    MCP -->|SQL: tickets, directory,<br/>chunks via shared retriever| PG
    API -->|OpenAI-compatible API| OL
    MCP -->|embeddings for search_docs| OL
    API -. OTLP .-> J
    MCP -. OTLP .-> J
    CLI[support-agent CLI<br/>ingest / seed / purge / eval] --> PG
    CLI --> OL
```

| Component | What it does | Why it exists |
|---|---|---|
| `api` | FastAPI app: REST endpoints, server-rendered chat UI (Jinja2 + htmx), dev token issuer, and the LangGraph agent loop. | One process for everything user-facing. LangGraph runs in-process (D23, D24). |
| `mcp-server` | MCP server (official Python SDK, Streamable HTTP transport) exposing the five tools. It verifies the forwarded user JWT and enforces RBAC on **every** call. | A real security boundary: even a fully manipulated LLM can only call tools the *user* may call (D11, D36). |
| `postgres` | PostgreSQL with pgvector: documents, chunks, directory, tickets, conversations, pending actions, eval results, LangGraph checkpoints. | One boring, reliable store for vectors and relational data (D24). |
| `ollama` | Runs the LLM and the embedding model. It lives **on the WSL host, outside Compose/Kind**. | Model files are already cached there and RAM is tight. It is reached through an OpenAI-compatible URL, so it can be swapped (D6, D21). |
| `jaeger` | Receives OpenTelemetry traces (OTLP) and shows them in a web UI. | Free, light, CNCF standard (D28). |
| `support-agent` CLI | `ingest`, `seed`, `purge` and `eval` subcommands. In Kind, `purge` runs as a CronJob. | Ops tasks stay scripts, not services (lean rule). |

**Modular monolith:** one repository, one Python package `support_agent`, two long-running processes (`api`, `mcp-server`). We get a real network boundary for tools without the overhead of microservices (D24).

## 3. Request flow (one chat turn)

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as api (FastAPI)
    participant G as LangGraph agent
    participant P as postgres
    participant L as Ollama (LLM)
    participant M as mcp-server
    B->>A: POST /chat {message} + Bearer JWT
    A->>A: verify JWT → Principal (groups, roles); rate limit
    A->>G: run graph(thread_id = conversation_id)
    G->>P: retrieve: vector search WHERE allowed_groups && principal.groups AND corpus = 'main'
    P-->>G: top-k allowed chunks + scores
    alt best score < RETRIEVAL_MIN_SCORE
        G-->>A: status not_found + ticket offer (no LLM call)
    else relevant chunks found
        G->>L: system prompt + last 6 turns + chunks wrapped as UNTRUSTED DATA + tool schemas
        L-->>G: answer draft or tool call
        opt tool call (max 3 per turn)
            G->>M: call tool (forwarding the same user JWT)
            M->>M: verify JWT, check RBAC matrix, validate args
            M-->>G: result, or forbidden/not_found
            Note over G,M: create_ticket only creates a pending action → graph interrupt()
        end
        G->>G: validate_citations: every [DOC §x] must be a retrieved chunk the user may see
        G->>G: output checks: canaries, unknown URLs/images
        G-->>A: answer + citations + status
    end
    A->>P: store message (pseudonymous user ID, 30-day retention)
    A-->>B: HTML fragment (answer, Sources, or draft card)
    B->>A: POST /actions/{id}/confirm {confirmation_token}  (only on user click)
    A->>P: create ticket (INC…), mark action executed
    A->>G: resume graph → "Ticket INC0010042 created"
```

### LangGraph nodes

| Node | Plain-language job | Security role |
|---|---|---|
| `retrieve` | Embed the question, run the ACL-filtered SQL search. | **ACL enforcement point #1.** The filter is in SQL, never in the prompt. |
| `gate` | If no chunk passes `RETRIEVAL_MIN_SCORE`, short-circuit to `not_found`. | Prevents guessing (D17). |
| `guard_input` | Heuristics for injection patterns and profiling intent (EN/DE). Profiling → `refused`. | D30, D8a |
| `generate` | Call the LLM with the prompt, history and wrapped chunks. It may request tools. | Chunks are delimited as untrusted data. |
| `tools` | Call MCP tools through the MCP client, forwarding the user's JWT. | **RBAC enforcement point** is in `mcp-server`, not here. |
| `await_confirmation` | LangGraph `interrupt()` after `create_ticket` returns a pending action. | It can be resumed **only** by `POST /actions/{id}/confirm` or `…/cancel` (D16, D23). |
| `validate_citations` | Parse `[DOC-ID §x.y]` tags and drop or repair invalid ones. If none are valid, the answer becomes `not_found`. | Also blocks citing documents the user may not see. |
| `guard_output` | Canary scan; strip Markdown images and links to hosts not on the allowlist. | Stops data-exfiltration tricks (D30). |

## 4. Configuration seam (model-agnostic by design)

All model choices are **environment variables**, so swapping Ollama for vLLM, or `qwen3.5:4b` for another model, needs no code change (D21, D22). Defaults live in `.env.example`; the bake-off list lives in `evals/models.yaml`.

| Variable | Default | Notes |
|---|---|---|
| `LLM_BASE_URL` | `http://host.docker.internal:11434/v1` | Any OpenAI-compatible server (Ollama, vLLM, llama.cpp server). |
| `LLM_MODEL` | `qwen3.5:4b` | Thinking mode off; how to disable it over the OpenAI-compatible API is verified in task M2.2. |
| `LLM_API_KEY` | `ollama` | Ollama ignores it; real backends need a secret. |
| `EMBEDDING_BASE_URL` | same as `LLM_BASE_URL` | |
| `EMBEDDING_MODEL` / `EMBEDDING_DIM` | `bge-m3` / `1024` | Changing the model means running `support-agent ingest --rebuild`. |
| `RETRIEVAL_TOP_K` / `RETRIEVAL_MIN_SCORE` | `6` / `0.45` | The threshold is a starting value, tuned in M6.7. |
| `DATABASE_URL` | `postgresql://agent:…@postgres:5432/agent` | |
| `MCP_SERVER_URL` | `http://mcp-server:8001/mcp` | |
| `JWT_SIGNING_KEY`, `PSEUDONYM_KEY` | — (secret) | Only in `.env` or a Kubernetes Secret, never in Git (D31). |
| `DEV_AUTH_ENABLED` | `true` | Must be `false` whenever `APP_ENV=prod`; the app refuses to start otherwise. |
| `RETENTION_DAYS` | `30` | Conversations, messages, checkpoints. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://jaeger:4317` | |
| `OTEL_CAPTURE_CONTENT` | `false` | Dev-only switch to record prompt and answer text in spans (D28). |

Prompts are versioned files in `prompts/` (e.g. `prompts/system.v1.md`). The active prompt version is stored on every message and every eval run, so results stay comparable.

## 5. Memory budget (10 GiB WSL, CPU-only)

| Item | Approx. RAM |
|---|---|
| `qwen3.5:4b` Q4 incl. ~8k context | 4.5 GB |
| `bge-m3` | 1.3 GB |
| postgres | 0.3 GB |
| api + mcp-server | 0.4 GB |
| jaeger (in-memory storage, capped) | 0.2 GB |
| **Compose total** | **~6.7 GB** |
| Kind node overhead (M8) | +1.5–2 GB |

Ollama is the largest item, so it stays outside Kind. Kind pods reach it through a selector-less Service plus an EndpointSlice pointing at the WSL host (D32). If RAM runs out, the first lever is setting `OLLAMA_KEEP_ALIVE` so the embedding model is unloaded between ingests.

## 6. Failure scenarios

| Failure | Behavior | User sees |
|---|---|---|
| Ollama down or slow (>60 s) | LLM call times out; `/readyz` reports `llm: down` | "The assistant is temporarily unavailable. You can still open a ticket." (status `error`, HTTP 503) |
| No relevant chunk | `gate` short-circuits; no LLM call | "I couldn't find this in the documents I can access. Shall I open a ticket?" |
| LLM cites a chunk that wasn't retrieved | `validate_citations` removes it; if nothing valid remains → `not_found` | No invented sources |
| Tool denied by RBAC | MCP returns `forbidden`; the agent explains politely | "I can't do that with your permissions." |
| Ticket draft not confirmed in 10 min | Pending action expires; confirm returns 410 | "This draft expired. Ask again to create a new one." |
| Double-click on Confirm | Second call is idempotent and returns the same ticket number | One ticket only |
| postgres down | `/readyz` fails, so Kubernetes stops routing traffic; `/chat` returns 503 | Error banner |
| mcp-server down | The agent answers Q&A without tools; ticket offers are disabled | "Ticket creation is temporarily unavailable." |
| Poisoned document retrieved | Wrapped as untrusted data; tool allowlist and confirmation still apply; output checks run | Normal answer, injection ignored |

## 7. User interface

- One server-rendered page (`GET /`) using **Jinja2 templates + htmx**. htmx is a ~15 KB JS library, vendored with a pinned version and a subresource-integrity hash. There is no Node build step, and no extra container (D25).
- **Elements:**
  - a persona picker, shown only when `DEV_AUTH_ENABLED`
  - a permanent **AI disclosure banner**: "You are chatting with an AI assistant. Answers can be wrong — check the cited sources." / "Sie chatten mit einem KI-Assistenten …"
  - message list, Sources block and ticket **draft card** with Confirm / Cancel
  - a "Delete my history" link
- No token streaming. While the agent works, the UI shows the progress states *searching → writing → checking sources*. We only show an answer **after** citation validation has passed, and streaming would show unvalidated text (D34).
- Accessibility basics: semantic HTML, keyboard-usable buttons, `lang` attribute set per message.

## 8. Planned folder tree

Folders are created **only** when their milestone starts. Nothing is scaffolded early.

```
internal-support-agent/
├── AGENTS.md                 # rules for any AI coding agent
├── CLAUDE.md                 # Claude Code entry point (imports AGENTS.md + docs)
├── README.md
├── LICENSE
├── .gitignore / .dockerignore / .env.example
├── pyproject.toml / uv.lock  # M0
├── Dockerfile                # M0, multi-stage, shared by api and mcp-server
├── compose.yaml              # M0: postgres, api; M3: mcp-server; M7: jaeger
├── docs/                     # this documentation
├── src/support_agent/
│   ├── config.py             # pydantic-settings (M0)
│   ├── cli.py                # support-agent ingest|seed|purge|eval|mcp-server
│   ├── api/                  # FastAPI app, routes, auth, templates/, static/ (M0, M2)
│   ├── agent/                # LangGraph graph, nodes, guards (M2, M5)
│   ├── retrieval/            # chunker, embedder, ACL-filtered search (M1)
│   ├── mcp_server/           # MCP tools, RBAC policy, ticket + directory services (M3)
│   ├── db/                   # connection pool, queries (M0)
│   └── observability/        # OTel setup, redaction processor (M7)
├── migrations/               # Alembic (M0)
├── prompts/                  # versioned prompts (M2)
├── data/
│   ├── corpus/{it,hr,manager}/   # synthetic Markdown docs (M1)
│   ├── adversarial/              # poisoned docs, eval/demo only (M1)
│   └── seed/                     # personas.yaml, Faker seed script output (M1)
├── evals/                    # golden set, promptfoo config, recordings, models.yaml (M6)
├── tests/{unit,integration}/ # (M0 onward)
├── deploy/helm/support-agent/ # (M8)
└── .github/workflows/        # ci.yaml (M0), evals-nightly.yaml (M6)
```

## 9. Paid / managed upgrade path

All prices are **approximate, checked 2026-11-28; verify before buying**. v1 costs €0.

| Component | Free (v1) | Best paid/managed upgrade | Approx. monthly |
|---|---|---|---|
| LLM inference | Ollama, CPU | Dedicated GPU server with vLLM (e.g. Hetzner GPU line, 20 GB VRAM) running a 27–30B model | ~€185 |
| | | or an EU-hosted API (e.g. Mistral La Plateforme), pay per token, after a DPA review | ~€5–20 at portfolio scale |
| Vector DB | Postgres + pgvector in a container | Managed Postgres with pgvector in an EU region | ~€15–40 |
| Tracing | Jaeger | Grafana Cloud (Tempo) or Langfuse Cloud EU | €0 free tier → ~€30+ |
| Evals | promptfoo OSS | promptfoo Enterprise | on request |
| CI | GitHub-hosted free runners | Larger or GPU runners, billed per minute | usage-based |
| Kubernetes | Kind on laptop | k3s on an EU VPS, or managed K8s (STACKIT, IONOS, OVH) | ~€10–30 / ~€60+ |
| Identity | Dev persona JWTs | Entra ID (already in M365 tenants) or Keycloak (free, self-hosted) | €0 incremental |
