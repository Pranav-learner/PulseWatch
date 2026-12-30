# Alternatives, positioning and personal problem validation

**Revision:** 0.1 | **Status:** Initial category-level analysis; not a comprehensive or current market audit

## 1. Positioning

PulseWatch is a learning-driven, owner-operated reliability workspace for projects across five lifecycle stages. Its purpose is to integrate useful evidence, expose engineering trade-offs and build practical skill. It does not claim to outperform established observability tools or to be a product with proven market demand.

| Problem | Alternatives to evaluate | Our narrow approach |
|---|---|---|
| Repository readiness | GitHub's repo/workflow views; linters; dependency analyzers; static scanners | A deterministic evidence report linked to a commit |
| Local process visibility | OS utilities, application logs, local metrics exporters | An opt-in Go agent that measures configured apps and uploads bounded observations |
| Build/deployment visibility | GitHub Actions logs and provider dashboards | Associate run/deployment observations with repo SHA and project environment |
| Uptime & incidents | Uptime Kuma, established uptime services | Build our own durable scheduling, bounded probes, incidents and history to learn |
| Application observability | Prometheus, Grafana, OpenTelemetry ecosystem | Reuse conventions and components, not rebuild a full monitoring ecosystem |
| Test execution | Existing CI, local VM/container workflows | Owner-only isolated trusted execution experiment, after explicit gate |

Named examples are illustrative; no claims about their live pricing, current features or license terms. Verify official documentation and licenses when selecting a specific tool. We do not need broad competitive research before owner-only implementation.

## 2. Build versus reuse

Build personally: repository evidence classification, monitor scheduler, leases/retry implementation, probe adapter, incident reduction, agent buffering/heartbeat protocol, telemetry idempotency and aggregates, core SQL, capacity/benchmark experiments.

Reuse: TLS/crypto primitives, HTTP libraries, database driver, framework/router if helpful, container runtime, GitHub API, metrics/tracing SDKs, mature sandbox runtime. Do not write authentication cryptography, a database engine, container runtime, Kubernetes clone, log indexing engine or custom TLS.

An important distinction: using an existing metrics collector to observe PulseWatch is appropriate; outsourcing all PulseWatch's scheduling and processing to a monitoring SaaS defeats the core learning goal.

## 3. Owner as first customer

Do a baseline diary for a selected owned repo before writing logic. Example candidate only: Java Spring Boot finance app or another repo the owner can access and run.

| Question | Record actual evidence |
|---|---|
| Is there a reproducible build? | Commands, commit and result |
| Do tests execute? | CI or local report for same SHA |
| What endpoints are authorized? | URL/port, environment, ownership proof |
| How do I detect downtime today? | Actual current workflow |
| How do I diagnose slow requests? | Logs, metrics, existing tools; not hypothetical |
| What information is missing? | Concrete event or developer friction |
| What device/OS/resources can run PulseWatch? | Owner confirms, not assumed |
| What is useful enough to return to? | Repeated usage notes |

Run the baseline on one project. After initial release, add one different owned stack to expose portability issues; do not claim generic language coverage before tests. Keep anonymized records with timestamps and links to test evidence, not private source.

## 4. Owner-only validation criteria

- At least one report identifies real, verifiable evidence with source path/commit and no unsupported conclusions.
- Monitoring produces a record while an owned service runs; controlled stop/restart causes correct state transitions.
- An offline agent or suspended laptop does not count as observed application downtime.
- Build and deployment data correspond to actual workflow runs; unknown/unsupported states are shown.
- Owner uses history to answer a real question at least once; record outcome or state why no value was found.

## 5. Later pilot

Invite only after M9 approval and verification of permissions, security, cost, isolation, deletion and support. Ask 3–5 developers about their existing project practices, not whether they like a pitch. Track opt-in, repeated usage, false alarms and barriers. No private repo connection by default. Give feedback/deletion instructions. Do not conflate a small personal pilot with a market validation study.

## 6. Stop/reconsider triggers

If ownership cannot be checked, do not enable probes. If an agent requires privileges beyond intended safety, reduce metrics. If the owner has no continuously available host, run scheduled checks only while local system is awake and label gaps. If a capability is already adequately solved by an existing tool and adds little learning value, integrate evidence rather than rebuilding it. Never spend money or add major services solely for resume keywords.
