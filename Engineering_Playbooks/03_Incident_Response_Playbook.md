# INCIDENT RESPONSE PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

Production service degradation, outage, data loss, security breach, or a monitoring alert classified as page-worthy. A single user complaint does not trigger this playbook unless it indicates systemic failure.

---

# 2. Severity Levels

| Level | Definition | Examples | Response |
|---|---|---|---|
| SEV1 | Critical: full outage of a core path, data loss, active security breach | Auth down, payments failing globally, PII exposed | Page immediately, 24/7, all hands as needed |
| SEV2 | Major: core path degraded for a meaningful subset, no safe workaround | Elevated 5xx on one region, checkout slow for 20% of users | Page on-call, business hours response, mitigation target 1 hour |
| SEV3 | Minor: non-core path broken, workaround exists | Admin export failing, non-critical integration down | Ticket with next-business-day response; no page unless it worsens |
| SEV4 | Observation: anomaly with no user impact yet | Single-node disk warning, rising latency below threshold | Track in alert; page only on escalation |

**Downgrade rule:** Anyone may propose a downgrade. Only the Incident Commander (or Engineering Lead if no IC assigned) approves it, and only with a stated reason in the channel.

---

# 3. Roles

- **Incident Commander (IC)** — single point of coordination. Owns timeline, severity, communication, and the declaration of resolution. Does not debug.
- **Technical Lead (TL)** — owns the technical investigation and mitigation choice. May be multiple; one is accountable.
- **Communications Lead (CL)** — owns status page, internal exec updates, and customer messaging. Separate from IC when SEV1 lasts > 30 minutes.
- **Scribe** — records timeline, actions, and decisions in the incident channel.
- **On-call Engineer** — first responder from the paging rotation; may become IC if the incident is simple or until an IC is assigned.

In small teams one person may hold IC + Scribe; never IC + TL for a SEV1 longer than 30 minutes.

---

# 4. Timeline Phases

## 4.1 Detection (target: < 5 minutes from onset)

- Alert fires (Playbook 17) or human reports.
- On-call acknowledges the page within 5 minutes.
- On-call opens an incident channel `#inc-YYYYMMDD-short-name`, posts the alert link, and states a working hypothesis and a severity estimate.
- If the alert is a false positive, acknowledge and close with `false-positive` tag within 15 minutes. Repeated false positives on the same alert trigger alert tuning (Playbook 17, Section 7).

## 4.2 Triage (target: < 15 minutes from detection)

1. Confirm blast radius: which users, which regions, which endpoints. Query, do not guess.
2. Declare severity per Section 2 and state it in the channel: `SEV2 declared: checkout 5xx at 12% in eu-west-1.`
3. Assign IC, TL, Scribe. For SEV1, page the secondary on-call and notify the Engineering Lead within 15 minutes.
4. Establish a single incident channel. All discussion moves there. Status page updated for SEV1 and SEV2 with customer-facing wording.
5. Set the next update time (SEV1: every 30 minutes; SEV2: every 60 minutes).

## 4.3 Mitigation (target: SEV1 < 30 min, SEV2 < 60 min)

Mitigation means user impact is gone or acceptably reduced. Preferred order:

1. **Rollback** the most recent change if timeline correlation is strong (Playbook 16).
2. **Feature flag off** if the change is flaggable.
3. **Failover / scale** if the cause is capacity or infrastructure.
4. **Shed load / queue** if the cause is resource exhaustion.
5. **Partial fix** (guard, retry, circuit breaker) if the above do not apply.

Record every action with timestamp and actor in the incident channel. Announce mitigation with evidence (metric recovering, error rate dropping), not with intent ("deploying a fix now" is not mitigation).

## 4.4 Resolution

1. Confirm the golden signals for the affected service are at baseline for 15 continuous minutes.
2. Confirm no data inconsistency from the incident (run the reconciliation queries if data was touched).
3. IC declares `RESOLVED` with timestamp and a one-line cause summary.
4. Status page updated to resolved. Customer communications closed out.
5. Post-incident work begins (Section 5). The incident channel remains open for 24 hours for stragglers.

## 4.5 Postmortem

- SEV1: draft within 3 business days, review meeting within 5 business days, final published within 10 business days.
- SEV2: written summary within 5 business days.
- SEV3/SEV4: no postmortem required; summary appended to the alert or ticket.

**Postmortem rules:**
- Blameless. Name systems and decisions, not people's failures. "Retry storm after deploy" not "X forgot to set backoff."
- Required sections: timeline, impact (users, revenue, duration), root cause(s), contributing factors, what went well, what went poorly, action items with owners and dates.
- Every action item enters the tracking system with an owner and a due date before the review meeting ends. Unowned action items are not action items.

---

# 5. Communication Templates

## 5.1 Internal page (pager)

```
[SEV?][Service] <one-line impact>
Started: <time>
Channel: #inc-YYYYMMDD-<name>
Trigger: <alert name or report link>
IC: <name or "unassigned">
```

## 5.2 Status page (customer)

**Degraded:**
```
We are investigating issues with <service/feature>. Some users may experience <symptom>.
Next update in <30/60> minutes.
```

**Identified:**
```
We have identified the cause of <symptom> and are applying a fix.
Next update in <30/60> minutes.
```

**Resolved:**
```
<Feature/service> was unavailable/degraded from <start> to <end> <timezone>.
Cause: <one plain-language sentence>.
Affected: <scope>.
We are taking steps to prevent recurrence; see <link to postmortem if public>.
```

## 5.3 Executive update (SEV1, every 30 minutes)

```
SEV1 <service> — <status: investigating/mitigating/resolved>
Impact: <users affected, revenue if known>
ETA to mitigation: <time or "unknown, next update in 30 min">
Ask: <none / specific decision needed>
```

---

# 6. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| SEV1 not mitigated in 60 minutes | VP Engineering / on-call director | Immediate |
| SEV1 involves data loss or security | Security lead + legal, per security incident addendum | Immediate |
| External dependency (cloud, vendor) is root cause | Vendor support with account tier escalation path | Within 15 minutes of identification |
| IC unavailable for > 10 minutes during SEV1 | Secondary IC from the IC rotation | Immediate |
| Incident spans > 3 teams | Engineering Lead as program-level coordinator | Within 30 minutes |

---

# 7. On-Call Expectations

- Shift duration: 1 week, handoff Friday 12:00 local with a 30-minute overlap.
- Handoff checklist: open incidents, flaky alerts, pending postmortem actions, upcoming deploys.
- On-call carries a laptop and reliable network during the shift. Maximum one concurrent non-SEV personal interruption.
- Compensation or time-off-in-lieu per the on-call policy; the policy is referenced, not restated, here.
- Two consecutive SEV1s resolved by the same on-call trigger a staffing review by the Engineering Lead.

---

# 8. Verification

- Incident channel contains: severity declaration, IC assignment, mitigation evidence, RESOLVED declaration.
- Status page has a matching resolved entry for SEV1/SEV2.
- Postmortem published (SEV1/SEV2) with all action items owned and dated.
- SLA metrics (time to acknowledge, time to mitigate, time to resolve) recorded for the monthly reliability report.

---
END OF DOCUMENT
