# REQUIREMENTS SPECIFICATION TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Document Control

| Field | Value |
|---|---|
| System / Feature | <name> |
| Version | 1.0 |
| Status | Draft / In Review / Baseline |
| Author | <name> |
| Approver | <name / board> |
| Baseline date | <YYYY-MM-DD> |
| Related PRD | <link> |

*The spec enters "Baseline" only after approval. After baseline, changes follow the change-control procedure in section 9.*

---

# 2. Purpose and Scope

## 2.1 Purpose

*State what this specification defines and which decisions it unlocks.*

<Purpose paragraph>

## 2.2 In Scope

- <system, module, or interface>
- <system, module, or interface>

## 2.3 Out of Scope

- <explicitly excluded item> — owned by <other spec / team>

## 2.4 Definitions

| Term | Definition |
|---|---|
| <term> | <precise definition used throughout this document> |
| <term> | |

---

# 3. Requirements Convention

Every requirement in this document follows a fixed format.

- **ID prefix:** `FR-` functional, `NFR-` non-functional, `IF-` interface, `DF-` data.
- **Numbering:** sequential and never reused. Retired IDs stay retired.
- **Priority:** MoSCoW — Must / Should / Could / Won't (this time).
- **Status:** Proposed / Accepted / Implemented / Verified / Retired.
- **Traceability:** each requirement links to a PRD story or goal, and later to a test case.

**Rule:** A requirement that cannot be verified by a test, an inspection, or a demonstration is not a requirement. Rewrite it.

---

# 4. Functional Requirements

*One row per requirement. Keep the wording testable and unambiguous: no "user-friendly", "fast", or "as appropriate".*

| ID | Requirement statement | Priority | Status | Source | Acceptance criteria |
|---|---|---|---|---|---|
| FR-001 | The system shall <action> for <actor> when <condition>. | Must | Proposed | PRD Story 1 | AC-001 |
| FR-002 | The system shall <action> and shall reject <condition> with error code <code>. | Must | Proposed | PRD Story 1 | AC-002 |
| FR-003 | The system shall <action> within <timeframe>. | Should | Proposed | PRD Story 2 | AC-003 |
| FR-004 | The system shall <action>. | Could | Proposed | PRD Story 3 | AC-004 |

---

# 5. Non-Functional Requirements

| ID | Category | Requirement | Target / SLO | Priority | Status |
|---|---|---|---|---|---|
| NFR-001 | Performance | <e.g., checkout API p95 latency under load> | <200 ms at 500 rps> | Must | Proposed |
| NFR-002 | Availability | <service uptime excluding planned maintenance> | <99.9% monthly> | Must | Proposed |
| NFR-003 | Scalability | <sustained load the system must handle> | <10k concurrent users> | Should | Proposed |
| NFR-004 | Security | <encryption, authn, authz requirement> | <TLS 1.2+, AES-256 at rest> | Must | Proposed |
| NFR-005 | Accessibility | <standard conformance> | <WCAG 2.1 AA> | Should | Proposed |
| NFR-006 | Recoverability | <RPO / RTO> | <RPO 15 min, RTO 1 h> | Must | Proposed |
| NFR-007 | Compatibility | <browsers, OS, clients supported> | <last 2 versions> | Could | Proposed |

---

# 6. Interface Requirements

| ID | Interface | Direction | Contract | Consumer | Status |
|---|---|---|---|---|---|
| IF-001 | <REST endpoint `/v1/...`> | Outbound | OpenAPI 3.0 | <team / client> | Proposed |
| IF-002 | <event topic `orders.created`> | Outbound | Avro schema <link> | <team> | Proposed |
| IF-003 | <inbound webhook from vendor> | Inbound | Vendor spec <link> | This system | Proposed |

---

# 7. Data Requirements

| ID | Entity | Key fields | Retention | Classification | Notes |
|---|---|---|---|---|---|
| DF-001 | <entity> | <fields> | <period> | Public / Internal / Confidential / PII | |
| DF-002 | | | | | |

Link to the full data dictionary: `<path to 18_Data_Dictionary_Template.md output>`

---

# 8. Acceptance Criteria Register

*Every FR maps to at least one acceptance criterion. Test cases in the Test Plan reference these IDs.*

| AC ID | Requirement ID | Given | When | Then | Test case ID |
|---|---|---|---|---|---|
| AC-001 | FR-001 | <precondition> | <action> | <observable outcome> | TC-001 |
| AC-002 | FR-002 | | | | TC-002 |
| AC-003 | FR-003 | | | | TC-003 |

---

# 9. Traceability Matrix

*This matrix proves nothing was dropped between product intent and test execution. Update it at every change.*

| PRD story / goal | Requirement ID | Test case ID | Status |
|---|---|---|---|
| Story 1 | FR-001, FR-002 | TC-001, TC-002 | Proposed |
| Story 2 | FR-003 | TC-003 | Proposed |
| Goal G1 | NFR-001 | TC-101 | Proposed |

---

# 10. Change Control After Baseline

1. Raise a change request naming the affected requirement IDs.
2. Assess impact on cost, schedule, and dependent requirements.
3. Approver decides: accept, reject, or defer.
4. Update the requirement row (new status), the traceability matrix, and the version number.
5. Notify all consumers of the affected interfaces within two working days.

Retired requirements: set Status to `Retired`, keep the row, and note the reason. Never delete the ID.

---

# 11. Assumptions, Constraints, Open Items

**Assumptions**

- <assumption>

**Constraints**

- <budget, regulatory, platform, or timeline constraint>

**Open items**

| # | Item | Owner | Needed by | Status |
|---|---|---|---|---|
| 1 | | | | Open |

---

# 12. Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Product owner | | Approve / Reject | |
| Technical lead | | Approve / Reject | |
| QA lead | | Approve / Reject | |

---

# 13. Self-Check Before Baseline

- [ ] Every requirement has a unique ID, a MoSCoW priority, and a status.
- [ ] Every requirement is testable (no vague adjectives).
- [ ] Every FR maps to an AC; every AC maps to a test case ID.
- [ ] Traceability matrix covers all PRD stories and goals.
- [ ] Non-functional targets are numeric.
- [ ] No placeholders or guidance comments remain.

---
END OF DOCUMENT
