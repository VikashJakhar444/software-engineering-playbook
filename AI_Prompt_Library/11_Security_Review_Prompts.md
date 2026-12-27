# SECURITY REVIEW PROMPTS

Version: 1.0
Status: Official
Phase: 7 — AI Prompt Library
Authority: Mandatory

---

# Purpose

Prompts that produce structured, OWASP-aligned security findings — with severity, exploit scenario, and concrete fixes. Security prompts never accept "looks secure" as an answer.

---

# 1. Endpoint Security Review Prompt

```
You are a senior application security engineer reviewing this endpoint:

[PASTE route handler + auth middleware + relevant models]

Context: auth model is [session/JWT/OAuth], data classification [public/internal/PII/PCI]

Review against:
1. Authentication — can it be reached unauthenticated? token validation gaps?
2. Authorization — is access checked per-object (not just "logged in")? IDOR risk?
3. Input validation — injection (SQL/NoSQL/command/path), type coercion, size limits
4. Output — data exposure (over-fetching, verbose errors, stack traces)
5. Rate limiting — abuse potential, cost amplification
6. Business logic — can quantities/negatives/duplicates break invariants?

For each finding:
- Title | Severity (Critical/High/Medium/Low) | Exploit scenario | Fix (code)

End with: overall verdict SAFE TO SHIP / FIX FIRST / NEEDS ARCHITECT REVIEW.
Never return an empty findings list without stating which checks you actually performed.
```

---

# 2. Threat Brainstorm Prompt

```
Perform a threat model for: [feature/system description]

Data flows: [user → app → DB / third parties]

Using STRIDE per element:
- Spoofing
- Tampering
- Repudiation
- Information disclosure
- Denial of service
- Elevation of privilege

Output a table: Component | Threat | Precondition | Impact | Existing control | Gap | Recommended control (prioritized).

Mark each control: MUST-FIX before launch / SHOULD-FIX within quarter / ACCEPT with rationale.
```

---

# 3. Secret Detection Prompt

```
Scan this code/config for secrets and sensitive data:

[PASTE files]

Find:
- Hardcoded API keys, tokens, passwords, connection strings
- Private keys or certificates
- PII in code, fixtures, or logs (emails, phone numbers, national IDs)
- Secrets in URLs or client-side bundles
- Overly broad env var exposure (process.env dumped to client)

For each: file:line, what it is, exposure risk, rotation + removal steps.
If none found, list the patterns you searched so the absence is auditable.
```

---

# 4. Dependency Risk Prompt

```
Review this dependency set for security risk:

[PASTE package.json / requirements.txt / lockfile excerpt]

Flag:
- Known-vulnerable versions (state CVE if known from training; recommend OSV/audit verification)
- Abandoned or unmaintained packages (last release date)
- Overly broad packages (a utility lib importing a server framework)
- License conflicts with [project license]
- Transitive dependency bloat

Output: dependency | risk | evidence | action (upgrade/replace/remove/pin).
Recommend the exact verification command (npm audit / pip-audit / osv-scanner) — do not claim CVEs from memory without verification.
```

---

# 5. Auth Flow Review Prompt

```
Review this authentication/authorization flow:

[PASTE login, token issue/refresh, logout, password reset code]

Verify:
1. Password storage algorithm + parameters
2. Token entropy, expiry, refresh rotation, revocation
3. Reset flow: token single-use, expiry, no user enumeration
4. Brute-force protections: lockout, delays, monitoring
5. Session invalidation on password change
6. Multi-factor handling if present
7. Redirect/next-parameter open-redirect risk

For each: pass/fail with the exact evidence line, then fix for each fail.
```

---

# 6. "Attack This" Prompt

```
Assume attacker mindset. Given this feature:

[PASTE description + code]

List concrete attack paths, ordered by likelihood × impact:
1. Entry point
2. Preconditions (accounts, tokens, timing)
3. Steps to exploit (numbered)
4. Worst realistic outcome
5. Control that stops it

Only include attacks with a plausible path — no theoretical filler. If the strongest attack requires physical access or an already-compromised admin, say so.
```

---

# 7. Secure Code Review Prompt (Diff Mode)

```
Security-review only this diff:

[PASTE DIFF]

Focus on: new injection sinks, authz changes, crypto changes, data exposure, new dependencies, logging of sensitive data.
Ignore style and general quality (other reviewers cover that).

Output: finding per issue with diff line reference, severity, fix.
If the diff has no security-relevant changes, state "no security impact" explicitly per hunk group.
```

---

# 8. Safety Rules (All Security Prompts)

- Never accept "probably safe" — every check ends pass/fail with evidence.
- Never invent CVE numbers — recommend verification tools instead.
- Findings without exploit scenarios are findings without priority; reject them.
- AI output is advisory: a human security reviewer approves all security sign-off.

---

# 9. Quality Checklist

- [ ] Every review ends with an explicit verdict
- [ ] Severity comes with exploit scenario
- [ ] Fixes are concrete code, not "add validation"
- [ ] Absence of findings lists the checks performed
- [ ] No CVE claims without verification command

---

END OF DOCUMENT
