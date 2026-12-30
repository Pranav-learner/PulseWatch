# PulseWatch — Five mode PRDs

**Revision:** 0.1 | **Status:** Working requirements. Modes share one project model, evidence provenance and job system. Security requirements in file 11 apply to every mode.

## Mode 1: Repository Engineering Health (FR-03–05)

**User story:** As the owner, I connect an authorized repository and see what can actually be determined without running it.  
**Inputs:** GitHub owner/repo selected by user, explicit authorization, branch or commit (resolved immutable SHA), read-only credentials if needed. Public repo may be read unauthenticated within limits.  
**Workflow:** resolve canonical provider repo ID → resolve SHA → enqueue analysis → fetch bounded tree and selected manifests via provider API → parse safely → persist findings/report → display source paths and rule version.

### First slice
- Support manually initiated sync; public repositories first; selected private repositories via owner-supplied least-privilege credential only when needed.
- Inspect README, language manifests (go.mod, package.json, pom.xml, build.gradle, requirements/pyproject), test configuration, .github/workflows, Dockerfile and compose manifests, example environment config and license presence. Support only parsers actually implemented.
- Detect technology declarations, CI workflow presence, test framework/config presence, docs, container config. Record direct evidence (path, SHA, rule version).
- Do not execute code, dependencies, build hooks or workflow instructions; do not fetch secrets or recursively download arbitrary files. Treat all text as untrusted; bound bytes, file count, traversal and parse time.
- Findings: detected, not detected within scanned paths, not applicable, unknown (missing permissions, truncation or unsupported ecosystem). Severity is advisory; security vulnerability status requires a vetted scanner/database and freshness, not guessing.
- Report statuses: queued/running/succeeded/partial/failed; partial scan explains gaps and counts.
- Recommendations map to rule and evidence, e.g. "No workflow observed in scanned paths; investigate adding CI." No arbitrary quality/proficiency score.
- Avoid raw source retention by default. Keep minimal paths and extracted declarative evidence. Idempotent by workspace, repository ID, SHA, analyzer version; manual repeat returns same immutable report or new version if changed.

### Later
GitHub App and selected webhook sync (FR-14), dependency scan using approved existing tool, evidence import for tests/coverage, diffs across commits, incremental metadata caching. No general repository AI.

**Acceptance:** run on owned fixture and actual selected repo; known files detected; missing config means "not detected", never "no tests exist"; denied token and partial API failures remain unknown; repeated same SHA creates no duplicate immutable report; changed SHA creates new report; token never appears in log; API rate limit reschedules.

## Mode 2: Local Development Monitoring (FR-10–13)

**User story:** Monitor an owned application on my laptop without exposing localhost to internet.  
**Flow:** owner creates scoped enrollment → Go agent configures locally approved targets → agent probes local service → buffers bounded batches → initiates outbound TLS (loopback-only development exception) → ingestion validates and persists → UI shows separate app and agent status.

### Minimum CLI (provisional contract in file 09)
`pulsewatch agent enroll`, `pulsewatch agent monitor add --url http://127.0.0.1:8080/health`, `pulsewatch agent run`, `pulsewatch agent status`. Foreground run first; service install/autostart later. Config stored per user, no admin required. Linux first based on confirmed environment; other OS explicitly unsupported until tested.

- Only user-local approved HTTP targets, explicit port/path. Cloud/scheduled external workers cannot use this permission. Remote directives cannot turn agent into arbitrary internal scanner.
- Local samples: status outcome, duration, HTTP status if available, scheduled/observed times, monitor ID, agent ID, stable event ID. No response body by default. Heartbeat every 30s (proposed); stale after 90s (configurable). Heartbeat reports agent version, sequence, limited health and dropped sample count.
- Agent and monitor outcomes distinct: agent online/offline/revoked, monitor unknown/healthy/degraded/unhealthy/paused. Agent offline marks runtime view stale/unknown, not observed outage. Late or replayed observations populate history but never incorrectly regress current state.
- Agent has bounded goroutines/queue, cancellation, request deadlines, disk spool max 10 MiB and expiry 24h; if full drop oldest and record explicit gap/dropped counters; backoff+jitter; on successful acknowledgment remove accepted/duplicate events only.
- Enrollment token one-use and short-lived, per-agent credential revocable, store with restrictive file permissions or OS credential store; no credentials in config sample/log. Token expiry/rotation and reconnect handle auth failure without busy loop.
- Process metrics later for explicitly selected PID/process owned by user, with process start time to avoid PID reuse; label sampling method/platform, no privileged scraping. CPU percentage and working set semantics documented; unsupported measurement unknown. Logs/traces opt-in later, redacted and capped.

**Acceptance:** local app returns 200 then fails then recovers; no inbound listener needed; stop agent shows offline without false downtime; disconnect network then reconnect yields deduplicated buffered history; expired/oversized sample rejected; agent revocation blocks upload; process exit/PID reuse handled if enabled.

## Mode 3: CI/CD and Staging (FR-14–15)

**User story:** Understand build, test and release evidence relevant to one project and environment.  
**Flow:** GitHub workflow execution → manual poll initially (no public webhook needed) or validated webhook → dedup inbox → provider API reconcile → CI run/artifact metadata → explicit deployment association → optional authorized staging verification → historical comparison.

- Import workflow run ID, attempt, commit SHA, status/conclusion, started/completed UTC, link to provider. Do not collect raw logs or secrets by default.
- File/config presence does not equal a passed CI workflow. Coverage/test counts only when trusted structured report supplied; record schema, attempt, commit, report validity.
- Distinguish running, success, failure, cancelled, skipped, timed out, unknown, missing. Replayed or out-of-order events cannot override a newer authoritative provider record.
- Staging endpoint is explicitly registered and passes target ownership/security gate. A successful workflow is not proof of successful deployment. Deployment event requires provider evidence or owner-created record with source label.
- Compare matching monitor/environment, pre/post window, sample count, vantage and configuration version. Correlation is hypothesis, not cause of regression. Show insufficient data for short/missing windows.
- Webhook endpoint optional and disabled locally until needed. Verify HMAC signature on original bounded body, dedup provider delivery, handle asynchronous errors and periodic reconciliation.

**Acceptance:** actual owned CI run linked to exact SHA/attempt; two run attempts do not collapse; duplicate delivery does not duplicate event; stale update ignored; staging verification records observed result; invalid signature rejected; missing artifacts unknown; correlation never asserted as causation.

## Mode 4: Production/External Monitoring (FR-06–09)

**User story:** Track availability and latency for explicitly approved deployed applications, understand incidents and detect recovery.  
**Initial scope:** HTTP(S) only, safe GET/HEAD to owner-authorized target, default 60 s cadence, response body not persisted, no arbitrary request headers or user-supplied bearer secrets. Dedicated local external-probe worker uses same public-target restrictions even on laptop; reports vantage as owner machine, not independent cloud monitoring.

### Workflow
1. Owner creates environment/monitor with verified permission, URL, expected status, interval and timeout.
2. Scheduler atomically creates one check job per monitor version/scheduled slot and advances next_due_at; no long catch-up storms.
3. Worker acquires lease; validates destination at execution; bounded network request; writes result, incident state transition, notification record and job completion transactionally.
4. Dashboard displays observed history, p50/p95 duration, success counts, unknown/skipped/missed counts, last observation and vantage.
5. Incident opens after 2 consecutive eligible failures; closes after 2 subsequent eligible successes; change thresholds with monitor config version. Failures separated by missing/unknown slots do not count consecutive. One incident per failure episode; no false incident for worker/network-policy outage. Notification dedup per incident transition.

### Failure classes
Observed healthy: expected response. Observed endpoint failure: explicit timeout/status/connectivity (vantage-labeled). Unknown: probe infrastructure unavailable, policy denied, missing result, agent stale; avoid overconfidence. A single vantage cannot distinguish target failure from network path issues. Mark check outcome and explanation; do not claim root cause. Retries of job processing do not create extra scheduled samples. Optional confirmation probes later with bounded count, not unlimited retries.

### Later
TLS certificate/DNS checks, TCP for approved endpoints only, optional body assertions with strict bounds, manual/authorized deployment correlation, SLO/SLI report, regional workers only after cost/need, app-instrumented metrics/logs/traces through scoped ingestion. Public status pages optional after privacy gate; no initial email/SMS paid service (UI notification first).

**Acceptance:** known healthy endpoint; controlled bad status/timeout; two failures open one incident; duplicate results no duplicate transition; two successes close; downtime gap is unknown; monitor disabled/reconfigured invalidates old active samples; forbidden destination never reached; crash/reclaim test; UI shows actual duration and last observation.

## Mode 5: Isolated Execution Sandbox (FR-16; optional and gated)

**Purpose:** Learn how restricted jobs are scheduled and executed; obtain build/test measurements for code the owner owns, has reviewed and expressly authorizes. Not a hosted execution product.

**Safe initial experiment:** a manually created disposable VM, separate from host secrets and production network; only owner-reviewed repository pinned to SHA. Explicit plan reviewed before run: exact repository/commit, approved build/test commands, dependency policy, image/VM digest, quotas and allowed artifact names. Start with tiny offline fixture, then known own repository where runtime dependencies are available locally or via approved controlled fetch phase.

- Mode disabled by default. No remote job creation for arbitrary users, shell interpolation from webhook/config, arbitrary repo URLs, privileged containers, host mounts, Docker socket, cloud credential injection or production access.
- Network denied during execution by default; dependency acquisition is separately approved and bounded, no access to host/private network. Require enforceable runtime isolation and cleanup; ordinary Docker alone is not a hostile-code security boundary. If compatible VM/isolation resources unavailable, skip or simulate scheduling without executing code.
- Allocate one job max; suggested initial cap 1 CPU/512 MiB memory/1 GiB temporary disk/5 min, 1 MiB logs, 10 MiB artifacts (adjust after resource survey). Limit subprocesses; enforce deadlines outside workload. Never use machine with sensitive owner data as sole trust boundary.
- Lifecycle: requested → approval_required → approved → queued → running → collecting → succeeded/failed/timed_out/cancelled → cleanup_verified; cleanup failure quarantines execution environment and blocks subsequent runs.
- Cleanup proof mandatory, retained bounded artifacts hashed, sanitized logs, metadata (commit, image digest, timestamps, measured limits, exit code, test results, host/VM profile). Only report results under tested conditions. No automatic retry of an execution whose previous isolation state is uncertain. Lease fencing prevents duplicate active runs.

**Acceptance:** VM boundary and network restriction independently verified; test fixture runs; bounded busy job times out; artifact quota enforced; cancellation destroys workload; failure prevents next job until cleanup verified; no secrets exposed; owner reviews evidence. Defer if any prerequisite fails. See file 11.
