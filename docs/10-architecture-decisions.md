# Architecture Decision Records (ADR)

**Revision:** 0.2 · 2026-12-31 | **Status:** ADR-001 through ADR-012 **Accepted** by owner on 2026-12-31 as the initial architecture baseline, subject to documented security gates, host verification, resource constraints (notably disk space and local PostgreSQL setup), and future evidence-driven revisions. Acceptance does not claim software is installed, compatibility tested, security verified, or infrastructure deployed.

## Decision log

| ADR | Working choice | Status |
|---|---|---|
| ADR-001 | Go modular monolith plus separate worker, later agent | Accepted (2026-12-31) |
| ADR-002 | PostgreSQL primary data store (native local preferred, conditional on host verification) | Accepted (2026-12-31) |
| ADR-003 | PostgreSQL durable jobs / at-least-once attempts with lease fencing | Accepted (2026-12-31) |
| ADR-004 | Local-first zero incremental spend | Accepted (2026-12-31); budget constraint owner-fixed |
| ADR-005 | Go `net/http` initially, `pgx`/`pgxpool`, handwritten SQL initially, `goose` migrations | Accepted (2026-12-31) |
| ADR-006 | Read-only GitHub manual/poll first, optional App/webhook later | Accepted (2026-12-31) |
| ADR-007 | External probe vs local agent strict separation | Accepted (2026-12-31); security baseline |
| ADR-008 | Raw relational observations + retention/aggregation | Accepted (2026-12-31) |
| ADR-009 | Single owner, workspace model, private-by-default | Accepted (2026-12-31); owner constraint fixed |
| ADR-010 | Sandbox disabled, trusted owned code in disposable isolated VM only | Accepted (2026-12-31); safety baseline |
| ADR-011 | Reuse OSS observability (`log/slog`, `/metrics`) and keep UI minimal (`html/template`) | Accepted (2026-12-31) |
| ADR-012 | No premature distributed infra; benchmark-gated extraction | Accepted (2026-12-31) |

### ADR-001 — Modular architecture
Context: solo developer, learning and maintainability. Alternatives: one process for everything; separate services per domain. Select same Go repository/modules, API and worker processes, an outbound agent binary; initially co-located. Benefit: clear failure domains and concurrent workers without network overhead/multiple deploys. Cost: share DB and deploy coordination. Revisit when actual throughput, failure isolation, ownership or deploy cadence demands extraction; use interface/event contracts.

### ADR-002 — PostgreSQL
*Status: Accepted (2026-12-31) — Unresolved prerequisite: native PostgreSQL is not yet verified/installed on the host and workspace disk space is constrained (5.2 GiB free in M0.1).*
Context: transactions, constraints, reliable jobs, relational evidence. Alternatives: SQLite (excellent local simplicity, more limited fit for multi-process job exercises), multiple specialized stores. Select PostgreSQL, native local install preferred (conditional on host verification; container optional if disk permits); more memory and setup, but learn SQL, indexes, locks, transactions. Revisit if resource survey cannot run it (SQLite temporary learning experiment, not silently replace schema), or data volumes justify separate telemetry store. No paid managed DB required.

### ADR-003 — Durable queue
*Status: Accepted (2026-12-31) — Implementation constraint: job finalization must validate `state = 'running'`, matching `lease_owner`, matching `lease_generation`, and an unexpired lease (`lease_until > now()`); stale workers must not commit results after ownership is lost.*
Context: crash recovery and scheduler. Alternatives: Go in-memory channel only (not durable), Redis queue, Kafka, managed queue. Select DB queue with short transactional claim, SKIP LOCKED, leases and fencing; no promise of exactly-once execution. Trade-off polling/write contention, fairness and lease complexity. Revisit after measured queue lag, DB contention, event replay/consumer needs. Preserve idempotency and transactional outbox if migrating.

### ADR-004 — Deployment/cost
Context: owner explicitly cannot fund project. Select local-first on existing machine, loopback dashboard, manual/poll GitHub, local DB/worker. Alternative free cloud: terms, sleep/resource/egress limits and billing risk; existing always-on hardware only if authorized. Local not reachable 24/7; report gaps honestly. Revisit for external pilot only with secure available host, verified free quota/terms, no billing activation without approval.

### ADR-005 — Go implementation choices
*Status: Accepted (2026-12-31) — Implementation constraint: `net/http` (stdlib), `pgx`/`pgxpool`, handwritten SQL initially, `goose` forward migrations, and `log/slog` structured logging.*
Choose net/http (Chi only if routing becomes cumbersome), pgx, handwritten SQL initially (sqlc optional later), migrations via `goose`. Alternative heavy ORM/framework: less direct query/control learning. Trade-off more explicit code. Freeze maintained Go/Postgres/tool versions in M1 after checking local compatibility and official releases; do not claim latest version here. Use standard crypto/TLS/context. Review when repeated boilerplate or portability demands change.

### ADR-006 — GitHub integration
Manual/poll, public repo no credential if allowed; selected owner private repo with limited read-only credential if required. GitHub App with installation-scoped access and signed webhooks for future pilot; evaluate permissions against actual APIs. Alternatives: broad OAuth/PAT or scrape; reject broad/unnecessary access. Local ingress not required; rate limit/backoff/reconciliation. Revisit when private repos, multiple users or freshness need it. Verify current provider auth docs and revoke workflow before enabling.

### ADR-007 — Probe boundary
External probes approved public HTTP(S) destinations only, no redirects initially; resolve/validate/connect pinned approved IP, preserve hostname/TLS verification; egress policy defense in depth. Agent local explicit loopback targets and separate scope, no remote arbitrary commands. Alternative unified arbitrary request tool rejected due SSRF and abuse. Revisit additional ports/private environments only with dedicated authorized agent and security review. Never relax cloud private address restrictions simply for tests.

### ADR-008 — Telemetry store
Relational observations retained 7d, hourly aggregates 30d, bounded metadata; no raw bodies/logs initially. Alternative TimescaleDB or dedicated TSDB: valuable after scale evidence but more infrastructure. Trade-off high write volume later; measure WAL, query plans, storage. Introduce partitioning/TSDB only after measured retention/query costs. Percentiles computed on raw retained samples or proper histogram, not averaged.

### ADR-009 — Identity and tenancy
Owner-only bootstrap/session; workspace-scoped schema and auth from first release. Reject public signup, complex org roles or SSO until pilot. Benefit: simple access and future defense; initial ownership testing still necessary. Revisit after pilot and privacy checklist. Use reviewed auth libraries/primitives; no homemade crypto or unsafe default credentials.

### ADR-010 — Execution isolation
Long-term Mode 5, disabled. Only explicitly approved owned reviewed commit, disposable isolated local VM and enforced no production secrets/networks; bounded run and verified cleanup. Ordinary containers alone are insufficient boundary for hostile code; rootless defense in depth, not permission to run untrusted apps. Alternative use existing CI evidence (prefer if no VM); microVM evaluation later if hardware supports it. No user arbitrary execution. If cannot prove isolation, defer/simulate scheduling without executing.

### ADR-011 — Observability and UI
*Status: Accepted (2026-12-31) — Implementation constraint: use `log/slog` structured logging, bounded Prometheus-format `/metrics`, and Go `html/template` for the initial UI.*
Use structured Go logs (`log/slog`), Prometheus-format metrics/optional OSS Grafana and OpenTelemetry later; simple UI tables/graphs using Go `html/template` initially (React/TS only if later justified). Avoid full APM/reinventing charting; prioritize backend. Trade-off fewer polished views. Revisit actual need and hardware. No external collector bills or high-cardinality unbounded labels.

### ADR-012 — Infrastructure evolution
Run one instance first; add local multiple workers with Postgres and controlled faults; then optional orchestration/Kafka/Redis only measured need or clearly isolated learning experiment. Avoid claiming locally simulated cluster is production. Record baseline, load, bottleneck, new design, measured outcome and rollback. Regional monitoring only with permission/resources. Do not equate more technologies with better resume.

## ADR template (append new numbered decision)

- Title / ID / date / status (Proposed, Accepted, Rejected, Superseded)
- Owner approval and context; requirement IDs
- Constraints (cost, security, scope)
- Alternatives including do nothing; evidence
- Selected decision and consequences
- Failure/security/privacy implications and rollback
- Acceptance tests and reconsideration trigger
- Affected docs/code/milestones

Record any revision across HLD, schema/contracts, limits and tests. Explicitly flag disagreement or unresolved security. Do not silently edit past accepted decisions; supersede with traceable ADR.
