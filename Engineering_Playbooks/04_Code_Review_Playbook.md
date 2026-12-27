# CODE REVIEW PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A pull request (PR) is opened against the main branch. Every PR is reviewed before merge. Exceptions (self-merge, hotfix) are defined in Section 8.

---

# 2. Roles

- **Author** — writes the change, responds to feedback, keeps the PR current.
- **Reviewer** — reads, tests, and approves or rejects. Assigned by CODEOWNERS or by the author.
- **Maintainer** — merges after approval and CI green. May be the reviewer.

---

# 3. What Reviewers Check

Review in this order. Stop and comment on blocking issues before polishing style.

## 3.1 Correctness

- Does the diff do what the PR description claims?
- Are edge cases handled: empty input, max-size input, concurrent access, partial failure, timezone/locale boundaries?
- Are invariants preserved? If the change touches an invariant, is the invariant stated in the code or docs?
- Is error handling complete: every new failure path either recovers, surfaces, or is explicitly ignored with a comment?

## 3.2 Security

- New inputs validated at the trust boundary (never trust client-provided data).
- No secrets, keys, tokens, or PII in code, logs, or test fixtures.
- Authn/authz checks present for every new endpoint or query path.
- Injection risks: queries parameterized, shell commands escaped, HTML escaped or sanitized.
- Dependency additions justified and from reputable sources; license compatible.

## 3.3 Tests

- New behavior has tests. Bug fixes have a regression test that fails pre-fix.
- Tests assert behavior, not implementation details (a test that breaks on a rename of a private method is a bad test).
- Tests are deterministic. No new sleeps, no reliance on wall-clock or network.
- Coverage of the changed lines: the diff's new logic is exercised. Global coverage number is secondary; untested new branches are blocking.

## 3.4 Design and Scope

- Change is at the right layer (no business logic in controllers, no SQL in view models, per architecture rules).
- No unrelated changes in the same PR (formatting, renames, refactors) unless the PR is explicitly labeled `refactor` and the PR description says so.
- Naming matches the domain vocabulary of the codebase.

## 3.5 Docs and Operability

- Public/internal API changes update the API docs (Playbook 13).
- User-facing behavior changes update user docs or release notes.
- New failure modes are observable: logs at the right level, metrics incremented, or alerts noted for Playbook 17.
- Migrations and rollbacks documented (Playbook 06).

## 3.6 Style (last, and only if it blocks)

- Matches the linter and formatter output. Do not hand-debate formatting the tool already decides.
- Naming, structure, and idioms consistent with surrounding code.

---

# 4. Review SLAs

| PR size (changed lines) | Review response | Complete review | Target merge |
|---|---|---|---|
| ≤ 100 | 2 business hours | 4 business hours | Same day |
| 101–400 | 4 business hours | 1 business day | 1 business day |
| 401–800 | 1 business day | 2 business days | 2 business days |
| > 800 | 1 business day (first pass) | 2 business days | Split the PR; see 4.1 |

**4.1 Oversized PRs.** A reviewer may request a split at any time, for any reason, without debate. The author splits within 1 business day. Splitting is not a failure; shipping an 1,800-line PR as one review is.

**Review clock rules:**
- Clock starts when the PR is marked ready and CI is green. Draft PRs are not reviewed.
- First response means substantive engagement: a comment, a request for changes, or an approval — not an emoji reaction alone.
- Reviewers on planned leave are reassigned before leave starts; a PR does not wait on an absent reviewer for more than 4 business hours before reassignment.

---

# 5. How to Give Feedback

**Format:**
```
<blocking | non-blocking | question | nit>
<what is wrong>
<why it matters>
<suggested fix or direction>
```

**Rules:**
- Blocking comments must be specific enough that the author can act without a follow-up conversation.
- Non-blocking comments are labeled `nit:` or `non-blocking:` and must not delay merge.
- Questions are labeled `question:` and do not block unless the answer changes the diff.
- One comment per issue. Do not thread a debate across five replies before the author has responded once.
- Praise is free and welcome when something is genuinely well done; it is not a substitute for finding the real issues.

**Bad:** "This is messy."
**Good:** "blocking: `processOrder` mutates `cart.items` after the total is computed (line 88). Any order with a discount applied computes the pre-discount total. Move the mutation above the total computation or recompute after."

**Bad:** "Why did you do it this way?"
**Good:** "question: is the lock here needed? The map is per-request in this context, so the concurrent map access path may be dead. If it's defensive, a comment would help."

---

# 6. Approve / Reject Criteria

## 6.1 Approve when

- [ ] Correctness, security, tests, and scope checks pass (Section 3.1–3.4).
- [ ] No blocking comments outstanding.
- [ ] CI green, including required checks.
- [ ] Author has addressed every blocking comment (resolved or superseded with explanation).

## 6.2 Request changes when

- Any blocking comment stands, or the author's response does not resolve the underlying issue.
- The PR's stated goal does not match its contents.
- A required test is missing or the regression test does not fail pre-fix.

## 6.3 Comment-only (no decision) when

The PR is a draft, or the reviewer was asked for early design feedback explicitly labeled as such.

**Approval is not consensus.** One approval from a qualified reviewer is sufficient for normal changes. Two approvals are required for: migrations (Playbook 06), auth/security-sensitive paths, public API changes (Playbook 13), and changes to this playbook's own folder.

---

# 7. Handling Disagreements

1. **Timebox.** Author and reviewer exchange positions once each, in the PR thread, within 4 business hours.
2. **Escalate with a question, not a position.** The escalation message states: the decision to make, the options, the recommendation of each party, and the constraint (deadline, risk, precedent).
3. **Decide.** For technical disputes: the Tech Lead decides within 1 business day. For cross-team or architecture disputes: the Architecture Board decides within 3 business days. The decision and rationale are posted in the PR and become precedent for the next similar case.
4. **Comply then appeal.** The author implements the decision. If new evidence emerges, the decision may be revisited; "I disagree" alone may not reopen it.
5. **No re-litigating in later PRs.** If a decision keeps resurfacing, it belongs in a decision record (Phase 5, Framework 00) or a constitution rule, not in every PR thread.

---

# 8. Exceptions

| Exception | Condition | Requirement |
|---|---|---|
| Self-merge | Docs-only, typo, or generated-file update; author is a maintainer | CI green; self-merge logged |
| Hotfix | Production user impact, release train closed | Expedited review by one qualified reviewer within 2 hours (Playbook 16) |
| Trivial CI fix | Config-only change to unblock CI, no product code | Comment with justification; follow-up PR within 1 business day |
| Emergency incident | During a declared SEV1 | IC may authorize merge without review; retrospective action item to review within 1 business day |

---

# 9. Author Responsibilities (Before Requesting Review)

- [ ] PR description states what changed and why, links the ticket, lists risk.
- [ ] Self-reviewed the diff line by line (not just the files you remember touching).
- [ ] CI green locally or on the PR.
- [ ] No debug prints, commented-out code, or unrelated changes.
- [ ] Rebased or merged main so the PR is current.
- [ ] Reviewers assigned or requested.

---

# 10. Verification

- Every merged PR has at least one approval (or a logged exception).
- Zero blocking comments unresolved at merge time.
- Review SLA metrics recorded monthly: median first response, median time to approval, PR size distribution.

---
END OF DOCUMENT
