# ROLLBACK SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# 1. Purpose

To restore production to a known-good state quickly and safely when a change causes or risks user-visible degradation. This SOP defines when to roll back, who decides, how to execute rollback across application, database, and configuration layers, and how to verify and communicate the result.

**Bias:** rolling back is cheap; investigating while users suffer is expensive. When in doubt, roll back first and diagnose after.

---

# 2. Scope

**Applies to:** any production change — application deploy, configuration change, feature flag state, database migration, or infrastructure change — that degrades service or creates credible risk of degradation.

**Does not apply to:** forward-only remediation for data that cannot be reverted (see section 7.4), and third-party outages where our change is not implicated (see `09_Third_Party_Outage_SOP.md`).

---

# 3. Roles

- **Decision Authority** — decides to roll back: the Incident Commander if an incident is declared; otherwise the On-call Engineer may decide alone for application and configuration rollbacks. Database rollback requires the Release Owner or Database Owner in addition.
- **Executor** — performs the rollback steps (on-call engineer or release engineer).
- **Verifier** — confirms health after rollback (may be the Executor; note it if so).
- **Communicator** — posts internal and external messages per `05_Incident_Communication_SOP.md`.

---

# 4. Prerequisites

- [ ] Previous known-good version identified (deploy log, artifact registry, or release tag).
- [ ] Rollback method for each layer confirmed (see section 7).
- [ ] Current state recorded: running version, last migration applied, current flag states — take a snapshot before touching anything.
- [ ] Incident channel open (or created) for coordination.
- [ ] For database rollback: backup or pre-change snapshot confirmed to exist and its timestamp recorded.

---

# 5. Procedure

## 5.1 Decision (target: within 5 minutes of suspicion)

1. Identify the suspect change: latest deploy, config change, flag change, or migration — check the change log for the last 60 minutes.
2. Confirm correlation: did degradation start within the change's rollout window?
3. Check severity of impact: errors, latency, failed transactions, data issues.
4. **Decision rule:**
   - If impact is user-visible and the suspect change is confirmed or strongly correlated → roll back immediately.
   - If impact is user-visible and correlation is uncertain → roll back (restore known good, then diagnose).
   - If impact is not user-visible and the change is needed for a fix in flight → you may hold with Incident Commander approval; document the decision.
5. Announce in the incident channel: "ROLLBACK decision: <service>, reason: <one line>, executor: <name>, ETA: <minutes>."

## 5.2 Application rollback

1. Trigger the deployment pipeline's rollback action targeting the previous version, or redeploy the last known-good artifact digest.
   - Command pattern: `<pipeline rollback command>` or `kubectl rollout undo deployment/<name> -n <ns>` (adapt to platform).
2. Verify all instances report the previous version:
   - Run: `<version check command>`
   - Expected: 100% of instances on `<previous version>`; no instances stuck.
3. Confirm background workers and consumers restarted on the previous version.

## 5.3 Configuration and feature-flag rollback

1. Revert the configuration change through the configuration pipeline (never hand-edit production config).
2. Set implicated feature flags to their pre-change states — record old and new states with timestamps.
3. If the platform supports it, verify config reload: `<config verification command>` or log line confirmation.
4. Configuration rollback can be executed in parallel with application rollback; do not serialize them if both are needed.

## 5.4 Database rollback

*Proceed only with the required approvals from section 3. Prefer backward-compatible application rollback over schema reversal when the schema change was additive.*

1. Confirm the down migration exists and has been tested: `<test evidence>`.
2. Confirm a backup or snapshot exists covering the pre-change state: record backup ID and timestamp.
3. If the migration is reversible and data-safe: run the down migration with the platform's migration tool:
   - Command pattern: `<tool> down --to <migration-id>`
   - Record start and end time.
4. If the migration is not safely reversible (destructive, long-running):
   - Stop. Do not improvise.
   - Restore from backup into a verification environment first if time allows, or apply compensating data fix under `Production_Data_Change_SOP.md`.
   - Escalate to Database Owner and Engineering Manager.
5. Verify schema state matches expectation:
   - Run: `<schema verification query>`
   - Expected: pre-change structure present; no orphaned objects.

## 5.5 Communication during rollback

1. Post start: "Rollback started for <service>: <from version> → <to version>. ETA <minutes>."
2. Post completion: "Rollback complete for <service>. Running <version>. Verification in progress."
3. Update status page if user-visible per `05_Incident_Communication_SOP.md`.
4. Notify stakeholders from the incident stakeholder list.

---

# 6. Verification

Rollback is complete only when all checks pass:

- [ ] Application reports previous version on all instances.
- [ ] Smoke tests pass (health, auth, one read, one write, one background job).
- [ ] Error rate and latency back to pre-change baseline for 10 consecutive minutes.
- [ ] Configuration and flags at pre-change states, recorded with timestamps.
- [ ] Database schema (if changed) verified against expected state.
- [ ] No data loss or corruption detected by verification queries (spot-check critical tables).
- [ ] Incident channel updated with verification results.

---

# 7. Post-Rollback Actions and Analysis

1. Keep the bad change out of main: revert the merge, or block re-deploy with a failing test that reproduces the issue.
2. Open a ticket: root cause of why the change passed CI and review but failed in production.
3. Update monitoring or tests so this class of failure is caught before deploy next time.
4. File action items with owners and dates; link them to the postmortem if severity warrants one (`09_Postmortem_Template.md`).
5. Record in the deploy log: rollback time, duration, cause, verification result.
6. Do not re-attempt the same deploy until: root cause known, fix tested, and Release Owner approves a new attempt.

---

# 8. Escalation

| Condition | Escalate to | Method | Time |
|---|---|---|---|
| Rollback cannot start within 10 minutes | On-call lead | Phone | Immediately |
| Rollback does not restore health within 15 minutes | Incident Commander; declare incident | Page + channel | Immediately |
| Database rollback blocked or unsafe | Database Owner + Engineering Manager | Page | Immediately |
| Data loss suspected at any point | Incident Commander + Security/Privacy | Page | Immediately |
| Unclear whether to roll back | On-call lead | Phone | Within 5 minutes of doubt |

---

# 9. Related Docs

- `01_Deployment_SOP.md` — forward deployment, abort triggers
- `03_Hotfix_SOP.md` — fixing forward instead of rolling back
- `05_Incident_Communication_SOP.md` — messaging
- `08_Production_Data_Change_SOP.md` — compensating data changes
- `17_Monitoring_Alert_Response_SOP.md` — alert-to-rollback path
- Deploy log: `<location>` · Incident channel: `<channel>`

---
END OF DOCUMENT
