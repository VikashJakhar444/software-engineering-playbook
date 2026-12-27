# ON-CALL SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Define how on-call shifts run — handover, acknowledgment, escalation, and decision authority — so incidents get fast, competent response at any hour.

---

# Scope

All production services with paging. Applies to primary and secondary on-call engineers.

---

# Roles

- **Primary on-call** — first responder for all pages in the assigned rotation.
- **Secondary on-call** — escalation target; paged when primary is unreachable or out of depth.
- **Service owner (day)** — business-hours owner for non-urgent follow-up.
- **Incident commander (IC)** — takes over coordination for Sev-1/Sev-2 (see Incident SOP).

---

# Prerequisites

- [ ] Rotation published ≥2 weeks ahead; swaps approved before take effect
- [ ] Pager tool tested (test page delivered to current on-call weekly)
- [ ] Access verified: dashboards, deploy tools, break-glass credentials (or documented path to them)
- [ ] Runbooks linked from every alert
- [ ] Phone with notifications not silently muting pages

---

# Procedure

## Shift Start (during rotation)

1. Skim status board and open incidents — know what's already burning.
2. Acknowledge any pages already assigned.
3. Verify alert routing reaches you (send test alert).

## On Receiving a Page

1. **Acknowledge within5 minutes** (Sev-1/Sev-2). If you can't respond: escalate immediately — never leave a page unacked hoping it resolves.
2. Open the linked runbook; follow it. Record actions in the incident channel/ticket as you go (timestamped).
3. Assess severity (see matrix in Incident SOP). If Sev-1: start the incident process — declare, don't wait to be sure.
4. Mitigate first, diagnose second — restore service, then root-cause. (Exception: data-corruption risks — pause before actions that could worsen data state; backup first if feasible.)

## Within the First10 Minutes

- Post in the incident channel: what, impact, current action, your name.
- For Sev-1: page the secondary + incident commander if not you.
- If a deploy correlates: prepare rollback (see Rollback SOP) — deploy-marker check is step one on every dashboard.

## Escalation Ladder

| Time / Condition | Action |
|---|---|
| No ack in5 min | Page secondary |
| Primary acked but stuck15 min on Sev-1 | Page secondary + service owner |
| Secondary unreachable5 min | Page engineering manager (via escalation contact tree) |
| External dependency outage | Follow Third-Party Outage SOP |
| Suspected security incident | Page security on-call immediately (parallel, not sequential) |

Escalation is never failure — unescalated stalled incidents are.

## Decision Authority (On-Call May Alone)

- Rollback of any deployment
- Feature flag / kill-switch toggles
- Scale up/down predefined capacity steps
- Read-only investigation, log/DB inspection
- Traffic shifting to healthy region (pre-defined playbooks)

Requires a second human (IC or owner): production data mutation beyond pre-approved scripts, anything irreversible, anything not in a runbook that affects user data.

## Shift End (Handover)

1. Write handover notes: open incidents, what's in progress, current hypotheses, next actions, any flaky alerts.
2. Pass any in-flight incident to the incoming primary LIVE (5-min call, not text-only).
3. Confirm incoming primary received and understood.
4. Close nothing you're unsure about — hand over explicitly, don't silently drop.

---

# Verification

- Test page ack time measured weekly (target:100% acked <5 min during business hours drills).
- Handover notes exist for every shift with an active incident.
- Monthly: review pages-per-shift (noise audit) and time-to-ack (SLO tracking).
- Quarterly: escalation tree contact accuracy check (numbers/availability re-verified).

---

# Rollback / Escalation

- Primary unreachable at shift boundary → do not start shift silently: escalate to manager immediately; rotation broken is a Sev-2 process incident.
- Repeated pages in a shift exceeding [threshold] → request secondary takeover for fresh eyes (fatigue management is a control, not a luxury).
- Runbook wrong or missing → fix the runbook THIS shift if possible, else file ticket tagged on-call-blocker with priority above feature work.

---

# Related Documents

- Incident Response SOP, Incident Communication SOP
- Monitoring Alert Response SOP, Rollback SOP, Hotfix SOP
- Escalation contact tree (in pager tool)

---

END OF DOCUMENT
