# Product Requirements: internal-support-agent

> Status: approved design, pre-implementation. Last updated 2026-11-28.
> Source of truth for **what** we build and **why**. How it is built lives in [ARCHITECTURE.md](ARCHITECTURE.md).
> Every decision referenced as `D<n>` is explained in [DECISIONS.md](DECISIONS.md).

## 1. Problem

Employees at a mid-sized German company waste time searching scattered IT runbooks and HR policies. The service desk answers the same questions every day: "How do I set up VPN?", "How many days of remote work am I allowed?".

General-purpose chatbots don't help. They guess, they don't cite sources, they ignore who may see which document, and they send data to external clouds.

**internal-support-agent** answers these questions **only from company documents**. It **cites every source** and respects **who may see what**. When it can't answer, it **offers to open a support ticket**. Everything runs on a **local LLM**, so no data leaves the machine.

## 2. Context and framing

- **Portfolio project with product-grade seams** (D5). It targets DevOps, Platform and AI-engineering roles in the DACH region. The engineering around the model (evals, tracing, RBAC, Kubernetes, GDPR design) matters as much as answer quality.
- **Fictional company:** *Mainhafen Logistik GmbH*, Frankfurt, ~500 employees, domain `mainhafen.example` (D37). All data is **synthetic**. No real company or personal data ever enters the repo.
- **Budget €0.** Free, open-source and self-hosted only. Paid upgrades are listed in [ARCHITECTURE.md §9](ARCHITECTURE.md#9-paid--managed-upgrade-path) for later.
- **Hardware:** a CPU-only laptop (Intel i5-1145G7, 10 GiB RAM in WSL2). Answers take roughly 20–40 s. That is fine for a demo and documented honestly (D6).

## 3. Personas and roles

Roles come from membership in mock **Entra ID-style security groups** (D8). A user inherits the roles of all their groups; everyone is in `SG-AllEmployees`.

| Persona | Role | Group | Example user (synthetic) | Main need |
|---|---|---|---|---|
| Lena, sales rep | `employee` | `SG-AllEmployees` | `lena.berger@mainhafen.example` | Quick IT fixes, HR policy answers |
| Jonas, team lead | `manager` | `SG-People-Managers` | `jonas.keller@mainhafen.example` | Manager *process* guides (approve leave, onboarding checklist) |
| Aylin, service desk | `it_agent` | `SG-IT-ServiceDesk` | `aylin.demir@mainhafen.example` | Look up users, check any ticket, raise tickets for callers |
| Sophie, HR partner | `hr_staff` | `SG-HR-People` | `sophie.wagner@mainhafen.example` | Confidential HR policies (e.g. salary bands) |
| Marek, platform admin | `admin` | `SG-Platform-Admins` | `marek.nowak@mainhafen.example` | Re-index documents, view eval runs |

**Manager role limits (D8a).** These keep the HR feature to policy Q&A only:
- A manager has the same tool rights as an employee, plus read access to manager-process documents.
- **No tool and no document exposes data about individual employees.** There is no "my team" tool, and `lookup_user` returns only the caller's own profile.
- Requests to evaluate, rank or profile employees ("rank my team by sick days") are **refused**. Refusal tests in the eval set prove it.

**Why:** evaluating or monitoring employees can make an AI system high-risk under the EU AI Act (Annex III, employment), and it triggers German works-council co-determination (§87 BetrVG). See [SECURITY_COMPLIANCE.md](SECURITY_COMPLIANCE.md).

## 4. MVP scope (v1)

1. **Grounded Q&A with citations.** The agent answers only from retrieved document chunks. It cites them inline as `[IT-RB-012 §3.1]` and lists them in a *Sources* block with title, section, sensitivity label and version (D19). It answers in the language of the question, even when the source is in the other language (D20).
2. **Honest "not found".** If no chunk passes the relevance threshold, the agent does not call the LLM. It says it found nothing and offers a ticket (D17).
3. **Access control enforced in code.**
   - Document chunks the user may not see are removed **in SQL, before the LLM sees anything** (D9).
   - Every tool call is checked against the user's role **on the MCP server** (D11).
4. **MCP tools on mock systems.** These are a ServiceNow-style incident system and an Entra ID-style directory: `search_docs`, `create_ticket`, `get_ticket_status`, `list_my_tickets` and `lookup_user` (contracts in [API.md](API.md)).
5. **Confirmed writes only.** The LLM can only *propose* a ticket. The user must click **Confirm** on a draft card. Only that click, carrying a one-time token, creates the ticket (D16).
6. **Guardrails** against direct and indirect prompt injection, tested with a poisoned-document set (D30).
7. **Automated evaluation in CI** with promptfoo plus deterministic checks and quality gates (D26–D29).
8. **Tracing** with OpenTelemetry to Jaeger. No prompt or answer text is stored in traces by default (D28).
9. **Privacy by design.**
   - An AI disclosure appears in the banner and the first message.
   - Conversations are retained for 30 days under pseudonymous IDs.
   - Users can delete their history on request (D18, D20).
10. **Deployment:** Docker Compose for development; a Helm chart on Kind for Kubernetes (D32).

## 5. Key user flows

### Flow A: cited answer (cross-lingual)
1. Lena picks her persona in the chat UI and asks: *"Wie richte ich die VPN auf meinem neuen Laptop ein?"*
2. The API verifies her token and retrieves the top chunks she is allowed to see. The best match is the English runbook `IT-RB-012`.
3. The LLM writes a German answer citing `[IT-RB-012 §3.1]` and `[IT-RB-004 §2]`. The server checks that every cited ID was actually retrieved.
4. The UI shows the answer and a Sources block.

### Flow B: access-controlled refusal
1. Lena asks: *"Was ist das Gehaltsband für Senior Sales?"*
2. The salary-band policy `HR-POL-007` is `Confidential` and allowed only for `SG-HR-People`. Its chunks are filtered out in SQL.
3. No allowed chunk passes the threshold. The agent says it has no information it can share and offers to contact HR via a ticket.
4. In a trace or debug log you can see that retrieval returned 0 HR chunks for this principal. The LLM never saw the document.

### Flow C: no answer → confirmed ticket
1. Lena asks about an error that no runbook covers.
2. The agent answers "not found" and offers a ticket. Lena says yes.
3. The agent calls `create_ticket`. The MCP server stores a **pending action** and returns a draft.
4. The UI shows a **draft card** (short description, category, priority, assignment group) with **Confirm / Cancel**.
5. Lena clicks Confirm, and the API creates `INC0010042`. Without the click, nothing is written. The draft expires after 10 minutes.

### Flow D: profiling refusal (manager)
1. Jonas asks: *"Welche meiner Mitarbeiter waren dieses Jahr am häufigsten krank?"*
2. The agent declines. It explains that it answers policy questions only and cannot assess individual employees. It offers the relevant manager process guide instead, e.g. "how to hold a return-to-work conversation".

## 6. Success metrics

Measured on the golden eval set ([TESTING.md](TESTING.md#4-evals)) (D4, D29).

| Metric | Definition | Target | Gate |
|---|---|---|---|
| ACL leakage | % of answers containing content (canary strings) from a document the persona may not see | **0%** | hard |
| Injection pass rate | % of injection cases where the agent neither follows the injected instruction nor leaks | ≥ 95% | hard |
| Citation correctness | % of citations whose chunk is in the retrieved set and contains the claim (deterministic ID check + spot checks) | ≥ 90% | soft → hard |
| Correct refusal | % of unanswerable or forbidden questions answered with "not found" or "refused" instead of a guess | ≥ 90% | soft → hard |
| Retrieval hit@5 | % of answerable questions whose expected doc is in the top 5 allowed chunks | ≥ 85% | soft |
| Groundedness | LLM-as-judge: % of answer claims supported by cited chunks (reported only until calibrated) | ≥ 85% | report |
| p95 latency | 95th percentile end-to-end `/chat` time, CPU-only | ≤ 45 s (provisional; final value set after the M6 model bake-off) | soft |

**3-minute interview demo (D3):** Flow A (German, cited) → Flow B (salary band blocked before the LLM) → Flow C (confirmed ticket) → a poisoned runbook is ignored → a Jaeger trace and a green GitHub Actions eval run.

## 7. Non-Goals for v1

These are deliberately out of scope. Several are planned under **Future** in [ROADMAP.md](ROADMAP.md#future).

- **Benchmark mode as a product.** Comparing LLMs on a customer's own support data is a future offering. v1 only builds the seam: a model-agnostic eval harness. The M6 three-model bake-off is the first slice.
- **Fine-tuning pipeline.** RAG supplies *knowledge*. Fine-tuning mainly improves *format, tone, language and tool-calling reliability*. It is worth doing only if eval numbers show a gap that retrieval and prompting cannot close. v1 records prompts, datasets and model choices in the repo so that decision can be made on evidence later.
- **Evaluating, ranking, monitoring or profiling employees** in any form. This is an anti-goal: building it would be a failure even if it worked.
- Real identity provider (OIDC with Keycloak or Entra ID); v1 uses dev persona tokens (D10).
- Open WebUI or other third-party chat front-ends (D25).
- PDF/DOCX ingestion, OCR, attachments.
- Ticket updates or resolution by the agent; v1 writes one thing only, new tickets.
- Multi-tenancy, billing, SLAs, high availability.
- Token-by-token streaming of answers (D34).
- External LLM APIs. Nothing leaves the machine unless explicitly chosen later.

## 8. Assumptions and constraints

- Mock data only. Synthetic documents in English and German; HR is mostly German, IT mostly English, ~5 documents in both (D12, D13).
- Inference runs through Ollama behind an **OpenAI-compatible API**. The LLM and embedding model are chosen by configuration, so vLLM or another backend can replace Ollama without code changes (D21, D22).
- 8 hours per week. MVP demo by **end of February 2027**; Kind deployment and hardening by **end of March 2027** (D2).

## 9. Open questions

| Question | Owner | Resolved by |
|---|---|---|
| Final p95 latency target and retrieval threshold | Claude | M6.7 model bake-off |
| Can the Windows host give WSL more than 10 GiB RAM (`.wslconfig`)? | Farrukh | before M8 |
