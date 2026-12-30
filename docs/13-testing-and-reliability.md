# Testing, reliability and verification strategy

**Revision:** 0.1 | **Status:** Test plan, no tests executed. Each milestone verifies applicable requirements before marking complete.

## 1. Test pyramid

- Unit tests: pure rules, error class, state transitions, clock, parsing, rate limiter, slot logic, redaction, retry calculation, auth validation. Table-driven Go tests, deterministic clock and transport, no sleep where possible.
- Integration tests: real ephemeral PostgreSQL, migrations, queue leases and race, unique keys, scope, scheduler atomicity, retention, API handlers, fake GitHub and mock HTTP endpoints. Separate test DB and isolated fixtures; Testcontainers only if local runtime available; local test instance otherwise. Never use real owner DB in automated destructive tests.
- End-to-end: owner bootstrap → project → repo evidence → monitor config → samples and incidents; agent → batch/offline/revoke; CI → run/staging; sandbox only gated.
- Security/negative tests: file 11. Concurrency: go test -race on selected packages, bounded cancellation, leak detection, multiple claims/reapers. Performance: repeatable local controlled benchmark with actual system profile.

## 2. Traceability matrix

| Test ID | Requirements | Scenario / pass criterion |
|---|---|---|
| T01 | FR-01/02, NFR-06 | Anonymous/no CSRF denied, ID from another seeded workspace inaccessible, valid owner creates project |
| T02 | FR-03/04/05 | Repo fixture known manifest, partial/unsupported parser unknown, same SHA dedup, changed SHA new report, no code execution |
| T03 | FR-04 | Provider quota/backoff, timeout, revoked permission and max bytes; no leaked token |
| T04 | FR-06, NFR-06 | Invalid scheme, private/reserved/mapped IPs, DNS rebind/redirect, proxy, unauthorized hostname fail before network |
| T05 | FR-07, NFR-03/04/08/11 | Concurrent schedulers unique slot, worker crash and lease expiry, old lease fenced, out-of-version result no current update |
| T06 | FR-08/09 | 2 observed failures open one incident, duplicate no effect, 2 successes close; unknown/gap breaks streak; late result historical |
| T07 | FR-08, NFR-10 | Summary counts and coverage: 8 healthy + 2 failed + 2 missing → 80% observed success, 10/12 coverage; labels clear |
| T08 | FR-10/11 | Enroll once, expired/revoked denied; agent local only, stop heartbeat marks stale not failure |
| T09 | FR-12/13, NFR-05 | Offline 5 min buffer bounded; replay duplicates no double row; full spool drops with explicit gap; mismatch hash conflict |
| T10 | FR-14/15 | Valid/invalid signature, delivery replay, out-of-order poll, multiple attempts, actual SHA, unknown test data |
| T11 | FR-16, NFR-15 | Sandbox disabled by default; isolated fixture quota/cancel/cleanup proof; quarantine on failure; no untrusted repos |
| T12 | FR-17, NFR-12 | UI empty/loading/error/history/status, labels, keyboard, timezone; scoped API |
| T13 | FR-18, NFR-07/09 | Retention and deletion stop queued work; backup/restore to new DB, reapply revocations |
| T14 | FR-19, NFR-17 | Metrics/logs redact secrets, bounded labels; DB outage readiness; worker failure visible |
| T15 | FR-20, NFR-01/02 | Usage report real/synthetic distinction; API latency under defined load; cost ledger ₹0 or approved |
| T16 | NFR-05/14 | Slow endpoint, queue cap, cancellation/graceful shutdown, goroutine/connection stability |
| T17 | NFR-13 | Clean build/setup, migration, dependency review and CI/local reproducibility |

Numeric targets from file 05; failures recorded, not averaged away. Coverage example assumes 12 expected slots with none paused.

## 3. Fault injection procedure

Use dedicated local fake owned endpoint capable of controlled 200, bad status, timeout, connection close; no real third-party stress. Record test commit, config, environment and time. One fault at a time, then combinations.

1. Start baseline five external or test-policy fixture monitors, record scheduled/started/result counts and resource baseline.
2. Terminate worker mid-attempt; wait lease expiry; start another worker. Expect at-least-once execution but one logical result; no old generation finalization.
3. Kill between sample/incident/terminal update via transaction fault; roll back all or commit all. Replay exact event.
4. Suspend scheduler/host; resume without catch-up flood; missed ranges shown. No application outage inferred from absent samples.
5. Simulate DB disconnection; no acknowledgment for uncommitted upload; recovery and bounded backoff.
6. Inject slow targets and high queue arrival; check deadlines, per-kind isolation, caps and controlled rejection.
7. Disable local network for agent; spool within bounds; reconnect; inspect dedup/rejected events and staleness.
8. Mock GitHub rate limited response and delayed/duplicate events; reconciliation.
9. Restore small backup into separate DB; measure actual recovery time. Do not destroy personal data.
10. Only approved sandbox experiment: restricted harmless fixture, timeout and cleanup test, stop on isolation uncertainty.

## 4. Benchmark design

Record hypothesis and baseline. Compare sequential vs bounded workers, one vs two workers, DB query before/after index, spool batch size, connection reuse and memory profile. Warm up; same fixture data/target, commit and hardware; run >=3 trials where feasible, report sample counts, median and variability; include errors, p50/p95/p99 and CPU/RAM if meaningful. Profile using Go pprof/race separately (instrumentation overhead changes timing). Do not compare different environments without qualification. Synthetic capacity is not user load or uptime. File 16 defines report format.

## 5. Definition of Done

For a milestone: owner-reviewed plan; core code personally understood; migrations/tests pass; applicable T IDs and NFR measurements recorded (or explicitly deferred nonessential with reason); no unresolved critical security; docs/API/ADR updated; test logs and failures archived redacted; repeatable demo; owner verifies. For UI check meaningful empty state, route and actual data. For public release require file 11 pilot gate. Optional/blocked features not declared complete.

Test record: ID, commit, timestamp UTC, environment, input fixture, expected, actual, PASS/FAIL/BLOCKED, evidence path, defect/next action.
