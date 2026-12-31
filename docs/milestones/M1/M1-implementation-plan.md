# PulseWatch — M1 Implementation Plan (Foundation)

**Milestone:** M1 — Go, API, PostgreSQL, Identity & Durable Job Foundation  
**Status:** Planned (Not Started — blocked on M0 host prerequisites: disk space & PostgreSQL setup)  
**Estimated Total Effort:** 12–20 focused hours (per [14-milestones-roadmap.md](../../14-milestones-roadmap.md))  
**Budget:** ₹0 incremental expenditure  

---

## M1 Overview & Non-Goals

M1 establishes the working Go modular monolith (`cmd/api` and `cmd/worker`), PostgreSQL schema and migrations, owner-only workspace authentication, project/environment CRUD, minimal HTML dashboard, and a crash-safe durable job queue.

**Explicit Non-Goals for M1:**
- Do **not** implement Mode 1 GitHub repo scanning (M2), Mode 4 external HTTP probes (M3), Mode 2 local agent (M4), Mode 3 CI/CD (M5), or Mode 5 sandbox (M8).
- Do **not** add Redis, Kafka, ORMs, or React/TypeScript build pipelines.

---

## M1.1 — Go Application Foundation

### 1. Objective
Initialize the Go module, establish clean `cmd/` and `internal/` package boundaries, load and validate typed configuration, configure `log/slog` structured logging, wire `context.Context` cancellation and graceful shutdown, and expose process liveness (`/healthz`) on `cmd/api` (with database and migration readiness checks completed in M1.2).

### 2. Relevant Documentation & Requirement IDs
- [08-low-level-design-and-schema.md](../../08-low-level-design-and-schema.md) (Section 1: Go repository layout)
- [09-api-and-event-contracts.md](../../09-api-and-event-contracts.md) (`/healthz`, `/readyz`)
- [10-architecture-decisions.md](../../10-architecture-decisions.md) (`ADR-001`, `ADR-005`, `ADR-011`)
- [12-infrastructure-and-deployment.md](../../12-infrastructure-and-deployment.md) (Section 2–3)
- **Requirements:** `FR-19`, `NFR-05`, `NFR-13`, `NFR-14`, `NFR-17`

### 3. Prerequisite Knowledge
- Go modules (`go.mod`), packages, and `internal/` visibility rules.
- Go `os.Signal` handling (`SIGINT`, `SIGTERM`) and `context.WithCancel` / `signal.NotifyContext`.

### 4. Technical Concepts to Learn
- **Modular Monolith Boundaries:** How `internal/` prevents external imports and keeps domain packages decoupled without circular dependencies.
- **Structured Logging (`log/slog`):** Attaching `request_id`, `component`, and `error_class` while redacting secrets.
- **Liveness vs. Readiness:** `/healthz` checks only that `cmd/api` is alive; `/readyz` verifies DB connectivity and migration state (wired in M1.2). `cmd/worker` operates independently without an HTTP server initially.

### 5. Design & Data Flow
```text
cmd/api/main.go    ──▶ load & validate Config ──▶ init slog ──▶ http.Server on 127.0.0.1:8081 (/healthz; /readyz wired in M1.2)
                                                                       │
cmd/worker/main.go ──▶ load & validate Config ──▶ init slog ──▶ worker loop (no HTTP server initially) ──▶ graceful drain
```
- `internal/platform/config`: parses env vars (`PW_ENV`, `PW_HTTP_ADDR=127.0.0.1:8081`, `PW_DATABASE_URL`, `PW_WORKER_PROBE_COUNT`, etc.) and fails fast on invalid/missing required values.
- `internal/platform/logging`: `slog.NewJSONHandler` with custom redaction helpers.

### 6. Implementation Sequence
1. Run `go mod init` and create directory skeleton (`cmd/api`, `cmd/worker`, `internal/platform/...`, `migrations/`, `web/`).
2. Implement typed `Config` struct + validation (fail-closed on empty DSN or non-loopback bind in dev unless intentional).
3. Implement `slog` logger factory and request-ID context helper.
4. Implement `signal.NotifyContext` graceful shutdown for `http.Server` (`Shutdown(ctx)` with timeout) and `cmd/worker`.
5. Add `/healthz` and `/readyz` handlers and `Makefile` targets (`fmt`, `vet`, `test`, `run-api`, `run-worker`).

### 7. Core Logic Owner Should Implement Personally
- `Config.Validate()` rules and startup fail-fast checks.
- `signal.NotifyContext` graceful shutdown loop in both `cmd/api` and `cmd/worker`.
- `/healthz` and `/readyz` handlers.

### 8. Security Implications
- Never log `PW_DATABASE_URL` (contains DB credentials) or raw tokens.
- Default `PW_HTTP_ADDR` strictly to `127.0.0.1:8081` (loopback only).
- `/readyz` must not leak internal DB error strings or stack traces to callers.

### 9. Testing & Failure Scenarios
- Unit tests for `Config.Validate()` (missing DSN, invalid port, negative timeouts).
- Shutdown test: send cancellation to server/worker context and verify clean exit within deadline.
- `go vet ./...` and `go test -race ./...`.

### 10. Acceptance Criteria
- `cmd/api` and `cmd/worker` build cleanly; **only `cmd/api` binds HTTP port `127.0.0.1:8081`** and responds `200` on `/healthz`; `cmd/worker` runs independently without an HTTP server; both emit JSON logs and shut down cleanly on `SIGINT`.

### 11. Estimated Effort
2–3 focused hours.

### 12. Interview Questions & Model Answers
1. **Q:** *Why separate `/healthz` (liveness) from `/readyz` (readiness)?*  
   **A:** Liveness tells a supervisor whether the process is wedged and needs a restart; readiness tells a router/caller whether dependencies (like PostgreSQL) are reachable. Failing `/healthz` on a transient DB blip can cause unnecessary restart loops.
2. **Q:** *How does `context.Context` propagate cancellation in Go servers?*  
   **A:** `http.Request.Context()` cancels when the client disconnects or server shuts down, and `signal.NotifyContext` cancels the root context on `SIGINT`/`SIGTERM`, allowing in-flight DB queries and worker loops to abort cleanly.

---

## M1.2 — PostgreSQL, Identity and Project Management

### 1. Objective
Connect `pgxpool` (to `127.0.0.1:5433`) with explicit connection budgets, complete database and migration readiness checks (`/readyz`), set up `goose` forward-only migrations, separate `pulsewatch_dev` and `pulsewatch_test` databases with test guards, implement one-time owner bootstrap + session/CSRF auth, and build workspace-scoped `projects` and `environments` persistence.

### 2. Relevant Documentation & Requirement IDs
- [08-low-level-design-and-schema.md](../../08-low-level-design-and-schema.md) (Section 2 & 5)
- [09-api-and-event-contracts.md](../../09-api-and-event-contracts.md) (`/auth/*`, `/projects`, `/environments`)
- [11-security-and-threat-model.md](../../11-security-and-threat-model.md) (Section 2 & 6)
- **Requirements:** `FR-01`, `FR-02`, `FR-18`, `NFR-06`, `NFR-11`, `NFR-14`

### 3. Prerequisite Knowledge
- PostgreSQL `CREATE DATABASE`, roles, `pgxpool.Config`, and SQL transactions (`BEGIN`/`COMMIT`/`ROLLBACK`).
- Password hashing (`argon2id` or `bcrypt`) vs. fast hashes (`SHA-256` for high-entropy random session tokens).

### 4. Technical Concepts to Learn
- **Connection Pool Budgeting:** Splitting DB connections across `cmd/api` (4), `cmd/worker` (4), and admin headroom (2).
- **Composite Foreign Keys for Tenancy:** Using `UNIQUE(workspace_id, id)` and composite FKs `(workspace_id, project_id)` so cross-workspace linking is impossible even at the DB layer.
- **Session + CSRF Security:** `HttpOnly`, `SameSite=Lax/Strict` cookies, storing only `SHA-256(token)` in `sessions`, and CSRF tokens for state-changing routes.

### 5. Design & Data Flow
- Tables in initial migration (`0001_init.sql`): `users`, `workspaces`, `workspace_members`, `sessions`, `projects`, `environments`.
- Bootstrap (`POST /api/v1/auth/bootstrap`): runs inside one transaction; checks `COUNT(*) FROM users == 0` (with advisory or table lock), creates owner user, default workspace, and `workspace_members` row. Disabled once any user exists.

### 6. Implementation Sequence
1. Verify `pulsewatch_dev` and `pulsewatch_test` DBs on host PostgreSQL (`127.0.0.1:5433`).
2. Write `migrations/0001_init.sql` with `goose` up/down (or forward-only) SQL and run against both DBs.
3. Implement `internal/platform/db` (`pgxpool` setup, `Ping`, transaction helper `WithTx`, and test-DB safety guard that refuses to run integration tests if targeting `pulsewatch_dev`).
4. Wire `/readyz` on `cmd/api` to verify DB connectivity and migration readiness.
5. Implement `internal/identity` (bootstrap, login, logout, session lookup, password hashing, token hashing).
6. Implement `internal/projects` (CRUD for `projects` and `environments`, all queries filtered by `workspace_id`).

### 7. Core Logic Owner Should Implement Personally
- `migrations/0001_init.sql` schema, constraints, and indexes.
- `WithTx` transaction wrapper in `internal/platform/db`.
- Owner bootstrap transaction and `CreateProject` / `DeleteProject` SQL queries.

### 8. Security Implications
- Never store plaintext passwords or raw session tokens in PostgreSQL.
- Derive `workspace_id` strictly from the authenticated session, never from JSON request bodies.
- Return `404` (not `403`) for inaccessible resource IDs in another workspace to avoid ID enumeration.
- Integration test helpers must enforce a hard guard against targeting `pulsewatch_dev` (require explicit `PW_TEST_DATABASE_URL` / `_test` DB name).

### 9. Testing & Failure Scenarios
- `T01`: Anonymous write rejected (`401`); missing CSRF rejected (`403`); seeded second workspace cannot read/modify first workspace's project (`404`).
- Double bootstrap call returns `409 Conflict` / disabled error.
- Expired or revoked session rejected.

### 10. Acceptance Criteria
- Migrations apply cleanly to empty `pulsewatch_test` DB; owner can bootstrap once, log in, create/list/archive a project and environment; cross-workspace isolation test (`T01`) passes.

### 11. Estimated Effort
4–6 focused hours.

### 12. Interview Questions & Model Answers
1. **Q:** *Why store `SHA-256(session_token)` in the DB instead of the raw token, while using `argon2id` for passwords?*  
   **A:** Passwords have low entropy and need slow, salted, memory-hard hashing (`argon2id`) to resist offline brute-force. High-entropy random session tokens (e.g., 32 bytes from `crypto/rand`) cannot be brute-forced, so fast `SHA-256` hashing protects against DB read leaks without slowing down every authenticated HTTP request.
2. **Q:** *How do composite foreign keys prevent cross-workspace bugs?*  
   **A:** Including `workspace_id` in both `UNIQUE(workspace_id, id)` and the child table's `FOREIGN KEY (workspace_id, project_id)` enforces at the database engine level that an environment cannot reference a project from a different workspace.

---

## M1.3 — API and Minimal Dashboard

### 1. Objective
Build `net/http` routing, auth/CSRF/request-ID/body-limit middleware, strict JSON validation, structured error responses, cursor pagination, and a minimal server-rendered Go `html/template` dashboard.

### 2. Relevant Documentation & Requirement IDs
- [03-master-prd.md](../../03-master-prd.md) (Section 5: UI and user actions)
- [09-api-and-event-contracts.md](../../09-api-and-event-contracts.md) (Section 1–2)
- [10-architecture-decisions.md](../../10-architecture-decisions.md) (`ADR-005`, `ADR-011`)
- **Requirements:** `FR-17`, `NFR-02`, `NFR-12`, `NFR-17`

### 3. Prerequisite Knowledge
- Go 1.22+ `http.ServeMux` method/path patterns (`POST /api/v1/projects`, `r.PathValue("id")`).
- `encoding/json` (`DisallowUnknownFields()`), `http.MaxBytesReader`, and `html/template`.

### 4. Technical Concepts to Learn
- **Middleware Chaining:** Composing request ID, structured logging, panic recovery, body size cap (`64 KiB`), and session auth cleanly.
- **Cursor Pagination:** Stable `(created_at, id)` keyset pagination instead of `OFFSET` (avoids drift and slow deep pages).
- **Consistent Error Envelope:** `{"error":{"code":"...","message":"...","request_id":"...","fields":[...]}}`.

### 5. Design & Data Flow
- `internal/platform/httpserver`: middleware stack, JSON encode/decode helpers, `WriteError`.
- `web/templates/`: minimal base layout, bootstrap/login page, project list/create form, project detail with environment list, empty/error states.

### 6. Implementation Sequence
1. Implement JSON decoder (`MaxBytesReader` + `DisallowUnknownFields`) and structured `APIError` writer.
2. Implement middleware (`RequestID`, `Recover`, `AccessLog`, `RequireAuth`, `RequireCSRF`).
3. Wire `/api/v1/auth/*`, `/api/v1/me`, `/api/v1/projects*`, `/api/v1/projects/{id}/environments`.
4. Implement cursor pagination (`limit` default 25 max 100, `next_cursor`).
5. Build minimal `html/template` pages for bootstrap, login, and project/environment views.
6. Write `httptest` API integration tests against `pulsewatch_test`.

### 7. Core Logic Owner Should Implement Personally
- Middleware chain and `RequireAuth` / `RequireCSRF`.
- Cursor pagination SQL query and cursor encode/decode.
- `WriteError` and validation mapping.

### 8. Security Implications
- Reject unknown JSON fields on write endpoints (`400`) and cap request bodies at `64 KiB` (`413`).
- `html/template` auto-escapes output to prevent XSS; display timestamps in UTC + local label.
- Never return internal SQL errors or stack traces in HTTP responses.

### 9. Testing & Failure Scenarios
- `T12` baseline: empty state renders cleanly without crashes; malformed JSON returns `400`; oversized body returns `413`; pagination returns deterministic non-overlapping pages.

### 10. Acceptance Criteria
- Owner can bootstrap, log in via browser, create a project and environment via UI and JSON API, paginate projects, and see structured `400`/`401`/`403`/`404` responses.

### 11. Estimated Effort
3–5 focused hours.

### 12. Interview Questions & Model Answers
1. **Q:** *Why use cursor (keyset) pagination instead of `LIMIT/OFFSET`?*  
   **A:** `OFFSET` degrades linearly on large tables and skips/duplicates rows if new items are inserted between page fetches. Keyset pagination on `(created_at, id)` uses an index seek (`O(log N)`) and stays stable under concurrent inserts.
2. **Q:** *Why use `http.MaxBytesReader` and `DisallowUnknownFields()`?*  
   **A:** `MaxBytesReader` prevents memory exhaustion from oversized payloads (`NFR-05`), and `DisallowUnknownFields` catches client typos or unexpected fields early rather than silently ignoring them.

---

## M1.4 — Durable Job Processing

### 1. Objective
Implement the PostgreSQL-backed durable job queue (`jobs`, `job_attempts`), transactional enqueueing, concurrent claiming via `SELECT ... FOR UPDATE SKIP LOCKED`, lease renewal, strict lease-generation fencing on finalization, retry/backoff classification, expired-lease recovery (reaper), and controlled crash/recovery tests.

### 2. Relevant Documentation & Requirement IDs
- [08-low-level-design-and-schema.md](../../08-low-level-design-and-schema.md) (Section 2, 3, 4)
- [09-api-and-event-contracts.md](../../09-api-and-event-contracts.md) (Section 5: Job catalog)
- [10-architecture-decisions.md](../../10-architecture-decisions.md) (`ADR-003`)
- [13-testing-and-reliability.md](../../13-testing-and-reliability.md) (`T05`, fault injection)
- **Requirements:** `FR-07`, `NFR-04`, `NFR-05`, `NFR-08`, `NFR-11`

### 3. Prerequisite Knowledge
- PostgreSQL row locks (`FOR UPDATE`, `SKIP LOCKED`) and transaction isolation (`READ COMMITTED`).
- Difference between **at-least-once** execution and **idempotent** state effects.

### 4. Technical Concepts to Learn
- **`SKIP LOCKED` Queueing:** Letting multiple workers claim distinct ready rows concurrently without blocking each other.
- **Lease Generation Fencing:** Incrementing `lease_generation` on every claim and requiring `state = 'running' AND lease_owner = $owner AND lease_generation = $gen AND lease_until > now()` on finalization so a stalled worker cannot corrupt state after its lease expires.
- **Clock Injection:** Using a `Clock` interface for deterministic unit tests while using DB server time (`now()`) for authoritative lease expiration.

### 5. Design & Data Flow
```text
Enqueue (in domain TX): INSERT INTO jobs (..., state='queued', lease_generation=0) ON CONFLICT (workspace_id, kind, logical_key) DO NOTHING
Claim   (worker TX)   : SELECT ... FROM jobs WHERE kind=$1 AND state IN ('queued','retry_wait') AND available_at <= now() ORDER BY priority DESC, available_at, id FOR UPDATE SKIP LOCKED LIMIT 1
                        UPDATE jobs SET state='running', attempts=attempts+1, lease_owner=$w, lease_generation=lease_generation+1, lease_until=now()+$lease
                        INSERT INTO job_attempts (...)
Execute (NO DB TX)    : Run handler with ctx deadline
Finalize (worker TX)  : UPDATE jobs SET state='succeeded', completed_at=now() WHERE id=$id AND state='running' AND lease_owner=$w AND lease_generation=$gen AND lease_until > now()
                        (If 0 rows affected -> stale lease! Rollback any side effects & return ErrStaleLease)
Reaper  (worker loop) : Every 5s, move expired 'running' rows (lease_until <= now()) to 'retry_wait' (with backoff) or 'dead' (if attempts >= max_attempts)
```

### 6. Implementation Sequence
1. Add `migrations/0002_jobs.sql` (`jobs`, `job_attempts`, partial indexes on ready and running rows).
2. Define `internal/jobs` interfaces (`JobStore`, `Handler`, `Clock`) and error classification (`PermanentError` vs `RetryableError`).
3. Implement `Enqueue` (transactional), `Claim`, `Renew`, `FinalizeSucceeded`, `FinalizeRetryOrDead`, and `ReapExpired`.
4. Implement bounded worker pool in `cmd/worker` + reaper goroutine + a harmless M1 fixture job kind (`noop_echo` / `test_fixture`).
5. Write concurrency/race tests and a controlled worker-kill recovery test (`T05` baseline).

### 7. Core Logic Owner Should Implement Personally
- `Claim` SQL (`FOR UPDATE SKIP LOCKED`) and `lease_generation` increment.
- `FinalizeSucceeded` fencing `WHERE` clause (`state = 'running' AND lease_owner = ... AND lease_generation = ... AND lease_until > now()`).
- `ReapExpired` logic and exponential backoff + jitter calculation.
- Worker pool loop with `errgroup` / `WaitGroup` and graceful drain.

### 8. Security Implications
- `payload_json` must store only references (IDs, SHAs), never secrets or raw tokens.
- Enforce `UNIQUE(workspace_id, kind, logical_key)` so duplicate enqueue requests cannot spawn duplicate logical jobs.
- Bound worker goroutine count and per-job context deadlines (`NFR-05`).

### 9. Testing & Failure Scenarios
- **Concurrent Claim Test (`go test -race`):** Two goroutines/workers claim from 20 queued jobs; verify each job is claimed by at most one worker per generation.
- **Stale Lease Fencing Test:** Worker A claims job (gen 1); simulate lease expiry; Reaper resets job; Worker B claims job (gen 2); Worker A attempts to finalize gen 1 -> **must be rejected** (`0 rows affected` / `ErrStaleLease`), and Worker B succeeds.
- **Crash / Restart Test:** Kill `cmd/worker` mid-job, restart, verify Reaper recovers the expired lease within `90s` (`NFR-08`) and job completes.

### 10. Acceptance Criteria
- `T05` baseline passes: `cmd/worker` claims and completes a fixture job across `cmd/api` enqueue -> PostgreSQL -> `cmd/worker`, recovers from a simulated worker crash, and rejects stale lease finalization.

### 11. Estimated Effort
3–6 focused hours.

### 12. Interview Questions & Model Answers
1. **Q:** *Why check `state = 'running' AND lease_owner = $1 AND lease_generation = $2 AND lease_until > now()` at finalization if we already used `SKIP LOCKED` at claim time?*  
   **A:** `SKIP LOCKED` only protects the claim transaction. Once `Claim` commits and the worker starts slow network/CPU work, the worker could freeze (GC/OS pause) past `lease_until`, allowing the reaper to reassign the job to another worker with `lease_generation + 1`. Checking all four conditions inside the finalization transaction guarantees a stale worker can never overwrite the new owner's work.
2. **Q:** *What is the difference between `attempts >= max_attempts` going to `dead` vs. `retry_wait`?*  
   **A:** Transient errors (network timeout, 5xx) move to `retry_wait` with exponential backoff + jitter until `max_attempts` is reached, after which the job moves to `dead` for manual inspection. Permanent errors (invalid policy/validation) skip retries and go straight to `dead`.

