# Low-Level Design and Database Schema

**Revision:** 0.1 | **Status:** Design baseline, not executable migration. Review M1 before coding. PostgreSQL timestamps UTC; UUIDs for external entities; numeric milliseconds where explicit.

## 1. Go repository layout

```text
cmd/api/                 # HTTP bootstrap, dependencies, graceful shutdown
cmd/worker/              # scheduler, worker pools, maintenance
cmd/agent/               # local enrollment, monitor, run, status
internal/identity/
internal/projects/
internal/repository/     # github adapter, scanner, report rules
internal/jobs/           # claim, lease, retries, queue, clock
internal/monitoring/     # scheduling, probe policies, result reducer
internal/agents/         # enrollment, ingest, heartbeat
internal/cicd/
internal/incidents/
internal/reports/
internal/sandbox/        # disabled until approved
internal/platform/       # db, config, logging, metrics, HTTP primitives
migrations/
queries/                 # reviewed SQL / optional sqlc
web/                     # simple dashboard
tests/fixtures/          # synthetic/redacted
docs/                    # this documentation pack
scripts/
```

Each domain defines service boundaries and repository interfaces where needed, not over-abstracted per table. Standard library context; explicit deps, no global mutable state, no import cycle. Handler parses/authenticates/validates → service implements use case/transaction → persistence adapter. Worker calls application use cases, never internal HTTP unnecessarily. Separate agent pure scheduling/spool/probe modules so external probe policy cannot accidentally allow loopback.

Illustrative Go contracts (design only):
```go
type Clock interface { Now() time.Time }
type JobStore interface {
    Claim(ctx context.Context, kind string, owner string) (Job, error)
    Renew(ctx context.Context, id string, generation int64, owner string) error
    Retry(ctx context.Context, job Job, reason string, next time.Time) error
}
type Probe interface {
    Check(ctx context.Context, target ApprovedTarget) (Observation, error)
}
type RepoProvider interface {
    Resolve(ctx context.Context, request RepoRef) (RepoCommit, error)
    SelectedFiles(ctx context.Context, ref RepoCommit, limits ScanLimits) ([]FileEvidence, error)
}
```
Concrete types, error classification and transactional completion interface reviewed at M1/M3. Context cancellation and monotonic durations; inject clock and transport for tests.

## 2. Logical schema (key columns)

Each scoped table has workspace_id NOT NULL, foreign key to workspace; use UNIQUE(workspace_id,id) and composite foreign keys where scoped relationships exist. IDs are UUID, enum values via CHECK or reviewed migration, timestamps timestamptz. Decimal or bigint counts; never use float for counters. Index foreign keys/query patterns. Avoid storing raw repo source, secrets or bodies. Store credentials as encrypted references outside plain database or use approved environment/credential store for owner-only baseline.

| Table | Core fields / constraints |
|---|---|
| users | id, unique login, password_hash or approved external subject, created_at, disabled_at |
| workspaces | id, owner_id, name, created_at |
| workspace_members | workspace_id,user_id,role, PK pair; initially owner only |
| sessions | token_hash unique, user_id, expires_at, revoked_at |
| projects | workspace_id,id,name,description,archived_at,created_at,updated_at |
| environments | workspace_id,id,project_id,kind(local/staging/production),name, unique(project_id,name) |
| repo_connections | workspace_id,id,project_id,provider,provider_repo_id,canonical_name,credential_ref,permission_state,default_branch,last_sync_at, revoked_at; unique workspace/provider/provider_repo_id/project_id |
| repo_snapshots | workspace_id,id,repo_id,commit_sha,analyzer_version,status,coverage_metadata,created_at; unique(repo_id,commit_sha,analyzer_version) |
| findings | workspace_id,id,snapshot_id,rule_id,path,evidence_json,status,severity; unique(snapshot_id,rule_id,path) using non-null normalized path |
| reports | workspace_id,id,snapshot_id,report_version,summary_json,created_at; unique(snapshot_id,report_version) |
| monitors | workspace_id,id,environment_id,kind(external_http/agent_http),agent_id nullable,target_config_json,ownership_status,status,version,interval_s,timeout_ms,next_due_at,created_at,archived_at |
| target_approvals | workspace_id,id,monitor_id,monitor_version,normalized_target,method,redacted_evidence,approved_by,approved_at,expires_at,revoked_at; unique(monitor_id,monitor_version) |
| monitor_versions | workspace_id,monitor_id,version,config_json,effective_at,ended_at; unique(monitor_id,version); immutable |
| monitor_gaps | workspace_id,id,monitor_id,version,from_slot,to_slot,reason,count; nonoverlapping ranges per version/reason via lock and merge |
| jobs | workspace_id,id,kind,logical_key,payload_json,state,priority,available_at,attempts,max_attempts,lease_owner,lease_generation,lease_until,last_error,created_at,first_started_at,completed_at; unique(workspace_id,kind,logical_key) |
| job_attempts | workspace_id,id,job_id,lease_generation,worker_id,started_at,finished_at,outcome,error_class; unique(job_id,lease_generation) |
| idempotency_requests | workspace_id,route,key,payload_hash,response_status,response_ref,expires_at; unique(workspace_id,route,key) |
| check_results | workspace_id,id,monitor_id,monitor_version,scheduled_at,started_at,measured_at,received_at,source_kind,source_id,vantage,outcome,error_class,http_status,duration_ms,event_id nullable; unique(monitor_id,monitor_version,scheduled_at) |
| monitor_state | workspace_id,monitor_id PK,version,last_processed_slot,last_eligible_slot,health,consecutive_failures,consecutive_successes,updated_at |
| incidents | workspace_id,id,monitor_id,monitor_version,state,opened_at,first_failure_slot,resolved_at,resolution_reason |
| incident_events | workspace_id,id,incident_id,transition_key,kind,observed_at,created_at; unique(incident_id,transition_key) |
| notifications | workspace_id,id,incident_id,event_id,channel,status,dedup_key,created_at,read_at; unique(workspace_id,dedup_key) |
| agents | workspace_id,id,name,version,status,last_seen_at,credential_hash,revoked_at,created_at |
| enrollments | workspace_id,id,token_hash unique,expires_at,used_at,agent_id nullable |
| agent_events | workspace_id,agent_id,event_id,kind,received_at,payload_hash,status; PK(agent_id,event_id) |
| process_samples | workspace_id,id,agent_id,project_id,environment_id,process_identity,event_id,measured_at,cpu_pct nullable,memory_bytes nullable,source_metadata; unique(agent_id,event_id) |
| webhook_inbox | workspace_id,id,provider,delivery_id,event_type,received_at,payload_hash,bounded_payload_ref,state; unique(provider,delivery_id) |
| ci_runs | workspace_id,id,repo_id,provider_run_id,attempt,commit_sha,status,conclusion,started_at,finished_at,provider_updated_at,source; unique(repo_id,provider_run_id,attempt) |
| deployments | workspace_id,id,environment_id,repo_id nullable,commit_sha,provider_deployment_id nullable,source,status,occurred_at; unique provider ID when present |
| hourly_metrics | workspace_id,monitor_id,monitor_version,bucket_utc,successes,failures,unknown,missed,duration_sum_ms,count_with_duration; PK(monitor_id,monitor_version,bucket_utc) |
| sandbox_runs | workspace_id,id,project_id,commit_sha,approved_plan_json,approved_at,state,generation,resource_profile,result_json,cleanup_state,created_at |
| artifacts | workspace_id,id,sandbox_run_id,relative_key,size_bytes,sha256,created_at,expires_at; no absolute host paths exposed |
| audit_events | workspace_id,id,actor_kind,actor_id,action,target_type,target_id,occurred_at,redacted_meta |
| usage_events | workspace_id,id,user_id,kind,data_class,occurred_at,scoped_ref; unique(workspace_id,id); optional at M7 |

Additional indexes: due monitors(next_due_at) WHERE enabled and external; jobs(kind,available_at,priority) WHERE queued/retry_wait, jobs(lease_until) WHERE running; results(monitor_id,scheduled_at DESC); incidents partial unique on (monitor_id) WHERE state='open'; reports(snapshot_id); agents(last_seen_at); CI(repo_id,provider_updated_at DESC); retention timestamps. Ensure DB-level uniqueness and cancellation/archival can't race. Partitioning deferred until evidence. No unrestricted JSON payloads: validate schema and cap before persistence.

## 3. State machines

- Jobs: queued → running → succeeded | retry_wait | dead | cancelled; retry_wait → running; expired running → retry_wait/dead by reaper. attempts increment on claim, max attempts default 3. Lease generation monotonically increases each claim/revocation. Lease default 30s probe, 90s repo scan, renew < lease/2; reaper every 5s. Use bounded exponential backoff+jitter, classify permanent policy/validation as terminal. Respect provider limits. Probe observed endpoint failures are valid completed results, **not** job retry triggers.
- Monitor config: enabled/paused/archived; version increments for meaningful changes (target, interval, thresholds) and reset projection. Open old incident resolved as config_changed, not recovery. Out-of-version results historical only.
- Agent: enrolled → online → stale/offline → online, revoked terminal. Server receipt determines heartbeat.
- Incident: open → resolved; manual archive annotation not health evidence. Duplicate transitions no-op.
- Repo snapshot: queued/running/succeeded/partial/failed; immutable published result; stale/versioned provenance.
- Sandbox: see Mode 5; terminal state plus cleanup status independent.

## 4. Scheduler and job lease algorithms

Scheduler tick with server DB time. In short tx select eligible due monitor rows via locking; calculate deterministic slot from next_due_at, version and UTC interval. If overdue beyond allowed slot grace or backlog cap, merge gap record, advance past missed slots; for eligible current slot, insert unique check job, advance next_due_at atomically. Only external scheduler monitors; agent schedules local. Max one outstanding probe per monitor/version (lock monitor row while checking and enqueuing; validate in worker); skipped slots represented. Pause/deletion locks monitor and cancels pending jobs. Recheck monitor version and state before probe and at commit.

Claim tx: choose ready job in kind pool, order by priority/available_at/id (fairness caps); SELECT FOR UPDATE SKIP LOCKED, update state/attempts/lease_owner/lease_until/generation, insert job_attempts row and return. Commit; execute network outside transaction. Heartbeat renew only if matching generation/owner and lease not expired. Finalize tx locks job and checks running+generation+owner+unexpired lease; checks active config; insert result ON CONFLICT DO NOTHING; if inserted and newer, lock monitor_state and apply reducer; mark attempt and job success. Stale lease completion rejected. Agent/CI ingestion uses independent event dedup. Reaper uses DB time and row locks. No claim of exactly-once execution.

Reducer: eligible observations only; if slot older than last processed → history only. Slot gap or unknown resets streak; failure increments fail streak, clears successes; success reverse. At 2 failures open uniquely, at 2 subsequent successes resolve. Existing open incident remains open through unknown gaps, but UI marks observation stale; no automatic recovery. For agent data, late batches should be sorted by slot where feasible; projection uses monotonic watermark. Backfill history not retroactive alerts in MVP. Rebuild aggregates idempotently for dirty buckets; late events update aggregates within retention. Percentile raw queries only for bounded windows; do not average p95 across buckets.

## 5. Transaction and deletion rules

- Create project and config atomically. Cross-workspace lookup always includes authenticated workspace; composite FKs support defense in depth.
- Enqueue state/request with durable job in one tx. Agent event dedup + result/heartbeat + status + ack commit together. Duplicate ID with different payload hash → conflict.
- Job result + incident + notification + terminal update in one tx. Outbox later for external emit.
- Deletion workflow first revoke/disable/increment version, prevent new jobs/ingest, cancel pending, wait/expire active safely, purge dependents, artifact cleanup, audit minimal non-sensitive deletion record. Delete backup copies on configured expiration; restored backup must reapply pending deletion/revocation before use.
- Migration: forward SQL scripts, no schema auto-reset in durable env; test rollback or forward fix. Restore verification mandatory before destructive migration.

Reference: PostgreSQL locking clauses and queue-specific use of SKIP LOCKED: https://www.postgresql.org/docs/current/sql-select.html (review against actual installed version).
