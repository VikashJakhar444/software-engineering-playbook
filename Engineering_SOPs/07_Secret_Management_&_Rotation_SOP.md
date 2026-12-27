# SECRET MANAGEMENT & ROTATION SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Manage credentials and keys so secrets live in exactly one place, reach only what needs them, rotate on schedule, and can be re-issued fast during compromise.

---

# Scope

API keys, database credentials, TLS private keys, signing keys, OAuth client secrets, encryption keys, third-party tokens, personal access tokens. Applies to all environments; production rules are strictest.

---

# Roles

- **Secret owner** — the team accountable for a secret (named in the register).
- **Platform/security** — operates the secret store, enforces policy, runs audits.
- **On-call** — executes emergency rotation during incidents.

---

# Prerequisites

- [ ] Central secret store in place (managed secrets service or vault-class tool) — env-var injection from store, NOT files in repos
- [ ] Secret register: name, owner, store location, rotation cadence, last rotated, consumers
- [ ] CI scanning for accidental commits (pre-receive + full-history scan) active
- [ ] `.env` git-ignored; documented `.env.example` with placeholders only
- [ ] Break-glass access to store documented and tested

---

# Procedure

## Creation

1. Generate in the store (never invent/pass around in chat).
2. Register entry: name, owner, environment, rotation cadence, consumers.
3. Distribute via store references only — the secret value is read by workloads at runtime (injected/ fetched), not pasted into tickets, docs, or chat.
4. Minimum scope on the credential itself (DB user with only needed grants; API key with narrowest permissions).

## Storage Rules

- NEVER in: git history, source code, config committed to repos, CI logs, tickets, chat, screenshots, client-side bundles.
- Allowed: secret store; runtime env injected from store; (local dev) local `.env` — never committed, never shared.
- Test fixtures use fake values; production secrets never used outside production consumers.

## Distribution

- Workloads: identity-based access to the store (instance role/service identity) — no long-lived secret copies on disk where avoidable.
- Humans: password manager / SSO — never email, never chat.
- Rotation changes consumers via store reference updates — consumers read by name, not pinned value (enables zero-downtime rotation).

## Rotation Schedule

| Secret type | Cadence | Notes |
|---|---|---|
| Personal/user credentials | On compromise, role change, or ≤1 year | SSO reduces individual secrets |
| Service API keys | ≤90 days (or provider max if longer) | Dual-key rotation where supported |
| DB credentials | ≤90 days | Coordinated with connection pooling |
| TLS private keys | ≤1 year + on vulnerability | Automate via ACME where possible |
| Signing/encryption keys | Per crypto policy (typically ≤1 year) | Versioned keys; verify old data decrypts after rotation |
| Break-glass credentials | Quarterly test (verify usable), rotate after each use | Sealed until emergency |

Rotation mechanics (zero-downtime): create new credential → update consumers to read new → verify → retire old (overlap window ≤24–48h) → register updated.

## Emergency Rotation (Compromise Suspected)

1. Rotate FIRST, investigate second (containment).
2. Create new credential, push to consumers, invalidate old immediately (accept brief risk of consumer failure — prefer outage over ongoing compromise).
3. Audit logs: what did the old credential access during exposure window? Treat as potential breach (Incident SOP + security notification).
4. Post-incident: how did it leak? (Commit? Log? Phish?) — fix the leak path, not just the credential.
5. Update register; write timeline into incident record.

## Auditing

- Weekly: automated scan — secrets in git (full history), secrets in logs (pattern scan), secrets in client bundles (build scan).
- Monthly: register vs store drift (registered secrets exist; store entries registered).
- Quarterly: rotation compliance report per owner; overdue → owner's manager notified.
- Post-incident: rotate anything possibly touched — when in doubt, rotate.

---

# Verification

- CI grep/scan blocks a planted fake secret in a test PR (drill).
- Zero-downtime rotation executed successfully for one service per quarter (practice the real path).
- Audit: no secret older than its cadence (report green3 months running).
- Consumer reads by reference: changing store value requires zero code changes (demonstrated).

---

# Rollback / Escalation

- Rotation broke a consumer (service fails to start): restore previous value to store immediately (rollback <5 min), fix consumer to read by reference properly, retry rotation — rotation incidents get postmortems like any outage.
- Secret store outage: documented break-glass sealed credentials (physical/offline copy) for critical services only; use, then rotate on store recovery.
- Leak discovered in git history: rotate + purge history (filter-repo) + force-push coordination + consider the secret compromised regardless of purge (rotation is the real fix; purge is hygiene).

---

# Related Documents

- Access Request SOP, Incident Response SOP
- Dependency Upgrade SOP (advisory handling), Production Data Change SOP
- .env.example conventions (README Template §13)

---

END OF DOCUMENT
