# SECURITY CHECKLIST TEMPLATE (DESIGN PHASE REVIEW)

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Review Record

| Field | Value |
|---|---|
| Feature / system | <name> |
| Version of checklist | 1.0 |
| Date of review | <YYYY-MM-DD> |
| Author | <engineer proposing the change> |
| Security champion / reviewer | <name> |
| Data classification touched | None / Internal / Confidential / PII / Regulated |
| Decision | Approved / Approved with conditions / Rejected / Needs re-review |
| Re-review required by | <date> |

*Complete this checklist during design, before implementation begins. A design-phase review costs hours; a post-incident review costs weeks.*

**Trigger:** any change touching authentication, authorization, personal data, payments, external input, or new third-party integrations.

---

# 2. Scope and Data Classification

| Question | Answer |
|---|---|
| What new data is collected or stored? | <list or "none"> |
| Does it include personal data (PII)? | Yes / No — <which fields> |
| Is it regulated data (PCI, HIPAA, GDPR, etc.)? | Yes / No — <regime> |
| Where is data resident? | <region / cloud / on-prem> |
| Retention period | <period, or "per existing policy"> |
| New external-facing surface? | Yes / No — <URL, port, or API> |

---

# 3. Authentication

- [ ] Identity source defined: <internal IdP / SSO / API keys / sessions>.
- [ ] Session or token lifetime specified: <duration>.
- [ ] Re-authentication required for sensitive actions: <which>.
- [ ] Multi-factor required for admin or privileged paths: <yes/no and where>.
- [ ] Credential storage uses a reviewed, standard library — no custom crypto.
- [ ] Password rules (if applicable) follow current guidance (length over composition; no forced periodic rotation without cause).
- [ ] Account lockout / brute-force protection defined: <mechanism and threshold>.
- [ ] Logout invalidates sessions server-side: <how verified>.

**Notes / gaps:**

---

# 4. Authorization

- [ ] Permission model defined: <RBAC / ACL / ABAC / ownership rules>.
- [ ] Every endpoint or action has an explicit permission check — default deny.
- [ ] Object-level checks enforce ownership (no IDOR): <how verified — e.g., tests for other-user access>.
- [ ] Privilege escalation paths reviewed: <admin actions, role changes>.
- [ ] Service-to-service calls authenticate and are authorized: <mechanism>.
- [ ] Deny paths tested, not only allow paths: <test cases referenced>.

**Notes / gaps:**

---

# 5. Input Handling and Injection

- [ ] All external input is validated (type, length, range, format) at the boundary.
- [ ] Output encoding applied for the target context (HTML, SQL, shell, URL).
- [ ] Parameterized queries or an ORM used for all database access — no string-built SQL.
- [ ] File uploads (if any): type validation, size limit, storage outside web root, random names, no executable content served.
- [ ] Deserialization of untrusted data avoided or strictly schema-validated.
- [ ] Server-side request forgery (SSRF) considered for any URL-fetching feature: <allowlist / network controls>.
- [ ] Rate limiting on expensive or abuse-prone endpoints: <which, what limits>.
- [ ] Error responses do not leak stack traces, internal paths, or query details.

**Notes / gaps:**

---

# 6. Data Protection

- [ ] Data encrypted in transit: <TLS version, minimum cipher policy>.
- [ ] Data encrypted at rest: <mechanism, key management>.
- [ ] Secrets never in code, logs, URLs, or client-side bundles: <verified how>.
- [ ] Logs redact sensitive fields: <which fields, redaction mechanism>.
- [ ] Backups include this data and are encrypted: <link to Backup SOP>.
- [ ] Data deletion / export path exists for user data: <link to User Data Request SOP>.
- [ ] PII access is audited: <audit log location and retention>.
- [ ] Non-production environments use masked or synthetic data only.

**Notes / gaps:**

---

# 7. Dependencies and Supply Chain

- [ ] New dependencies listed with purpose: <list>.
- [ ] Licenses approved: see License Compliance SOP.
- [ ] Dependency scan shows no high/critical vulnerabilities: <scan link>.
- [ ] Pinned versions and lockfile committed.
- [ ] Build provenance / integrity checks where supported (checksums, sigstore).
- [ ] Abandoned or low-population dependencies avoided: <justification if used>.

**Notes / gaps:**

---

# 8. Secrets Handling

- [ ] All new secrets stored in the approved secret manager — never in the repository.
- [ ] Secret rotation owner and schedule assigned: <who, interval>.
- [ ] Least-privilege scope for each new credential: <scope>.
- [ ] No secret appears in CI logs, error messages, or client payloads: <verified how>.
- [ ] Emergency rotation procedure identified: `Secret_Management_&_Rotation_SOP.md`.

**Notes / gaps:**

---

# 9. Logging, Monitoring, and Audit

- [ ] Security-relevant events logged: <login success/failure, permission denial, admin action, data export>.
- [ ] Logs include: timestamp, actor, action, target, request ID, result.
- [ ] Retention meets policy: <period>.
- [ ] Alerts defined for suspicious patterns: <which, thresholds>.
- [ ] Audit trail is tamper-resistant or append-only where required: <mechanism>.

**Notes / gaps:**

---

# 10. Abuse and Failure Cases

- [ ] Threat model reviewed (STRIDE or equivalent) for new surface: <link>.
- [ ] Business logic abuse considered: <e.g., negative quantities, coupon reuse, race conditions>.
- [ ] Concurrency and race conditions on money or inventory paths reviewed.
- [ ] Denial-of-service exposure assessed: <expensive endpoints, mitigations>.
- [ ] Third-party failure modes handled safely: <timeouts, circuit breakers, no silent data loss>.

**Notes / gaps:**

---

# 11. Penetration-Test Readiness

- [ ] Scope of new surface documented for the test team: <in scope / out>.
- [ ] Test accounts and fixtures available: <how provisioned>.
- [ ] Known accepted risks documented so testers do not re-report them: <list>.
- [ ] Findings channel and SLA agreed: <channel, response times>.

---

# 12. Findings and Disposition

| # | Finding | Severity (Critical / High / Medium / Low) | Required action | Owner | Due | Status |
|---|---|---|---|---|---|---|
| 1 | <finding> | | <fix, control, or accepted risk> | <name> | <date> | Open |
| 2 | | | | | | |

**Accepted risks:** each must name an approver (Engineering Manager or above) and a review date. No finding may be silently dropped.

---

# 13. Decision and Sign-off

| Role | Name | Decision | Date | Conditions |
|---|---|---|---|---|
| Author | | Attest complete | | |
| Security champion | | Approve / Reject | | |
| Engineering manager (if Critical/High findings) | | Approve / Reject | | |

**Approval conditions:** <list, e.g., "Findings 1–2 must be closed before production enablement">

---

# 14. Self-Check

- [ ] Data classification answered before any other section.
- [ ] Every unchecked box has an owner and a date, or an explicit "not applicable" reason.
- [ ] Findings table has no empty owners.
- [ ] Sign-off obtained before implementation starts (or conditions recorded).

---
END OF DOCUMENT
