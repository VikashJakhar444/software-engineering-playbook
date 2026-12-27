# KNOWLEDGE BASE MAINTENANCE SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Keep the engineering knowledge base accurate, findable, and trusted — with ownership, review cadence, and stale-content detection — so docs are an asset instead of a liability that misleads.

---

# Scope

All engineering documentation: playbooks, SOPs, ADRs, runbooks, wikis, READMEs, architecture docs. Code comments excluded (they live and die with the code).

---

# Roles

- **Content owner** — every doc/page has a named owner (not "the team"); owners maintain accuracy.
- **Knowledge curator** — runs cadence, stale reports, onboarding path (usually tech lead or rotating).
- **Contributors** — update docs as part of the change that invalidates them (definition of done).
- **Readers** — report stale/wrong docs via one-click feedback (a doc that misleads must be trivially reportable).

---

# Prerequisites

- [ ] Doc site/repo searchable with owners metadata (front-matter: owner, last-reviewed, status)
- [ ] Contribution path obvious (how to fix a typo in <2 minutes — findable from any page)
- [ ] Stale-detection: CI checks for docs older than review cadence + broken links
- [ ] Doc templates exist (this SOP's style: purpose, scope, procedure — template library in Project Templates)

---

# Procedure

## Single Source of Truth

- One canonical location per topic; others link (duplicate copies drift — the #1 knowledge-base failure).
- Canonical URL stable (renames update inbound links — redirect/alias, never silent break).
- Ephemeral sources (chat decisions, meeting notes) promoted to docs within days if they carry decisions — chat is not memory.

## Write Standards (All Docs)

1. Front-matter: title, owner, status (draft/active/deprecated), last-reviewed date, audience.
2. Structure: purpose first, then how-to (scannable), then why/details — readers arrive mid-problem.
3. Dated context for decisions ("as of Q3-2026 we use X because…") — future readers need the clock.
4. No aspirational docs: if it describes how we WISH it worked, mark it "goal" or delete it — aspirational docs erode trust in ALL docs.
5. Examples over adjectives (bad: "we do reviews carefully"; good: checklist with real examples).

## Change-Driven Updates (Definition of Done)

- PR that changes behavior touches affected docs IN THE SAME PR (or files a follow-up issue within1 day, linked — same-PR is the goal; the issue is the safety net).
- Incident/postmortem actions that change process update the relevant SOP/runbook before the action item closes.
- New ADR supersedes old → previous ADR marked superseded WITH link (never deleted — decision archaeology matters).

## Review Cadence

| Doc class | Cadence | Reviewer |
|---|---|---|
| SOPs, runbooks | Quarterly | Owner: verify still true, still followed |
| ADRs | On supersession only | Author/owner marks status |
| Architecture/overview | Bi-annual | Tech lead + current maintainers |
| READMEs | Bi-annual + on change | Repo owner |
| Playbooks (long-form) | Annual | Content owner with team feedback input |

Review = actually re-validate steps against reality (spot-check procedure), not bump the date. Unvalidated date-bumps are fraud — next reader pays for it.

## Stale Detection (Automated)

- CI report: docs past review date, broken internal links, orphan pages (nothing links to them), pages linking OUT to dead URLs.
- Curator triages monthly: fix, reassign, or mark deprecated — every stale item gets an outcome, not silence.
- "Deprecated" needs: replacement link or explicit "this concept was dropped" — deprecated-without-successor is a gap.

## Deprecation & Cleanup

1. Superseded docs → status: deprecated + banner link to replacement (kept ≥1 year for link stability, then archived).
2. Archived (not deleted) to an archive section — deletion loses decision history.
3. Quarterly: merge/dedupe overlapping pages flagged by search analytics (same query landing on3 pages = consolidation candidate).

## Onboarding Loop

- Every new engineer's first-week feedback on docs is collected (confusion points = fix list — new eyes see staleness veterans gloss over).
- Onboarding doc path maintained by curator: "start here" links stay valid (bi-annual check).

---

# Verification

- Broken-link check green in CI; stale-report triaged monthly (outcome recorded per item).
- Change-driven updates: sample10 behavior-changing PRs → docs touched same PR or linked issue (target >80%).
- Search success: common queries ("how to deploy", "on-call") land on ONE canonical page (check top-10 queries monthly).
- New-hire week-1 doc feedback acted on within their first2 weeks (closed loop — they see their confusion fixed).
- Zero "aspirational" docs in active status (quarterly sweep).

---

# Rollback / Escalation

- Runbook/SOP wrong during an incident → fix immediately after stabilization (incident overrides cadence; accuracy during fire matters most).
- Owner left/moved → curator reassigns within1 week of role change (ownerless doc = future stale doc).
- Doc conflicts with reality discovered → whoever finds it fixes or files; conflicting docs (two truths) = same-day priority (someone is following the wrong one RIGHT NOW).
- Cadence consistently missed → reduce doc count (merge aggressively) rather than pretend: fewer accurate docs beat many rotting ones.

---

# Related Documents

- Incident Response SOP (post-incident doc updates), Onboarding SOP (week-1 feedback loop)
- ADR Template, Runbook Template, Documentation Constitution
- Knowledge Transfer Playbook, Retrospective Playbook (improvement actions land here)

---

END OF DOCUMENT
