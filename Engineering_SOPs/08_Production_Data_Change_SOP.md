# PRODUCTION DATA CHANGE SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Change production data safely — with approval, backup, batching, verification, and a rollback plan — because data mistakes are the least reversible class of change.

---

# Scope

All writes to production databases outside normal application flows: backfills, corrections, one-off migrations, bulk updates, deletions, data fixes from support. Schema changes follow the Migration section of this SOP.

---

# Roles

- **Requester** — authors the change script + plan.
- **Reviewer** — second engineer reviewing script AND impact.
- **Approver** — data owner / on-call lead (two-person rule for high-risk).
- **Executor** — runs it (usually requester, after approval).

---

# Prerequisites

- [ ] Change script written, reviewed, and dry-run against a production-shaped COPY (staging restored from recent prod snapshot — not toy data)
- [ ] Row-count impact estimated BEFORE execution (SELECT COUNT matching the WHERE — must match expectation exactly)
- [ ] Backup/snapshot confirmed fresh enough to restore from (or change is proven reversible by script)
- [ ] Rollback script exists and was as carefully written as the forward script
- [ ] Verification queries written BEFORE running (expected output known)
- [ ] Off-hours scheduled for >[threshold] rows or any user-visible data mutation

---

# Procedure

## Risk Classification

| Tier | Criteria | Process |
|---|---|---|
| Low | Reversible script, <1k rows, non-user-visible | Reviewer only |
| Medium | User-visible data,1k–100k rows, medium blast | Reviewer + approver |
| High | >100k rows, deletions, PII, financial data, schema change | Reviewer + approver + data owner; maintenance window; DBA consult if available |

## Execution Steps

1. **Announce** in ops channel: what, window, expected duration, who executes.
2. **Backup:** snapshot or verified recent backup (High: mandatory snapshot immediately before).
3. **Pre-verification:** run count/SELECT checks — numbers must match the plan exactly. Mismatch → STOP, reassess (never "close enough" on data).
4. **Execute in batches:** never one giant statement on large tables.
   - Batch size: start conservative (e.g.,1k–10k rows per batch), measure batch duration, keep batch time <5s to limit lock impact.
   - Sleep between batches (e.g.,200–500ms) — let replication/replicas breathe.
   - Monitor: replication lag, locks, error rate DURING execution — pause if lag exceeds threshold.
5. **Interim verification:** after first batch, spot-check affected rows — correctness before volume.
6. **Complete** all batches; record total rows affected (must equal estimate ±documented delta).
7. **Post-verification:** run the written verification queries; check application behavior (key flows via app, not just SQL).
8. **Confirm:** post result in ops channel: rows, verification output, duration.

## Rollback (If Verification Fails)

1. STOP the script — do not "finish and fix after."
2. Assess: partial change (rollback script restores) vs full (restore snapshot for High tier).
3. Execute rollback with the same verification discipline (verify restored state).
4. Communicate: ops channel + support if user-visible during the window.
5. Root-cause why pre-verification didn't catch it; fix the script/approach before re-attempting.

---

# Verification

- Pre/expected vs actual row counts recorded in the ticket.
- Post-verification query output attached to ticket.
- App-level spot check evidence (screenshot/log of working flow) for user-visible changes.
- High-tier: replication lag stayed below threshold during run (dashboard evidence).
- No related alerts during window (or explained).

---

# Rollback / Escalation

- Verification query itself uncertain → treat as High tier regardless (uncertainty about measuring = uncertainty about the change).
- Approval unavailable within window → postpone; unapproved data changes are never executed (including "temporary" support fixes).
- Suspected wrong change already applied → stop, declare incident if user-visible, snapshot-restore path for High tier, security notified if PII involved.
- Production data change DURING a Sev-1 → IC approval + this SOP compressed: announce, count, batch, verify — ceremony never blocks genuine emergency repair, but the four controls stay.

---

# Related Documents

- Deployment SOP, Rollback SOP, On-Call SOP
- Backup & Restore SOP (snapshot mechanics)
- Access Request SOP (who may execute at all)

---

END OF DOCUMENT
