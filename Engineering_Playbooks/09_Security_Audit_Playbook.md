# SECURITY AUDIT PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

Scheduled audit (default: quarterly for systems handling payments or personal data; semi-annually otherwise), pre-compliance gate (SOC 2, ISO, PCI), or a material change (new auth model, new data category, new external integration).

---

# 2. Roles

- **Audit Lead** — runs the audit, owns the findings report.
- **System Owner** — owns remediation of findings in their system.
- **Security Champion** — per-team advisor; reviews designs before audit; not a gatekeeper.
- **Independent Reviewer** — engineer outside the audited teams who validates findings before they are published.

---

# 3. Scope

Written before the audit starts. Contains:

- In-scope systems, repositories, and data stores (explicit list).
- In-scope attack surfaces: external APIs, admin panels, auth flows, file uploads, webhooks, third-party integrations.
- Out-of-scope items with a one-line reason each.
- Data classifications in scope (PII, payment data, credentials, health data).

Scope changes during the audit require Audit Lead approval and a note in the report.

---

# 4. Threat Modeling (Design Review)

For each in-scope system with changed attack surface since last audit:

1. **Diagram the flow.** Trust boundaries, entry points, data stores, trust decisions.
2. **Enumerate threats** using STRIDE per component:
   - Spoofing — can identity be forged?
   - Tampering — can data in transit or at rest be altered without detection?
   - Repudiation — can an action be denied after the fact?
   - Information disclosure — can data leak via API, log, error message, or side channel?
   - Denial of service — what is the cheapest way to exhaust this service?
   - Elevation of privilege — can a low-privilege actor reach high-privilege functions?
3. **Rate each threat:** likelihood (1–5) × impact (1–5). Score ≥ 12 requires a mitigation plan in this audit cycle.
4. **Record mitigations** already present. An unmitigated threat with score ≥ 12 is a finding.

Timebox: 2 hours per system for an experienced reviewer. Longer means the diagram is too detailed or the system is too complex (consider splitting).

---

# 5. Dependency Audit

Run on every in-scope repo, and in CI continuously:

1. **SCA scan** (e.g., `npm audit`, `pip-audit`, `trivy`, `snyk`) for known CVEs.
2. **Policy thresholds:**
   - Critical CVE with a known exploit or network-reachable path: fix or mitigate within 7 days.
   - High: 30 days.
   - Medium: 90 days.
   - Low: next scheduled upgrade.
3. **License scan:** no copyleft-incompatible licenses in distributed artifacts (GPL/AGPL in proprietary distribution requires legal sign-off).
4. **Typosquat / confusion check:** package names verified against a pinned allowlist for critical path dependencies; version pinning with lockfiles mandatory.
5. **Abandoned dependency check:** no direct dependency unmaintained for > 18 months without an owner-logged replacement plan.

Findings enter the remediation tracker (Section 9) with the CVE ID, affected path, and fix version.

---

# 6. Secret Scan

1. Run a history-wide secret scan (e.g., gitleaks, trufflehog) across all in-scope repos, including deleted branches.
2. Verify no secrets in: source, test fixtures, CI logs, error messages, client bundles, Docker layers, IaC state files.
3. **On finding a live secret:**
   1. Rotate the credential immediately — rotation precedes everything else.
   2. Assess exposure: when it was committed, who had repo access, whether it was ever deployed in a public artifact.
   3. Purge from history in a follow-up (coordinate; do not rewrite main history casually).
   4. File a finding with severity per Section 8.
4. **Prevention gate:** pre-commit hook + CI secret scan on every PR. A PR containing a secret-shaped string fails CI.

---

# 7. Penetration Testing Basics

Not a substitute for a professional pentest where compliance requires one. This is the internal baseline:

1. **Scope and rules of engagement** in writing: targets, time window, allowed techniques (no DoS of production without approval; no social engineering without prior sign-off).
2. **Checklist execution:**
   - Authentication: brute-force resistance, password policy, MFA enforcement, session fixation/timeout, token entropy.
   - Authorization: horizontal access control (user A accessing user B's object IDs), vertical privilege escalation, missing checks on rarely used endpoints.
   - Injection: SQL/NoSQL/OS/command/LDAP/HTML with standard and obfuscated payloads.
   - File handling: upload type/size validation, path traversal, stored files served with correct headers.
   - API: mass assignment, excessive data exposure, verbose errors, IDOR, rate-limit behavior.
   - Transport: TLS configuration, HSTS, mixed content, cookie flags (`Secure`, `HttpOnly`, `SameSite`).
   - Config: default credentials, debug endpoints in production, directory listing, exposed actuator/metrics endpoints.
3. **Record every attempt and result**, including negatives. A passing checklist with no evidence is not a pass.
4. **Independent Reviewer** confirms findings are reproducible before the report.

---

# 8. Findings Severity

| Severity | Definition | Remediation SLA |
|---|---|---|
| Critical | Exploitable now for full compromise, data exfiltration, or auth bypass | 72 hours; mitigation same day |
| High | Exploitable with modest effort or preconditions; significant data exposure | 14 days |
| Medium | Requires unusual conditions or yields limited data | 45 days |
| Low | Defense-in-depth gap, no direct exploit path | Next audit or scheduled upgrade |

Severity may be downgraded only with a written compensating control. Severity may be raised by the System Owner or Security Champion at any time with new evidence.

---

# 9. Remediation Tracking

1. All findings enter one tracker with: ID, system, description, severity, SLA due date, owner, status.
2. Weekly review of open Critical/High items by Audit Lead with owners.
3. **Waiver:** a finding may be accepted as risk only with: written justification, compensating control, accepting authority (Engineering Lead for Medium; Engineering Lead + security lead for High; no waiver for Critical), and an expiry date ≤ 6 months.
4. **Closure:** finding closes with a link to the fix PR and a re-test note (Independent Reviewer or scanner) confirming remediation. Scanner-only closure is acceptable for dependency findings; manual findings need manual re-test.
5. Report published within 10 business days of audit completion with: scope, method, findings table, trends vs previous audit, and waived items.

---

# 10. Continuous Gates (Between Audits)

- [ ] CI: SCA, secret scan, SAST on every PR.
- [ ] Pre-commit: secret scan.
- [ ] Monthly: dependency policy report.
- [ ] Quarterly: threat model review for changed systems.
- [ ] On every new external integration: security review added to the integration's checklist before first production data flows.

---

# 11. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Actively exploited vulnerability in production | Incident path (Playbook 03) + Security lead | Immediate |
| Critical finding cannot meet 72-hour SLA | Engineering Lead + security lead for waiver decision | Within 24 hours of discovery |
| Scope disagreement | Audit Lead decides; Engineering Lead arbitrates | 1 business day |
| Audit cannot complete due to access | Engineering Lead | 1 business day |

---

# 12. Verification

- Findings report published with scope, method, evidence, and owners.
- Tracker shows all Critical/High items with owner and due date.
- CI gates active on all in-scope repos.
- Previous audit's findings confirmed closed or waived with expiry.

---
END OF DOCUMENT
