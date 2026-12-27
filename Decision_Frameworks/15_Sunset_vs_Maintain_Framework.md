# SUNSET VS MAINTAIN FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Decide whether to keep maintaining a system/product/dependency or retire it — with data, migration plans, and honest accounting of what "maintain forever" actually costs.

---

# 1. Why This Decision Gets Avoided

Sunset conversations lose to inertia: nobody owns the kill, the cost of keeping it is diffuse, and the emotional cost of killing something real. Meanwhile maintain-forever quietly taxes every team member.

This framework makes the decision scheduled, data-driven, and owned.

---

# 2. Inputs (Measured, Not Felt)

1. **Usage** — active users/accounts trend over6 months; MAU/WAU; feature-level usage if available.
2. **Revenue/attribution** — revenue or strategic value attributable directly (be honest about halo effects).
3. **Cost to maintain** — engineering hours/month (support, fixes, upgrades, security patches, on-call), infra cost, opportunity cost of the people doing it.
4. **Risk surface** — security exposure (old dependencies), compliance obligations, incident history.
5. **Strategic fit** — does it still serve the company direction? Would we start it today?
6. **Alternatives for users** — is there a migration path to another product (ours or industry-standard)?
7. **Contractual/legal** — commitments to customers (terms, SLAs), data retention obligations.

---

# 3. The Maintain Math

```
annual_maint_cost = eng_hours × rate + infra + support overhead
value_score = usage trend × revenue/strategic contribution
```

If maintain cost grows while value falls for2+ consecutive quarters → the decision is already made by default; this framework makes it explicit.

"Maintain" also has a quality bar: security-patched, dependency-current, incident-free. Unmaintained-but-alive is not an option — it's a slow-motion liability.

---

# 4. Decision Matrix

| Usage | Value | Cost/Risk | Decision |
|---|---|---|---|
| Growing | High | Any | Maintain + invest |
| Stable | High | Manageable | Maintain (standard care) |
| Stable | Low | High | Migrate users / consolidate, then sunset |
| Declining | Low | Any | Sunset with migration plan |
| Declining | High (strategic) | — | Investigate: why declining? Fix distribution or sunset honestly |
| Any | Any | Unfixable risk (unpatchable vuln, compliance breach) | Immediate wind-down path |

---

# 5. Sunset Procedure (When Chosen)

1. **Decision record** — ADR: data, options considered, chosen date, owner.
2. **Communicate early** — announce with timeline (default:90 days for external products; internal tools30 days after alternatives exist), in-product notices + direct channels.
3. **Migration path** — working export (data), documented alternative (function), assisted transition for critical users. Sunset without migration is abandonment.
4. **Freeze scope** — no new features; only security and data-integrity fixes during wind-down.
5. **Execute** — date arrives → read-only → data export window → decommission.
6. **Data disposition** — delete/transfer per policy; produce deletion evidence; update subprocessor/privacy docs.
7. **Decommission fully** — code archived (tagged), infra destroyed, domains/certs/scripts removed, cost confirmed gone.
8. **Retrospective** — what did we learn to avoid building the next zombie?

---

# 6. Communication Templates (External)

- Announcement: what's happening, last-use date, why (brief, honest), what users get (export/alternative), where to get help.
- Reminders: at60/30/7 days.
- Final notice:72h before shutdown with export deadline.
- Never: silent removal, vague "improvements" language, or moving the date backward repeatedly.

---

# 7. Maintain Path Requirements (When Keeping It)

Choosing maintain means committing to the bar:

- Named owner (not "the team").
- Dependency/security patch cadence (at least quarterly review; critical CVEs within policy SLA).
- Usage reviewed quarterly — with a re-run of this framework if trend worsens.
- Cost recorded so the maintain decision stays visible in planning.
- If the owner disappears, the framework re-triggers automatically at the next quarterly review.

---

# 8. Dependency/Component Sunset (Smaller Scale)

Same logic for libraries, services, features inside products:

- Feature flags with usage telemetry → kill flags with zero usage after N weeks.
- Dependencies: if unmaintained upstream and we depend on it → schedule replacement (this is Build-vs-Buy's cousin: replace or fork-with-owner).
- Internal libraries: deprecation notices → codemod → removal PRs within two cycles; "deprecated" that lives forever is a lie.

---

# 9. ADR Contents

- Inputs (Section2) with data date range
- Maintain math: annual cost vs value
- Matrix row + decision
- If sunset: timeline, migration path, comms plan, data disposition
- If maintain: owner, quality bar, review date
- What we'd do differently (learning)

---

# 10. Verification

- Sunset: zero active users at decommission (verified by telemetry); export used by affected users; deletion evidence produced; infra cost line hits zero within one billing cycle.
- Maintain: quality bar metrics green (patch latency, incidents, support load); quarterly review actually happened with fresh data.
- Organizational: at least one zombie was actually killed this year — a framework that never sunsets anything is being applied with fear, not rigor.

---

END OF DOCUMENT
