# RETROSPECTIVE PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# Purpose

Run retrospectives that produce owned, dated, tracked actions — not venting sessions.

A retrospective without closed action items is a meeting tax. This playbook defines the cadence, data, format, and follow-through that make retrospectives compound into improvement.

---

# 1. When to Run

- Sprint retrospective: every sprint end (1–2 weeks).
- Project retrospective: at every milestone and at project close.
- Incident retrospective: within5 business days of any Sev-1/Sev-2 (separate postmortem, same discipline).
- Trigger retro: after any release with3+ hotfixes, a missed quarter goal, or a major customer escalation.

Duration:60 minutes max for sprints,90 minutes for projects.

---

# 2. Roles

- **Facilitator** — rotates each session; runs the agenda, enforces blameless rules.
- **Scribe** — captures actions verbatim.
- **Owner per action** — named in the meeting, never "the team".
- **Participants** — everyone who did the work; managers speak last.

---

# 3. Pre-Work (Facilitator, before the meeting)

Gather objective data — feelings without data produce anecdotes:

- Velocity / throughput trend (and whether the goal changed mid-sprint)
- Defect count and escape rate
- Build/CI failure rate and mean time to recovery
- Incident count and severity
- Review cycle times
- Carry-over items from last retro (FIRST agenda item)
- Customer-visible failures

Send the data pack24 hours before.

---

# 4. Agenda (60 min)

1. **Carry-over review** (10 min) — last retro's actions: done / not done / why. Not-done actions need a new owner or an explicit kill decision.
2. **Data walk-through** (5 min) — facilitator presents metrics, no interpretation yet.
3. **What went well** (10 min) — silent brainstorm, then cluster. Protect what works.
4. **What hurt** (15 min) — silent brainstorm, then cluster by theme. Impact ranked by group vote.
5. **Root cause on top1–2 themes** (10 min) — five-whys on the highest-impact pain. Stop at systems and process, not people.
6. **Actions** (10 min) — max3 actions. Each: what, owner, due date, expected measurable effect.

---

# 5. Action Rules

- Maximum3 actions per retro. More than3 means nothing ships.
- Every action has a single named owner and a date.
- Actions are tracked in the same board as product work — visible daily.
- Each action must have a verifiable completion signal ("CI failures <5%/week", not "improve CI").
- If an action keeps slipping twice, escalate or kill it — never let it rot silently.

---

# 6. Blameless Rules

- Discuss systems, incentives, and conditions — not individuals.
- Forbidden: "Who broke it?" → Ask: "What allowed this to reach production?"
- Every incident narrative includes what the person was trying to do and what information they had.
- Psychological safety test: would a junior raise the same issue without fear? If no, that is THE finding.

---

# 7. Anti-Patterns (Facilitator Blocks These)

- Manager speaks first → managers speak last.
- Same theme3 retros in a row with no owner → escalate to lead; it is a systemic issue.
- Actions assigned to "everyone" → reassign or drop.
- Retro becomes a status meeting → cut status to async, protect retro time.
- No data → delay retro one cycle rather than run on vibes.

---

# 8. Project Retrospective Additions (90 min)

- Pre-mortem comparison: what did we predict vs what happened?
- Scope vs delivered: what was cut and why (informational, not blame).
- Cross-functional view: product, design, engineering, QA each name one win and one friction.
- Release the team: explicitly close the project — archive docs, celebrate, hand over remaining work.

---

# 9. Verification

A retro succeeded when:

- All prior actions are closed or explicitly killed with reasons.
- Actions from this session exist on the board with owners and dates.
- At least one systemic root cause was identified (not a person).
- Participants rate it worth their time (anonymous one-line poll).

---

# 10. Escalation

If two consecutive retros produce no closed actions:

- Escalate to Engineering Manager.
- Treat the backlog of unclosed actions as the primary finding.
- Consider facilitator training or shorter action lists.

---

END OF DOCUMENT
