# API, agent and event contracts — v1

**Revision:** 0.1 | **Status:** Proposed contracts; implement only milestone subset. Review before freezing. All routes under /api/v1 except /healthz and /readyz. JSON, HTTPS except explicit loopback dev.

## 1. Authentication and API conventions

Owner bootstrap is local one-time setup; no public signup. Session cookie HttpOnly, SameSite and Secure except loopback dev, CSRF protection for state changes, expiry and revocation. Owner workspace inferred from authenticated context, not trusted client-provided ID. Agent bearer token separate and scoped; webhook HMAC separate. No credentials in URL or logs. Use UUID opaque IDs, RFC3339 UTC timestamps, duration milliseconds, bytes, explicit enums. Request ID in response and logs. Pagination cursor, default 25 max 100; sort stable by timestamp+ID. Filter time range capped; malformed returns 400. Validate unknown fields for write endpoints, bound lengths/body size.

Success: JSON object or list envelope {"items":[],"next_cursor":null}. Async accepted: 202 {"job_id":"...","status":"queued"}. Error: {"error":{"code":"VALIDATION_FAILED","message":"...","request_id":"...","fields":[{"field":"interval_s","reason":"minimum 60"}]}}. Never include secrets/internal stack trace. 400 malformed; 401 unauthenticated; 403 forbidden (404 for inaccessible resource IDs); 409 state conflict/idempotency mismatch; 413 too large; 422 invalid policy/input; 429 quota/backpressure with Retry-After; 503 temporary unhealthy.

Idempotency-Key for enqueue/create operations where retries expected: scope workspace/route/key, payload hash, replay response, expiry 24h (jobs have own logical uniqueness longer). Different payload same key → 409. Config change includes expected_version; stale → 409. Validation occurs server-side.

## 2. Endpoint catalog

| Method/path (under /api/v1) | Permission | Request/result |
|---|---|---|
| POST /auth/bootstrap | loopback, one-time setup | owner login/passphrase; disabled after created |
| POST /auth/login; POST /auth/logout | owner | session create/revoke |
| GET /me | owner | user and workspace |
| GET/POST /projects | owner | list/create name, description |
| GET/PATCH/DELETE /projects/{id} | owner | project/update/delete async |
| GET/POST /projects/{id}/environments | owner | kind/name |
| POST /projects/{id}/repositories | owner | provider, selected owner/repo, credential_ref (not raw token) |
| POST /repositories/{id}/sync | owner | branch/ref or SHA; job |
| GET /repositories/{id}/reports | owner | list versions |
| GET /reports/{id} | owner | typed findings, coverage/provenance |
| POST /repositories/{id}/disconnect | owner | revoke access, disable sync |
| GET/POST /environments/{id}/monitors | owner | validated target config; starts disabled until verification |
| POST /monitors/{id}/verify | owner | explicit owner verification challenge/evidence, no unsafe network bypass |
| PATCH /monitors/{id}; DELETE /monitors/{id} | owner | expected_version/config or disable/purge |
| GET /monitors/{id}/history?from=&to=&cursor= | owner | observations and gap metadata |
| GET /monitors/{id}/summary?from=&to= | owner | measured counts, coverage, percentiles if sufficient raw data |
| GET /incidents; GET /incidents/{id} | owner | incident details/events and evidence |
| GET /notifications; POST /notifications/{id}/read | owner | durable in-app alerts |
| GET /jobs/{id} | owner | state, attempts, sanitized error |
| POST /agents/enrollments | owner | creates one-use short-lived enrollment token |
| POST /agent/enroll | enrollment credential | name/version/token; agent ID & scoped token once |
| POST /agent/heartbeat | agent | event ID, seq, version; server receipt acknowledgment |
| POST /agent/batches | agent | bounded sample batch, per-event acknowledgments |
| GET /agents; POST /agents/{id}/revoke | owner | status/revoke token |
| GET /repositories/{id}/ci-runs; POST /repositories/{id}/ci-sync | owner | poll/import run records |
| POST /webhooks/github | GitHub HMAC, gated | signed bounded raw body; inbox accepted |
| GET/POST /environments/{id}/deployments | owner | evidence/source; not invented |
| POST /sandbox/runs | owner-only, feature off by default | reviewed trusted plan; no arbitrary shell |
| POST /sandbox/runs/{id}/approve | owner, isolation gate | explicit approval; plan digest |
| GET /sandbox/runs/{id}; POST /sandbox/runs/{id}/cancel | owner | state, cleanup, approved artifacts |
| GET /analytics/summary | owner | aggregate real usage, time window |
| POST /projects/{id}/export | owner | bounded sanitized export job |

Public /healthz process status; /readyz dependency check (no sensitive info). Metrics endpoint bound to private interface or authenticated.

## 3. Example monitor and report

```json
{"kind":"external_http","url":"https://example.com/health","expected_status":[200],"interval_s":60,"timeout_ms":10000,"failure_threshold":2,"recovery_threshold":2}
```
Illustrative URL only; no permission to probe it. Target stays verification_pending until explicit approval. Only owner authorized host; no arbitrary URL forwarded to worker. Example result:
```json
{"monitor_version":1,"scheduled_at":"2026-12-24T10:00:00Z","measured_at":"2026-12-24T10:00:01Z","source_kind":"external_probe","vantage":"owner-laptop","outcome":"healthy","http_status":200,"duration_ms":42,"error_class":null}
```
All example data is fictional schema illustration, not measurements.

## 4. Agent protocol

Enrollment TTL 10 min proposed; token appears only once; atomic consume. Agent receives ID and revocable scoped credential. CLI commands match file 04. Local monitor must have server-registered agent_http monitor ID and locally confirmed URL/config; do not accept remote arbitrary URLs. Batch:
```json
{"schema_version":1,"batch_id":"example-batch","events":[{"event_id":"example-event","kind":"check_result","monitor_id":"example-monitor","monitor_version":1,"scheduled_at":"2026-12-24T10:00:00Z","measured_at":"2026-12-24T10:00:01Z","outcome":"healthy","duration_ms":18,"http_status":200}]}
```
IDs in real contract UUID and schema validated. Agent ID from token, server workspace/environment authorization and registered monitor relationship. Stable event ID generated once before spool. Ingest response:
```json
{"accepted":["example-event"],"duplicates":[],"rejected":[],"retry_after_s":null}
```
Per-event rejects include reason and retryable flag; terminal invalid events dropped/quarantined with counter; transient retry, no ack before commit. Duplicates same hash success; changed payload same event ID conflict. Sort within monitor by slot; allow late <=24h with server clock bounds; future skew <=5 min. Old config historical only if version known and authorized; unknown/expired rejected. Agent heartbeat stale via receipt; local monitor IDs can't be claimed by another agent.

## 5. Durable job and event catalog

No Kafka required. Internal job payload carries references, not secret or raw source. Envelope fields: job_id, kind, schema_version, workspace_id, logical_key, created_at, references; DB controls state, attempts/lease. Kinds and keys:

| Kind | Logical key |
|---|---|
| repo_analyze | repo_id:commit_sha:analyzer_version |
| external_check | monitor_id:version:scheduled_slot |
| ci_reconcile | repo_id:run_id:attempt:event_version_or_poll_slot |
| retention | workspace_id:day |
| aggregate | monitor_id:version:hour:dirty_revision |
| notify (future external) | incident_event_id:channel |
| sandbox_run | approved_run_id:plan_digest |

Logical keys normalized/ bounded; polling resolver can have a distinct sync job with requested ref + request ID; resolved analysis unique on actual SHA. Events persisted as domain records or transactional outbox if external broker added later: RepoReportPublished, CheckObserved, CheckGapRecorded, IncidentOpened, IncidentResolved, AgentHeartbeatReceived, CIRunUpdated, DeploymentRecorded, SandboxCleanupVerified. Event schema = event_id, event_type, v, workspace_id, aggregate_id, occurred_at, correlation_id, cause_id, small typed payload. Consumers dedup by event_id; ordering only within aggregate when needed; never presume global order or exactly-once delivery.

Webhook verification: HMAC SHA-256 over raw bounded body, constant-time compare with header; route to workspace using authorized installation/repo mapping; dedup delivery, verify event type, persist then async process. Manual CI poll/reconcile remains fallback. See security file.
