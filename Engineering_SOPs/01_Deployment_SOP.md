# DEPLOYMENT SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# 1. Purpose

To deploy changes to production safely, repeatably, and reversibly, with verification at every stage and a defined abort point. This SOP prevents unverified code from reaching users and ensures every deploy is traceable to an approved change.

---

# 2. Scope

**Applies to:** all production application, service, and configuration deployments across all environments above staging.

**Does not apply to:** database schema migrations (see `Production_Data_Change_SOP.md`), infrastructure-as-code changes requiring Change Advisory review (see `Change_Advisory_SOP.md`), and emergency hotfixes (see `Hotfix_SOP.md` — which still performs sections 3–8 of this SOP).

---

# 3. Roles

- **Release Owner** — owns the go/no-go decision; confirms change approvals; declares deploy complete.
- **Deployer** — executes the deployment steps; reports results; stops on any abort trigger.
- **Verifier** — runs smoke tests and confirms health checks (may be the Deployer if independent verification is unavailable, which must be noted).
- **On-call Engineer** — monitors during the watch window; first responder if the deploy causes an incident.

---

# 4. Prerequisites

- [ ] Change approved per the team's merge rules (required approvals on the pull request).
- [ ] CI pipeline green on the exact commit being deployed (all tests, scans, build).
- [ ] Release notes drafted: `08_Release_Notes_Template.md`.
- [ ] Rollback plan known: previous artifact version identified and rollback procedure reviewed (`02_Rollback_SOP.md`).
- [ ] Database migrations compatible with both current and new application versions (expand-contract pattern) — or migration already applied separately.
- [ ] Feature flags for the change set to their intended initial state (default off for risky changes).
- [ ] Change window confirmed: no code freeze in effect; deploy window within allowed hours.
- [ ] Monitoring dashboards for the affected service open in a second screen.
- [ ] For high-risk changes: Change Advisory approval recorded.

**Abort before starting if:** CI is red on the target commit, rollback target is unknown, or a freeze is in effect without an approved exception.

---

# 5. Procedure

## 5.1 Pre-deploy checklist (Deployer)

1. Record the deploy in the deploy log: service, version, commit SHA, time, change ticket.
2. Confirm the artifact exists in the registry and its digest matches the build output.
   - Expected: digest printed by CI matches `docker inspect <image> --format='{{.Digest}}'` (or equivalent).
3. Confirm current production version and health:
   - Run: `<health check command or curl endpoint>`
   - Expected: 200 / `status: healthy`, current version = last known good.
4. Notify in `<deploy channel>`: "Deploying <service> <version> to production. Change: <ticket>. Window: <start–end>."
5. Confirm no active incident is open on the service (check incident channel and status page). If one is open, do not deploy — coordinate with the Incident Commander.

## 5.2 Staged deployment

*Deploy in stages. Never move to the next stage until the current stage's checks pass.*

**Stage 1 — Canary (5–10% of traffic or one instance)**

1. Trigger the deployment pipeline targeting the canary stage.
2. Wait for the rollout to complete; verify all canary instances report the new version.
   - Run: `<version check command>`
   - Expected: 100% of canary instances on `<new version>`.
3. Run smoke tests against the canary (section 5.4).
4. Watch canary metrics for at least 10 minutes: error rate, p95 latency, saturation.
   - Abort triggers: error rate exceeds baseline by >1 percentage point, p95 latency increases >20%, any new alert fires.

**Stage 2 — Production rollout**

1. If canary checks pass, promote the rollout to 100% of instances.
2. Confirm rollout completion: all instances on the new version, no instances stuck in rollout.
3. Run smoke tests against production endpoints (section 5.4).
4. Verify background workers and consumers restarted on the new version.

**Stage 3 — Post-rollout verification**

1. Confirm all health checks green across regions/zones.
2. Confirm queue depths and consumer lag are at baseline.
3. Confirm no new errors in the error dashboard for the service.
4. Confirm downstream integrations show no elevated error rates.

## 5.3 Configuration and flags

1. Apply any configuration changes required by this release through the configuration pipeline — never by hand-editing production config.
2. Enable feature flags per the rollout plan. Record flag states in the deploy log.
3. If flags must be changed post-deploy, record the change: who, when, flag, state.

## 5.4 Smoke tests

Run the standard smoke suite `<link to smoke suite>` covering:

1. Health endpoint returns 200.
2. Authentication flow completes (login or token issuance).
3. One critical read path returns correct data.
4. One critical write path succeeds end to end (or its safe equivalent in a test account).
5. Background job processes one item successfully.

Expected: all five pass. Any failure = abort trigger.

## 5.5 Monitoring watch window

1. Watch window: **30 minutes** for standard deploys, **2 hours** for high-risk or large-surface deploys.
2. Monitor: error rate, latency, saturation, business metric (orders, logins, messages), alert feed.
3. Record observations in the deploy log every 10 minutes during the window for high-risk deploys.
4. The Deployer or On-call Engineer remains reachable for the entire window.

---

# 6. Verification

The deploy is complete only when all of the following are true:

- [ ] 100% of instances report the target version.
- [ ] All smoke tests pass in production.
- [ ] Health checks green across all zones for 10 consecutive minutes.
- [ ] Error rate and latency at or better than pre-deploy baseline.
- [ ] No new alerts fired, or fired alerts resolved and explained.
- [ ] Feature flags in intended states, recorded.
- [ ] Deploy log entry complete (service, version, SHA, time, tester, result).
- [ ] Release owner declares: "Deploy complete — <service> <version>" in the deploy channel.

---

# 7. Rollback / Escalation

**Abort / rollback triggers (any one):**

- Smoke test failure that cannot be fixed within 10 minutes.
- Error rate exceeds baseline +1 percentage point for 5 minutes after promotion.
- p95 latency degrades >20% for 5 minutes.
- Data integrity concern of any kind.
- Any S1 or S2 alert attributable to the deploy.

**Actions on trigger:**

1. Deployer stops the rollout immediately; announces "ABORT deploy <service> <version>" in the deploy channel.
2. Execute `02_Rollback_SOP.md` within the target time of 10 minutes to last known good.
3. Re-run smoke tests against the rolled-back version.
4. If rollback does not restore health within 15 minutes, escalate to On-call lead and declare an incident per `05_Incident_Communication_SOP.md`.

**Escalation ladder:** Deployer → Release Owner (immediate) → On-call lead (within 15 min of failure) → Engineering Manager (within 30 min).

---

# 8. Related Docs

- `02_Rollback_SOP.md` — rollback procedure
- `03_Hotfix_SOP.md` — expedited path
- `08_Release_Notes_Template.md` — release documentation
- `12_Release_Cut_SOP.md` — how the release candidate was built
- `17_Monitoring_Alert_Response_SOP.md` — alert handling during watch window
- Deploy channel: `<channel>` · Deploy log: `<location>` · Dashboards: `<links>`

---
END OF DOCUMENT
