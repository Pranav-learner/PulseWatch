# PulseWatch

PulseWatch is a solo-developer, local-first application lifecycle monitoring and reliability platform built in **Go** and **PostgreSQL**. It is designed as a learning-first engineering workspace to practice backend architecture, distributed systems, networking, security, and SRE fundamentals with **₹0 incremental expenditure**.

> **Current Status:** M0 planning complete; **M1 application implementation has not started yet** (blocked on host PostgreSQL setup and disk-space remediation). No application code, migrations, or runtime binaries exist in this repository yet.

---

## Five Monitoring Modes

1. **Mode 1 — Repository Engineering Health (`FR-03–05`):** Static, deterministic readiness reports linked to an immutable Git commit SHA via read-only GitHub API inspection (no code execution).
2. **Mode 2 — Local Development Monitoring (`FR-10–13`):** Outbound-only Go CLI agent (`cmd/agent`) probing explicitly approved local `127.0.0.1` targets with bounded disk spooling and heartbeats.
3. **Mode 3 — CI/CD and Staging (`FR-14–15`):** Read-only GitHub Actions run/attempt ingestion, deployment evidence, and staging window comparisons without causal overclaims.
4. **Mode 4 — Production / External Monitoring (`FR-06–09`):** Scheduled HTTP(S) availability and latency probes with strict SSRF/pinned-IP egress controls and a stateful incident reducer.
5. **Mode 5 — Isolated Execution Sandbox (`FR-16`, Optional & Gated):** Disabled by default; future owner-reviewed experiment inside a disposable isolated VM with strict resource/network/cleanup gates.

---

## Learning Objectives

- Implement core Go backend patterns personally: `net/http`, `context.Context` cancellation, `pgx`/`pgxpool`, handwritten SQL, and `log/slog`.
- Build a durable PostgreSQL-backed job queue (`SELECT ... FOR UPDATE SKIP LOCKED`), lease generation fencing, and idempotent state transitions without Redis or Kafka.
- Practice defense-in-depth security: SSRF-safe pinned-IP dialing, workspace-scoped authorization, and honest availability vs. coverage semantics.

---

## Architecture Overview

PulseWatch uses a **modular monolith** in one Go repository compiled into separate processes sharing one local PostgreSQL database:

- **`cmd/api`:** HTTP API (`/api/v1/*`) and minimal server-rendered Go `html/template` dashboard bound to `127.0.0.1:8081`.
- **`cmd/worker`:** Background scheduler, bounded worker pools, and expired-lease reaper.
- **`cmd/agent`:** Independent outbound local monitoring CLI (added in M4).

All 12 initial Architecture Decision Records (`ADR-001`–`ADR-012`) are accepted as the M1 baseline in [docs/10-architecture-decisions.md](docs/10-architecture-decisions.md), subject to host prerequisites and security gates.

---

## Documentation Index

| Document | Purpose |
|---|---|
| [01-project-scope.md](docs/01-project-scope.md) | Mission, scope, owner constraints, and index |
| [02-alternatives-and-positioning.md](docs/02-alternatives-and-positioning.md) | Build vs. reuse and problem validation |
| [03-master-prd.md](docs/03-master-prd.md) | Master PRD, releases (R1–R7), and evidence semantics |
| [04-five-mode-prds.md](docs/04-five-mode-prds.md) | Mode-specific requirements for Modes 1–5 |
| [05-functional-nonfunctional-requirements.md](docs/05-functional-nonfunctional-requirements.md) | Traceable `FR-01–20` and `NFR-01–17` |
| [06-capacity-and-cost.md](docs/06-capacity-and-cost.md) | Workload math, caps, and ₹0 budget plan |
| [07-high-level-design.md](docs/07-high-level-design.md) | System boundaries, data flows, and failure handling |
| [08-low-level-design-and-schema.md](docs/08-low-level-design-and-schema.md) | Go package layout, logical schema, and lease algorithms |
| [09-api-and-event-contracts.md](docs/09-api-and-event-contracts.md) | REST API, agent protocol, and job/event catalog |
| [10-architecture-decisions.md](docs/10-architecture-decisions.md) | Accepted ADRs (`ADR-001`–`ADR-012`) |
| [11-security-and-threat-model.md](docs/11-security-and-threat-model.md) | Threat register, SSRF policy, and release gates |
| [12-infrastructure-and-deployment.md](docs/12-infrastructure-and-deployment.md) | Local setup, CI, backups, and runbooks |
| [13-testing-and-reliability.md](docs/13-testing-and-reliability.md) | Test pyramid, `T01–T17`, fault injection, benchmarks |
| [14-milestones-roadmap.md](docs/14-milestones-roadmap.md) | M0–M9 roadmap and 34 backend study phases |
| [15-implementation-and-launch.md](docs/15-implementation-and-launch.md) | Learning-first workflow, onboarding, interview Q&A |
| [16-analytics-and-resume-evidence.md](docs/16-analytics-and-resume-evidence.md) | Metric catalog, benchmark templates, factual resume guide |

### Milestone Reports

- **M0:** [M0.1 Environment Assessment](docs/milestones/M0/M0.1-environment-assessment.md) · [M0.2 Architecture Baseline](docs/milestones/M0/M0.2-architecture-baseline.md) · [M0.3 Implementation Readiness](docs/milestones/M0/M0.3-implementation-readiness.md) · [M0 Completion Report](docs/milestones/M0/M0-completion-report.md)
- **M1:** [M1 Implementation Plan](docs/milestones/M1/M1-implementation-plan.md)

---

## Milestone Roadmap

- **M0:** Scope, environment assessment, ADR review, and M1 plan (Planning Complete)
- **M1:** Go foundation, PostgreSQL migrations, owner auth, projects CRUD, durable job queue
- **M2:** Mode 1 — Repository engineering health (`R1`)
- **M3:** Mode 4 — External HTTP monitoring MVP (`R2`)
- **M4:** Mode 2 — Local Go agent (`R3`)
- **M5:** Mode 3 — CI/CD & staging (`R4`)
- **M6–M7:** Multi-worker durability, fault injection, observability, and optimization (`R5–R6`)
- **M8:** Mode 5 — Optional isolated sandbox (`R7`, gated)
- **M9:** Portfolio evidence review and optional invited pilot

---

## Zero-Budget Strategy & Known Limitations

- **₹0 Incremental Cost:** Runs locally on the owner's machine with native Go binaries and local PostgreSQL. No cloud accounts, paid domains, or billing-enabled services without explicit owner approval.
- **Known Limitations:**
  - Not a 24/7 service: laptop sleep/offline windows create monitoring gaps, explicitly recorded as `unknown` / `monitor_gaps` rather than target downtime.
  - External probe vantage is the owner's machine unless an authorized host is later approved.
  - Mode 5 (sandbox) is disabled by default and deferred until disk space and VM isolation gates are satisfied.
