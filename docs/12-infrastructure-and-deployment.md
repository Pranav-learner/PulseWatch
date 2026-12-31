# Infrastructure, deployment and zero-budget operations

**Revision:** 0.1 | **Status:** Proposed implementation path; no cloud chosen or cost commitment made.

## 1. Environment strategy

| Environment | Topology | Access and data |
|---|---|---|
| Dev | Go API/worker, PostgreSQL on owner machine; optional local dashboard | Bind loopback, synthetic/redacted fixtures, disposable DB |
| Personal live | Separate local database/volume + owner-only browser, actual own repos/targets | Loopback; durable backups; service while laptop awake |
| Test/CI | Ephemeral DB and fixture target; no real secrets/network scans | Test runner, migrations, controlled integration |
| Sandbox experiment | Separate disposable VM, offline restricted workload | Gated, no production DB/secrets |
| Optional pilot | Approved existing or verified affordable host | HTTPS, firewall, scoped access, separate egress, privacy and cost gate |

"Personal live" means actual projects/observations, not internet-facing or guaranteed 24/7. To monitor a deployed own endpoint, local worker makes outbound requests; no public PulseWatch ingress needed. Local agent uses loopback API if same machine; on separate devices use owner-approved private/secure connection and TLS, not exposing local app ports. If no always-on host, document interruptions.

## 2. Prerequisites and version pinning

M0 survey: OS/arch, free RAM/disk, virtualization availability/permissions, Git, maintained Go version, PostgreSQL local runtime, network access and current budget. Use official installation docs after versions selected; record toolchain in go.mod and dependency lock, Postgres major, optional container image pinned by digest, frontend tool version if used. Avoid global privileged installs without owner approval. Do not enable free trial requiring payment method. Choose existing open-source/local tools compatible with hardware, verify licenses.

Suggested environment variables (example only, actual config validated): PW_ENV=dev; PW_HTTP_ADDR=127.0.0.1:8081; PW_DATABASE_URL=<local DSN on 127.0.0.1:5433>; PW_WORKER_PROBE_COUNT=4; PW_WORKER_REPO_COUNT=1; PW_AGENT_BATCH_MAX=100; PW_SANDBOX_ENABLED=false; PW_PUBLIC_SIGNUP=false; PW_EXTERNAL_PROBES_ENABLED=false until verification. Use local .env ignored from Git, restrictive permissions, separate credentials per environment. Never default prod-like access to empty password. *(Owner-verified local host uses native PostgreSQL 18.7 on `127.0.0.1:5433`, as `5432` is occupied by an existing Docker container.)*

## 3. Local bootstrap (intended commands after implementation)

```bash
# From actual repo root, once scripts/commands exist
go mod download
go test ./...
# Provision local postgres via existing install or compose (not yet created).
# Set local DSN securely; apply versioned migrations using chosen tool.
go run ./cmd/api
# separate terminal; enables jobs/scheduler
go run ./cmd/worker
# later, agent on same owner machine
go run ./cmd/agent --help
```
These are planned entry points, not runnable in an empty repository. Create reproducible Makefile/scripts at M1: lint, test, integration-test, migrate, dev, worker, backup, restore-test. Pin test fixtures and tool versions. API startup checks config/DB migration compatibility. Shutdown cancels new work, finishes within grace, releases/lets leases expire; spool remains durable.

## 4. CI/CD and containers

Local validation first: format, vet, unit, race targeted, DB integration, build, secret/dependency scan. GitHub Actions only approved quota/current terms: trigger push/PR, cancel superseded runs, concurrency cap, timeouts, minimal permissions, do not run untrusted PR with secrets. Publish artifacts only intentional; cap retention. No hosted runner payment auto-activation. If unavailable use local scripts and store actual logs.

Optional local Docker multi-stage Go builds with non-root user, read-only FS where possible, minimal pinned base, no secret images. Compose for API/worker/DB/optional metrics; DB persistent volume and localhost port only, internal networks, readiness/health probes, resource caps. Do not mount Docker socket. Use processes directly if laptop resources constrained; avoid containerizing local process agent unnecessarily. Docker usage for normal trusted app is different from sandbox security boundary.

Deployment pipeline when justified: build/test immutable artifact → apply backward-compatible migration with verified backup → start new process/roll forward → readiness and smoke test → release evidence → rollback app binary if compatible or forward fix schema. Never rollback destructive schema blindly. Local release tag and changelog.

## 5. Operations runbooks

| Symptom | Action |
|---|---|
| API fails startup | Check redacted config, DB readiness, migrations, occupied port; fix, no reset of durable DB |
| Queue lag rising | Check worker saturation, job kind, DB query/locks, timeout errors; reduce rate/pause; scale only after evidence |
| Worker crash | Confirm no active work; expired lease recovery/reaper; inspect duplicate/retry metrics |
| GitHub throttle | Pause/schedule retry per provider limits, no busy loop or token rotation to evade rate |
| Agent offline | Check owner machine/credential/network, inspect bounded spool; don't declare target outage |
| Disk low | Pause new nonessential jobs/ingest, verify backup, apply bounded retention, monitor; never delete entire DB blindly |
| Target unreachable | Confirm vantage, status/timeout and config; distinguish external path from source root cause |
| DB lost | Stop writers, restore to clean instance, validate counts/checks, reapply revocations/deletions, resume after approval |
| Leak | Follow security file incident response; revoke/rotate, isolate, review logs |
| Sandbox stuck | Stop new runs, terminate/isolate VM safely, verify cleanup before reenable |

## 6. Backup, restore, retention

Use local owner-controlled storage; daily when running and before risky migration. Backup format/version documented; backup file permissions and encryption if private data; copy to separately controlled existing device if available (single-disk loss risk otherwise). Proposed retaining 3–7 snapshots within space quota, expire no longer than privacy policy. Test restore into separate empty DB; verify project/repo counts, job state and incident history, reset/revalidate stale leases, revoke credentials and deletions since backup. Record time and RPO/RTO actual. No backups in public repo. Artifact cleanup and database retention independently tracked.

## 7. Self-monitoring

Expose private metrics endpoint, process/DB health, worker queue lag, stale heartbeat, failed jobs, disk/backup age; monitor manually or local OSS stack. Independent external watchdog only if existing authorized machine can run it; otherwise declare no independent outage coverage. Avoid monitoring loops calling self recursively. Alert via local dashboard first (no paid SMS/email). Resource/budget ledger in file 06 and file 16.

## 8. Optional real deployment gate

Evaluate only after local MVP. Verify live provider terms, free plan limits, CPU sleep/always-on rules, database durability, outbound request permissions, network restrictions, quotas/egress, TLS, pricing and no billing activation. Never promise a free tier will run continuous scheduler. Prefer existing owner-controlled hardware if safe and available; if not, retain local demo/video. Explicit owner approval to publish; configure HTTPS, restricted access, verified target ownership, egress isolation, monitoring, deletion, backups and abuse controls. Public registration and sandbox remain off. Do not buy domain or activate charges automatically.
