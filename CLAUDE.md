# CLAUDE.md

@AGENTS.md
@docs/PRD.md
@docs/ARCHITECTURE.md
@docs/ROADMAP.md

Other docs: read them when the task touches their area. They are not imported, to save context.
- `docs/DATABASE.md`: tables, retention
- `docs/API.md`: REST and MCP contracts
- `docs/SECURITY_COMPLIANCE.md`: threat model, RBAC matrix, GDPR/AI Act/works council
- `docs/TESTING.md`: tests, evals, CI gates
- `docs/CODE_STYLE.md`: conventions
- `docs/DECISIONS.md`: why things are the way they are

## Critical rules
1. **Explain like a mentor.** The owner is new to LLM apps: define jargon on first use and always give the *why*.
2. **Plan mode first.** Present a plan for the ROADMAP task and wait for approval before writing code.
3. **One task per session.** Finish, verify and summarize; then the owner runs `/clear`.
4. **Security is enforced in code, server-side.** ACL in SQL before the LLM, RBAC on every MCP tool call, writes only via the confirm endpoint (AGENTS.md security invariants).
5. **Never commit secrets** or real data. Never print secrets in chat or logs.
6. **Lean repo.** No speculative files, folders or dependencies; end milestones with a prune pass.
7. **Docs are the source of truth.** If scope or design changes, update the doc and append to `docs/DECISIONS.md` in the same change.
8. **Be honest.** Only report checks you actually ran; state skipped steps and known limits (CPU latency, small-model quality).
