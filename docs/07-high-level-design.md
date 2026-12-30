# High-Level Design — PulseWatch

**Revision:** 0.1 | **Status:** Proposed baseline (ADR-001). Start local; evolve based on measurement. This is not a microservices mandate.

## 1. Context and deployment boundaries

```mermaid
flowchart TD
    Owner[Owner browser] --> API[Go API / dashboard]
    CLI[Owner Go agent] -->|Outbound authenticated batches| API
    GH[GitHub API] <-->|Read only| Worker
    GH -. optional signed webhook .-> API
    API --> DB[(Local PostgreSQL)]
    Scheduler[Scheduler - worker process] --> DB
    Worker[Bounded worker pools] <--> DB
    Worker -->|Authorized public HTTPS| Target[Owned deployed app]
    CLI -->|Explicit local HTTP| Local[Owned local app]
    DB --> Backup[Owner-controlled backups]
    API --> Obs[Local operational metrics and logs]
    Worker --> Obs
    Runner[Optional isolated local VM runner] -. gated results .-> API
```

Baseline API process and worker process share one Go repository, module boundaries and PostgreSQL; scheduler initially runs in worker process. Agent is independent executable. Sandbox runner does not share DB credentials or host trust. GitHub webhook disabled until ingress and signature controls verified; poll/manual sync works locally.

## 2. Component responsibility

| Module | Owns | Must not do |
|---|---|---|
| Identity | Owner bootstrap, sessions, workspace auth | Grant broad repo/agent permissions implicitly |
| Projects | Project/env/repo/monitor configuration | Infer runtime status from config |
| Repository | Provider adapter, snapshots, findings/reports | Run source/build hooks |
| Scheduler | Due slots, job creation, missed slots | Perform network requests inside DB tx |
| Jobs | Leasing, retry, terminal/dead state, fencing | Claim exactly once delivery |
| Probes | Safe external HTTP request, observation classification | Reach private addresses; agent-only rules are distinct |
| Agent ingestion | Enrollment, scoped token, event validation/dedup | Remote arbitrary scanning |
| CI integration | Run/deployment evidence, inbox reconciliation | Infer deploy success from CI alone |
| Incidents | Reducer, thresholds, notification intents | Treat missing data as outage |
| Reports | Query/aggregate evidence, render charts | Expose private data or fabricate metrics |
| Sandbox | Isolated run plan/results/cleanup status | Arbitrary public or unapproved execution |
| Ops | Health, metrics, backups, retention | Depend on dashboard to detect total outage later |

## 3. Critical data flows

### Repository
API validates ownership and requests analysis; transaction persists request and job; worker leases, fetches bounded evidence outside transaction, commits immutable report keyed by SHA/version and job completion. Duplicate sync can return same report. Partial failure is represented; transient provider failures reschedule.

### Scheduler/external probe
```mermaid
sequenceDiagram
    participant S as Scheduler
    participant D as PostgreSQL
    participant W as Worker
    participant T as Approved target
    S->>D: Lock due monitors; insert unique slot jobs; advance next_due
    W->>D: Claim ready job + lease generation
    W->>W: Re-check monitor version and target policy
    W->>T: Bounded HTTP request
    T-->>W: Status or error
    W->>D: Fence lease; insert sample; reduce incident; complete job
    Note over W,D: Retry or expired lease can re-execute, but logical result is unique
```
Intervals and pauses use server clock, scheduled slot immutable. If schedule backlog exceeds cap, record missed/unknown ranges and advance to next future slot (no catch-up storm). One process may contain multiple worker pools; separate processes via same DB can lease jobs and scale later.

### Local agent
Agent owns local scheduling and checks. Agent connects outbound to API, sends heartbeat and bounded batches. Server checks scope, event IDs, timestamps and quotas, persists accepted results before acknowledgment. Spool retries on transient failure; local server may run on same machine and be unavailable when asleep. Agent is not remote command/control; target changes require local owner action.

### CI and staging
Pull API/import from owner configured repo; optional signed webhook enters inbox with delivery ID unique; asynchronous worker fetches authoritative run attempt; upserts newer version; staging monitor associated only by explicit environment. Report compares windows and records evidence caveat.

### Incident and notification
Run reducer serialized per monitor state. In transaction, uniquely insert sample, update latest eligible state, append incident event, create dedup notification record. In-app notifications read durable table. Later external delivery uses outbox/worker, retries and idempotency where provider permits. Never claim exactly-once external delivery.

### Sandbox
Approval gate before scheduling, separately isolated execution context, resource and time controls verified, limited artifact collection and cleanup attestation. No arbitrary network or DB access. Quarantine on uncertainty; no retry without cleanup proof.

## 4. Data ownership and consistency

PostgreSQL is sole initial durable source, not cache. Workspace-scoped records and composite relations prevent cross-workspace linking. Source observations immutable except deletion/retention; projections mutable and rebuildable within retained data. Strong consistency for ownership/config, lease fencing, sample dedup, incident state, enrollment use. Eventual consistency for analysis, derived dashboard/report, aggregation, notifications, CI reconciliation. Use transactions for state + durable work; do not hold a transaction during network calls. At-least-once attempts, idempotent state effects.

## 5. Failure handling

| Failure | Behaviour |
|---|---|
| API down | UI unavailable; agent buffers; worker can continue if DB alive |
| Worker down | API remains available; queued jobs recover after lease expiry |
| Scheduler stopped or sleeping laptop | Due gap recorded; no inferred outage |
| DB unavailable | Reject writes/no false acknowledgment; backoff; resume/reconcile |
| Slow endpoints | Deadline, bounded body/concurrency, no per-job infinite retry |
| GitHub throttles | Reschedule respecting server limits; report stale |
| Old or duplicated result | Fenced job completion and unique observation; history not regress current |
| Agent offline | Stale, unknown local health; retain history |
| Disk pressure | Stop nonessential ingestion/scheduling; alert; clean according to retention |
| Sandbox cleanup fails | Quarantine, block further executions, manual review |

## 6. Architecture evolution

A: single local API+worker+DB: all functions. B: multiple local probe workers using same durable queue, validate leases/backpressure. C: separate ingest/worker plane only if measured isolation/throughput need; preserve ownership. D: optional dedicated time-series storage or broker after bottleneck measured; transactional outbox/replay/delivery contracts. E: independently reachable secure deployment or regional worker only under budget/pilot gate. Use in-memory queue only in unit-test doubles, never sole durable scheduler. No mandatory Redis, Kafka or Kubernetes.

## 7. Observability design

Structured logs with correlation ID, kind, redacted error class; per-job metrics, durations and lag; traces optional OpenTelemetry. Avoid monitor/user IDs as metric labels; drill-down via authorized DB. Readiness checks DB and migration compatibility; liveness only process health. Independent vantage for whole-system outage detection only if available; local health checks can't detect offline host from itself. Security and data flows in files 08/09/11.
