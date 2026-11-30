# Decision Log: internal-support-agent

> Lightweight ADR log (ADR = architecture decision record). **Append-only:** to change a decision, add a new entry that says "Supersedes D<n>". Never rewrite history.
> "Who" is the person who made the call. *User* = Farrukh's interview answer. *Claude* = a proposal Farrukh can still overrule.
> Research dates and sources are given where facts were verified.

| ID | Date | Decision | Alternatives considered | Reason | Who |
|---|---|---|---|---|---|
| D1 | 2026-11-28 | Develop in **WSL2 (Ubuntu 26.04)**; repo on the Linux filesystem | Native Windows; WSL1 | Only Windows option with Claude Code sandboxing (code.claude.com/docs, checked 2026-11-28); Linux toolchain matches Docker/K8s/CKA; fast file I/O | User |
| D2 | 2026-11-28 | **8 h/week**; MVP demo end of Feb 2027; Kind + hardening end of Mar 2027 | Faster/slower pace | Sustainable alongside job, M.Sc. and CKA prep | User |
| D3 | 2026-11-28 | 3-minute demo: DE cited answer → ACL refusal → confirmed ticket → injection resisted → trace + CI evals | Feature tour | Shows RAG, RBAC, tools, security and MLOps, the five things DACH interviewers probe | User |
| D4 | 2026-11-28 | Targets: leakage 0%, injection ≥95%, citation ≥90%, refusal ≥90%, hit@5 ≥85%, groundedness ≥85%, p95 ≤45 s (provisional) | Higher targets; no targets | Reachable with a small model; leakage is binary | User |
| D5 | 2026-11-28 | Frame as **CV project with product-grade seams** | Early-stage product (multi-tenancy, billing, SLA) | Keeps MVP focused; product ideas go to ROADMAP Future | User |
| D6 | 2026-11-28 | **CPU-only**, 3–4B model; model runs **outside Kind** | 8B model; model inside the cluster | i5-1145G7, no NVIDIA GPU, 10 GiB WSL RAM (measured 2026-11-28) | User |
| D7 | 2026-11-28 | **uv** with `uv.lock` | pip-tools, Poetry | Already installed (0.13.5), fast, one lockfile | Claude |
| D8 | 2026-11-28 | **Five roles** incl. Manager, mapped from Entra-style groups | 4 roles without Manager; 3 roles | Realism | User |
| D8a | 2026-11-28 | Manager = Employee tool rights + manager-process docs; **no per-employee data, no "my team" tool**; profiling refused and tested | Manager sees team HR data | Keeps outside AI Act Annex III employment use and reduces §87 BetrVG exposure | Claude (accepted) |
| D9 | 2026-11-28 | Doc ACL = `allowed_groups[]` (filter) + Purview-style `sensitivity_label` (display); copied onto every chunk; filtered in SQL before the LLM | Levels only; groups only | Expressive, one rule, testable; ties to M365 day job | User |
| D10 | 2026-11-28 | MVP auth = **dev persona JWTs**, Entra-shaped claims | Keycloak OIDC now; header-based role | Saves ~1 GB RAM and setup time; same claim shape allows an OIDC swap | User |
| D11 | 2026-11-28 | **Strict least-privilege tool matrix** (see SECURITY_COMPLIANCE §3) | Colleague lookup for all; ticket updates by IT | Least privilege; one write tool to secure | User |
| D12 | 2026-11-28 | Mixed languages: HR mostly DE, IT mostly EN, ~5 bilingual | Fully parallel EN/DE; English only | Realistic German company; cross-lingual retrieval is a strong demo point | User |
| D13 | 2026-11-28 | Corpus ~30 docs (15 IT / 10 HR / 5 manager) + separate adversarial set | ~10 or ~100 docs | Hand-reviewable; enough for ~100 eval questions | User |
| D14 | 2026-11-28 | Claude writes the docs, user reviews; seeded Faker for users and tickets | Local-LLM generator; templates only | Highest quality, deterministic | User |
| D15 | 2026-11-28 | Markdown + YAML front matter; heading-aware chunks of 300–500 tokens; content-hash re-index | PDF/DOCX; fixed-size windows | Precise citations, no parser dependencies | User |
| D16 | 2026-11-28 | Writes via **server-side pending action + one-time token** (10 min TTL); the LLM cannot confirm | User types "yes" | Injection-proof writes | User |
| D17 | 2026-11-28 | Relevance threshold short-circuit + must-cite + server-side citation validation | LLM decides alone; threshold only | Small models guess; deterministic layers fix that | User |
| D18 | 2026-11-28 | Last 6 turns as context; **30-day retention**, HMAC pseudonyms, purge, erasure endpoint | Session-only; 90 days | GDPR minimization while keeping auditability | User |
| D19 | 2026-11-28 | Inline `[DOC-ID §x.y]` + Sources block, validated | Sources list only | Per-claim verifiability | User |
| D20 | 2026-11-28 | Answer in the question's language; AI disclosure in banner + first message | Fixed language | AI Act Art. 50 (applies since 2 Aug 2026); bilingual workforce | Claude |
| D21 | 2026-11-28 | Default LLM **`qwen3.5:4b`** (Apache 2.0, 4.7B, Q4 3.3–4.0 GB, tools); thinking off; M6 bake-off vs `ministral-3:3b`, `granite4.2:3b` | ministral-3:3b (EU origin); granite4.2:3b; gemma4:e4b (too large: 6.6–9.5 GB); lfm2.5:8b (LFM license limits commercial use) | Best fit for 10 GB CPU-only. Sources: ollama.com/library, HF model cards, checked 2026-11-28. German quality is from model cards, to be verified by the bake-off | User |
| D22 | 2026-11-28 | Embeddings **`bge-m3`** (MIT, 567M, 1024-dim, 8K ctx); reranker deferred unless hit@5 < 85% | qwen3-embedding 0.6b (MIRACL-DE 54.2) / 4b (63.0, too heavy) | Best German retrieval among small models (MIRACL-DE 57.6, wz-it.com, data Sep 2026); mature | User |
| D23 | 2026-11-28 | Agent loop in **LangGraph**; security checks stay in plain code (retriever SQL, MCP RBAC, citation node); `interrupt()` resumed only by the confirm endpoint | Minimal custom loop (Claude's recommendation); LlamaIndex | User preference; industry-relevant; built-in interrupts fit the confirm flow | User |
| D24 | 2026-11-28 | FastAPI, psycopg 3 + Alembic, official MCP Python SDK; modular monolith with two processes | Microservices; ORM-heavy stack | Real MCP boundary without service sprawl | Claude |
| D25 | 2026-11-28 | **Thin FastAPI + htmx UI** in MVP; Open WebUI deferred to Future F1; DESIGN_SYSTEM.md dropped | Open WebUI now with mitigations; Streamlit | Open WebUI keeps chats indefinitely (GitHub discussion #21027), can't render the confirm card, needs header-trust identity, has a branding-clause license (docs.openwebui.com/license, checked 2026-11-28), ~1 GB RAM | User (after conflict flagged) |
| D26 | 2026-11-28 | Golden set ~100 questions; deterministic checks gate; judge report-only until calibrated on 30 hand-labeled answers | Judge-heavy; ~30 questions | Low-noise gates on a small model | User |
| D27 | 2026-11-28 | CI tiers: PR = tests + live retrieval/ACL + replayed agent evals + live smoke; nightly full live run; **promptfoo** (MIT, OpenAI-owned since 9 Mar 2026, checked 2026-11-28) with telemetry off | Full live run per PR; self-hosted runner | Fast feedback; a self-hosted runner on a public repo is a security risk | User |
| D28 | 2026-11-28 | OTel GenAI semconv → **Jaeger v2**; no prompt/answer content in spans by default; redaction | Arize Phoenix (ELv2); Langfuse (heavy self-host) | Light, CNCF, Apache 2.0, K8s-standard; GDPR/§87 | User |
| D29 | 2026-11-28 | Hard gates: tests, leakage 0, injection ≥95%; others soft until stable | All hard | Avoid flaky blocking while tuning | User |
| D30 | 2026-11-28 | Layered injection defense, **no guard model** | Add guard model (~5 GB); prompt rules only | RAM; enforcement in code | User |
| D31 | 2026-11-28 | `.env` locally; Kubernetes Secrets created out-of-band | Sealed Secrets; SOPS + age | Simple, CKA-relevant; upgrades in Future F6 | User |
| D32 | 2026-11-28 | Kind: Helm chart, Postgres StatefulSet, **Gateway API via Envoy Gateway**, NetworkPolicies, purge CronJob; Ollama on the host via EndpointSlice | Port-forward only; ingress-nginx | ingress-nginx retired in 2026; Gateway API is in the CKA curriculum. Versions pinned at task time | User |
| D33 | 2026-11-28 | Roadmap M0–M9 + Future as in ROADMAP.md | Evals earlier; Kind earlier | Working slices first, measurement in M6 | User |
| D34 | 2026-11-28 | **No token streaming** in v1; show progress states | SSE streaming | Answers are shown only after citation validation; streaming would display unvalidated text | Claude (while writing docs) |
| D35 | 2026-11-28 | **No vector index** at v1 scale (~300 chunks); exact scan | HNSW from day one | Exact top-k after the ACL filter; HNSW + filter can under-return. Revisit above ~10k chunks | Claude (while writing docs) |
| D36 | 2026-11-28 | MCP server authenticates by the **forwarded user JWT**; tools never take caller identity as an argument | Shared service secret between api and mcp-server | RBAC is enforced on the user's real identity even if `api`'s agent is manipulated | Claude (while writing docs) |
| D37 | 2026-11-28 | Fictional company **Mainhafen Logistik GmbH**, domain `mainhafen.example` | Microsoft's Contoso/Northwind | Avoid others' brands; `.example` is reserved (RFC 2606) | Claude (while writing docs) |
| D38 | 2026-11-28 | Directory omits manager, phone and birth date; `lookup_user` returns limited fields | Full Entra-like profile | Data minimization; supports the D8a no-team-data rule | Claude (while writing docs) |
| D39 | 2026-11-28 | `/chat` limits: 10 req/min/user, 2000-char messages, max 3 tool calls per turn, 60 s LLM timeout | No limits | OWASP LLM10 (unbounded consumption); CPU is scarce | Claude (while writing docs) |
