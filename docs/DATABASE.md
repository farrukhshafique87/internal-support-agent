# Database: internal-support-agent

> Last updated 2026-11-28. PostgreSQL 17+ with the `pgvector` extension, one database `agent`.
> Schema changes go through **Alembic migrations** in `migrations/`. Never edit tables by hand.
> Each table is created by the migration in the milestone listed (see [ROADMAP.md](ROADMAP.md)).

## 1. Overview

```mermaid
erDiagram
    documents ||--o{ chunks : "split into"
    directory_users ||--o{ group_members : ""
    directory_groups ||--o{ group_members : ""
    directory_users ||--o{ tickets : "caller"
    directory_groups ||--o{ tickets : "assignment_group"
    conversations ||--o{ messages : ""
    conversations ||--o{ pending_actions : ""
    pending_actions |o--o| tickets : "creates"
    eval_runs ||--o{ eval_results : ""
```

**Personal-data map.**
- Real-world personal data: **none**. Everything is synthetic.
- *Treated as* personal data, so the design is production-ready:
  - `directory_users` and `tickets.caller_id`: identifiable.
  - `conversations` and `messages`: pseudonymous.

## 2. Knowledge base (M1)

### `documents`
One row per source Markdown file. Values come from the file's YAML front matter.

| Column | Type | Notes |
|---|---|---|
| `doc_id` | `text` PK | e.g. `IT-RB-012`, `HR-POL-007`, `MGR-GD-003`, `ADV-002` |
| `title` | `text` | |
| `doc_type` | `text` | `it_runbook` \| `hr_policy` \| `manager_guide` \| `adversarial` |
| `language` | `text` | `en` \| `de` |
| `translation_of` | `text` NULL | `doc_id` of the original, for the ~5 bilingual pairs |
| `allowed_groups` | `text[]` | e.g. `{SG-HR-People}`. **Must not be empty**; ingest rejects documents without it. |
| `sensitivity_label` | `text` | `Public` \| `Internal` \| `Confidential` (Purview-style; display and logs only) |
| `owner_group` | `text` | Group responsible for the content |
| `version` | `text` | e.g. `1.2` |
| `corpus` | `text` | `main` \| `adversarial` |
| `source_path` | `text` | e.g. `data/corpus/it/IT-RB-012-vpn-setup.md` |
| `content_hash` | `text` | SHA-256 of the file. Unchanged hash → skip re-embedding. |
| `ingested_at` | `timestamptz` | |

### `chunks`

| Column | Type | Notes |
|---|---|---|
| `chunk_id` | `text` PK | `<doc_id>#<chunk_index>`, e.g. `IT-RB-012#4` |
| `doc_id` | `text` FK → `documents` ON DELETE CASCADE | |
| `chunk_index` | `int` | Order within the document |
| `section` | `text` | Citation anchor, e.g. `§3.1` |
| `section_path` | `text` | e.g. `VPN setup › 3 Install › 3.1 Windows` |
| `language` | `text` | Copied from the document |
| `content` | `text` | Chunk text including its heading line |
| `token_estimate` | `int` | ≈ characters ÷ 4 (approximation; no tokenizer dependency) |
| `embedding` | `vector(1024)` | `bge-m3` output, normalized |
| `allowed_groups` | `text[]` | **Copied** from the document so the filter needs no join |
| `sensitivity_label` | `text` | Copied |
| `corpus` | `text` | Copied |
| `content_hash` | `text` | SHA-256 of `content` |

**The ACL-filtered search (enforcement point #1):**
```sql
SELECT chunk_id, doc_id, section, content, sensitivity_label,
       1 - (embedding <=> %(q)s) AS score          -- cosine similarity
FROM chunks
WHERE allowed_groups && %(principal_groups)s       -- at least one shared group
  AND corpus = ANY(%(corpora)s)                    -- 'main' only, except in evals
ORDER BY embedding <=> %(q)s
LIMIT %(top_k)s;
```
`principal_groups` comes from the verified JWT, never from user input or the LLM.

**Indexes.**
- `GIN (allowed_groups)` and `btree (doc_id)`.
- **No vector index in v1** (D35). At ~300 chunks, an exact sequential scan takes well under 10 ms and always returns the *true* top-k *after* the ACL filter.
- An approximate HNSW index can return fewer than k results when combined with a filter. We'll add HNSW (with `hnsw.iterative_scan`) only above roughly 10k chunks.

## 3. Mock directory (M1). Entra ID-style

### `directory_users`

| Column | Type | Notes |
|---|---|---|
| `user_id` | `uuid` PK | Like an Entra object ID |
| `upn` | `text` UNIQUE | `lena.berger@mainhafen.example` |
| `display_name` | `text` | |
| `given_name`, `surname` | `text` | |
| `job_title` | `text` | |
| `department` | `text` | Sales, Finance, Engineering, Operations, IT, HR, Platform |
| `office_location` | `text` | Frankfurt, Hamburg, Remote |
| `account_enabled` | `boolean` | |

**Deliberately omitted:** manager, phone, birth date, employee ID. No feature needs them (data minimization, D38).

### `directory_groups`

| Column | Type | Notes |
|---|---|---|
| `group_name` | `text` PK | The five groups in the glossary |
| `display_name` | `text` | |
| `description` | `text` | |
| `role` | `text` | `employee` \| `manager` \| `it_agent` \| `hr_staff` \| `admin` (the group → role mapping) |

### `group_members`
`(group_name FK, user_id FK)` composite PK.

Seed data:
- About 26 users; every user is in `SG-AllEmployees`.
- 3 users in `SG-IT-ServiceDesk`, 2 in `SG-HR-People`, 4 in `SG-People-Managers`, 1 in `SG-Platform-Admins`.
- Generated by `support-agent seed` with a fixed Faker seed, plus the named personas from `data/seed/personas.yaml` (D14).

## 4. Mock ticket system (M1 table, M3 writes). ServiceNow-style incident

### `tickets`

| Column | Type | Notes |
|---|---|---|
| `number` | `text` PK | `INC` + 7 digits, from sequence `ticket_number_seq` starting at `0010001` |
| `caller_id` | `uuid` FK → `directory_users` | Who the incident is *for* |
| `opened_by` | `uuid` FK → `directory_users` | Who created it (differs only when an `it_agent` raises it for someone) |
| `short_description` | `text` | ≤ 160 chars |
| `description` | `text` | ≤ 4000 chars |
| `category` | `text` | `network` \| `hardware` \| `software` \| `access` \| `hr_inquiry` \| `other` |
| `priority` | `smallint` | 1 Critical, 2 High, 3 Moderate, 4 Low, 5 Planning (default 4) |
| `state` | `text` | `new` \| `in_progress` \| `on_hold` \| `resolved` \| `closed` \| `canceled` |
| `assignment_group` | `text` FK → `directory_groups` | Derived **server-side** from the category: `hr_inquiry` → `SG-HR-People`, everything else → `SG-IT-ServiceDesk` |
| `source` | `text` | `agent` \| `seed` |
| `pending_action_id` | `uuid` NULL UNIQUE | Links an agent-created ticket to its confirmation; also enforces at most one ticket per action |
| `created_at`, `updated_at` | `timestamptz` | |

About 40 seeded tickets in mixed states, so `list_my_tickets` and `get_ticket_status` have realistic data.

## 5. Agent state (M2, M3)

### `conversations`

| Column | Type | Notes |
|---|---|---|
| `conversation_id` | `uuid` PK | Also the LangGraph `thread_id` |
| `user_pseudonym` | `text` | `HMAC-SHA256(PSEUDONYM_KEY, user_id)`, hex. **The real user ID is not stored here.** |
| `created_at`, `last_activity_at` | `timestamptz` | Retention is counted from `last_activity_at` |

### `messages`

| Column | Type | Notes |
|---|---|---|
| `message_id` | `uuid` PK | |
| `conversation_id` | `uuid` FK ON DELETE CASCADE | |
| `role` | `text` | `user` \| `assistant` |
| `content` | `text` | Message text (may contain what the user typed, so it is deleted after 30 days) |
| `status` | `text` NULL | Answer status (assistant messages) |
| `citations` | `jsonb` | `[{"doc_id","section","chunk_id"}]` |
| `prompt_version` | `text` | e.g. `system.v1` |
| `model` | `text` | e.g. `qwen3.5:4b` |
| `latency_ms` | `int` | |
| `created_at` | `timestamptz` | |

The agent sends only the **last 6 turns** to the LLM as context (D18).

### `pending_actions`

| Column | Type | Notes |
|---|---|---|
| `action_id` | `uuid` PK | |
| `conversation_id` | `uuid` FK ON DELETE CASCADE | |
| `user_pseudonym` | `text` | Must match the confirming principal's pseudonym |
| `action_type` | `text` | `create_ticket` (the only write in v1) |
| `payload` | `jsonb` | Validated draft: short_description, description, category, priority, caller_id |
| `idempotency_key` | `text` UNIQUE | `SHA-256(conversation_id + canonical payload)`. Proposing the same draft twice returns the existing action. |
| `confirmation_token_hash` | `text` | SHA-256 of the one-time token; the token itself is only sent to the browser |
| `status` | `text` | `pending` \| `executed` \| `canceled` \| `expired` |
| `expires_at` | `timestamptz` | `created_at + 10 min` |
| `result` | `jsonb` NULL | e.g. `{"ticket_number": "INC0010042"}` |
| `created_at`, `decided_at` | `timestamptz` | |

### LangGraph checkpoint tables
Created by the `langgraph-checkpoint-postgres` library's own `setup()`. The exact table names are confirmed when the library is added in M2.5 and listed here then. They hold graph state per `thread_id` (= `conversation_id`), so they contain conversation text. **The purge job deletes them together with their conversation.**

## 6. Evaluation (M6)

### `eval_runs`

| Column | Type | Notes |
|---|---|---|
| `run_id` | `uuid` PK | |
| `started_at`, `finished_at` | `timestamptz` | |
| `trigger` | `text` | `pr` \| `nightly` \| `manual` \| `bakeoff` |
| `git_sha` | `text` | |
| `mode` | `text` | `live` \| `replay` |
| `llm_model`, `embedding_model` | `text` | |
| `prompt_version`, `dataset_version` | `text` | |
| `metrics` | `jsonb` | Aggregates: leakage, injection_pass, citation_correctness, correct_refusal, hit_at_5, groundedness, p95_ms |

### `eval_results`

| Column | Type | Notes |
|---|---|---|
| `run_id` | FK ON DELETE CASCADE | |
| `question_id` | `text` | e.g. `Q-ACL-007` |
| `passed` | `boolean` | |
| `checks` | `jsonb` | Per-check outcome |
| `answer_status` | `text` | |
| `latency_ms` | `int` | |

Eval data is entirely synthetic and is kept indefinitely so trends can be compared over time. CI also uploads each run's summary as a build artifact.

## 7. Retention and deletion (GDPR)

| Data | Retention | Mechanism |
|---|---|---|
| `conversations`, `messages`, LangGraph checkpoints | **30 days** after `last_activity_at` (`RETENTION_DAYS`) | `support-agent purge` (daily; Kubernetes CronJob in M8) |
| `pending_actions` | 24 h after `expires_at` or decision | same purge job |
| `tickets` | Operational records of the mock ITSM. A real deployment would follow the company's ITSM retention policy; for the mock, they are kept until a re-seed. | — |
| Traces (Jaeger) | Dev: in memory, capped trace count, lost on restart. Kind: 7 days. No message content in spans by default. | Jaeger config |
| Application logs | 14 days (container log rotation); no message content, pseudonymous IDs only | Docker/Kubernetes log rotation |
| `eval_runs` / `eval_results` | Kept; synthetic data only | — |

**Right to erasure** (`DELETE /me/conversations`): computes the caller's pseudonym and deletes their `conversations` (which cascades to `messages` and `pending_actions`) and the matching checkpoint threads, in one transaction.

**Right of access** (`GET /me/conversations`): returns the caller's stored conversations as JSON. See [API.md](API.md).
