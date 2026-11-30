# Code Style: internal-support-agent

> Last updated 2026-11-28. Short on purpose. Tools enforce most of this, so CI fails if it isn't followed.

## Python and tooling

| Topic | Rule | Why |
|---|---|---|
| Python version | Target **3.13+**. The exact pin (`.python-version`) is set in task M0.1: try the installed 3.15, fall back to 3.13 with `uv python pin 3.13` if a dependency lacks wheels. | New Python releases sometimes lack binary wheels for libraries like psycopg or pydantic-core |
| Package manager | **uv** with a committed `uv.lock`. Add dependencies with `uv add <pkg>` (or `uv add --dev <pkg>`), never `pip install`. | One lockfile = reproducible builds (D7) |
| Lint + format | `ruff check` and `ruff format` (line length 100). Rules: `E,F,W,I,B,UP,SIM,S,N,RUF`. | Fast; also catches unused imports and dead code |
| Types | `mypy --strict` on `src/`. Public functions have type hints. | Catches bugs before runtime, and documents code for beginners |
| Unused dependencies | `deptry` in CI | Lean repo rule |
| Security lint | ruff `S` rules (bandit) + `pip-audit` + gitleaks | See [SECURITY_COMPLIANCE.md](SECURITY_COMPLIANCE.md) |
| Run anything | `uv run <cmd>`, e.g. `uv run pytest`, `uv run support-agent ingest` | Always uses the locked environment |

## Code conventions

- **Layout:** `src/support_agent/<area>/`. Each area owns its code. Cross-area calls go through small, typed functions, not by reaching into another area's internals.
- **Config:** read only in `config.py` (pydantic-settings, `Settings` class). Pass settings explicitly to the code that needs them; never call `os.environ` elsewhere.
- **SQL:** plain SQL with psycopg 3 parameters (`%(name)s`). **Never build SQL with f-strings.** Queries live next to the area that owns the table.
- **Pydantic models** for every API body, every MCP tool input/output and the document front matter. Validate at the edge, trust inside.
- **Names:** use the glossary in [ARCHITECTURE.md §1](ARCHITECTURE.md#1-glossary-shared-names-used-in-every-doc). For example, it is `principal`, not `user_ctx`; `chunk`, not `passage`.
- **Comments** explain *why*, not *what*. Every security check gets a one-line comment naming the rule it enforces, e.g. `# ACL enforcement point #1 (D9)`.
- **Async:** FastAPI routes and MCP tools are `async`. Use psycopg's async pool. Don't mix in blocking calls; wrap CPU-bound work in `asyncio.to_thread`.

## Errors

- Raise domain exceptions (`Forbidden`, `NotFound`, `InvalidInput`, `DependencyUnavailable`, `ActionExpired`, `AlreadyDecided`) from `support_agent/errors.py`. One handler maps them to RFC 9457 problem responses ([API.md §1](API.md#1-conventions)).
- Never swallow exceptions silently. Either handle them meaningfully, or let them reach the handler.
- Don't reveal existence: a resource the caller may not see raises `NotFound`, not `Forbidden`.

## Logging

- Structured JSON logs via the standard `logging` module plus a JSON formatter. No print statements.
- Every log line carries `trace_id` (when available) and `user_pseudonym`, **never** `user_id`, UPN, name, email, message text or tool argument values.
- Levels: `INFO` for request outcomes and tool decisions, `WARNING` for denied actions and injection-pattern hits, `ERROR` for failures needing attention.

## Commits

- Small commits, one ROADMAP task per branch/PR, e.g. `feat(retrieval): ACL-filtered search (M1.8)`.
- Conventional-commit prefixes: `feat`, `fix`, `docs`, `test`, `chore`, `refactor`, `ci`.
