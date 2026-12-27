# TEST PLAN TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Document Control

| Field | Value |
|---|---|
| Release / Feature | <name and version> |
| Version of plan | 1.0 |
| Status | Draft / Approved / Completed |
| Test lead | <name> |
| Date created | <YYYY-MM-DD> |
| Related PRD / Tech Spec | <links> |

---

# 2. Scope

## 2.1 In Scope

- <feature, module, integration>
- <feature, module, integration>

## 2.2 Out of Scope

- <item> — reason: <why not tested here>

## 2.3 Risk Assessment

*Rank what can go wrong. High-risk areas receive deeper coverage and are listed first in the test design.*

| # | Area | Risk | Reason | Coverage level |
|---|---|---|---|---|
| 1 | <area> | High / Med / Low | <new code / money path / prior incidents> | Deep / Standard / Light |
| 2 | | | | |

---

# 3. Test Types and Coverage

| Test type | Objective | Scope | Automation | Owner | Target |
|---|---|---|---|---|---|
| Unit | Verify logic in isolation | All new business logic | Yes (CI) | Dev team | ≥80% of new lines |
| Integration | Verify boundaries: DB, queues, external APIs | All new interfaces | Yes (CI) | Dev team | All new contracts |
| End-to-end | Verify critical user journeys in a production-like environment | <list of journeys> | Yes (staging nightly) | QA | All Must stories |
| Performance | Verify latency and throughput targets | <workload profile> | Yes (scheduled) | QA / SRE | p95 < target |
| Security | Verify authn/authz and input handling | <scope> | Partial | Security | All auth paths |
| Accessibility | Verify WCAG conformance of new UI | <pages> | Partial | QA / Design | New screens |
| Manual exploratory | Find defects automation misses | <areas, time-boxed> | No | QA | <hours> |

---

# 4. Test Cases

*Reference acceptance criteria IDs from the Requirements Spec. Every Must requirement needs at least one passing test case.*

| TC ID | Requirement / AC | Title | Precondition | Steps | Expected result | Priority | Type | Status |
|---|---|---|---|---|---|---|---|---|
| TC-001 | FR-001 / AC-001 | <name> | <state> | 1...2...3 | <observable outcome> | P1 | E2E | Not run |
| TC-002 | FR-002 / AC-002 | | | | | P1 | Integration | Not run |
| TC-003 | NFR-001 | | | | | P2 | Performance | Not run |
| TC-101 | FR-003 / AC-003 | <negative case: invalid input rejected> | | | | P1 | Unit | Not run |

**Priority definitions:** P1 — blocks release; P2 — should pass before release; P3 — nice to have.

---

# 5. Test Data

| Data set | Purpose | Source | Refresh method | Contains PII? |
|---|---|---|---|---|
| <seed set> | <baseline scenarios> | <script / seed file> | <reseed command> | No |
| <edge cases> | <boundaries, empty, max values> | <script> | | No |
| <masked production copy> | <realistic volumes> | <anonymization pipeline> | | No — masked |

**Rule:** never use unmasked production personal data in non-production environments.

---

# 6. Environments

| Environment | Purpose | Version deployed | Data | Availability |
|---|---|---|---|---|
| Local | Developer iteration | Branch build | Seed | Always |
| Staging | Integration, E2E, UAT | RC build | Seed / masked | Always |
| Pre-production | Final verification | Release candidate | Production-like | As needed |

Environment issues blocking testing: <list, with owner>

---

# 7. Entry and Exit Criteria

## 7.1 Entry criteria (testing may start when all are true)

- [ ] Build passes CI on the release branch.
- [ ] Tech spec reviewed and approved.
- [ ] Test environments provisioned and accessible.
- [ ] Test data loaded and verified.
- [ ] Test cases reviewed and approved by the test lead.

## 7.2 Exit criteria (release may proceed when all are true)

- [ ] 100% of P1 test cases executed and passed.
- [ ] ≥95% of P2 test cases executed and passed; remaining failures have approved waivers.
- [ ] No open Severity 1 or Severity 2 defects.
- [ ] Severity 3 defects have agreed workarounds or fixes.
- [ ] Performance targets met with evidence attached.
- [ ] Regression suite green on the release candidate.
- [ ] Test lead and product owner signed section 11.

---

# 8. Schedule

| Activity | Start | End | Owner | Status |
|---|---|---|---|---|
| Test design and case review | | | | |
| Environment and data setup | | | | |
| Functional testing | | | | |
| Integration / E2E | | | | |
| Performance testing | | | | |
| Regression and sign-off | | | | |

---

# 9. Defect Management

**Severity definitions**

| Severity | Definition | Response time | Fix expectation |
|---|---|---|---|
| S1 | Data loss, security breach, core flow unusable, no workaround | Immediate | Same day; release blocker |
| S2 | Major function broken, workaround exists but poor | 1 business day | Before release |
| S3 | Minor function broken, acceptable workaround | 3 business days | Next release or this release if cheap |
| S4 | Cosmetic | Backlog | Backlog |

**Workflow:** Log → Triage (daily) → Assign → Fix → Verify → Close. Every defect records severity, environment, steps to reproduce, and expected vs actual result.

Defect metrics tracked: open by severity, fix turnaround, reopened rate.

---

# 10. Risks and Mitigations

| Risk | Probability | Impact | Mitigation | Contingency |
|---|---|---|---|---|
| Environment instability | H/M/L | | Dedicated env owner | Reduce scope to core flows |
| Late code delivery | | | Test harness ready before code | Parallel test on mocks |
| Data volume unrealistic | | | Generate synthetic load | Defer perf sign-off with waiver |

---

# 11. Sign-off

| Role | Name | Decision | Date | Comment |
|---|---|---|---|---|
| Test lead | | Approve / Reject | | |
| Tech lead | | Approve / Reject | | |
| Product owner | | Approve / Reject | | |

**Waivers granted (if any):** <defect ID, reason, approver, expiry>

---

# 12. Self-Check Before Approval

- [ ] Every Must requirement maps to at least one test case.
- [ ] Entry and exit criteria are objective and verifiable.
- [ ] Defect severities defined with response times.
- [ ] Test data contains no unmasked PII.
- [ ] Schedule has owners and dates.

---
END OF DOCUMENT
