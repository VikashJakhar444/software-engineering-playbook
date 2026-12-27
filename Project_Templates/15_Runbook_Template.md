# RUNBOOK TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Document Control

| Field | Value |
|---|---|
| Service / system | <name> |
| Runbook title | <condition it covers> |
| Version | 1.0 |
| Status | Draft / Active / Retired |
| Owner | <team> |
| Last reviewed | <YYYY-MM-DD> |
| Review cadence | Quarterly, or after any related incident |
| Linked alert(s) | <alert names / IDs> |

*One runbook per alertable condition. A runbook that covers five unrelated situations is five runbooks that will be wrong during an incident.*

---

# 2. Alerts Covered

| Alert name | Severity | Threshold / condition | Dashboard link |
|---|---|---|---|
| <alert> | S1 / S2 / S3 | <e.g., error_rate > 5% for 5 min> | <link> |
| <related alert> | | | |

**Alert description:** <one paragraph: what this alert means in plain language, and what it does NOT mean>

---

# 3. Preconditions

*State what must be true before acting. Reading this section during an incident should take under one minute.*

- Access required: <systems, roles, VPN>
- Tools: <kubectl / cloud console / SQL client / dashboards — with links>
- Notifications: <who to inform, channel>
- Known constraints: <e.g., deploys frozen until cause identified>

---

# 4. First Two Minutes (Triage)

1. Acknowledge the alert in the on-call tool.
2. Open the dashboard in section 2 and confirm the alert is real (not a monitoring artifact).
3. Determine blast radius: which regions, tenants, or user flows are affected.
4. Post an initial note in `<incident channel>`: alert name, suspected impact, that you are investigating.
5. If blast radius is customer-visible or growing, escalate per `Incident_Communication_SOP.md`.

---

# 5. Diagnosis Steps

*Ordered checks. Each step names the command or query and the expected result.*

1. **Check service health**

   ```bash
   <command, e.g., kubectl get pods -n <ns>>
   ```

   Expected: all pods `Running` / `Ready`. If not, note restart counts and events.

2. **Check recent changes**

   - Latest deploys: <link to deploy history>
   - Recent config changes: <link to change log>
   - Recent dependency or data changes: <link>

   If a change correlates with onset, proceed to section 6 mitigation "revert" path first.

3. **Check error logs**

   ```bash
   <command, e.g., logs query with request_id filter>
   ```

   Expected: error volume matches alert. Note the top error signature.

4. **Check dependencies**

   - Database: <connection count, slow queries dashboard>
   - Queue: <depth, consumer lag>
   - Upstream / third party: <status page link, latency dashboard>

5. **Check capacity**

   - CPU / memory / disk: <dashboard>
   - Rate limits or quotas: <where to look>

6. **Classify the cause**

   | Classification | Signature | Go to |
   |---|---|---|
   | Bad deploy | Errors began at deploy time | Section 6.1 |
   | Dependency failure | Upstream errors / timeouts | Section 6.2 |
   | Capacity / traffic | Saturation, queue growth | Section 6.3 |
   | Data problem | Validation / constraint errors | Section 6.4 |
   | Unknown | None of the above | Escalate per section 7 |

---

# 6. Mitigation Steps

## 6.1 Revert a bad deploy

1. Identify the last known good version: <deploy history link>.
2. Execute the rollback procedure: `Rollback_SOP.md` (app layer).
3. Verify: error rate returns to baseline within <N> minutes.
4. Announce mitigation in the incident channel.

## 6.2 Dependency failure or third-party outage

1. Confirm with the provider status page: <link>.
2. Enable the degradation path: <feature flag / fallback behaviour>.
3. Notify customers if user-visible: `Incident_Communication_SOP.md`.
4. Track provider recovery; do not resume full traffic until verified.

## 6.3 Capacity or traffic surge

1. Scale out: <exact command or console steps>.
2. If autoscaling is enabled, confirm it triggered: <how to verify>.
3. Apply load shedding / rate limit adjustment if documented: <steps>.
4. Set a reminder to scale back down after the event.

## 6.4 Data problem

1. Stop any failing writes: <how>.
2. Assess affected data scope: <query>.
3. Follow `Production_Data_Change_SOP.md` for any corrective write.
4. Do not delete data; quarantine and escalate.

---

# 7. Escalation

| Condition | Escalate to | Method | Time |
|---|---|---|---|
| Not mitigated within 15 minutes | On-call lead | Phone / page | Immediately at threshold |
| Suspected data loss or security issue | Incident Commander + Security | Page | Immediately |
| Customer-visible, unresolved > 30 min | Engineering Manager + Comms lead | `<channel>` | Immediately |
| Requires vendor engagement | Vendor contact <name / contract #> | <portal / phone> | Per contract SLA |

Escalation ladder reference: `OnCall_SOP.md` section on escalation.

---

# 8. Verification of Recovery

*Do not close the alert until every item passes.*

- [ ] Primary metric returned to baseline: <metric and threshold>
- [ ] Error rate < <threshold> for <10> consecutive minutes
- [ ] No new related alerts firing
- [ ] Customer-facing flow manually verified: <exact flow>
- [ ] Deploys / changes that were paused are re-enabled or explicitly deferred
- [ ] Incident note posted with resolution summary

---

# 9. Post-Resolution Actions

1. Update this runbook if any step was wrong, missing, or confusing.
2. If the incident meets severity criteria, open a postmortem: `09_Postmortem_Template.md`.
3. File action items for detection gaps with owners and dates.
4. Update the alert threshold if the alert was noisy or too late.

---

# 10. Related Documents and Links

- Dashboards: <primary>, <dependency>, <business metric>
- Alerts: <alert catalog entry>
- SOPs: `Deployment_SOP.md`, `Rollback_SOP.md`, `Incident_Communication_SOP.md`, `OnCall_SOP.md`
- Architecture: <link>
- Runbook history / review log:

| Date | Reviewer | Change |
|---|---|---|
| | | |

---
END OF DOCUMENT
