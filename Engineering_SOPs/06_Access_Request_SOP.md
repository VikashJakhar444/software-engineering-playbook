# ACCESS REQUEST SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Grant system access with least privilege, recorded approval, and automatic expiry — so access is auditable and revocation is routine, not emergency.

---

# Scope

All access to production systems, data stores, cloud consoles, admin tools, third-party SaaS with customer data, and CI/CD with deploy rights. Applies to employees, contractors, and service accounts.

---

# Roles

- **Requester** — describes need.
- **Resource owner** — approves for their resource (listed in the access catalog).
- **Manager** — approves headcount-linked roles (people management check, not technical).
- **Security** — approves privileged/production-data access; runs the quarterly review.
- **Provisioner** — executes grant (automated where possible; admin otherwise).

---

# Prerequisites

- [ ] Access catalog published: system → roles → owner → approval chain (reviewed quarterly)
- [ ] Identity provider + SSO in place (no shadow accounts)
- [ ] Ticketing with approval trail (chat approvals don't count — they vanish)
- [ ] Time-bound access mechanism supported (or ticket due-date as enforced backstop)

---

# Procedure

## Request

1. Requester files ticket: system, role (from catalog), business reason, duration (default: role's standard TTL), data sensitivity acknowledged.
2. Break-glass/standing-admin requests: require justification of why a scoped role won't work + security approval.

## Approve

| Access tier | Approvals required |
|---|---|
| Read-only, non-prod | Resource owner |
| Standard prod role | Resource owner + manager |
| Production data (PII/financial) | Resource owner + security |
| Admin / deploy / break-glass | Resource owner + security + engineering lead; max7 days |
| Third-party SaaS (customer data) | Resource owner + security (DPA coverage checked) |

Approval in the ticket by named individuals — no group "team approved" without a name.

## Provision

1. Grant the LEAST-privileged role that fits (catalog default; requester doesn't pick privilege level — owner maps need→role).
2. Set expiry: standard roles auto-expire per catalog (default30/90 days); temporary grants expire on requested date.
3. Confirm grant: notify requester with what was granted + expiry date + how to request extension.
4. Log in access register: who, what, when, approved-by, expires.

## Extend / Modify

Treat as a new request (fresh approval) — silent extension is how permanent access is born from "temporary" grants.

## Revoke (Triggers)

- Automatic: expiry date (automated, verified in audit log)
- Role change / offboarding: per offboarding checklist (same day as role change)
- Manager or security request: within4 business hours for standard, immediate for security-driven
- Trigger events: termination, contract end, project completion, suspicion of misuse

Revoke = remove from IdP group/role AND confirm dependent sessions/tokens invalidated (short-TTL tokens bounded by policy).

---

# Verification

- Provisioning automation confirms expiry set (grant without expiry = policy violation — alert).
- Quarterly access review: every owner attests user list for their resource; dormant (>60 days unused) access removed; evidence archived.
- Offboarding sample audit monthly: terminations → access gone within SLA.
- Random spot check quarterly:10 grants → match ticket approvals to actual state.

---

# Rollback / Escalation

- Access needed urgently (incident): break-glass flow — pre-approved emergency role, auto-expires ≤7 days, security notified at grant, reviewed next business day.
- Owner unreachable for approval >1 business day → resource owner's backup (listed in catalog); still stuck → security as approver of last resort with documented reason.
- Suspected excessive access discovered → security revokes first, reviews after (containment over ceremony).

---

# Related Documents

- Secret Management & Rotation SOP, Production access runbooks
- Offboarding checklist (Onboarding Checklist Template §16)
- Quarterly Access Review (Compliance SOP references)

---

END OF DOCUMENT
