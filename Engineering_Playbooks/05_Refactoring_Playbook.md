# REFACTORING PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

Structural problems in existing code are blocking safe change: high change-coupling (every feature touches the same file), missing seams for testing, duplicated logic with divergent behavior, or an API surface that leaks internals. Refactoring is a change in structure with no change in observable behavior.

**Not triggers:** a preference for different style; a new framework fashion; "this file is ugly" without a cost. Cosmetic preferences go to linters or are ignored.

---

# 2. Roles

- **Refactor Author** — performs the change.
- **Behavior Guardian** — the author or a second engineer who proves behavior is unchanged (Section 6).
- **Reviewer** — approves per Playbook 04 with the additional checklist in Section 7.

---

# 3. When to Refactor — Decision Test

Refactor only if you can answer yes to at least two:

1. The next planned feature or fix requires touching this code in the next quarter.
2. The structural problem has caused a bug or a slow review in the last two releases.
3. Test coverage of the area is below 60% and the missing tests are blocked by the structure.
4. The area is on the ownership map of a team that will maintain it for at least two quarters.

If the answer is no, record the observation in the Technical Debt register (Playbook 10) and stop.

---

# 4. Safe Techniques (Ordered by Risk, Lowest First)

| Technique | Behavior change allowed? | Typical PR size | Notes |
|---|---|---|---|
| Extract method/function | None | ≤ 100 lines | Pure moves first, then rename |
| Rename (variable, function, class) | None | ≤ 300 lines | IDE-assisted; update all references in one commit |
| Move file / reorganize modules | None | ≤ 400 lines | Update imports; no logic edits in the same commit |
| Inline (remove indirection) | None | ≤ 150 lines | Only when the abstraction has one caller |
| Replace conditional with polymorphism | None | ≤ 250 lines | Preserve the exact branch order |
| Introduce parameter object | None | ≤ 200 lines | Mechanical |
| Change internal data structure | None externally | ≤ 400 lines | Add characterization tests first |
| Replace library/framework | May change timing, errors | Separate project | Follow Playbook 06 Migration |

**Prohibited inside a refactor PR:** new features, bug fixes (unless the fix is a documented behavior correction approved separately), dependency version bumps unrelated to the move, performance "improvements."

---

# 5. Branch and PR Strategy

1. Branch from main: `refactor/<ticket-id>-<scope>`.
2. One technique per PR. "Extract methods and reorganize packages" is two PRs.
3. Sequence PRs so each merges and ships green. If PR 3 of 5 fails, PRs 1–2 are already safe in production.
4. Never combine a refactor PR with a feature PR. If a feature needs the refactor, merge the refactor first, rebase the feature, then continue.
5. If the refactor requires a long-lived branch (more than 3 business days), break it into smaller refactors. Long-lived refactor branches rot faster than the code they fix.
6. For multi-PR refactors, keep a tracking ticket with the PR list and a definition of done.

---

# 6. Keeping Behavior Identical

**Procedure:**

1. **Characterize before changing.** For the code being refactored, ensure tests capture current behavior including edge cases and error paths. If tests are missing, write them first as a separate PR against the current code (they must pass without the refactor).
2. **Snapshot observable surface.** For services: record API response fixtures, log line formats you depend on, metric names, and side effects (files written, messages published).
3. **Refactor in mechanical steps.** Each commit should be a pure move/rename/extract that a reviewer can verify by inspection. Avoid "while I was here" improvements.
4. **Run the full verification set after every step** (Section 8).
5. **Diff review discipline.** Reviewers should be able to answer: "if I ignore renames and moves, is any line's logic different?" If yes, it is not a pure refactor; it must be split or reclassified as a behavior change with tests proving the new behavior.

**Behavior-change detection heuristic:** If the PR diff, with whitespace and renames ignored, changes any conditional, loop bound, null check, or error path, behavior may have changed. Demand an explicit test for each such difference.

---

# 7. Test Coverage Requirements

- The refactored unit must have, after the change, at least the coverage it had before — measured on the changed files, not globally.
- Target for refactor PRs: ≥ 80% line coverage on changed source files, with all previously passing tests still passing.
- Characterization tests written in step 1 must remain in the suite after the refactor.
- If coverage cannot be reached because the code is untestable without the refactor, do the refactor in two PRs: (a) add seams and tests, (b) restructure.

---

# 8. Verification Checklist (Every Refactor PR)

- [ ] All existing tests pass without modification (except import/package path updates).
- [ ] No test assertions were weakened, skipped, or deleted. Deleted assertions require reviewer sign-off naming each one.
- [ ] Changed-file coverage ≥ 80% or explicitly waived with justification in the PR.
- [ ] Public API surface unchanged (or the PR reclassified as a breaking change).
- [ ] Generated code, migrations, and config untouched.
- [ ] Feature flags and runtime config unchanged.
- [ ] Binary/API compatibility checked if the project publishes a library (compile old consumers against new version).
- [ ] PR description states: techniques used, what was deliberately not touched, how behavior identity was proven.

---

# 9. Escalation

| Condition | Action |
|---|---|
| Refactor reveals a real bug | Stop. Split: file the bug per Playbook 02, revert the incidental fix from the refactor PR, land the refactor, land the fix separately with its regression test |
| Coverage or tests cannot be preserved | Revert the PR, reassess technique, or schedule a prerequisite test-writing PR |
| Refactor exceeds 400 changed lines after splitting attempts | Reduce scope further; if genuinely atomic (single rename across repo), reviewer may approve with a checklist exception recorded in the PR |
| Disagreement on whether a change is "pure refactor" | Treat as behavior change until proven otherwise (Section 6) |

---

# 10. Anti-Patterns

- The "drive-by refactor" inside a feature PR. Split it.
- Big-bang rewrite of a module with no intermediate mergeable states.
- Refactoring code you are about to delete; delete it instead.
- Refactoring in code paths with zero upcoming change and zero bug history.
- "Boy scout rule" applied without a ticket: leaving unrelated edits in every PR. Small cleanups in the lines you must touch are fine; sweeping changes are not.

---

# 11. Verification

- Refactor PR merged with Section 8 checklist complete.
- Tracking ticket closed with the list of PRs and final coverage numbers.
- No production incident attributed to the refactor within 30 days (review at the next retrospective, Playbook 18).

---
END OF DOCUMENT
