# DATA MIGRATION & BACKFILL PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

Historical or cross-store data must be copied, transformed, or consolidated: new table backfill, store-to-store migration, tenant consolidation, or correction of systematically wrong data. Schema-only changes follow Playbook 06; this playbook covers data movement.

---

# 2. Roles

- **Migration Owner** — plans and executes; single accountable person.
- **Data Steward** — approves transformation rules and reconciliation thresholds.
- **DBA** — executes DB-side operations, takes backups, monitors locks.
- **Verifier** — independent engineer who runs reconciliation queries and signs off. Never the Migration Owner.
- **Rollback Officer** — on shift during cutover; authority to halt and revert.

---

# 3. Planning

Write the migration plan before any code. Required sections:

## 3.1 Data Profile

| Field | Required content |
|---|---|
| Source | Store, table/collection, exact query or export definition |
| Target | Store, table/collection, schema (DDL or document shape) |
| Row count | Exact (or ±1%) count at plan time; recount at cutover |
| Data volume | Bytes, average row size, index size |
| Sensitivity | PII/PHI/payment data present? Encryption and access implications |
| Change rate | Rows created/updated per minute in the source (drives dual-write need) |
| Retention | How long old data must remain queryable |

## 3.2 Transformation Rules

- Every field: copy / transform (with the exact function) / drop (with justification) / derive (with the derivation formula).
- Null handling: explicit per field. "Default to zero" and "leave null" are different decisions; state which.
- Ambiguity policy: when the rule cannot decide (e.g., duplicate conflicting records), the defined behavior (keep newest / keep oldest / quarantine to an exception table) — never silent discard.
- Idempotency: running the transform twice produces the same result as running it once. Every rule must satisfy this.

## 3.3 Dry Run Requirement

Mandatory before production for: > 100,000 rows, any data with legal/financial consequence, or any transform beyond a pure column copy. Dry run produces:

1. Full run in staging (or a production replica) with production-scale data.
2. Timings per batch, total wall-clock, and peak lock/IO impact.
3. Reconciliation results (Section 6) on the dry-run output.
4. Exception counts by category with sample records.

**Rule:** if the dry run does not complete within the planned window at production scale, the plan is wrong. Fix the plan, not the window.

---

# 4. Batching

1. **Never one big transaction.** Batch size chosen from dry-run timings, targeting: each batch commits in < 2 seconds and holds locks < 500 ms.
2. **Resumable by key.** The job tracks a high-water mark (last processed ID or updated_at cursor) and can restart from it without redoing work. Verify: kill the job mid-run, restart, confirm no duplicates and no gaps.
3. **Idempotent writes.** Upsert/insert-if-absent semantics. Re-running a batch is always safe.
4. **Rate limiting.** Throttle to keep source DB CPU < 60% and replication lag (if any) within the DBA's stated bound during business hours; run heavy phases in the low-traffic window if needed.
5. **Progress logging.** Every batch logs: batch ID, rows processed, rows skipped, rows failed, elapsed. A dashboard or log query shows percent complete at any time.
6. **Failure handling.** Failed rows are captured to a dead-letter table with error and payload, counted, and retried after the main run. A failure rate > 0.1% of a batch pauses the job and pages the owner.

---

# 5. Dual-Write (When Source Keeps Changing)

Use when the source remains live during the backfill.

1. **Phase A:** enable dual-write in application code (new writes go to both stores). Deploy. Confirm both stores receive new writes for one full business cycle.
2. **Phase B:** backfill historical rows (Sections 4).
3. **Phase C:** reconcile (Section 6) — the only divergence allowed is writes that occurred between the backfill cursor and dual-write enablement; these are caught by the delta pass.
4. **Delta pass:** re-run the backfill for rows updated after the Phase A timestamp (query `updated_at >= <phaseA_start>`), then reconcile again.
5. **Reads switch** only after reconciliation passes (Playbook 06 Phase 3 rules apply).

If dual-write is impossible (source is an external system), use a change-data-capture feed or scheduled delta extracts with the same reconcile step; if neither is possible, schedule a write freeze (see Section 7).

---

# 6. Verification Queries

Prepare these before the run, execute after each phase, and record results:

```sql
-- 1. Count parity
SELECT COUNT(*) FROM source;          -- record
SELECT COUNT(*) FROM target;          -- must match within stated tolerance

-- 2. Null / sentinel check on critical fields
SELECT COUNT(*) FROM target WHERE critical_field IS NULL;   -- must be 0

-- 3. Checksum sampling (hash of concatenated key fields)
SELECT SUM(CHECKSUM(key_fields)) FROM source;
SELECT SUM(CHECKSUM(key_fields)) FROM target;               -- must match exactly

-- 4. Range continuity (no gaps in ID sequence)
SELECT MIN(id), MAX(id), COUNT(DISTINCT id) FROM target;    -- COUNT = MAX-MIN+1 for dense IDs

-- 5. Business invariants
-- e.g., sum of ledger balances equals sum of source:
SELECT SUM(amount) FROM source.ledger;
SELECT SUM(amount) FROM target.ledger;                      -- must match exactly

-- 6. Referential completeness
SELECT COUNT(*) FROM target.children c
LEFT JOIN target.parents p ON p.id = c.parent_id
WHERE p.id IS NULL;                                         -- must be 0 (or the documented orphan count)
```

**Tolerances:** counts may have a stated tolerance only for concurrently-changing data (state the expected delta rate × elapsed time). Sums, checksums, and invariants have zero tolerance.

**Sign-off:** Verifier runs all queries, pastes results into the migration ticket, and signs. Migration Owner may not self-verify.

---

# 7. Cutover

**Pre-cutover checklist:**
- [ ] Dry run complete with timings inside the window (with ≥ 20% margin).
- [ ] Backup of source taken; restore tested in staging.
- [ ] Reconciliation queries prepared in an executable script.
- [ ] Rollback plan written and tested for the previous phase (Playbook 06 Section 7 format).
- [ ] Write freeze scheduled if dual-write was not used (freeze length = backfill duration + reconcile, stated in the plan).
- [ ] Rollback Officer and DBA confirmed on shift.
- [ ] Comms posted with window and expected impact.

**Cutover sequence:**
1. Freeze writes (if required) or confirm dual-write delta is closed.
2. Run final delta/backfill pass.
3. Run all verification queries. **Stop here if any fail** — do not proceed to reads-switch.
4. Verifier signs off.
5. Switch reads to the new store (config flag, deploy per Playbook 06).
6. Observe golden signals 15 minutes minimum.
7. Unfreeze writes (if frozen) with dual-write on.
8. Declare complete with timestamp.

**Abort triggers:** any verification failure, error rate delta ≥ 1 pp, p95 delta ≥ 25%, unexplained row-count divergence, or window overrun ≥ 25%. Rollback Officer aborts without further approval.

---

# 8. Rollback

| Stage | Rollback |
|---|---|
| Mid-backfill | Stop job; target has partial data but is not yet read by anyone; delete partial data or re-run idempotently after fixing |
| Post-backfill, pre-read-switch | Target ignored; source remains authoritative; fix and re-run |
| Post-read-switch (before contract) | Flip reads back to source via config; source was never diverged if dual-write or freeze held |
| Post-contract | Restore from backup; hours of downtime assumed; incident path if discovered late |

Rollback scripts: written, tested in staging, and open in a window by the Rollback Officer before cutover starts.

---

# 9. Post-Migration

1. Keep the source of truth readable (not dropped) for 30 days minimum after contract; record the drop date.
2. Remove dual-write code after 14 days of clean reconciliation (register as tech-debt removal ticket if large).
3. Archive the migration job code and the reconciliation script with the ticket — they are the audit trail.
4. Update data catalog and architecture docs with the new store.
5. Close the ticket with: row counts, timings, verifier sign-off, incident count (target: 0).

---

# 10. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Verification query fails at cutover | Rollback Officer aborts; Migration Owner + Data Steward diagnose | Immediate |
| Dry run exceeds window by > 20% | Engineering Lead; re-plan before scheduling production | Before production run |
| Failure rate > 0.1% per batch | Migration Owner pauses job; Data Steward reviews exceptions | Same day |
| Source data quality worse than planned (nulls, dupes) | Data Steward defines quarantine rules before continuing | Before continuing |
| Cutover overrun ≥ 25% | Abort per Section 7 | Immediate |

---

# 11. Verification (Playbook Compliance)

- Migration plan with data profile, transformation rules, and dry-run results attached to the ticket.
- Verifier sign-off with query results recorded.
- Rollback script tested in staging, referenced in the ticket.
- Post-migration review note: actuals vs plan, and what to change next time.

---
END OF DOCUMENT
