# INCIDENT COMMUNICATION SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Standardize who says what to whom during incidents — internally and externally — so stakeholders get timely, accurate, consistent updates without engineers improvising under pressure.

---

# Scope

All Sev-1 and Sev-2 incidents. Sev-3 internal note only. External communication for incidents affecting customers.

---

# Roles

- **Incident commander (IC)** — owns communication decisions; approves all external messages.
- **Communications lead** — writes and posts updates (may be IC for small incidents).
- **Scribe** — maintains the timeline (feeds communication).
- **Executive sponsor** — informed for Sev-1 (notification ≠ approval for standard updates; approval needed only for statements beyond factual status).

---

# Prerequisites

- [ ] Status page tool access held by ≥2 people
- [ ] Template library current (below)
- [ ] Distribution lists: internal Slack channel, customer email list, social accounts
- [ ] IC role assigned before first external post — never post externally without a named IC

---

# Procedure

## Cadence

| Severity | Internal channel | External/status page | Executives |
|---|---|---|---|
| Sev-1 | Every15 min | Every30 min (or on material change) | Notify within15 min |
| Sev-2 | Every30 min | Every2 h if customer-visible | Notify within1 h |
| Sev-3 | On resolution + notable updates | Only if customer-visible degradation | None |

Cadence is a minimum — post EARLY on material changes regardless of schedule. Silence past cadence is itself a failure signal; post "still investigating, next update in30 min" rather than going quiet.

## Message Content (Every Update)

1. **Status** — investigating / identified / monitoring / resolved
2. **Impact** — what users can and cannot do (specific features, not "some users")
3. **Workaround** — if any, actionable
4. **Action** — what we're doing (one line, no speculation about cause until confirmed)
5. **Next update time** — always

## Templates

**Initial (external):**
> [Status: Investigating] We're aware that [feature/region] is [degraded/unavailable] for some users, starting [time UTC]. We're investigating and will update by [time UTC]. Workaround: [none / steps].

**Update:**
> [Status: Identified/Identified/Monitoring] [Cause statement — only when verified]. Impact: [specific]. Workaround: [steps]. Fix in progress: [action]. Next update: [time].

**Resolution:**
> [Status: Resolved] [Feature] fully restored at [time UTC]. Root cause: [one verified sentence]. Duration: [X min]. Affected: [scope]. Post-incident review will follow.

**Internal (always include):** severity, IC name, hypothesis list, actions taken with timestamps, who's doing what.

## Rules

- Facts only — no speculation in external messages ("may be caused by" only if verified enough to state as investigation lead; never name a third party as cause without their confirmation or overwhelming evidence).
- Never blame individuals or vendors publicly before facts.
- Consistent terminology across status page, social, support — one source message, adapted not rewritten.
- Support gets a canned response BEFORE external post goes out (support floods are part of the incident).
- Social replies: acknowledge + link status page; no one-off improvisation.
- Timestamps in UTC; impact scope quantified when known ("approx X% of requests" or "users in region Y").

## Shutdown

- Final resolution message posted.
- Internal post-incident summary scheduled (per Incident SOP).
- Comms timeline exported to postmortem (what was said when — for learning, not blame).

---

# Verification

- Drill quarterly: seeded incident → initial external update within10 min of IC assignment.
- Template fill-in tested under5 min by two people.
- Post-incident: comms cadence met (evidence: status page history) — misses reviewed without blame, process fixed.

---

# Rollback / Escalation

- Wrong/factual error posted → correct immediately with explicit correction note (never silently edit — trust depends on visible corrections).
- Uncertainty about severity or customer impact → default to the HIGHER severity communication until proven down.
- Pressure to under-communicate ("keep quiet until sure") → IC escalates to exec sponsor; our default is transparency within factual limits.

---

# Related Documents

- Incident Response SOP, On-Call SOP
- Status page runbook, Support macro library
- Postmortem Template (Project Templates §09)

---

END OF DOCUMENT
