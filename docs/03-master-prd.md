# PulseWatch — Master PRD

**Revision:** 0.1 | **Status:** Proposed baseline for owner review  
**Audience:** developer, coding assistant, future reviewer

## 1. Goal, users and entry point

Goal: a single project workspace that presents trustworthy engineering and operational observations across GitHub, local, CI/staging, deployment, and optional trusted sandbox execution. User is the owner at first; invited users later are optional. PulseWatch itself is a local/self-hosted Go application, not a commercial product.

## 2. Core concepts

- Workspace: ownership boundary; one initial workspace even though model supports later isolation.
- Project: one software project; may have a repo, environments and monitors.
- Repository connection: authorized GitHub repository with stable provider ID and limited permissions.
- Environment: local, staging, or production/deployed; distinct identities.
- Monitor: a configured, approved check of one target in one environment.
- Evidence: typed, timestamped fact with provenance (static repo SHA, runtime sample, CI run, external probe, sandbox run).
- Report: an immutable versioned summary of evidence, not a proficiency score.
- Agent: scoped local collector that initiates an outbound connection.
- Incident: stateful set of observed failures; missing observations are not failures.
- Job: durable asynchronous operation; may be retried, expired or cancelled.

## 3. Journeys and feature acceptance

| Journey | Requirements | Expected result |
|---|---|---|
| Create workspace & project | FR-01–02 | Owner can create/select project and environment |
| Import authorized repo | FR-03–05 | Provider ID/commit, readiness evidence, report with unknowns |
| Monitor deployed endpoint | FR-06–09 | Samples, latency history, incident/recovery and notification record |
| Observe local app | FR-10–13 | Explicit target selection, authenticated heartbeat, bounded buffering, history |
| Inspect CI/CD & staging | FR-14–15 | Runs tied to commit; configured staging check; evidence gaps shown |
| Trusted sandbox experiment | FR-16 | Reviewed plan, isolated run, limits and cleanup proof; disabled until approved |
| Operate PulseWatch | FR-17–20 | Dashboard, data lifecycle, platform health and truthful metrics |

## 4. Release strategy

R1 personal engineering report (M1–M2); R2 external HTTP monitoring and private local dashboard (M3), first usable owner MVP. R3 agent (M4); R4 CI/CD (M5); R5 reliability/distributed processing and measurement (M6); R6 observability, infrastructure and engineering reports (M7); R7 optional sandbox (M8). M9 final review and optional invited pilot. Release numbering is distinct from mode numbering. Every release adds safeguards rather than postponing them.

## 5. UI and user actions

Initial browser UI: project list and creation, project overview, repo evidence report, environment tabs, monitor form/status/history, incident list/detail, agent onboarding/status, CI run list, settings and data deletion. Use simple accessible forms and tables; show source, last observation, time zone label, severity and cause limitations. Use real data or explicit empty/loading/error states. No fake production graphs, decorative gamification, or public portfolio pages. React/TypeScript is a candidate; plain server-rendered pages/HTML are allowed to save effort. No mandatory mobile app.

## 6. Evidence semantics

| Evidence | Can show | Cannot infer |
|---|---|---|
| Source analysis | Detected files/config/dependency declarations | Uptime, CPU, mastery, actual test pass |
| External checks | Reachability/status/duration from a specified vantage | Internal CPU, database health, global availability |
| Local agent | Explicit measured endpoint or process data | Whole production fleet |
| CI provider | Recorded results for specific run/commit | Actual test quality or cause of regression |
| Sandbox | Result under its declared environment and limits | Universal production performance |
| Missing/stale | Unknown status and last timestamp | Application outage |

Every observation records source type, environment, measured_at, received_at and relevant version/commit. Tests/coverage are observed only from trusted reports, not merely configuration. Unknown fields remain null with reason, not zero.

## 7. Scope priorities

P0: secure owner setup; persistence; repo analyzer; job foundation; HTTP probe and incident/history; essential UI; observability; tests; local runbook.
P1: agent, CI/staging, distributed lease robustness, backups, simple resource/usage analytics.
P2: richer telemetry, SSE, advanced database/worker experiments, deployment automation, optional independent external vantage.
P3: sandbox gate; regional workers, Kubernetes, advanced broker/search and analytics only if justified.

## 8. Release checklist

- Required FR/NFR acceptance tests for release passed; owner signs milestone evidence.
- No unresolved critical security or data-loss defect.
- Cost plan remains ₹0; no automatic billing.
- Restore/deletion procedures verified for new durable data.
- Versioned docs, schema and API updated; rollback/forward-fix plan available.
- Known limitations visible in UI/readme and demonstration.
- Private local operation by default; public exposure needs explicit M9 gate.

Do not mark any release shipped merely because this PRD exists.
