# Implementation milestones, roadmap and study mapping

**Revision:** 0.1 | **Status:** All milestones not started. Documentation exists, implementation does not. M0 review is next. Estimates are planning assumptions for a solo student; revise after M1–M3. No calendar deadline assumed.

## 1. Release order and effort

| Milestone | Focus | Dependencies | Focused hours estimate | Status |
|---|---|---|---:|---|
| M0 | Scope, owner environment, ADR review | None | 4–6 | Not started |
| M1 | Go/API/DB/owner foundation | M0 | 12–20 | Not started |
| M2 | Mode 1 repository health | M1 | 14–24 | Not started |
| M3 | Mode 4 external HTTP monitoring MVP | M1–2 | 22–36 | Not started |
| M4 | Mode 2 local Go agent | M3 | 22–36 | Not started |
| M5 | Mode 3 CI/CD & staging | M2–4 | 12–22 | Not started |
| M6 | Durable processing and distributed experiments | M3–5 | 16–28 | Not started |
| M7 | Operational infrastructure, observability, optimization | M6 | 18–30 | Not started |
| M8 | Mode 5 sandbox (optional) | M6–7 + explicit gate | 16–40+ | Not started |
| M9 | Final review, evidence, optional pilot | M3 onward; M8 not required | 8–14 | Not started |

Core estimate excluding sandbox: 128–216 focused hours, not a guarantee; first MVP M0–3 roughly 52–86h. At 6h/week this is roughly 9–15 weeks to MVP and 22–36 weeks for core (rounding up); at 10h/week about 6–9 and 13–22 weeks. Learning, internship, exams, bugs, hardware limitations can extend timeline. Shorten by reducing feature depth, never security. No pressure to complete the sandbox. M9 evidence collection begins early.

## 2. Detailed work items

### M0 — Chosen project and operating baseline
- M0.1: owner confirms single-user scope, own repo(s), authorized endpoint(s), device resources, time and budget constraints, no billing. Record baseline diary (02).
- M0.2: read all docs; review ADR-001–004,009,010; choose version-compatible Go/Postgres setup and initial UI approach; review security policy and limits.
- M0.3: initialize repo/documentation structure, private-by-default repo decisions, data handling. Write milestone plan and acceptance criteria.
- Exit: confirmed inputs, approved/revised ADRs, no unresolved blocker. No code generation yet.

### M1 — Foundation
- M1.1: Go module/package layout, config validation, structured logs, context shutdown.
- M1.2: PostgreSQL migrations and scoped entities, local bootstrap/session auth, projects/environments.
- M1.3: REST validators/errors, minimal dashboard, local run scripts and dependency/test setup.
- M1.4: job persistence, basic lease/claim/retry unit+integration tests; simple fixture job.
- Exit: clean local start, scoped CRUD/auth, durable job across restart, T01/T05 baseline/T12/T14/T17; owner explains transactions/contexts.

### M2 — Repository health (Mode 1)
- M2.1: authorized GitHub public repo manual sync, mocked provider and rate limit.
- M2.2: bounded deterministic rules for initial manifests/test/CI/docs/Docker, evidence states.
- M2.3: immutable reports keyed SHA/version, background worker/UI, partial/error handling, owner fixture and one actual repo.
- Exit: T02/T03, no code execution or raw credentials, actual report with provenance. R1.

### M3 — External HTTP monitoring (Mode 4)
- M3.1: monitor config/security policy and target verification, safe HTTP client fixture, deadlines.
- M3.2: scheduler slots/gaps/jitter, bounded worker pool, fenced results and recovery.
- M3.3: reducer, incident/notification and history/coverage, pause/version semantics.
- M3.4: private personal live release, backup and restore, baseline metrics and fault tests.
- Exit: T04–07/T13/T16, authorized owned endpoint if available (otherwise controlled fixture clearly labeled), local shareable demo and cost ledger. R2.

### M4 — Local agent (Mode 2)
- M4.1: separate CLI, one-use enrollment/scoped credential, local target approval.
- M4.2: local check scheduler, heartbeat, bounded spool, upload idempotency, offline status.
- M4.3: actual owned local app demo; optional unprivileged process samples after core.
- Exit: T08/T09; stop/restart/offline/reconnect and revocation. R3.

### M5 — CI/CD and staging (Mode 3)
- M5.1: poll authorized GitHub Actions runs, normalize attempts and SHA; no public callbacks initially.
- M5.2: optional signed webhook in test or approved ingress, inbox dedup/reconcile.
- M5.3: deployment evidence, explicit staging monitor, comparable latency windows and unknown data.
- Exit: T10, actual owned run when available, no causal overclaims. R4.

### M6 — Distributed systems and durability
- M6.1: multiple worker processes, lease renewal/reaper/fencing and fairness/backpressure.
- M6.2: fault injection, retry classification, idempotent notification/aggregation and reconciliation.
- M6.3: controlled load and query/index tests; document bottleneck; evaluate Redis/broker only if needed.
- Exit: T05/T06/T13/T16 full, measured baseline and fault recovery evidence. R5.

### M7 — Infra, observability, performance
- M7.1: reproducible runtime (optional local containers), CI, migration/backup/rollback runbooks.
- M7.2: private metrics/logs/traces where useful, retained data, alerting and SLI dashboard.
- M7.3: Go pprof/runtime/networking experiments, SQL query tuning; optional local Kubernetes/infra-as-code experiment if resources.
- M7.4: owner live usage across modes, real-vs-synthetic dashboards; deploy only after explicit approved cost/security gate.
- Exit: T13–17, recorded actual resource costs and optimization evidence. R6.

### M8 — Trusted sandbox (optional)
- M8.1: security/isolation/hardware/authorization gate. If unavailable BLOCKED or DEFERRED, not failed project.
- M8.2: simulate durable lifecycle, then harmless approved fixture in disposable VM, quota/time/cleanup tests.
- M8.3: only after verification, reviewed owned repo/commit run and artifacts, no arbitrary user execution.
- Exit: T11 and proof; no auto-public execution. R7.

### M9 — Portfolio and optional pilot
- M9.1: review all release gates, clean setup, demo, architecture/ADR and actual measurements; resolve gaps honestly.
- M9.2: run owner projects for a chosen window, record downtime/gaps, feedback and improvements.
- M9.3: optional invited pilot only after security, hosting, privacy, capacity and cost gates; otherwise personal portfolio.
- M9.4: report, resume bullets factual, interview Q&A and next version decision.
- Exit: evidence folder and owner review, no fake claims; sandbox not required.

## 3. Mapping to 34 backend roadmap phases

Study concepts in Python and Go where useful; PulseWatch production logic is Go. Isolated learning experiments do not create production dependencies.

| Layer/phase | Application/experiment | Milestone |
|---|---|---|
| L1 01 Internet/networking | DNS/IP/ports/vantage/loopback | M0, M3–4 |
| L1 02 HTTP/protocols | HTTP clients/timeouts/TLS/status | M1, M3 |
| L1 03 API design | REST, pagination, idempotency, version | M1 |
| L1 04 Auth/security | sessions, workspace, GitHub/agent scope | M1–4 |
| L1 05 Relational DB | schema, indexes, constraints, transactions | M1–3 |
| L1 06 NoSQL/Redis | compare transient/cache structures; optional lab | M6 |
| L1 07 Caching | provider metadata and freshness, measure before adding | M2, M6 |
| L1 08 Messaging | durable queue, retries, inbox/outbox | M1–3, M5 |
| L1 09 Realtime | poll first; SSE optional for status updates | M3–4 |
| L1 10 Concurrency | goroutines, cancellation, pools | M3–4 |
| L1 11 Backend architecture | modular monolith + worker | M0–1 |
| L1 12 Docker | reproducible trusted app runtime | M1, M7 |
| L1 13 Kubernetes | optional local orchestration lab | M7 |
| L1 14 CI/CD | build/test deployment, consume actions | M1, M5 |
| L1 15 Testing | unit/DB/concurrency/E2E | Throughout |
| L1 16 Observability | structured logs/metrics/traces | M1, M7 |
| L2 17 Advanced DB | query plans, partitioning/replication lab | M6–7 |
| L2 18 Advanced NoSQL | evaluate telemetry alternatives, no migration without evidence | M6 |
| L2 19 Distributed caching | stampede/invalidation lab | M6 |
| L2 20 Kafka/advanced messaging | outbox/replay/consumer lab; broker optional | M6 |
| L2 21 Advanced realtime | event fanout/SSE scaling lab | M6–7 |
| L2 22 Advanced concurrency | backpressure, leases, fairness | M6 |
| L2 23 Advanced Kubernetes | autoscaling/health/rolling deployments lab | M7 |
| L2 24 DevOps/reliability | backup, IaC, deploy/rollback, runbooks | M7 |
| L2 25 Advanced testing | load/stress/fault injection | M6–7 |
| L2 26 Production observability | SLIs, alerts, incidents, bounded cardinality | M7 |
| L3 27 Linux/OS internals | PID/start time, memory, FD limits, syscalls | M4, M7 |
| L3 28 JVM internals | compare own Java app and Go fixture with limits | M7 lab |
| L3 29 Go runtime | pprof, GC, scheduler, escape analysis | M7 |
| L3 30 Node.js internals | isolated event-loop comparison | M7 lab |
| L3 31 Python internals | compare asyncio/concurrency | M7 lab |
| L3 32 Spring Boot internals | monitor own app, compare middleware/transactions | M7 lab |
| L3 33 High-performance networking | reuse, connection limits, throughput | M6–7 |
| L3 34 Large-scale systems | capacity, distributed coordination, isolation | M6–9 |

## 4. Milestone tracker rules

Status: Not started, In progress, Blocked, Under review, Completed; optional can be Deferred with reason. Start only one main milestone unless explicit parallel learning. For each subtask: requirement IDs, personal logic, acceptance tests, planned/actual hours, commit, evidence link, unresolved risks. Owner review marks completion, not assistant-generated plan. Update ADR/docs with changed assumptions. If time pressure, reduce P2/P3; do not skip essential security/durability.
