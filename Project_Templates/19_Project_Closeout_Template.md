# PROJECT CLOSEOUT TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Project Record

| Field | Value |
|---|---|
| Project name | <name> |
| Project ID | <ID> |
| Sponsor | <name> |
| Project manager | <name> |
| Tech lead | <name> |
| Start date | <YYYY-MM-DD> |
| End date | <YYYY-MM-DD> |
| Status | Closed / Cancelled / Merged into another initiative |
| Closeout author | <name> |
| Date of this document | <YYYY-MM-DD> |

**Closure type:** Completed as planned / Completed with deviations / Cancelled / Superseded.

*For cancelled projects, sections 2, 7, 8, and 10 are mandatory; sections 3–5 may be abbreviated but must state what was learned before cancellation.*

---

# 2. Outcomes vs. Goals

*Compare what was promised with what was delivered. Be honest about shortfalls — a closeout that claims 100% success every time teaches nothing.*

| Goal (from PRD) | Target | Actual | Met? | Notes |
|---|---|---|---|---|
| G1 <goal> | <metric target> | <measured value> | Yes / Partially / No | <why> |
| G2 | | | | |
| G3 | | | | |

**Non-goals respected?** Yes / No — <if no, what leaked in and why>

**Scope delivered:** <percentage or list of items shipped vs planned>

---

# 3. Final Metrics

| Metric | Baseline (before) | Target | Actual (after) | Measurement window |
|---|---|---|---|---|
| <primary product metric> | | | | |
| <technical metric, e.g., latency> | | | | |
| <business metric, e.g., revenue / cost> | | | | |
| <quality metric, e.g., escaped defects> | | | | |

**Evidence links:** <dashboards, reports, queries>

---

# 4. Financial and Effort Summary

| Item | Planned | Actual | Variance |
|---|---|---|---|
| Effort (person-days) | | | |
| External / vendor cost | | | |
| Infrastructure cost (one-time) | | | |
| Infrastructure cost (monthly run rate) | | | |

---

# 5. Lessons Learned

*Written before the team disperses. Each lesson names a practice to keep, stop, or start — not a general sentiment.*

## 5.1 Keep doing

- <practice> — because <evidence>

## 5.2 Stop doing

- <practice> — because <evidence>

## 5.3 Start doing

- <practice> — because <evidence>

**Process improvements for the next project:**

1. <improvement — feed back into templates, SOPs, or the playbook>
2. <improvement>

---

# 6. Technical State at Close

| Aspect | State |
|---|---|
| Code repositories | <active, archived, merged into> |
| Main branch protected? | Yes / No |
| CI green on final commit? | Yes / No — <link> |
| Test coverage at close | <value> |
| Open defects | <count, with severity breakdown> |
| Open pull requests | <count> |
| Feature flags still enabled | <list — must be removed or scheduled> |
| Documentation complete | Yes / No — <gaps> |
| Runbooks written and linked to alerts | Yes / No |
| Monitoring and alerts active | Yes / No — <list> |
| Security review completed | Yes / No — <link> |

---

# 7. Archive Checklist

- [ ] All source code pushed; no work in progress lost.
- [ ] Repositories marked with final status (active / archived) in the README.
- [ ] Design documents, PRDs, and specs moved to `docs/` and linked.
- [ ] ADRs marked Accepted / Superseded; no "Proposed" left behind.
- [ ] CI pipeline either retained for the archived repo or formally disabled.
- [ ] Development and staging environments destroyed or converted (recorded here):
  - <environment> — <action taken, date>
- [ ] Production environment ownership transferred (see section 8).
- [ ] Third-party services cancelled or downgraded (list with dates):
  - <service> — <cancellation ticket>
- [ ] Secrets rotated or revoked for project-only credentials.
- [ ] Access grants for departed members revoked per Access Request SOP.
- [ ] Artifacts (images, exports, reports) stored in the approved location with retention applied.
- [ ] Final release notes / changelog published.

---

# 8. Handover

| Item | Receiving owner / team | Date handed over | Accepted by | Notes |
|---|---|---|---|---|
| Production service operations | | | | |
| On-call rotation membership | | | | |
| Monitoring and alert ownership | | | | |
| Runbooks and dashboards | | | | |
| Backups and restore procedures | | | | |
| Vendor contracts and contacts | | | | |
| Outstanding defects / backlog | | | | |
| Budget commitments (if any) | | | | |

**Handover acceptance:** the receiving owner confirms they can operate the service by completing a restore drill or a documented walkthrough before final sign-off.

---

# 9. Celebration and Recognition

- [ ] Demo / showcase held: <date, audience>
- [ ] Team acknowledgment sent: <channel, date>
- [ ] Individual contributions recognized: <names and contributions, shared publicly with consent>
- [ ] Thank-you sent to partner teams: <teams>

*Skipping this section is a process failure. Projects that end silently teach teams that finishing well does not matter.*

---

# 10. Sign-off

| Role | Name | Decision | Date |
|---|---|---|---|
| Project manager | | Approve closure | |
| Tech lead | | Approve closure | |
| Product sponsor | | Approve closure | |
| Receiving owner (section 8) | | Accept handover | |

**Open items after closure:** <list with owners and dates — closure with open items requires sponsor approval>

---
END OF DOCUMENT
