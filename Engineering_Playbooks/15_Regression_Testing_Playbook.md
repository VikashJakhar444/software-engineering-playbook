# REGRESSION TESTING PLAYBOOK

Version: 1.0
Status: Official
Phase: 4 — Engineering Playbooks
Authority: Mandatory

---

# 1. Trigger

A release candidate is assembled (Playbook 07), a high-risk PR is merged, or a production defect reveals a test gap. This playbook defines what regression risk means here, how tests are selected for a given change, how flaky tests are handled, and the gate that must pass before release.

---

# 2. Roles

- **Test Selector** — the engineer (often the PR author or Release Owner) who maps the change to the regression set.
- **Test Owner** — maintains a given test suite's reliability and runtime budget.
- **Release Owner** — enforces the gate (Playbook 07).

---

# 3. What Qualifies as Regression Risk

A change creates regression risk when it alters behavior that other code, users, or integrations depend on. Concrete triggers:

| Change type | Regression risk | Why |
|---|---|---|
| Shared library / internal package change | High | Every consumer inherits it |
| Database schema or query change | High | Silent data/behavior differences |
| Auth, permissions, or tenancy logic | Critical | Wrong access is a security incident |
| Payment, billing, or ledger logic | Critical | Direct financial impact |
| Public/internal API contract change | High | Consumers break in other teams' code |
| Config/feature-flag defaults | Medium | Behavior flips without a deploy |
| UI component used in > 3 screens | Medium | Visual/behavioral drift propagates |
| Error handling / retry / timeout paths | Medium | Failures only appear under load or outage |
| Purely additive, isolated, well-tested code | Low | Still tested, but selection can be narrow |
| Docs, comments, log wording | Minimal | Lint + build gate may suffice |

**Rule of thumb:** if you cannot name the three things most likely to break, you have not thought about regression risk yet — do that before selecting tests.

---

# 4. Test Selection

## 4.1 Selection procedure

1. **Identify blast radius.** List the modules, endpoints, schemas, and consumers touched by the diff (from the diff itself, CODEOWNERS, and the dependency graph).
2. **Choose the layers:**
   - **Layer 1 — Unit tests of changed code:** always. New logic covered per Playbook 04.
   - **Layer 2 — Integration tests of touched boundaries:** always for any change touching DB, external API, auth, or a shared package.
   - **Layer 3 — Contract tests:** when a consumer-facing contract changed (Playbook 13).
   - **Layer 4 — End-to-end / golden-path tests:** for critical paths (login, checkout, primary CRUD flow) when those paths' code or their dependencies changed.
   - **Layer 5 — Full suite:** required for releases regardless of diff size; required on PRs touching auth, payments, or shared libraries.
3. **Apply the selection table:**

| Diff contains | Minimum selection |
|---|---|
| Files under `auth/`, `payment/`, `permissions/` | Full suite on PR; full suite at release |
| Shared package (`libs/*`) change | Full suite on PR + consumer project builds |
| Single service, single module, no contract change | Layer 1 + 2 for that module + golden path at release |
| Schema migration | Migration tests + data reconciliation queries (Playbook 06/14) + full suite at release |
| Frontend component | Component tests + affected screen E2E + visual regression if baseline exists |
| Docs/comments only | Build + lint |

4. **Record the selection** in the PR or release record: which layers ran, which were deliberately skipped and why. Unrecorded skips are violations.

## 4.2 Test suite runtime budget

- PR-level selection: target < 10 minutes wall-clock; hard cap 20 minutes. Over cap → split the suite (parallelize, shard, or select smarter).
- Nightly full suite: target < 45 minutes; failures open tickets automatically.
- Release full suite: whatever it takes; it is a gate, not a budget item.

---

# 5. Flaky Test Handling

A flaky test is worse than no test: it trains everyone to ignore red.

## 5.1 Definition

A test is flaky if it passes and fails on the same code without changes, over a sample of ≥ 10 runs. One failure is a failure until proven otherwise; a test that "usually passes" is not green.

## 5.2 Response procedure

1. **On a PR:** if a test fails, the author reruns it once to gather data (same SHA, same environment). If it passes on rerun, it is quarantined immediately per Section 5.3 — the PR does not merge with a known flake left in the active set.
2. **Triage the cause** (common causes, in order):
   - Time dependence: sleep, timezone, "today" boundary, date-sensitive fixtures → inject a clock.
   - Order dependence: test pollution, shared fixtures, parallel execution races → isolate state.
   - External dependency: real network, real clock, real third party → stub or use a contract-test double.
   - Non-determinism: random data, map iteration order, port conflicts → seed randomness, sort, allocate ports dynamically.
   - Resource limits: shared DB/file/lock contention → give the test its own resource.
3. **Fix or quarantine the same day.** A flaky test does not sit in the suite waiting for a "someday" ticket without an owner.

## 5.3 Quarantine rules

- Quarantine = the test runs but does not gate merges (reported separately).
- Every quarantined test has: an owner, a root-cause hypothesis, and a due date ≤ 10 business days.
- Quarantine list is reviewed weekly. Count is tracked; a rising quarantine count is a quality regression reported at the retrospective (Playbook 18).
- Quarantined tests are re-activated only after: fixed, then 20 consecutive green runs on main.
- A test quarantined twice for the same root cause must be rewritten, not re-quarantined.

## 5.4 Prevention

- No `sleep`/`wait` for synchronization in new tests; use condition polling with a timeout.
- No dependence on execution order; each test sets up its own state.
- No real external calls in the PR gate suite.
- Randomized test order in CI to expose order dependence early.

---

# 6. Gate Before Release

The release gate passes only when all are true:

- [ ] Selection from Section 4 executed for this release; layers recorded.
- [ ] Zero failing tests in active (non-quarantined) suites.
- [ ] Quarantine list reviewed; no item past its due date without Engineering Lead acknowledgment.
- [ ] New tests added for every fix and feature in the release (spot-check: each `Fixed` changelog entry maps to a test or an explicit waiver).
- [ ] Critical-path E2E suite green on the release SHA in a production-like environment.
- [ ] Performance smoke on the top 3 endpoints within budget (Playbook 08) — or explicitly waived by Release Owner with rationale recorded.
- [ ] No test was skipped, `xit`-ed, or weakened to make the gate green. Skips in the release SHA are listed with justification; any unexplained skip is an automatic no-go.

**No-go handling:** the Release Owner does not ship. The failing tests are triaged as bugs (Playbook 02) with severity; fixes re-enter the gate. "It's probably unrelated" is not a pass criterion — prove it is unrelated (revert test, run against previous SHA) or fix it.

---

# 7. Continuous Improvement

1. **Coverage of critical paths** reviewed quarterly: every Sev-1/Sev-2 incident and every rollback must answer "why did our regression selection miss this?" If it did, the selection table in Section 4.1 gets a new row.
2. **Slow-test report** monthly: tests > 30 seconds listed with owners; parallelize or split.
3. **Flake rate** tracked weekly: target < 0.5% of runs; above 1% triggers a dedicated fix sprint item.
4. **Selection accuracy:** sample 10 releases per quarter; for each, check whether any post-release bug was in an area the selection could reasonably have covered. Misses update the table.

---

# 8. Escalation

| Condition | Escalate to | Time |
|---|---|---|
| Gate fails within 4 hours of the release window | Release Owner + Tech Lead: fix or slip | Before window closes |
| Full suite runtime exceeds 45 minutes nightly for 1 week | Test Owner proposes sharding/selection changes | Within 1 week |
| Quarantine count doubles in a month | Engineering Lead; allocate a fix sprint | Next sprint planning |
| Disagreement on whether a test is flaky vs a real failure | Treat as real failure until 10-run data proves flakiness; Tech Lead arbitrates | Same day |

---

# 9. Verification

- Selection recorded per release with layers and skip justification.
- Quarantine list current with owners and dates.
- Gate checklist complete on the release record.
- Flake and runtime metrics recorded monthly.

---
END OF DOCUMENT
