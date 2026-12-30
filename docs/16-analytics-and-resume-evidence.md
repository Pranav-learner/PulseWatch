# Analytics, benchmark reports and resume evidence

**Revision:** 0.1 | **Status:** Measurement plan. No usage, latency, uptime, users or performance achievements recorded yet.

## 1. Reporting categories

A. Personal/real usage: actual owner projects/repositories, active monitors, agent uptime observations, reports generated, CI runs imported, incident counts, time window. One owner = one user, not five users because five projects.  
B. Production-like/real operation: actual PulseWatch running on owner machine/approved host, scheduler lag, job outcomes, external check coverage, app availability as observed, memory/disk and actual cost. Local live data is not public production traffic.  
C. Controlled benchmark/fault experiments: tagged synthetic fixtures, sample size, deployment/runtime/hardware, injected failure and before/after measurements. Never mix into real user metrics or claim customer impact.

## 2. Metric catalog

| Metric | Definition / dimensions | Store/source |
|---|---|---|
| Registered users | Unique real enabled user IDs; exclude fixtures | users |
| Active developers | Unique real users who perform intentional qualifying action per day/week | minimal usage events; not passive checks |
| Connected repos/projects | Active authorized distinct objects, not report count | projects/repo_connections |
| Active agents | Nonrevoked heartbeat freshness, explicit threshold | agents |
| Active monitors | Enabled approved monitor configs per environment/source | monitors |
| Repository report generation | Distinct completed report versions and partial/failed | reports/jobs |
| Observed monitor availability | successes / (successes+observed failures); show numerator/denominator and vantage | check_results |
| Coverage | eligible executed slots / expected eligible slots; unknown/missed/paused separately | results + monitor_versions/gaps |
| Application check duration | p50/p95/p99 of selected raw samples; units ms, include outcome subset/sample count | raw check_results |
| Scheduling lag | start−scheduled slot; p50/p95 | jobs/results timestamps |
| Worker throughput | completed logical jobs/s by kind, attempts separately | jobs/metrics |
| Job retry/dead/duplicate | class/count/ratio by kind; duplicate effects should be zero | jobs/metrics |
| Queue depth | ready/running/retry/dead counts and oldest-ready age | jobs |
| Agent spool | pending bytes/events and dropped count; stale heartbeat | agent events |
| Incidents | open/resolved, detection delay from first evidence; distinguish controlled faults | incidents/events |
| API latency/errors | histogram and status class per bounded route label | API metrics |
| DB | query latency, connections, relation sizes, lock waits | PostgreSQL stats |
| Resource use | CPU/RAM/FD, disk and backup age, host profile | local system/metrics |
| Infrastructure cost | actual incurred ₹ with date and components; planned zero not automatically measured zero | manual ledger |
| Sandbox | approved runs, cleanup status, bounded resource/exit/test result | sandbox_runs; only if enabled |

Usage event minimal: event ID, workspace/user ID (private), kind (repo_report_viewed, monitor_created etc.), server timestamp, data_class (real/test/synthetic), optional scoped reference. No session replay, advertising tracking or raw payload. Implement only metrics needed, with retention. API metrics labels bounded route/kind/result, not URL/repo/user ID. Exclude test fixtures from real reports using separate DB/environment/classification. For percentiles use raw retained samples or histogram; omit if not supported, never average percentiles.

## 3. Engineering measurement method

For every optimization:
1. Define problem/hypothesis and target workload; declare real vs synthetic.
2. Record baseline commit, Go/DB versions, OS, CPU/RAM, network/vantage, config, sample count, duration, relevant dataset.
3. Investigate via query plan, pprof, trace, metrics or logs; identify bottleneck evidence.
4. Evaluate alternatives and trade-offs; record ADR if architectural.
5. Implement narrow change; rerun same test with warmup, repeated trials (where feasible), same constraints.
6. Record throughput, latency percentiles, errors, memory and limitations; calculate improvement with direction and denominator.
7. Include regressions/trade-offs, unsuccessful changes and remaining work. Do not cherry-pick only best runs.

For lower-is-better metric: improvement % = (baseline − new)/baseline ×100. Higher throughput: (new − baseline)/baseline ×100. Undefined if baseline zero. Compare comparable data, state variance and environment.

## 4. Template: weekly owner usage report

- Date range UTC / local timezone:
- PulseWatch commit / runtime operating windows:
- Real user count: owner only until actual pilot.
- Owned projects linked, active monitors, repositories analyzed:
- Check counts (expected / successful / observed failed / unknown / missed / paused), coverage and measured availability:
- Local agent heartbeat status, gaps, batches/dropped:
- CI runs and report versions, sandbox runs (if enabled):
- Incidents (actual vs deliberate controlled fault), evidence sources:
- Actual resource measurements and costs:
- Useful owner observations / changes made:
- Known limitations, data deletion/retention note:
- Evidence location (redacted screenshot, export, query output, logs):

## 5. Template: experiment report

ID / date / commit / classification: synthetic or real observation  
Question and hypothesis:  
Scope, environment, fixture and workload:  
Method/warmup/trials/sample size:  
Baseline values and error rates:  
Diagnostic evidence:  
Change and alternative considered:  
After values / failure rate / variability:  
Calculated difference and limitations:  
Reproduction commands and evidence path:  
Decision / next steps / owner review:

Recommended experiments: 1 vs 4 probe workers; two claimers and worker crash; queue lag under slow targets; DB index before/after; agent 1 vs batched ingestion with network failure; Go allocation profile; retention/storage sizes; backup/restore; connection reuse. Measure own local fixture, not public endpoints.

## 6. Portfolio package and factual resume examples

Suggested actual evidence directory (not created yet):
- evidence/usage/ — anonymized owner weekly reports
- evidence/benchmarks/ — commands, raw summaries, profiles, comparative notes
- evidence/faults/ — controlled failures and recovery timelines
- evidence/screenshots/ — sanitized actual UI only
- evidence/releases/ — tags, tests, known limitations, cost ledger
Keep private evidence outside public Git if sensitive; publish sanitized summaries only.

Potential resume lines, **placeholders must be replaced with measured results**:
- Built a Go-based application lifecycle monitoring platform integrating repository readiness, local agent telemetry, CI/CD evidence and authorized external probes (list only delivered modes).
- Implemented durable scheduling with lease fencing, bounded worker pools and idempotent observations; processed [actual check count] over [actual period] or sustained [measured synthetic throughput] in controlled tests.
- Developed an outbound Go monitoring agent with bounded offline buffering and replay-safe telemetry, validating recovery after [measured test condition].
- Reduced [metric] from [baseline] to [after] under [declared synthetic workload] using [actual optimization], with [trade-off].
- Operated PulseWatch for [actual users] and [actual monitored apps] during [actual operating window]; recorded [actual observed coverage], backed by usage reports.

If only owner used it, say "monitored my own projects"; never claim users/production scale that do not exist. If deployed privately/laptop, say local/self-hosted, not cloud SaaS. List only implemented tools, not future stack. Sandbox optional; do not claim secure arbitrary execution from a trusted VM fixture.

## 7. Interview and project review

Explain overall flow from repo/target to worker and data/report. Walk through lease recovery, duplicate handling, gap semantics, agent scope, SSRF prevention, DB index choice, local budget and deployment trade-offs. Bring actual code paths and benchmark methodology. Answer why alternatives were rejected and when to change. Describe one defect discovered and fixed with evidence. Review progress with owner after each milestone: completed work, learned lessons, unresolved items, actual metrics, next task.

## 8. Current evidence ledger

2026-12-24: planning only. No actual user data, connected repository, CI run, sandbox run, performance, costs beyond budget assumption, or achieved reliability metrics recorded. All numerical design targets in docs 05/06/14 are hypothetical until validated.
