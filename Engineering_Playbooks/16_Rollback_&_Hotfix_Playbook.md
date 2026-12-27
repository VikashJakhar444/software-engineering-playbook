# ROLLBACK & HOTFIX PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A defect in production is blocking or materially harming users: wrong data displayed, errors on a core path, performance collapse after deploy, or a failed migration. The choice between rollback and fix-forward is the first decision; this playbook governs both paths.

---

# 2. Roles

- **Incident Lead** — for user-facing outages, becomes the Incident Commander (Playbook 03). For non-outage defects, the Tech Lead on duty holds this role.
- **Rollback Officer** — executes the rollback (may be the same person as the deployer).
- **Hotfix Author** — writes the fix.
- **Expedited Reviewer** — one qualified reviewer for the hotfix (two if auth/payments/data-loss).
- **Communications** — status page and internal updates.

---

# 3. Rollback vs Fix-Forward Decision

Make this decision within 15 minutes of confirmation. Use the table:

| Question | Rollback answers | Fix-forward answers |
|---|---|---|
| Was the last deploy the cause (strong correlation in time)? | Yes → rollback | No → fix-forward |
| Is the fix small, obvious, and testable in < 1 hour? | No | Yes |
| Is rollback safe for data? (writes since deploy would be lost or inconsistent) | No → see Section 3.1 | Yes |
| Will rollback take longer than a confident fix? | Yes → fix-forward | No → rollback |
| Is the defect a data corruption or security issue? | Usually rollback first to stop the bleeding | Fix-forward only after rollback if rollback is unsafe |

**Default bias: rollback first, fix-forward second.** Rolling back restores a known state; a hotfix in production adds an unknown. Rolling back is not an admission of failure — it is the fastest way to stop harm.

**3.1 Rollback-unsafe cases (data-heavy):** if the deploy changed the schema or wrote data in a new format, rollback of the app without a data rollback plan can corrupt state. In that case:
1. Stop the bleeding another way first: feature flag off, traffic shifted, write path disabled.
2. Assess data written since deploy with the reconciliation queries (Playbook 14, Section 6).
3. Choose: forward-fix the data with a script, or restore-and-replay from backup. Data Steward decides.
4. Never roll back an app version across an irreversible schema change without a tested data plan.

**Decision record:** post in the incident channel or release channel: `Decision: rollback (reason) | fix-forward (reason)` with timestamp. Revisit only with new evidence.

---

# 4. Rollback Procedure

1. **Confirm the target version:** previous known-good SHA and deploy time. Verify it is actually good (check its own release record, not memory).
2. **Execute the rollback** using the standard deploy pipeline in reverse (same artifact store, same config management). Manual `ssh` + copy is forbidden except when the pipeline itself is down; then the manual method is documented in the channel as it happens.
3. **Time budget:** app rollback ≤ 10 minutes; config-only rollback ≤ 5 minutes; DB rollback follows Playbook 06/14 and may take longer — state the ETA.
4. **Verify:** golden signals recover within 15 minutes; the defect signature is gone (query, manual check, or synthetic test). Record the verification evidence.
5. **Do not roll forward** during the incident window without Incident Lead approval.
6. **Freeze redeploys** of the affected service until the root cause is understood. Freeze communicated in the channel.
7. **Preserve evidence:** leave the bad version's logs, metrics, and artifacts intact for diagnosis; do not delete the bad deploy from the artifact store.

---

# 5. Hotfix Rules

Hotfixes run when rollback is unsafe or when fix-forward is demonstrably faster and the risk is bounded.

## 5.1 Branch rules

1. Branch from the commit that is in production (not from a diverged main if main has moved): `hotfix/<defect-id>-<short-desc>`.
2. **The hotfix branch contains only the fix.** No refactors, no formatting, no unrelated changes, no "while I'm here" cleanups. Reviewers reject anything else.
3. The regression test proving the fix **is** included — this is the one exception to "minimal diff," because the test is part of the fix.
4. After the hotfix ships, the branch is merged back to main (or cherry-picked with a linking comment) so main does not diverge. Main and production must not stay different for more than 1 business day.
5. If main has moved past the hotfix base, the hotfix is re-based onto main and re-tested before merge-back.

## 5.2 Expedited review

| Defect class | Reviewers | Target time |
|---|---|---|
| Security / data loss / auth bypass | 2, including one security-capable reviewer | 1 hour |
| Core path user-facing outage | 1 qualified reviewer | 30 minutes |
| Non-outage user-facing defect | 1 qualified reviewer | 2 hours |

- Review happens in the PR with the defect ID and the failing test linked.
- Reviewers may approve from mobile; the standard of review is unchanged — "urgent" does not mean "skip correctness checks." The reviewer must state they verified the regression test fails before the fix.
- CI must be green (including the new regression test). Red CI is never waived for a hotfix; fix the CI first.

## 5.3 Deployment of the hotfix

1. Deploy through the normal pipeline (no scp-to-prod).
2. Deploy directly to 100% or use a single fast canary step (5 minutes) if the service supports it. Full staged rollout is not required for an outage fix, but the first 15 minutes of monitoring are.
3. Verify the defect signature is gone and golden signals are clean.
4. Post in the channel: what shipped, SHA, verification evidence.

---

# 6. Communication

**During (channel + status page if user-facing):**
```
[ROLLBACK|HOTFIX] <service> — <one-line description>
Cause: <confirmed or under investigation>
Action: <reverting to <version> | shipping fix <SHA>>
ETA: <minutes>
Next update: <time>
```

**After (status page resolved entry, if user-facing):**
```
<Feature> was degraded from <start> to <end> <tz>.
Cause: <one sentence in plain language>.
Action taken: <rolled back to <v> | hotfixed in <v>>.
Preventing recurrence: <specific action + owner + date, or "under review; postmortem by <date>">.
```

**Internal:** update the team channel and, for SEV1/SEV2, the incident record (Playbook 03). Every rollback and hotfix is an incident-class event for postmortem purposes if it caused user impact.

---

# 7. Post-Hotfix Cleanup

Within 1 business day:

- [ ] Hotfix merged to main; main's SHA matches or exceeds production.
- [ ] Regression test is in main's suite and will gate future releases (Playbook 15).
- [ ] Feature flags/config from the incident restored to intended states.
- [ ] Rollback-related data reconciled (if any writes were rolled back or dual-written).
- [ ] Bad artifact marked or documented so it cannot be redeployed silently (add to a "do not deploy" list if the artifact store has no block feature).
- [ ] Postmortem opened if user impact met the criteria (Playbook 03); action items owned and dated.
- [ ] The original root cause ticket updated with the hotfix link and a note on why the original release missed it — this feeds regression selection (Playbook 15, Section 7).

Within 1 week:
- [ ] The underlying defect is fixed properly in main if the hotfix was a stopgap (guard, flag-off, partial fix).
- [ ] Any temporary alerts added during the incident are either kept (with thresholds tuned) or removed deliberately.
- [ ] Retrospective item added to the next retro if the incident revealed a process gap (Playbook 18).

---

# 8. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Rollback fails or makes things worse | Incident path (Playbook 03) immediately | Immediate |
| Fix-forward chosen for a data-corruption defect | Data Steward + Engineering Lead sign-off required | Before fix ships |
| Hotfix review not started within target time | Engineering Lead assigns another reviewer | At target + 15 min |
| Main diverged from production > 1 business day after hotfix | Engineering Lead | Day 2 |
| Second hotfix to the same service within 7 days | Engineering Lead; consider a full release of accumulated fixes | Immediate |

---

# 9. Verification

- Decision (rollback vs fix-forward) recorded with reason and timestamp.
- Post-action verification evidence attached (signal recovery, defect signature gone).
- Hotfix merged to main with regression test present.
- Cleanup checklist complete within stated deadlines.
- Postmortem opened where user impact occurred.

---
END OF DOCUMENT
