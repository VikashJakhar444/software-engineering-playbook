# RELEASE MANAGEMENT PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A release window opens (calendar-driven) or an on-demand release is requested. This playbook governs versioning, candidate selection, rollout, and the go/no-go decision.

---

# 2. Release Models

| Model | Cadence | Use when |
|---|---|---|
| **Release train** | Fixed date, e.g. every Tuesday 10:00 UTC | Multiple teams, shared QA, regulated environments, high blast radius |
| **On-demand** | Merge-to-main → deploy on green | Single team, strong test suite, feature-flagged changes, mature CD |
| **Hotfix** | Immediate, bypasses train | Production user impact (Playbook 16) |

**Default:** on-demand for services with full CI coverage and feature flags; train for anything else. A team may mix: trains for the customer-facing app, on-demand for internal tools.

---

# 3. Versioning

- **Applications/services:** SemVer — `MAJOR.MINOR.PATCH`.
  - MAJOR: breaking change to an API or contract consumed by others.
  - MINOR: backward-compatible feature.
  - PATCH: backward-compatible fix.
- **Databases/migrations:** timestamped migration IDs, not SemVer.
- **Libraries:** SemVer with a published deprecation window (see Playbook 13, Section 8).
- **Build metadata:** `+<git-sha>` appended for traceability. Every deployed artifact is traceable to a commit.

**Rule:** The version in production must be resolvable to a git SHA, a build time, and a changelog entry within one query.

---

# 4. Changelog

- Maintained in `CHANGELOG.md`, human-written, grouped: `Added`, `Changed`, `Fixed`, `Deprecated`, `Removed`, `Security`.
- Entries are written at PR merge time by the author, not at release time by the Release Owner. The PR template includes a changelog line.
- Customer-visible entries use user language, not ticket IDs. Internal entries may reference ticket IDs.
- Security fixes are marked `Security` and are not published until the release ships (or a coordinated disclosure date passes).

**Release notes** = changelog section for the version range + known issues + rollout plan link.

---

# 5. Release Candidates (RC)

Required for: MAJOR version bumps, database migrations, anything touching payments/auth/PII, and any change the Release Owner flags as high risk.

1. RC is built from main after all intended PRs are merged.
2. RC deploys to staging and runs the full regression suite (Playbook 15).
3. RC soak: minimum 24 hours in staging with the team's own daily use, or 4 hours with a designated tester executing the critical paths.
4. RC is promoted, not rebuilt. The exact artifact moves from staging to production.
5. If the RC is rejected, fix on main, cut RC2. Never patch an RC in place.

---

# 6. Staged Rollout

Default rollout ladder (configurable per service, recorded in the service's runbook):

| Step | Audience | Hold | Exit criteria |
|---|---|---|---|
| 1 | Internal / dogfood | 1 hour | No S1/S2 defects; golden signals within budget |
| 2 | 5% of production traffic | 4 hours | Error rate delta < 0.5 pp; p95 delta < 10% |
| 3 | 25% | 12 hours (includes a peak-traffic window if possible) | Same as step 2 |
| 4 | 100% | — | 24-hour watch begins |

**Abort at any step:** error rate delta ≥ 1 pp, p95 latency delta ≥ 25%, any new S1/S2 signature, or any anomaly that cannot be diagnosed in 15 minutes. Abort = rollback (Playbook 16), not "watch it a bit longer."

Feature flags are the preferred rollout mechanism for functional changes; percentage rollout at the deploy level is for changes that cannot be flagged.

---

# 7. Go/No-Go Checklist

Run by the Release Owner at T-1 hour (train) or at deploy time (on-demand).

**Code and tests**
- [ ] All intended PRs merged; nothing merged after the candidate was cut without re-running the suite.
- [ ] CI green on the release SHA (build, unit, integration, lint, typecheck).
- [ ] Regression selection for this release executed and green (Playbook 15).
- [ ] RC soak complete with sign-off if RC was required.

**Risk**
- [ ] Migration steps reviewed with rollback scripts tested (Playbook 06) — or none.
- [ ] Feature flag states listed with intended final states.
- [ ] Rollback path known: previous version SHA and deploy command, tested within the last 30 days.
- [ ] Blast-radius assessment: which services/endpoints are affected.

**Operations**
- [ ] On-call aware of the release window; secondary on-call confirmed reachable.
- [ ] Golden-signal dashboards open for affected services during rollout.
- [ ] Status page and comms templates ready if customer impact is possible.
- [ ] Freeze on conflicting deploys (migrations, dependent services) confirmed.

**People**
- [ ] Release Owner named. Rollback Officer named for high-risk releases.
- [ ] Author of any risky PR available or explicitly handed off.

**No-go if any box is unchecked**, unless the Release Owner records a documented waiver with rationale. Waivers for test or rollback boxes are not permitted.

---

# 8. During Rollout

1. Deploy step 1. Announce in the release channel: version, steps, who is watching.
2. Watch the dashboards live for the first 15 minutes of each step.
3. Record step transitions with timestamps and observed metrics in the release record.
4. If an abort triggers, execute rollback (Playbook 16) and post the reason in the channel within 5 minutes.

---

# 9. After Release

1. Confirm step 4 complete; record final metrics at 1 hour and 24 hours.
2. Remove stale feature flags older than 30 days (tracked as tech debt if not removed).
3. Publish release notes.
4. Update the version dashboard: current prod SHA per service.
5. Close the release record with: version, SHA, rollout times, incidents (none expected), deviations.

---

# 10. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Go/no-go disagreement | Release Owner decides; Engineering Lead arbitrates | Within the window, decision ≤ 15 min |
| Rollout abort | Rollback Officer executes; Release Owner informed immediately | Immediate |
| Release blocked by an unmerged PR | PR's Tech Lead; if not resolved in 30 min, drop the PR from the release | 30 min |
| Train slips twice consecutively | Engineering Lead reviews whether the train cadence fits the team | Next train |

---

# 11. Verification

- Release record exists with: version, SHA, checklist completion, rollout step timestamps, final metrics.
- Changelog contains an entry for the version.
- Production dashboard shows the expected SHA.

---
END OF DOCUMENT
