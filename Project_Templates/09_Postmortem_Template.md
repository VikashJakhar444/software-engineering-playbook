# INCIDENT POSTMORTEM TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Incident Summary

| Field | Value |
|---|---|
| Incident ID | INC-<YYYY-MM-DD>-<NN> |
| Title | <one line, what users experienced> |
| Severity | S1 / S2 / S3 |
| Status | Draft / Review complete / Actions in progress / Closed |
| Date and time started | <YYYY-MM-DD HH:MM TZ> |
| Date and time resolved | <YYYY-MM-DD HH:MM TZ> |
| Total duration | <h:mm> (including detection time) |
| Detected by | <alert / customer report / engineer observation> |
| Detected within | <minutes from first symptom to detection> |
| Incident Commander | <name> |
| Author of postmortem | <name> |
| Review meeting date | <YYYY-MM-DD> |

**Summary paragraph:** *In two or three sentences, describe what happened, the user impact, and how it was resolved. No jargon, no blame.*

---

# 2. Impact

## 2.1 User Impact

- Users affected: <count or "all users in region X">
- Symptoms experienced: <what users saw>
- Duration of degraded experience: <time>

## 2.2 Business Impact

| Metric | Normal | During incident | Estimated loss |
|---|---|---|---|
| <revenue / transactions> | <value> | <value> | <amount> |
| <support tickets> | <value> | <value> | <count> |
| <SLA / SLO breach> | | | |

## 2.3 Data Impact

- Data lost or corrupted: <none / description and volume>
- Data exposed: <none / description>
- Recovery performed: <description or "n/a">

---

# 3. Timeline

*All times in UTC with local timezone noted. One row per meaningful action or state change. Include detection, not only mitigation.*

| # | Time (UTC) | Actor | Event / action | Result |
|---|---|---|---|---|
| 1 | HH:MM | System | <first symptom / error threshold crossed> | Degradation begins |
| 2 | HH:MM | Alerting | <alert fired> | Page sent |
| 3 | HH:MM | <name/role> | Acknowledged page; began triage | |
| 4 | HH:MM | | <hypothesis tested> | <result> |
| 5 | HH:MM | | <mitigation applied> | <result> |
| 6 | HH:MM | | <verified recovery> | Metrics normal |
| 7 | HH:MM | | Declared resolved | |

**Detection gap:** <time from symptom to alert> — if longer than 5 minutes for S1/S2, record a detection action item.

---

# 4. Root Cause

*State the technical cause in one or more causal statements of the form: "X happened because Y, which was possible because Z." Stop at a cause that, if changed, would have prevented the incident.*

- Root cause: <statement>
- Trigger: <the event that started the chain>
- Underlying condition: <the state that allowed the trigger to matter>

> Avoid: "human error" as a root cause. Ask why the error was possible and why it was not caught.

---

# 5. Contributing Factors

*Factors that did not cause the incident directly but made it more likely, longer, or harder to handle.*

| # | Factor | Category | Effect |
|---|---|---|---|
| 1 | <e.g., missing staging parity> | Process / Tooling / Knowledge / Design | <made detection slower> |
| 2 | | | |
| 3 | | | |

---

# 6. What Went Well

- <specific action that worked, with who did it>
- <specific action>

---

# 7. What Went Poorly

- <specific gap, stated as a system problem not a person problem>
- <specific gap>
- <specific gap>

---

# 8. Detection Gaps

| Gap | Current state | Required state | Action item ID |
|---|---|---|---|
| <e.g., no alert on queue depth> | No alert | Alert at threshold N with runbook link | AI-003 |
| <e.g., dashboard lacked region breakdown> | Aggregate only | Per-region panels | AI-004 |

---

# 9. Action Items

*Every action item has a single owner and a due date. "Team" is not an owner. Items without owners at review time are escalated to the engineering manager.*

| ID | Action | Type (prevent / detect / mitigate / process) | Owner | Due date | Status |
|---|---|---|---|---|---|
| AI-001 | <concrete, testable action> | Prevent | <name> | <YYYY-MM-DD> | Open |
| AI-002 | | Detect | | | Open |
| AI-003 | | Mitigate | | | Open |
| AI-004 | | Process | | | Open |

**Closure rule:** an action item is closed only when its effect is verified (test passes, alert fires in a drill, runbook updated and linked) — not when the code is merged.

---

# 10. Lessons Learned

*Two or three statements general enough to apply beyond this incident.*

1. <lesson>
2. <lesson>

---

# 11. Review and Sign-off

| Role | Name | Decision | Date |
|---|---|---|---|
| Incident Commander | | Approve | |
| Engineering Manager | | Approve | |
| Affected system owner | | Approve | |

**Blameless statement:** this review focuses on system conditions and process gaps. Individual performance matters and is handled separately through normal management channels, never through this document.

---

# 12. Closure Checklist

- [ ] Timeline complete from symptom to verified recovery.
- [ ] Root cause identified at a level where a fix prevents recurrence.
- [ ] Every action item has an owner and a due date.
- [ ] Detection gaps captured as action items where detection was slow.
- [ ] Postmortem reviewed within 5 working days of resolution (S1/S2).
- [ ] Action items tracked to completion in the team backlog.

---
END OF DOCUMENT
