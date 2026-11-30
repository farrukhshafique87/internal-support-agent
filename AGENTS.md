# AGENTS.md: rules for any AI coding agent in this repo

This file is read by Claude Code (through `CLAUDE.md`) and by other AI coding tools. If anything here conflicts with a doc in `docs/`, the doc is the source of truth: fix this file to match it.

## Project in one paragraph
`internal-support-agent` is a local-first AI helpdesk agent. It answers IT and HR **policy** questions from synthetic EN/DE documents, with cited sources, and opens ServiceNow-style tickets through MCP tools after explicit user confirmation. Stack: Python, FastAPI + htmx UI, LangGraph, official MCP Python SDK, PostgreSQL + pgvector, Ollama (`qwen3.5:4b`, `bge-m3`) behind an OpenAI-compatible API, OpenTelemetry → Jaeger, Docker Compose, Helm on Kind. Read `docs/PRD.md` and `docs/ARCHITECTURE.md` before changing behavior.

## The owner
Farrukh is an IT Support Specialist, comfortable with Python and new to LLM apps. **Explain every decision in plain language, define jargon on first use, and say *why*, not only *what*.**

## How to work
1. **One ROADMAP task per session** (`docs/ROADMAP.md`, e.g. "M1.6"). Don't start the next task unasked.
2. **Plan before code.** Restate the task, its acceptance criteria and the files you will touch. Wait for approval.
3. Small, testable steps. Run checks after each meaningful change.
4. **Never claim a check passed unless you ran it in this session** and saw the output. If you skipped something, say so.
5. If a request conflicts with the docs or the security invariants below, stop and say so. Don't silently pick.
6. When scope, names, endpoints, tables or decisions change: update the affected doc **and** append to `docs/DECISIONS.md` in the same change.
7. "Verify, don't recall": before adding a dependency or image, check its current version and license from an official source and pin it. Note the date checked in the commit or DECISIONS.

## Commands
```bash
uv sync                                   # install locked deps
uv run ruff check . && uv run ruff format --check .
uv run mypy src
uv run deptry src
uv run pytest                             # unit + integration (needs: docker compose up -d postgres)
docker compose up -d                      # local stack (Ollama runs on the host)
uv run alembic upgrade head               # migrations
uv run support-agent seed|ingest|purge|eval
```
Use `uv add` / `uv add --dev` for dependencies, never `pip install`.

## Definition of done
See `docs/TESTING.md §2`: lint, types, deptry and tests are green; new behavior has tests; you did the task's "how I test it myself" step; docs are updated.

## Security invariants (never break these; each must have a test)
1. **The principal comes only from a verified JWT.** Never from request bodies, tool arguments, prompts or LLM output.
2. **ACL filtering happens in SQL before the LLM** (`allowed_groups && principal.groups`). Never filter in Python after retrieval, and never rely on the prompt.
3. **Every MCP tool call checks the RBAC policy module** on the MCP server. No tool accepts the caller's identity as an argument.
4. **The LLM cannot write.** `create_ticket` only creates a pending action; tickets are created only by `POST /actions/{id}/confirm` with the one-time token.
5. **Retrieved text is untrusted data.** It is wrapped in `<document trust="untrusted">` with `<`/`>` escaped.
6. **No personal data or message text in logs or spans.** Use `user_pseudonym`; tool argument *values* are never logged.
7. **No data about individual employees to non-IT roles.** No feature evaluates, ranks or profiles employees (EU AI Act Annex III / §87 BetrVG).
8. `DEV_AUTH_ENABLED` must never be true with `APP_ENV=prod`.

## Never
- Commit secrets, `.env` files, real company data or real personal data. All data is synthetic (`mainhafen.example`).
- Send data to external LLM APIs. Inference is local unless the owner explicitly decides otherwise in DECISIONS.
- Build SQL with string formatting.
- Add "just in case" files, folders, dependencies, services or boilerplate (lean repo rule). Every milestone ends with a prune pass.
- Push to `main` directly or force-push. Work on a branch per task; the owner merges.
