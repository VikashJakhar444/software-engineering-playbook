# SECURITY REVIEW CONFIGURATION

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines the security dimension: the prompt and checklist the reviewer applies, how findings map to severity, and how external scanners integrate.

Security findings fail closed. There is no "advisory only" mode for `critical`.

---

# 2. Review Model

Security review runs in two layers:

1. **Deterministic scanners** (SAST, SCA, secret detection) run first and are authoritative for their rule set.
2. **AI security review** covers what scanners miss: authorization logic, business-logic flaws, misuse of crypto, unsafe composition.

The AI layer never contradicts a deterministic `critical`. It may only add findings.

---

# 3. OWASP Top 10 Checklist

The reviewer evaluates every changed endpoint, handler, and data path against:

| # | Category | What the reviewer asks |
|---|---|---|
| A01 | Broken Access Control | Is every new route/operation authorized? Are object IDs checked against the caller, not just presence of a token? |
| A02 | Cryptographic Failures | Are secrets hardcoded? Is weak hashing (MD5/SHA1) used for passwords? Is TLS verification disabled? |
| A03 | Injection | Is any user input concatenated into SQL, shell, LDAP, template, or regex? Are ORM raw-query paths used with bound parameters? |
| A04 | Insecure Design | Is there a trust boundary the design skips? Can a rate limit or quota be bypassed? |
| A05 | Security Misconfiguration | Are debug flags, default credentials, permissive CORS, or verbose errors introduced? |
| A06 | Vulnerable Components | Does the diff add or bump a dependency with known advisories? |
| A07 | Auth Failures | Are session tokens rotated? Are lockout and MFA paths altered? Is password reset token entropy sufficient? |
| A08 | Data Integrity Failures | Are deserialization sinks reachable from untrusted input? Are signed payloads verified before use? |
| A09 | Logging Failures | Are security events (auth failures, permission denials) logged without recording secrets or PII? |
| A10 | SSRF | Can user-supplied URLs reach internal hosts? Is the fetch target validated against an allowlist? |

Each applicable category produces at most 5 findings per run; the remainder is summarized.

---

# 4. Authorization Checks

Mandatory prompts applied to every new or modified handler:

1. Identify the principal (user, service, anonymous).
2. Identify the resource and its owner.
3. Verify the code asserts an ownership or policy check before data access.
4. Verify the check is not bypassable via a mass-assignment field, an alternate route, or a batch endpoint.
5. Verify error responses do not reveal existence of unauthorized resources (404 vs 403 policy must be consistent).

Red flags the reviewer must escalate:

- `if (user.id === req.params.id)` patterns that forget admin paths.
- Batch endpoints that check once and apply to all items.
- Object references that are sequential and enumerable.
- Middleware ordering where auth runs after the handler.
- Client-supplied roles, tenants, or org IDs trusted directly.

---

# 5. Injection Review Rules

Checklist:

- String-built SQL → `critical`. Suggest parameterized query or query builder.
- Shell execution with interpolation → `critical`. Suggest argument arrays and allowlists.
- Template rendering of raw user HTML → `high`. Suggest escaping or sanitization libraries.
- Regex built from user input → `medium`. ReDoS risk; suggest anchoring and length caps.
- Path traversal (`../`, absolute paths from input) → `high`. Suggest canonicalization and root-jail.
- Deserialization of untrusted bytes → `critical`.

The reviewer must name the sink and the source in every injection finding.

---

# 6. Secrets

Detection layers:

1. Deterministic scanners (gitleaks/trufflehog class) — authoritative.
2. AI review for semantic secrets: private keys in comments, connection strings in test fixtures, tokens split across strings, credentials in error messages.

Any secret committed to history is `critical` and requires rotation, not just deletion. The finding must state: "rotate the credential; removing the file does not invalidate it."

---

# 7. Dependency Scan Integration

Integration contract:

```
SCA scanner → SARIF → engine normalizer → findings store
```

Mapping:

| Scanner severity | Engine severity | Mode |
|---|---|---|
| Critical (exploited/known RCE) | critical | Gating |
| High with exploit available | high | Gating |
| High without exploit | medium | Advisory |
| Moderate/Low | low | Advisory |
| Dev-only dependency, no runtime reachability | downgraded one level | Advisory |

Reachability analysis: if the vulnerable symbol is not reachable from shipped code, downgrade one severity level and note `NOT_REACHABLE` in evidence.

---

# 8. Severity Mapping

| Finding class | Severity | Mode |
|---|---|---|
| Injection (SQL/shell/deserialization) | critical | Gating |
| Hard-coded secret | critical | Gating |
| Broken access control | critical | Gating |
| SSRF to internal network | critical | Gating |
| Weak crypto for credentials | high | Gating |
| Missing security logging on auth | medium | Advisory |
| Verbose error in production path | medium | Advisory |
| Missing security headers | low | Advisory |

---

# 9. Security Review Prompt Template

System prompt (maintained in `08_Reviewer_Prompts_&_Roles.md` as role `SECURITY_REVIEWER`):

```
You are a senior application security reviewer. Review ONLY the provided diff and its
immediate context. Report exploitable or materially risky issues, not style. For each
finding provide: OWASP category, severity (critical/high/medium/low), exact file:line,
the source of untrusted input, the sink, the exploitation path, and a concrete fix.
If a category does not apply, do not invent a finding. Confidence below 0.7 must be
reported as "needs human triage" rather than a finding. Never output exploit payloads
that could be copy-pasted into a live system; describe the mechanism only.
```

---

# 10. Human Escalation

Security findings of `critical` or `high` always require a human security reviewer sign-off in addition to the gate (see `11_Human_in_the_Loop.md`). AI confidence never substitutes for that approval.

---

END OF DOCUMENT
