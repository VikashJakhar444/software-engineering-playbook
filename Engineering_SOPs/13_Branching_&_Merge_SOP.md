# BRANCHING & MERGE SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

One branching model, clear merge rules, and protected history — so parallel work stays predictable and main is always releasable.

---

# Scope

All application and infrastructure repositories. (Docs-only repos may use simplified variants — noted inline.)

---

# Roles

- **All engineers** — follow the model; small PRs.
- **Maintainers** — enforce merge rules via branch protection (settings are policy, not preference).
- **Tech lead** — owns the model; changes to this SOP require team agreement.

---

# Prerequisites

- [ ] Branch protection on main: required reviews (≥1), passing CI, no force-push, no direct merge
- [ ] CI green = build + tests + lint + security scan (fast suite <10 min target)
- [ ] CODEOWNERS for critical paths
- [ ] Team agrees on ONE model below — mixed models across repos confuse transfers

---

# Procedure

## Branching Model (Trunk-based — default)

```
main ──●──●──●──●──●──→ always releasable (short-lived branches)
        \      /
 feature─●──●─ (lived: hours to ≤2 days)
```

- **main:** protected; releasable at any commit; merged only via PR with green CI.
- **Feature branches:** `feat/short-description`, `fix/issue-123` — branched from latest main, live ≤2 days (longer → draft PR early, rebase daily).
- **Release handling:** tags on main (or release branch per Release Cut SOP — consistent across repo).
- **Hotfix:** from main, minimal scope, both branches of history reconciled immediately (see Hotfix SOP).
- **No long-lived develop/integration branches** — integration pain grows silently; trunk + flags handles it.

Docs-only repos: direct commits acceptable with review for shared docs.

## Commit Discipline

- Conventional-ish messages (type: summary) — enough for changelog generation; no mandated tooling.
- Commits should build and pass tests at merge points (rebase fixes history hygiene).
- Never force-push shared branches; feature branch force-push during rebase is fine (it's yours).

## Pull Request Rules

1. **Small:** ideally <400 lines changed (review-quality guard; split when bigger — generated files excluded).
2. **One intent:** feature OR fix OR refactor — mixed intents → split (scope creep detector).
3. **Description:** what + why + how tested; screenshots for UI; migration/rollback notes if applicable.
4. **Review:** reviewer states what they checked (not rubber LGTM); author addresses every comment (resolve threads — they're documentation).
5. **Approval:** ≥1 approval required; CODEOWNERS paths need their owner; self-merge forbidden for protected paths.
6. **CI green** mandatory; flaky test discovered → fix or quarantine immediately, not merge-and-ignore.
7. **Merge strategy:** squash for features (clean history), merge commits acceptable for release branches — pick per repo, be consistent.

## Conflict Resolution

1. Rebase feature on main promptly (daily) — conflicts are cheapest early.
2. Resolve with the ORIGINAL author of conflicting code when semantics unclear — conflicts are design conversations hiding in syntax.
3. Never resolve by "take theirs/mine" wholesale without running tests after.
4. Same file conflicts repeatedly between two teams → boundary smell: extract shared module or negotiate ownership.

## Delete After Merge

Branches die when merged (auto-delete enabled). Stale branches are false signal — cleanup weekly if automation missed any.

---

# Verification

- Branch protection settings audited quarterly (rules actually enforced — test with a deliberate violation attempt).
- Main history: no broken builds at any main commit (CI on main, bisect-safe culture).
- PR size distribution tracked (median <400 lines; outliers explained).
- Median time-to-merge <2 days (long PRs = review bottleneck — act on it).

---

# Rollback / Escalation

- Merge rule bypass needed (hotfix under incident) → emergency override with post-incident record: who, why, what retro-review completed within24h — bypass is an incident-grade event, not a convenience.
- Reviewer bottleneck (PRs aging >2 days) → escalate to tech lead: add reviewers or reduce WIP — aging PRs are WIP inventory, not progress.
- Model violations recurring → team retro; if tooling causes workarounds (CI too slow, rebases painful), fix tooling before blaming people.

---

# Related Documents

- Hotfix SOP, Release Cut SOP, Deployment SOP
- Code Review Playbook, Dependency Upgrade SOP (lockfile conflicts)
- CODEOWNERS conventions (README Template §13)

---

END OF DOCUMENT
