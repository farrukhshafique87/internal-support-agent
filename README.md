# internal-support-agent

An AI support agent that answers internal IT helpdesk and HR policy questions from company documents, cites its sources, and can create support tickets after explicit user confirmation. It runs on a local LLM through Ollama.

**Status:** design complete, early development. Nothing is runnable yet. See [docs/ROADMAP.md](docs/ROADMAP.md).

## Planned features
- Answers grounded in IT runbooks and HR policies (English and German), with cited sources (RAG with PostgreSQL + pgvector)
- Tools served through an MCP server (ServiceNow-style tickets, Entra ID-style directory), mock data only
- Role-based access to documents and tools, enforced server-side before the LLM sees anything
- Guardrails and prompt-injection tests
- Automated evaluation in CI (promptfoo + deterministic checks)
- Tracing with OpenTelemetry and Jaeger
- Docker Compose for local use; Helm chart for Kubernetes (Kind) with the Gateway API
- GDPR-minded design: pseudonymized storage, 30-day retention, deletion on request

All data is synthetic (fictional company *Mainhafen Logistik GmbH*).

## Documentation
| Doc | What's in it |
|---|---|
| [PRD](docs/PRD.md) | Scope, personas, flows, metrics, non-goals |
| [Architecture](docs/ARCHITECTURE.md) | Components, request flow, config seam, folder tree |
| [Database](docs/DATABASE.md) | Schema, ACL metadata, retention |
| [API](docs/API.md) | REST endpoints and MCP tool contracts |
| [Security & Compliance](docs/SECURITY_COMPLIANCE.md) | Threat model, RBAC, GDPR / EU AI Act / works council notes |
| [Testing & Evals](docs/TESTING.md) | Tests, golden set, CI gates |
| [Roadmap](docs/ROADMAP.md) | Milestones and session-sized tasks |
| [Decisions](docs/DECISIONS.md) | Why each choice was made |

## License
MIT, see [LICENSE](LICENSE).
