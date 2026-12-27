# MONITORING ALERT RESPONSE SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Respond to monitoring alerts consistently — ack, triage, classify, mitigate, resolve — so alerts produce action, not anxiety, and every alert teaches us something.

---

# Scope

All alerts from infrastructure, application, security, and business monitoring. Paging alerts follow on-call SOP timing; ticket-class alerts follow business hours.

---

# Roles

- **Responder** (usually on-call) — triages and acts.
- **Alert owner** — the team that defined the alert (fixes thresholds/noise).
- **Incident commander** — when alert escalates to declared incident.

---

# Prerequisites

- [ ] Every alert links to a runbook (alert without runbook = not shippable — CI check on alert config)
- [ ] Alerts classified: page (immediate) vs ticket (business hours) vs dashboard-only
- [ ] Alert owner recorded per alert (who tunes it)
- [ ] Runbooks kept current (post-incident updates mandatory)

---

# Procedure

## On Receipt

1. **Acknowledge** (paging alerts: within5 minutes per On-Call SOP).
2. Open the runbook — follow it; if runbook is wrong/missing, fix it after stabilization (tag on-call-blocker).
3. **Triage in order:**
   - Is it real? (verify signal — check the dashboard the alert names; flapping/false positives exist but assume real until checked)
   - What's the user impact? (symptom-first: error rate up? latency? or only infra signal?)
   - Scope: one host/service/tenant or fleet-wide?
   - Correlation: recent deploy? (deploy markers), dependency outage? config change? traffic spike?

## Classify

| Class | Definition | Response |
|---|---|---|
| Sev-1 | User-facing core flow down/widespread | Declare incident (Incident SOP); page secondary |
| Sev-2 | Degraded experience or non-core down | Incident process light; mitigation urgent |
| Sev-3 | No user impact yet; will become Sev-2 without action | Fix within business hours; monitor closely |
| Sev-4 | Informational / capacity notice | Ticket to owning team |

When torn between severities: start HIGHER; downgrade with evidence (never the other direction).

## Mitigate

1. Runbook mitigation first (it exists for this).
2. No runbook fit → apply general levers: rollback suspect deploy, scale, shed load, disable feature flag, failover (each per its SOP).
3. Record actions with timestamps in the incident channel (suture for the postmortem).
4. If mitigation works: DON'T close yet — verify stability (hold watch per below).

## Resolve

1. Confirm root signal returned to normal AND user-facing metrics healthy (the alert metric alone may lie — check the RED/business dashboard).
2. **Watch window:** stay on monitoring for [15–30 min for Sev-1/2] — alert re-fires = not resolved, reopen.
3. Resolve alert state; post summary in channel: what, impact, action taken, current state.

## After (Same Day for Sev-1/2)

1. Ensure incident/postmortem process engaged (root cause ≠ "resolved alert").
2. Alert-quality review: should this have paged differently? Threshold right? Runbook accurate? → file alert-tuning ticket to the alert owner.
3. If runbook was wrong/missing → fix within24h (on-call-blocker priority).

## Noise Management (Monthly, Alert Owner)

- Pages that required zero action → demote to ticket or fix threshold.
- Repeated same-cause pages → root fix (the alert is a symptom reporter of missing automation).
- Alert count per service trended — rising = system teaching us something; investigate before silencing.
- Silence policy: time-boxed with ticket link + owner; never indefinite blanket silences.

---

# Verification

- Time-to-ack tracked (paging alerts ≥95% within5 min).
- Every Sev-1/2 alert response has channel timeline evidence.
- Monthly noise review completed by each alert owner (attendance/results recorded).
- Runbook accuracy sampled quarterly: pick5 alerts, follow runbook cold — gaps fixed.

---

# Rollback / Escalation

- Alert about monitoring itself (can't see metrics) → treat as Sev-2 minimum (blind operation); use secondary monitoring paths.
- Same alert re-fires within watch window → reopen, escalate one level (fresh eyes), suspect incomplete mitigation.
- Runbook leads to wrong action → stop, correct manually, file runbook-defect same day; if runbook caused harm → incident on the runbook (process failure is incident-class).
- Alert fatigue signal (engineer ignores/delays ack twice in a shift) → hand off to secondary per On-Call SOP fatigue rule; review alert volume for that service.

---

# Related Documents

- On-Call SOP, Incident Response SOP, Incident Communication SOP
- Observability Patterns (alert design: symptom-first), Monitoring & Alerting Playbook
- Rollback SOP, Feature flag runbook

---

END OF DOCUMENT
