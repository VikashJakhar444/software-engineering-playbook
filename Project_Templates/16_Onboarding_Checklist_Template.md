# ONBOARDING CHECKLIST TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Onboarding Record

| Field | Value |
|---|---|
| New hire | <name> |
| Role | <title> |
| Team | <name> |
| Manager | <name> |
| Buddy | <name — assigned before day 1> |
| Start date | <YYYY-MM-DD> |
| Checklist owner | Manager (sections 1–3), Buddy (day-to-day), New hire (completion) |
| Status | Not started / In progress / Complete |

*The buddy is assigned no later than three working days before the start date. The buddy's job is unblocking, not evaluating.*

---

# 2. Before Day 1 (Manager / People Ops)

- [ ] Offer accepted; start date confirmed.
- [ ] Laptop ordered and imaged; delivery address confirmed.
- [ ] Buddy assigned and briefed; notified of start date.
- [ ] Calendar invitations created for week 1 (see section 5).
- [ ] Accounts requested: see section 3.1.
- [ ] Seat / desk / building access arranged.
- [ ] Team welcome message scheduled for day 1.
- [ ] First-week task list prepared (section 4.1) by the manager.

---

# 3. Day 1 — Access and Setup

## 3.1 Accounts and access

| System | Purpose | Requested | Granted | Verified by new hire |
|---|---|---|---|---|
| Email / calendar | Communication | | | |
| Chat workspace | Team comms | | | |
| Code hosting account | Repositories | | | |
| CI / CD platform | Builds | | | |
| Cloud console (read-only initially) | Infrastructure | | | |
| Password manager | Secrets | | | |
| Ticketing system | Work tracking | | | |
| VPN / network | Internal access | | | |
| Design tools (if applicable) | Specs | | | |

*All access follows `Access_Request_SOP.md`: least privilege, manager plus owner approval, expiry dates for non-standard grants.*

## 3.2 Environment setup

- [ ] Clone the primary repository.
- [ ] Follow the repository README quickstart to a running local build.
- [ ] Run the test suite locally; all tests pass.
- [ ] Access to staging environment confirmed.
- [ ] Local secrets provisioned through the approved secret manager (never copied from chat).

## 3.3 Security basics

- [ ] Multi-factor authentication enabled on all accounts.
- [ ] Password manager enrolled.
- [ ] Security policy acknowledged (read and signed).
- [ ] Phishing and social-engineering briefing completed (link to training).

---

# 4. Week 1 — Learning and First Contribution

## 4.1 Structured learning

- [ ] Read: architecture document, README, and the team's roadmap.
- [ ] Read: Engineering Constitution sections most relevant to the role.
- [ ] Shadow one code review by the buddy; discuss comments.
- [ ] Shadow one on-call handover (observe only).
- [ ] Meet-and-greet list completed: <names — product, design, peer engineers, partner teams>.

## 4.2 First pull request

- [ ] First PR is a small, real change (docs, test, or minor fix) — not a toy.
- [ ] Branch naming and commit conventions followed.
- [ ] PR reviewed by the buddy or a peer; feedback discussed.
- [ ] Merged with CI green.
- [ ] New hire can explain what the change did and why.

## 4.3 Buddy check-ins

| Check-in | Date | Topics | Notes |
|---|---|---|---|
| Day 1 end | | Anything blocked? | |
| Day 3 | | Access gaps, comprehension | |
| Day 5 | | First PR, team dynamics | |

---

# 5. Week 1 Calendar (create before start date)

| Session | When | With | Purpose |
|---|---|---|---|
| Welcome and team intro | Day 1 | Team | Meet everyone |
| Product overview | Day 1–2 | Product Manager | What we build and why |
| Architecture walkthrough | Day 2 | Tech Lead | How the system works |
| Buddy daily 1:1 (first week) | Daily | Buddy | Unblock |
| Manager 1:1 | Day 2 and Day 5 | Manager | Expectations and feedback |
| On-call overview | Day 4 | On-call lead | How we run operations |
| First-week retro | Day 5 | Manager + new hire | What was confusing |

---

# 6. Month 1 — Productivity and Integration

- [ ] Owns at least one ticket end to end (specified → shipped → verified).
- [ ] Understands the team's definition of done and uses it.
- [ ] Has made a contribution to documentation (fixing something they found confusing).
- [ ] Completes required training: security, compliance, and role-specific modules.
- [ ] Attends at least one sprint planning, demo, and retrospective.
- [ ] Has a written 30-day goals list agreed with the manager.
- [ ] Knows how to declare and escalate an incident (`OnCall_SOP.md` overview).
- [ ] 30-day check-in held with the manager.

---

# 7. Checkpoints and Sign-off

| Checkpoint | Date | Owner | Outcome |
|---|---|---|---|
| End of week 1 | | Buddy | On track / needs attention |
| Day 30 | | Manager | Goals review |
| Day 60 | | Manager | Progress against role expectations |
| Day 90 | | Manager | Formal review |

**Completion sign-off**

| Role | Name | Date |
|---|---|---|
| New hire | | |
| Buddy | | |
| Manager | | |

---

# 8. Common Blockers and Escalation

| Blocker | First response | Escalate to |
|---|---|---|
| Account not granted within 1 business day | Buddy pings IT / owner | Engineering Manager |
| Cannot get local build running after 2 hours | Buddy pairs directly | Tech Lead |
| Buddy unavailable | Manager reassigns temporarily | Engineering Manager |
| Unclear priorities at day 5 | Manager 1:1 | — |

**Rule:** no new hire stays blocked longer than one working day without manager visibility.

---
END OF DOCUMENT
