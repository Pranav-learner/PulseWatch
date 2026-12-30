# Functional and non-functional requirements

**Revision:** 0.1 | **Status:** Proposed targets; not achieved measurements. P0 is mandatory for an applicable release; P1 next; P2 future; P3 stretch.

## Functional requirements (traceable baseline)

| ID | Priority | Requirement | Acceptance evidence |
|---|---|---|---|
| FR-01 | P0 | One owner setup, sessions/auth and workspace scope | Anonymous and cross-workspace writes denied |
| FR-02 | P0 | CRUD projects and environments | Valid relations; deletion disables jobs and targets |
| FR-03 | P0 | Authorized GitHub repo and immutable commit resolution | Provider stable ID, permission checks |
| FR-04 | P0 | Queued bounded deterministic analysis | Fixtures, no run of repository code |
| FR-05 | P0 | Versioned evidence and reports | Provenance, unknowns and stable dedup |
| FR-06 | P0 | Explicitly approved external HTTP(S) monitor | Unsafe targets rejected at setup and execution |
| FR-07 | P0 | Durable schedule, bounded jobs and result processing | Restart/reclaim/unique slot tests |
| FR-08 | P0 | Availability/latency history and status | Missing slots separate, observed counts shown |
| FR-09 | P0 | Incident transitions and in-app alerts | Threshold, duplicate and recovery tests |
| FR-10 | P1 | Scoped local agent enrollment/revocation | Invalid token and revoked agent rejected |
| FR-11 | P1 | Explicit local probe and heartbeat | Loopback local only; offline not outage |
| FR-12 | P1 | Bounded batch upload, spool and dedup | Disconnect/reconnect, quota and replay tests |
| FR-13 | P1 | Agent status and optional process samples | Version/staleness/unsupported metric explicit |
| FR-14 | P1 | CI read-only ingestion, reconciliation; validated webhook if enabled | Duplicate and stale events, actual run evidence |
| FR-15 | P1 | Deployment records, staging checks, comparison | Vantage/SHA/window and uncertainty shown |
| FR-16 | P3 | Owner-only isolated trusted execution | All sandbox security gates and cleanup proof |
| FR-17 | P0 | Dashboard and REST read APIs | Empty/error states and access checks |
| FR-18 | P0 | Project/connection deletion, retention, cleanup/export | Revocation, cascade plan, restored old backups not silently resurrected |
| FR-19 | P0 | Platform logs/metrics/health | Job failure, lag, resource evidence |
| FR-20 | P1 | Usage reports and controlled benchmark evidence | Real/synthetic labels, reproducible records |

## Non-functional requirements

Baseline all measured on declared local hardware and workload, starting from 1 user; adjust targets by ADR, not by hiding evidence.

| ID | Target/constraint | How to verify |
|---|---|---|
| NFR-01 | ₹0 incremental planned spend; no payment method or paid service activated | Cost ledger; explicit owner approval for any change |
| NFR-02 | API p95 < 300 ms for project/monitor list/read under 5 concurrent clients, warmed local dataset (excludes GitHub/other external I/O); p95 measured not presumed | Repeatable k6/Go test, sample count, device, dataset |
| NFR-03 | At baseline 5 monitors / 60 s, p95 schedule-to-start <= 5 s when service continuously running and no injected failure | Slot timestamps; missed/skipped ratio |
| NFR-04 | 100% of acknowledged durable writes in controlled restart test persist; duplicate logical check result count = 0 | Kill/restart DB/app, replay and constraints; no claim across disk loss |
| NFR-05 | Bounded queues, HTTP deadlines <= 10 s initially, bounded response and ingress sizes; no unbounded goroutines | Load/slow target tests; file 06 limits |
| NFR-06 | All accesses scoped to workspace; secrets never logged, unsafe external probe destinations blocked, agent only locally configured endpoints | Negative tests; security gate file 11 |
| NFR-07 | Raw check/agent samples 7 days initially; hourly aggregates 30 days; reports/CI/incident metadata 90 days; bounded retention and deletion | Retention tasks and deletion tests; configuration documented |
| NFR-08 | On local active service restart, recover expired leases within 90 s under tested baseline, barring extended DB/network outage | Lease/recovery test; p95 and max measured |
| NFR-09 | Restore from daily when-running backup: proposed RPO <= 24 h and RTO <= 60 min for local dataset; no uptime guarantee | Timed restore to clean DB; record missed backups |
| NFR-10 | Active windows only; no public 24/7 SLO initially. Define SLIs for check coverage, scheduler lag, observed availability, job completion | Dashboard and file 16 methodology |
| NFR-11 | All durable state transitions transactional or compensated; at-least-once delivery, logically idempotent effects | Concurrent tests and replay |
| NFR-12 | API errors structured; accessible labels, keyboard navigation, empty states; UTC storage with displayed time zone | E2E and manual accessibility |
| NFR-13 | CI unit/integration/security tests and reproducible local setup; no credentials committed | Clean machine/CI verification |
| NFR-14 | Maintainable modules, context propagation, testable clock/dependencies, no forbidden imports between private modules | Review, race tests, architecture checks |
| NFR-15 | Sandbox if enabled: hard time/resource/network/isolation limits, cleanup gate | Independent isolation verification before any real execution |
| NFR-16 | No private project/source/telemetry sharing by default; explicit permission before pilot | Access tests/settings review |
| NFR-17 | API/log cardinality bounded; no raw tokens, body, source text, or unrestricted labels | Log and metric inspection |

## Metric definitions

- Observed availability = eligible successful checks / (eligible successes + eligible observed failures). Unknown/missed/skipped excluded from denominator; also display coverage and counts so gaps cannot inflate interpretation.
- Coverage = unique executed eligible slots / expected scheduled eligible slots in active configuration window, with explicit paused ranges. If system was asleep, slots missed; do not silently remove them. Report active monitoring window and observation completeness.
- Scheduling lag = actual started_at − scheduled_at; execution duration = monotonic elapsed runtime. Queue waiting is not application latency.
- Agent heartbeat staleness from server received_at, not untrusted agent clock.
- Job completion = successful terminal jobs / terminal non-cancelled jobs; retries and dead letters separately counted.
- Incident delay measured from first qualifying observed failure to incident creation; actual outage start may be unknown.

No target is achieved until tested. For the local-first system, uptime of PulseWatch itself is not guaranteed when host sleeps. Record actual operating windows. Update targets when workload increases or environment changes.
