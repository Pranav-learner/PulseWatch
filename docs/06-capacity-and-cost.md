# Capacity estimation, workload limits and zero-budget plan

**Revision:** 0.1 | **Status:** Assumptions for planning, not measured performance.

## 1. Starting assumptions

One owner, up to 5 connected repos, 5 external HTTP monitors, one active local agent with up to 3 local monitors, 60 s minimum interval, 30 s heartbeats, at most 1 concurrent repository scan, one sandbox only after gate. Test projects should be authorized. These are configurable conservative defaults subject to local resource survey.

## 2. Scheduled check math

For N monitors and interval T seconds, average checks/s = N/T. Checks/day = N × 86400/T if continuously active. Peak load may exceed average; stagger schedules.

| Scenario | Monitors | Interval | Checks/s average | Checks/day | Checks/30d |
|---|---:|---:|---:|---:|---:|
| Personal external | 5 | 60 s | 0.083 | 7,200 | 216,000 |
| Personal local agent | 3 | 60 s | 0.05 | 4,320 | 129,600 |
| Combined personal | 8 | 60 s | 0.133 | 11,520 | 345,600 |
| Small hypothetical pilot | 50 | 60 s | 0.833 | 72,000 | 2,160,000 |
| Synthetic capacity scenario | 1,500 | 60 s | 25 | 2,160,000 | 64,800,000 |

These are 24/7 mathematical scenarios. Laptop operation yields fewer samples and missing gaps. Agent samples and scheduler jobs differ (agent schedules local checks itself). One agent heartbeat/30 s = 2,880/day if always online. Repo synchronization manually triggered initially; assume at most 2 scans/repo/day = 10 scans/day as a planning maximum, not allocation promised.

## 3. Worker concurrency and throughput

Little's Law approximation: in-flight concurrency ≈ arrival rate × average service duration, while stable. At 25 external checks/s and 1 s mean duration ≈ 25 active probes; with 10 s timeouts every probe, ≈250 concurrent checks (illustrative worst case before caps). At personal 0.083/s, a pool of 4 external workers is ample for many ordinary cases but must be measured. Burst if all monitors due together: 5 checks, 4 workers, one waiting. Spread with deterministic jitter, enforce one active slot per monitor, queue lag and backlog caps.

Baseline: 4 probe workers, 1 repo worker, 1 scheduler tick per second; independent capacity by job kind; deadlines and per-kind leases. DB pool initial 10 connections per shared process configuration (budget total across processes; start API 4, worker 4, admin headroom 2); measure before tuning. Network I/O occurs outside DB transactions.

## 4. Storage/bandwidth estimate

Assume 0.5–1.0 KiB per retained check sample including rough row/index overhead (measure actual DB table/index sizes; WAL/backups and job metadata extra). Combined 11,520 checks/day ≈ 5.6–11.3 MiB/day. 7-day raw ≈ 39–79 MiB before heartbeats/jobs/CI, WAL and replicas. 30-day raw would be ≈169–338 MiB. At 1,500 monitors, 7 days × 2.16M × 0.5–1 KiB ≈ 7.2–14.4 GiB. Aggregates: <=24 hourly rows/monitor/day (peer dimensions constrained). No raw response bodies. If one telemetry event is 0.5 KiB JSON payload, 11,520 samples ≈5.6 MiB/day plus protocol overhead and heartbeats; external probe bandwidth separately bounded by response cap.

Measure real usage with PostgreSQL relation sizes, disk, logs, WAL and backup size. Keep at least 20% disk free as a proposed local safety threshold; pause ingestion/check scheduling and alert on disk pressure before corruption. Do not assume cloud free quotas can support the hypothetical scenario.

## 5. Proposed limits (enforce on both API and worker)

| Resource | Initial cap |
|---|---|
| Workspaces/users | Owner only; one workspace |
| Projects/repos | 5 repos initially; 10 projects |
| Monitors | 5 external, 3 agent-local |
| Probe interval/time | >=60 s; total <=10 s; no redirects initially |
| Probe response | Read at most 64 KiB; close body; no persistence |
| Repository scan | 100 selected files; max 256 KiB/file, 8 MiB total, 60 s network/parse deadline |
| API bodies | ordinary 64 KiB; webhook 1 MiB; telemetry 256 KiB |
| Telemetry batch | <=100 events; max 24h age; future skew <=5 min; per agent rate & cardinality caps |
| Agent spool | 10 MiB / 24h; oldest dropped with explicit gap |
| Queue | 1,000 ready/pending combined, reserve capacity by kind; no unbounded catchup |
| Retention | raw 7d, aggregates 30d, completed jobs/inbox 7d, metadata 90d; failures tracked |
| Sandbox | 1 trusted job, quotas from Mode 5, no host credentials |

Default values are limits to review via configuration/ADR, not performance guarantees. Return 429 with bounded retry hints on quota; no automatic paid autoscaling. Disabled/missed work is explicitly counted.

## 6. Zero incremental cash architecture

| Need | Baseline at ₹0 incremental cash if existing hardware/internet available | Later gated option |
|---|---|---|
| API/worker/DB | Owner laptop/desktop, Go binaries and local PostgreSQL | Existing authorized always-on machine; verify any free hosting |
| Dashboard | Local browser | Private network/VPN or secured deployment only after approval |
| GitHub integration | Manual owner repo sync via read-only API; fixtures when offline | App/webhooks if safe reachable endpoint |
| Scheduling | DB jobs and local worker; no external broker | Measured migration if justified |
| Monitoring stack | Existing OSS local binaries/containers, bounded logs | Optional local Grafana/Prometheus |
| CI | Local scripts first; GitHub Actions only within verified allowed quota | Never enable billing automatically |
| TLS/domain | Loopback-only trusted development; no paid domain | Trusted TLS on existing approved host if reachable |
| Sandbox | Disposable local VM if hardware/permissions permit | Defer without safe resources |
| Backups | Existing local storage plus separate owner-controlled storage if available | Approved redundant storage; no provider assumed |

No promise of permanent free hosted infrastructure, public IP, always-on workers, unlimited API quotas or a free domain. Free tiers, terms and quotas can change. Verify official current limits, egress, sleep policies, credit-card requirement, retention and charges before selection. Default to local rather than activating a billable account. If user explicitly approves a paid cap later, record currency, hard spending limits/alerts, shutdown procedure and risks in ADR.

## 7. Capacity gates and experiments

Measure baseline locally before scaling. Introduce extra worker only if queue lag exceeds target persistently and resources permit; use partitioning if table size/query plans/retention warrant; consider message broker only if DB queue contention/throughput/consumer needs proved; regional worker only with actual vantage requirement and zero-spend/approved resources. Test synthetic loads against owned local fixture, never flood public endpoints or unrelated services.
