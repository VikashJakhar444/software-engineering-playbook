# DEVELOPER ONBOARDING PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A new engineer accepts an offer or joins an internal team. The hiring manager notifies the onboarding buddy at least 5 business days before day 1 so access requests can start.

---

# 2. Roles

- **Onboarding Engineer (hiree)** — executes the steps, flags blockers daily.
- **Onboarding Buddy** — a peer engineer; first point of contact; owns day-1/week-1 check-ins. Not the hiree's manager.
- **Hiring Manager** — owns access approvals, 30/60/90 checkpoints, and removes organizational blockers.
- **IT / Admin** — executes account and hardware provisioning.

---

# 3. Pre-Day-1 (T−5 to T−1)

| Task | Owner | Complete by |
|---|---|---|
| Laptop ordered and shipped to the hiree | IT | T−5 |
| Accounts requested: email, chat, code host, CI, cloud (read-only), issue tracker, password manager | Hiring Manager | T−5 |
| Repo access granted per least privilege (read on day 1, write after first merged PR) | Hiring Manager | T−1 |
| Calendar invites: buddy intro, team standups, first-week 1:1s | Hiring Manager | T−1 |
| Onboarding doc branch prepared (this playbook's checklist instance) | Buddy | T−1 |
| First task ticket drafted (Section 6) | Buddy + Tech Lead | T−1 |

**Access principle:** least privilege on day 1. Write, deploy, production, and customer-data access are earned through the progression in Section 6, not granted by default.

---

# 4. Day 1

1. **Setup (morning):** laptop decrypt, SSO, password manager, 2FA, email/chat. Verify code host login and ability to clone one repo.
2. **Buddy intro (30 min):** who's who, how work flows, where the docs live, how to ask questions (and that asking early is expected).
3. **Codebase tour (60–90 min, live with buddy):** not a lecture — open the repo, run the tests, follow one request end-to-end (entry point → handler → service → storage → response). The hiree runs the commands; the buddy narrates.
4. **Environment up:** the hiree gets one service running locally with tests green. Buddy does not type on the hiree's machine.
5. **Read (async, 2 hours):** architecture overview, this playbook folder, the team's service README, the current sprint board, the last two postmortems (Playbook 18), the last two release notes.
6. **EOD check-in (15 min):** what worked, what's blocked, what's confusing. Blockers go to the Hiring Manager same day.

**Day 1 exit:** environment running tests green locally; hiree can explain the main request path for one service in their own words.

---

# 5. Week 1

1. **Ship a trivial change by day 2–3:** typo fix, log line, doc update. Full PR flow (Playbook 04) with buddy as reviewer. Goal is to learn the pipeline, not the codebase.
2. **Pairing sessions (2–3 total this week):** buddy or teammates on a real task. Hiree drives the keyboard for at least half.
3. **Meet the interfaces:** 30-minute 1:1 with each of: product counterpart, adjacent team lead, on-call rotation owner (explains paging).
4. **Runbook read:** the hiree reads the incident and release playbooks (03, 07) and walks through one past incident timeline without executing anything.
5. **First real task started** (Section 6, Level 2 or 3 as appropriate).
6. **Friday check-in:** buddy + hiree review the checklist; items not started are either scheduled or explicitly descoped.

---

# 6. First-Task Progression

Tasks are staged. The hiree does not skip stages; the buddy approves moving up.

| Level | Task type | Support | Exit evidence |
|---|---|---|---|
| 1 | Docs/typo/config nits | Buddy reviews | PR merged through normal CI |
| 2 | Small isolated feature or fix with a clear spec | Buddy reviews; design questions to Tech Lead | PR merged; regression test included |
| 3 | Feature touching 2+ modules | Buddy + one other reviewer; design note drafted by hiree | Design note reviewed; PRs merged in ≤ 3 pieces |
| 4 | End-to-end feature owning design through release | Normal review path; buddy shadows | Feature shipped per Playbook 01 with post-release note |

**Anti-pattern:** giving the new hire a "prove yourself" mega-task in week 1, or giving them only typos for a month. The progression exists to calibrate support, not to gatekeep.

---

# 7. Access Earning (Weeks 1–4)

| Access | Granted when | Approver |
|---|---|---|
| Repo write | First PR merged | Buddy |
| CI trigger / pipeline write | Level 2 task merged | Tech Lead |
| Staging deploy | Week 2 complete, runbook read | Tech Lead |
| Production read (logs, metrics, dashboards) | Week 2 complete | Hiring Manager |
| Production deploy | Shadowed 2 deploys + release playbook read | Hiring Manager |
| On-call (secondary) | Day 45 checkpoint passed + runbook drill | Hiring Manager + current on-call lead |
| On-call (primary) | Day 90 checkpoint passed | Hiring Manager |

All grants recorded in the access system with date and approver. Access reviews at day 90 remove anything unused.

---

# 8. 30/60/90 Checkpoints

Run by the Hiring Manager with the hiree; buddy contributes written input. Structured conversation, not a performance verdict — but a genuine gate for on-call readiness.

**Day 30:**
- [ ] Environment, access, and Level 2 tasks complete without buddy typing for them.
- [ ] Can explain the service they work on: purpose, main flows, dependencies, top failure modes.
- [ ] Has read incident, release, and code review playbooks and can summarize each in 5 bullets.
- [ ] Feedback exchanged both directions; blockers listed with owners.

**Day 60:**
- [ ] Level 3 task shipped (or Level 2 with larger scope justified in writing).
- [ ] Has participated in one incident (as observer or scribe) or one release (as observer).
- [ ] Has given a code review on someone else's PR that found at least one real issue (buddy confirms quality, not count).
- [ ] Knows how to escalate and has done so at least once.

**Day 90:**
- [ ] Level 4 task shipped or in flight with a reviewed design.
- [ ] Eligible for primary on-call per Section 7.
- [ ] Has led one ceremony (standup, retro, demo) or one incident role.
- [ ] Written self-assessment: what they understand well, what is still opaque, what they want next.
- [ ] Hiring Manager decision: on-call ready (yes/no with conditions), role scope confirmed, next-quarter goals set.

---

# 9. Anti-Patterns

- Buddy is unavailable for the first week (reassign before day 1).
- Access granted wholesale "to save time."
- Hiree left to read docs with no human contact for 3 days.
- Checkpoints skipped or converted into a rubber stamp.
- Giving production access to "just run this one query" outside the schedule.

---

# 10. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Environment not running by end of day 1 | Hiring Manager | EOD day 1 |
| Buddy unavailable > 2 days | Hiring Manager reassigns | Same day |
| Access request blocked > 1 business day | Hiring Manager | Day 2 |
| Hiree reports a blocker twice with no resolution | Hiring Manager + Engineering Lead | After 2nd report |

---

# 11. Verification

- Onboarding checklist instance completed with dates for each section.
- 30/60/90 checkpoint notes saved in the hiree's file.
- Access grants recorded with approver and date.
- Day-90 note states on-call readiness explicitly.

---
END OF DOCUMENT
