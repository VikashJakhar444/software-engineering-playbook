# SPRINT PLANNING TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Sprint Details

| Field | Value |
|---|---|
| Sprint number | <e.g., Sprint 24> |
| Sprint goal (one sentence) | <see section 2> |
| Duration | <start date> to <end date> (<N> working days) |
| Team | <name> |
| Scrum Master / Facilitator | <name> |
| Planning date and time | <YYYY-MM-DD HH:MM> |
| Planning timebox | <2 / 4 hours> |

---

# 2. Sprint Goal

*One sentence describing the outcome the sprint delivers. It must be a goal, not a task list, and it must be achievable by the whole team. The goal is the tie-breaker when scope is debated mid-sprint.*

> Bad: "Work on payments and the dashboard and fix bugs."
> Good: "A first-time seller can complete onboarding and publish their first listing end to end."

**Sprint goal:** <one sentence>

**How we will know we achieved it:** <observable outcome, demo script, or metric>

---

# 3. Capacity

*Calculate available effort, not calendar days. Subtract meetings, holidays, support rotation, and planned leave.*

| Member | Role | Planned leave / support duty | Available days | Capacity (points or days) |
|---|---|---|---|---|
| <name> | Dev | <days> | | |
| <name> | Dev | | | |
| <name> | QA | | | |
| <name> | Designer | | | |
| **Total** | | | | **<N>** |

**Historical velocity:** last 3 sprints: <list> — average: <value>

**Planned commitment:** <value — typically ≤ 85% of capacity to absorb interrupts>

**Reserved for unplanned work:** <e.g., 20% of capacity>

---

# 4. Backlog Selection

*Select items in priority order until capacity is reached. Stop when capacity is full; do not "stretch".*

| Rank | Item ID | Title | Priority | Est. points | Owner | Selected? |
|---|---|---|---|---|---|---|
| 1 | <TICKET> | <title> | Must | | <name> | Yes |
| 2 | | | Must | | | Yes |
| 3 | | | Should | | | Yes |
| 4 | | | Should | | | Yes |
| 5 | | | Could | | | No — capacity full |

**Total selected:** <points> vs capacity <points>

**Explicitly deferred to next sprint:**

- <item> — reason: <capacity / dependency / priority>

---

# 5. Task Breakdown

*Break selected items into tasks small enough that no task exceeds one day. Every task has a single owner and an estimate.*

| Item ID | Task | Owner | Estimate (hours) | Depends on | Notes |
|---|---|---|---|---|---|
| TICKET-1 | <task> | <name> | | | |
| TICKET-1 | <task> | | | TICKET-1 task A | |
| TICKET-2 | <task> | | | | |
| TICKET-2 | <task> | | | | |

**Items needing spikes (unknowns):** <list, with timebox>

---

# 6. Risks and Dependencies

| # | Risk or dependency | Impact if it materializes | Mitigation | Owner |
|---|---|---|---|---|
| 1 | <e.g., waiting on API from team X> | Sprint goal at risk | Daily check-in; fallback to stub | <name> |
| 2 | <e.g., unknown legacy code area> | Estimate wrong | Timeboxed spike on day 1 | <name> |
| 3 | | | | |

---

# 7. Definition of Done Reminder

*A shared checklist. Items in this sprint are Done only when all applicable boxes pass.*

- [ ] Code complete and self-reviewed.
- [ ] Peer review approved; no unresolved comments.
- [ ] Unit and integration tests added and passing in CI.
- [ ] No new high or critical vulnerabilities in dependency scan.
- [ ] Documentation updated (README, API docs, runbook as applicable).
- [ ] Feature flagged or deployable independently.
- [ ] Product owner accepted the outcome.
- [ ] Demo-ready in staging.

**Sprint-specific Done additions:** <e.g., accessibility check, data migration verified>

---

# 8. Events Scheduled

| Event | Date / time | Owner |
|---|---|---|
| Daily standup | <time, daily> | Team |
| Mid-sprint check-in | <date> | Scrum Master |
| Backlog refinement | <date> | Product Owner |
| Demo | <date> | Team |
| Retrospective | <date> | Facilitator |

---

# 9. Planning Output Checklist

- [ ] Sprint goal written in one sentence.
- [ ] Capacity calculated after leave and support duties.
- [ ] Commitment ≤ 85% of capacity.
- [ ] Every selected item has an owner and an estimate.
- [ ] Every task ≤ one day of work.
- [ ] Risks have owners.
- [ ] Definition of Done reviewed with the team.
- [ ] All participants confirmed understanding of the goal.

---
END OF DOCUMENT
