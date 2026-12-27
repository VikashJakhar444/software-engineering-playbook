# TEMPLATE LIBRARY FOUNDATION

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Purpose

This document defines how the Project Template library is used, how templates are copied and cleaned, when deviation is permitted, and how templates are versioned. It is the index and the contract for all twenty templates in this folder.

A template is a starting structure, not a finished document. The structure is mandatory. The guidance comments are not.

---

# 2. Index of This Folder

| # | Template | Use when | Typical owner |
|---|---|---|---|
| 00 | Template Library Foundation | Always read first | Engineering Manager |
| 01 | PRD Template | Any new product or feature initiative | Product Manager |
| 02 | Requirements Spec Template | Requirements must be testable and traceable | Business Analyst |
| 03 | Architecture Document Template | New system or significant redesign | Tech Lead / Architect |
| 04 | ADR Template | A single consequential technical decision | Decision author |
| 05 | RFC Template | Cross-team design needing commentary before build | Proposing engineer |
| 06 | Tech Spec Template | Implementation work larger than one pull request | Tech Lead |
| 07 | Test Plan Template | Release or feature requiring formal test scope | QA Lead |
| 08 | Release Notes Template | Every version shipped to users | Release Owner |
| 09 | Postmortem Template | Any Severity 1 or Severity 2 incident | Incident Commander |
| 10 | Retrospective Template | End of sprint or project | Scrum Master |
| 11 | Sprint Planning Template | Start of every sprint | Scrum Master |
| 12 | Roadmap Template | Quarterly or multi-quarter planning | Product Manager |
| 13 | README Template | Every repository | Repository owner |
| 14 | API Documentation Template | Every public or internal API surface | API owner |
| 15 | Runbook Template | Every alertable operational condition | On-call lead |
| 16 | Onboarding Checklist Template | Every new engineer | Buddy / Manager |
| 17 | Security Checklist Template | Design phase of any feature touching data or auth | Security Champion |
| 18 | Data Dictionary Template | Any persistent store in production | Data Owner |
| 19 | Project Closeout Template | End of any funded project | Project Manager |

---

# 3. How to Use a Template

Follow this procedure exactly.

1. Copy the template file into the target repository or project workspace. Never edit the master template in this folder directly.
2. Rename the copy to the project's document naming convention, for example `docs/PRD_checkout_v2.md`.
3. Replace the title line with the document's real title. Keep the header block fields (Version, Status, Phase, Authority) updated to the project's own versioning.
4. Delete every italic or blockquote guidance comment once its section has been written. Guidance comments must never ship in a final document.
5. Fill every section. If a section does not apply, write "Not applicable — <reason>". Never delete a section heading silently; deletion hides gaps from reviewers.
6. Replace all example content marked "Example:" with real content, or delete the example line.
7. Run the template's own self-check (the checklist at the end of the file, where present) before requesting review.
8. Move the finished document into the project's `docs/` directory and link it from the project README.

**Rule:** A document is complete when a reader who was not involved can act on it without asking the author a clarifying question.

---

# 4. Guidance Comment Conventions

Templates in this folder use three markup devices to instruct the writer.

| Device | Meaning | Action before publishing |
|---|---|---|
| Italic sentence starting with "Write:", "State:", "List:" | Direct instruction for the section | Delete after writing |
| Blockquote (`>`) | Rationale or quality bar for the section | Delete after writing |
| Table with "Example" rows | Illustrative sample content | Replace or delete |

Example:

> ## 4. Goals and Non-Goals
>
> *Write three to five measurable goals. State non-goals explicitly — a goal list without non-goals invites scope creep.*
>
> - Goal: Reduce checkout abandonment from 24% to 18% within two quarters.
> - Non-goal: Redesigning the storefront browsing experience.

After filling the section, the final document contains only the real goals and non-goals.

---

# 5. When to Deviate

Deviation is permitted under these conditions only.

1. The project is a proof of concept or spike with an explicit end date. Mark the document `Status: Draft — Spike`.
2. A regulatory or client contract requires a section this template does not have. Add the section; do not remove existing ones.
3. The template provably does not fit the work type (for example, a data-migration-only project using the full PRD). Record the deviation in the project's decision log with a one-line justification.

Deviation is never permitted for:

- Removing acceptance criteria or verification steps.
- Removing ownership, dates, or version fields.
- Removing security or rollback sections from operational documents.

Any other structural change requires the template owner's approval and, if approved, an update to the master template itself.

---

# 6. Versioning Templates

Templates follow semantic versioning applied to documents.

| Change | Version bump | Example |
|---|---|---|
| Typo, wording, formatting | Patch (1.0 → 1.0.1) | Fixing a broken table |
| New guidance comment, new example, reworded instruction | Minor (1.0 → 1.1) | Adding a metrics section hint |
| New section, removed section, changed mandatory fields | Major (1.0 → 2.0) | Making a security section mandatory |

Procedure:

1. Edit the master template in this folder only.
2. Increment the `Version:` line in the header block.
3. Add a row to the Template Change Log below.
4. Announce the change in the engineering channel with a one-line summary.
5. Documents already created from older versions are not retroactively rewritten. They are updated when the document is next substantively revised.

## 6.1 Template Change Log

| Date | Template | Version | Change | Author |
|---|---|---|---|---|
| 2026-01-05 | All | 1.0 | Initial library release | Engineering Platform |

---

# 7. Quality Bar for Finished Documents

Before a document derived from this library is marked complete, verify all of the following.

- [ ] Header block present with current Version and Status.
- [ ] Every section heading retained; no section silently deleted.
- [ ] All guidance comments and examples removed or replaced.
- [ ] All placeholders (`<TBD>`, `TODO`, `XXX`) resolved or explicitly listed as open questions.
- [ ] Named owners and dates on every action item.
- [ ] Links resolve to real files or tickets.
- [ ] Peer review completed by at least one person outside the authoring team.

---

# 8. Roles

- Template Owner — maintains this folder, approves deviations, keeps the change log current.
- Document Author — copies, fills, cleans, and submits the document for review.
- Reviewer — confirms the quality bar above and rejects documents containing guidance comments or unfilled placeholders.
- Engineering Manager — resolves disputes about deviation requests within five working days.

---

# 9. Related Documents

- Phase 4 — Engineering Playbooks (`Engineering_Playbooks/`)
- Phase 5 — Decision Frameworks (`Decision_Frameworks/`)
- Phase 3 — Engineering Constitution (`Engineering_Constitution/21_Documentation_Constitution.md`)

---
END OF DOCUMENT
