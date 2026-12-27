# MIGRATION PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A change that cannot be shipped as a normal deploy: database schema migration, framework or runtime upgrade, platform move, or storage engine change. Data backfills have their own playbook (14); this one covers schema, framework, and platform migrations.

---

# 2. Roles

- **Migration Owner** — single accountable engineer for the whole migration.
- **DBA / Data Steward** — approves schema changes and data-touching steps.
- **Release Owner** — approves production steps (Playbook 07).
- **Verifier** — independent engineer who runs the verification queries and signs off. May not be the Migration Owner.
- **Rollback Officer** — person on-call during the cutover window with authority to trigger rollback.

---

# 3. Migration Types

| Type | Reversibility | Typical duration | Risk |
|---|---|---|---|
| Additive schema (new table/column/index) | High (drop or ignore) | Minutes | Low |
| Destructive schema (drop column/table) | Low without backup | Minutes after app stops writing | High |
| Data transform (backfill, re-type) | Medium (reverse transform needed) | Hours–days | High |
| Framework/runtime upgrade | Medium (revert deploy) | Hours | Medium |
| Platform move (cloud, DB engine) | Low after cutover | Days–weeks | High |

---

# 4. Core Pattern: Expand-Contract

Never combine the write of new structure with the removal of old structure in one release. Use four phases:

1. **Expand.** Add the new column/table/API field alongside the old. Old code keeps working. Deploy.
2. **Dual-write / backfill.** New code writes both. A backfill job populates history (see Playbook 14 for batching). Deploy.
3. **Switch reads.** New code reads from the new structure. Old structure still written. Deploy. Observe for at least one full release cycle.
4. **Contract.** Stop writing the old structure. Remove old code paths. Drop old structure only after a stated soak period (default: 14 days with zero reads/writes, confirmed by query).

**Rule:** Each phase is a separate deployable release. If any phase fails, you roll back that phase only — the previous phase remains valid.

---

# 5. Procedure

## 5.1 Plan (before any code)

1. Write the migration plan in the ticket with:
   - Current state and target state (schemas, versions, configs as tables).
   - Phase list mapped to Section 4 with a deploy per phase.
   - Estimated row counts, table sizes, index sizes, and data volume for each data-touching step.
   - Lock behavior: which statements take locks, expected duration, and the threshold at which you abort (default: any lock held > 2 seconds on a table with live traffic aborts the step).
   - Rollback steps per phase (Section 7).
   - Verification queries per phase (Section 8).
   - Cutover window and Rollback Officer name.
2. Get plan review from DBA (schema), Tech Lead (code), and Release Owner (window).
3. Measure a full dry run in staging with production-scale data if the migration touches > 1M rows or any index build estimated > 60 seconds. Record actual timings.

## 5.2 Build

1. Implement phase 1 (expand) code. No reads from the new structure yet.
2. Write the backfill/transform job as a resumable, idempotent, batched process (Playbook 14).
3. Write verification queries now, not at cutover.
4. Write the rollback script for each destructive step and test it in staging.
5. Feature-flag or config-switch every read-path change so a phase can be reverted by config, not by redeploy, where practical.

## 5.3 Deploy Phases

For each phase:
1. Announce the phase and window in the team channel.
2. Deploy during the agreed window. Schema changes on large tables run during low-traffic hours unless measured to be safe otherwise.
3. Run the phase's verification queries. Record results.
4. Observe golden signals for 15 minutes minimum (Playbook 17) before declaring the phase complete.
5. Mark the phase complete in the ticket with timestamp and verifier name.

## 5.4 Contract

1. Confirm zero traffic to the old structure via query (log counts, not assertions).
2. Remove old code paths in a normal PR with full tests (Playbook 04).
3. Wait the soak period (default 14 days).
4. Drop the old structure. Take a backup first if the drop is irreversible. Record backup location and restore command.
5. Update architecture docs and the data catalog.

---

# 6. Framework and Platform Migrations

Same structure, different artifacts:

- **Expand** = new dependency installed, parallel entry point, old path untouched.
- **Dual-run** = both stacks serve traffic (or a shadow/canary serves a percentage) and outputs are compared.
- **Switch** = new stack becomes primary; old stack stands by for one release cycle.
- **Contract** = old stack decommissioned.

For framework upgrades, capture a behavior baseline before starting: test suite results, golden-path recordings, performance numbers (p50/p95 for top 10 endpoints). The baseline is the contract for "identical behavior."

---

# 7. Rollback Plans

Every phase has a written rollback. A migration without a rollback plan does not start.

| Phase type | Rollback |
|---|---|
| Expand (additive) | Leave it in place; harmless. Fix forward or drop later |
| Dual-write | Disable the dual-write flag/config; old path is already authoritative for reads |
| Backfill | Stop the job; it is idempotent and resumable. Data in the new structure is ignored until read-switch |
| Read switch | Flip the config/flag back to old reads (must be possible in < 5 minutes) |
| Contract / drop | Restore from backup; redeploy previous release. Assume hours of downtime for restore |
| Framework switch | Revert deploy; old stack is still running and warm |

**Rollback triggers (any one):** verification query fails; golden signal breach beyond the phase's stated tolerance; error rate increase > 1 percentage point; unknown anomaly that cannot be diagnosed in 15 minutes.

**Authority:** Rollback Officer may trigger rollback unilaterally. No approval needed during an active trigger.

---

# 8. Verification Steps

**Per phase, before declaring complete:**

1. Schema: `\d <table>` (or equivalent) matches the target definition exactly — columns, types, nullability, defaults, indexes.
2. Data: counts match within stated tolerance; checksum/hash sample of N random rows matches source.
3. Application: golden-path test suite green in production smoke (read-only checks or synthetic transactions).
4. Performance: p95 latency of affected endpoints within 10% of pre-phase baseline.
5. Logs: no new error classes in the last 15 minutes attributable to the phase.

**At final completion:**
- Old-structure traffic = 0 for the soak period.
- All phases' verifier sign-offs recorded in the ticket.
- Rollback scripts retained for 30 days after contract, then archived with restore instructions.

---

# 9. Go/No-Go Checklist (Cutover Window)

- [ ] All prior phases complete and verified.
- [ ] Dry run timings recorded and within the window.
- [ ] Backup taken and restore tested once in staging.
- [ ] Rollback Officer on shift with the rollback script open.
- [ ] Verification queries prepared, copied into a scratch file for fast execution.
- [ ] Comms posted: window start, participants, customer impact (if any), update cadence.
- [ ] Freeze on unrelated deploys to affected services during the window.

**No-go if:** any box unchecked, dry run exceeded the window by > 20%, or an unexplained anomaly appeared in the last 24 hours on affected services.

---

# 10. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Phase verification fails | Migration Owner + Release Owner | Immediate; decide fix-forward vs rollback in 15 min |
| Cutover exceeds window by 25% | Engineering Lead | Immediate |
| Data discrepancy found post-contract | Data Steward + Engineering Lead; begin restore assessment | Immediate |
| Rollback fails | Incident path (Playbook 03) | Immediate |

---

# 11. Verification (Playbook Compliance)

- Migration ticket contains: plan, per-phase sign-offs, verifier sign-offs, final completion note.
- Rollback script exists and was tested in staging at least once.
- Backup exists with recorded restore command if any step was irreversible.

---
END OF DOCUMENT
