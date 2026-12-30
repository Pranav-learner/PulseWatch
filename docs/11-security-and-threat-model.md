# Security and threat model

**Revision:** 0.1 | **Status:** Required design gates; not a security audit. Owner-only does not mean trust all network inputs or repository code.

## 1. Assets, actors and trust boundaries

Assets: owner credentials, GitHub read token, session/agent/enrollment secrets, private repo metadata, monitoring targets, telemetry and incident history, job integrity, VM/host and backups. Actors: owner; compromised browser/session; compromised agent; repository content or workflow; unauthorized webhook sender; malicious target/redirect; future untrusted user; stolen credentials.

Boundaries: browser↔API; agent↔API; GitHub↔API/worker; worker↔egress network; API/worker↔Postgres; backup storage; isolated runner↔artifact intake. Network and files are untrusted, including from owner-owned repositories. Never follow instructions embedded in code/README/webhook.

## 2. Threat register and tests

| Threat | Impact | Prevention + verification |
|---|---|---|
| Cross-workspace ID access | Disclosure/modification | Auth from session, scoped queries/composite FKs; negative fixture with second workspace |
| Session theft/CSRF | Account takeover | Secure cookie, expiry/rotation, CSRF, rate limits, TLS off loopback; replay/CSRF tests |
| GitHub token exposure | Repo access | Minimal read scope, encrypted/owner store, redaction/revoke; logs/config scan |
| Forged webhook/replay | False evidence/jobs | Raw-body HMAC constant time, delivery dedup, authorized mapping; invalid signature and replay |
| SSRF, DNS rebinding, redirects | Internal network/cloud metadata access | Strict external target policy, pinned dial, network egress boundary; forbidden-address/redirect tests |
| Agent impersonation/replay | False telemetry | Scoped revocable credentials, one-use enrollment, unique event IDs/hash and time bounds |
| Excessive targets/telemetry | Resource/cost exhaustion | Quotas, deadlines, capped queue, payload, retention, per-kind pool; overload tests |
| Arbitrary code execution | Host compromise | No execution in analyzer; sandbox fail-closed and isolated VM only; negative gate tests |
| Log/artifact injection | Secrets/XSS/path traversal | Structured redaction, escape UI, artifact allowlist/size/path/hash; malicious fixture |
| Job double completion | Incorrect incident | Lease generation+expiry and tx unique keys; concurrency/kill |
| Supply chain compromise | Host/data | Lock dependencies, scan with current vetted tool, review changes and signatures, no privileged CI |
| Data loss | History/availability | Backups and timed restore, migration tests, disk alert |
| Public exposure | Privacy/abuse | Loopback default, no public signup, release gate, authorized targets only |

## 3. External monitoring policy (mandatory before actual probes)

- Only approved HTTP/HTTPS targets, initially exact hostname and expected port (443 or 80 where expressly authorized), safe GET/HEAD with no custom headers, URL credentials, fragment, or sensitive query; strict canonical parsing and length bounds. Reject raw-IP targets initially unless explicitly reviewed; never provide arbitrary network scanning.
- Owner-only alpha: manually record target ownership/authorization evidence (owned deployment/provider config or domain proof); independently recheck scope when host changes. Pilot requires implementable domain-control/permission verification, e.g. owner-controlled proof mechanism, abuse/quota policy, no self-attestation alone. No probing unverified domains.
- Resolve all A/AAAA via controlled resolver; normalize IPs including mapped IPv6; reject non-global, loopback, private, link-local, multicast, reserved, unspecified, metadata and internal networks, including mixed public/private resolution. Do not rely on URL/hostname regex alone.
- Dial only validated IPs selected from that resolution (avoid second uncontrolled DNS resolution) while retaining original Host and TLS SNI/certificate validation. Revalidate at new connection/monitor run; disable implicit environment proxies and unsafe redirects. Initial redirect policy: reject, do not follow. Later each hop separately validated/authorized and bounded.
- Egress firewall/network restrictions where enforceable, deny internal/metadata/DB planes to external probe process, no credential forwarding, strict timeouts including DNS/connect/TLS/headers/body, cap body. Disable request retries for observed failures; no arbitrary protocol. Tests use injected resolver/dialer and owned isolated local fixture, not live private target. If testing real HTTP integration, isolate test-only loopback transport; do not expose production bypass switch.
- Fail closed on ambiguous resolution, validation failure, unsupported scheme, authorization mismatch or inability to enforce policy. Record policy-denied unknown, not target outage. For public/pilot deployment require verified egress enforcement, not just application code.

Reference: OWASP SSRF Prevention Cheat Sheet, https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html

## 4. Local agent policy

Agent local only explicitly configured loopback service initially; may extend to owner-approved local interfaces with threat/permission review. Remote API cannot supply arbitrary targets, commands or process IDs. Run unprivileged, cap memory/spool, no privileged services. TLS for non-loopback server, verify certificates, token in owner keyring or protected file, rotate/revoke. Single-use enrollment, reject mismatched agent/project/monitor. No log capture or environment variable harvesting by default. Batch freshness/size/IDs checked, replay identical no effect, changed hash conflict. For higher trust report provenance: agent data self-observed, not independently verified.

## 5. Repository and CI

Use least-privilege read-only permissions; public repo API as permitted; never pull private repo by default. Protect app credentials and rotate if leak, disconnect cancels sync. Fetch allowlisted file paths under size/path caps, no executing content, no following symlinks or unsafe archives, no prompt/tool execution based on repository text. Do not store raw secrets, workflow logs or credentials. Webhook: read bounded original body, calculate HMAC SHA-256, constant-time check X-Hub-Signature-256, verify supported event type, dedup provider delivery, map to authorized repo/workspace; process asynchronously. Provider state reconciliation for reorder. Reference: https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries

## 6. Identity, secrets and privacy

Use local first-run setup or reviewed auth/session library; no default shared password, no plain hash of password (approved adaptive password hashing library). High-entropy random session/agent tokens, store hashes, expiry/revocation, safe cookie/CSRF. Record safe admin audit without raw payload. Use environment-secret files ignored by git with restrictive permissions or OS keyring; secret examples placeholders only. Never place secrets in frontend, container image, fixtures, build args, metrics labels, URLs. CI accesses only minimal scoped secrets, no secrets on untrusted PRs. Backup encrypted if sensitive, separately protected. Private by default; delete/revoke and expire backups; log/telemetry collection explicit opt-in. Public reports are later, sanitized and opt-in.

## 7. Sandbox security stop gate

Before any execution: confirm owner-reviewed commit and explicit approved commands/plan, known runtime image, disposable isolated VM with enforced network restrictions, no shared writable host directories/host credentials/runtime socket, unprivileged workload, enforced CPU/RAM/disk/process/time limits, separate artifact collection, no uncontrolled dependency retrieval. Independently verify denial and cleanup with harmless fixture. Rootless runtime can reduce privileges but is not sufficient evidence for hostile isolation. Reference: https://docs.docker.com/engine/security/rootless/

Never execute unreviewed external repo, never make arbitrary execution available to public, never run privileged host scripts or use main host as trust boundary. If VM cannot safely run or isolation/network/cleanup cannot be verified: **do not execute**; simulate job lifecycle or consume existing CI reports. Cleanup failure quarantines and stops new runs. No automatic retry until owner investigates.

## 8. Incident response and release checklist

On suspected leak: disable ingress/agent/monitor, revoke sessions/token/app access, pause jobs, isolate sandbox; preserve minimal safe evidence, rotate secrets, inspect audit and affected resources, restore clean config, test controls, document root cause and remaining risk. Do not post private evidence in public resume/report.

Gate local alpha: auth/ownership tests, no secrets, local bind, SSRF controls before probes, bounded queue, retention, backup restore, dependency review. Gate invited pilot/public: owner explicit approval, actual host/cost control, HTTPS, scoped onboarding and deletion, separate probe egress, no public sandbox, rate limits, backup/restore, support and privacy notice, abuse stop switch; all security tests executed. If any critical gate fails, keep private/local.
