# BACKUP & RESTORE SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Keep backups that actually restore — scheduled protection, regular restore drills, and fast, verified recovery when data is lost.

---

# Scope

All production data stores: databases, object storage, file shares, and critical configuration. Aligns RPO/RTO with the business continuity plan.

---

# Roles

- **Platform/DBA** — owns backup infrastructure and schedules.
- **Service owners** — confirm their stores are covered; define RPO/RTO needs.
- **On-call** — executes restore during incidents per this SOP.
- **Security** — verifies encryption and access controls on backups.

---

# Prerequisites

- [ ] Backup policy documented per store: method, schedule, retention, encryption, RPO/RTO targets
- [ ] Alerting on backup FAILURE (a silent backup system is a myth — alert on job failure AND on missing-schedule)
- [ ] Backup storage: separate account/region from source (ransomware/fire blast radius)
- [ ] Access to backups restricted (break-glass, audited — backups contain full production data)
- [ ] Quarterly restore drill on the calendar (recurring, owned)

---

# Procedure

## Backup Schedule (Defaults — adjust per store criticality)

| Store | Method | Frequency | Retention |
|---|---|---|---|
| Primary OLTP DB | Automated snapshots / continuous (WAL-class) | Hourly incremental + daily full |30 days + monthly ×12 |
| Object storage | Versioning + cross-region replication | Continuous | Lifecycle per policy |
| Critical config/IaC | In git (source of truth) | On change | Git history |
| Everything else | Daily | Daily |14–30 days |

PITR (point-in-time recovery) enabled where the store supports it and RPO demands it.

## Restore Procedure (Data Loss Event)

1. **Declare scope:** what's lost (rows/table/database/bucket), when last good state was needed (business-specified point-in-time).
2. **STOP the bleeding:** if corruption is ongoing (bad migration still running, ransomware active) — isolate source first; restoring into a live writer recycles the damage.
3. **Choose recovery point:** latest consistent backup ≤ desired RPO; for PITR: exact timestamp (verify transaction boundaries — recovering "mid-incident" may include the corrupting transaction; sometimes the right point is just BEFORE the change).
4. **Restore to ISOLATED target first** (scratch instance/bucket) — NEVER restore directly over production while uncertain.
5. **Verify restored data:**
   - Row counts / key business invariants (totals, referential integrity spot checks)
   - Application-level smoke: can the app run against it correctly?
   - Compare against expectations from before loss (checksums if available).
6. **Cut over:** maintenance window (announce), point application at restored store, run verification again in place.
7. **Recover the gap:** replay captured changes if any (logical replication/binlog from pre-loss point) — document what gap was covered and what was accepted as lost.
8. **Confirm + communicate:** RTO achieved? data-loss window (RPO reality) communicated to stakeholders per Incident Communication SOP.
9. **Re-establish backups** from the restored state; verify the next scheduled backup succeeds.

## Restore Drill (Quarterly — Mandatory)

- Pick a real store (rotate); restore latest backup to isolated env.
- Measure: full time-to-restore (vs RTO target), verification steps actually work, who executed (rotation of engineers — not just the person who built it).
- Record results: actual RPO/RTO vs targets; gaps → fix schedule/method or adjust targets honestly.
- A backup that has never been restored is a hypothesis, not a backup.

---

# Verification

- Backup success rate100% for the month (failures alerted AND resolved — alert history is evidence).
- Latest quarterly drill completed within target time; evidence archived (timestamps, verification output).
- Cross-region/separate-account copy verified accessible (touch it during drill).
- Encryption at rest + access audit reviewed quarterly (security).
- RPO/RTO for each store documented and matching business expectations (signed by service owner).

---

# Rollback / Escalation

- Backup job failing2× consecutive → page platform; treat as capacity/severity issue (protection gap growing every hour).
- Restore exceeding RTO estimate by >50% → escalate to engineering lead; parallelize (more hands, bigger instance) rather than waiting.
- Backup contains data it shouldn't (PII in a store with no policy) → security notified; retention/purge per data policy.
- Ransomware/corruption spanning backups → isolate, declare Sev-1, follow security incident path; restores ONLY from verified-clean copies (assume backups may be poisoned — verify integrity before cutover).

---

# Related Documents

- Incident Response SOP, Production Data Change SOP (the corruption sources)
- Business Continuity & Disaster Recovery (Lifecycle §25), Compliance retention rules
- Access Request SOP (backup access), Secret Management (backup encryption keys)

---

END OF DOCUMENT
