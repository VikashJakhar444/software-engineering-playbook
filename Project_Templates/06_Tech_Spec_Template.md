# TECHNICAL SPECIFICATION TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Document Control

| Field | Value |
|---|---|
| Feature / change | <name> |
| Version | 1.0 |
| Status | Draft / In Review / Approved |
| Author | <name> |
| Reviewers | <list> |
| Related PRD / RFC / ADR | <links> |
| Target milestone | <sprint / release> |
| Effort estimate | <person-days> |

*Use this template when implementation spans more than one pull request or touches more than one service. For a single small PR, a well-written pull request description is sufficient.*

---

# 2. Overview and Goals

<One paragraph: what is being built and why.>

**Goals**

- <goal>

**Non-goals**

- <non-goal>

**Success criteria**

- <observable outcome that proves the work is done>

---

# 3. Current Behaviour and Problem

*Describe what happens today, with references to code paths, tickets, or metrics. Include the specific pain: bug, latency, error rate, or missing capability.*

- Current code path: `src/...` / `service/...`
- Observed behaviour: <description>
- Problem: <why it must change>

---

# 4. Proposed Design

## 4.1 Design summary

<Paragraph plus diagram if useful.>

```mermaid
graph LR
  Client --> Gateway --> Service --> DB
```

## 4.2 Key decisions and rationale

| Decision | Rationale | Alternative rejected |
|---|---|---|
| <choice> | <why> | <alternative and why not> |

---

# 5. API Changes

| Method | Path | Change | Request | Response | Errors |
|---|---|---|---|---|---|
| POST | `/v1/resources` | New | See below | 201 + body | 400, 401, 409, 500 |

**Request example**

```json
{
  "field": "value"
}
```

**Response example**

```json
{
  "id": "res_123",
  "field": "value"
}
```

**Error contract**

| HTTP status | Code | When | Client action |
|---|---|---|---|
| 400 | `invalid_argument` | Validation failed | Fix payload |
| 409 | `conflict` | Duplicate resource | Refresh and retry |

Versioning and backward compatibility: <strategy, deprecation window>

---

# 6. Data Model Changes

## 6.1 Schema diff

```sql
-- Up migration
ALTER TABLE orders ADD COLUMN priority INTEGER NOT NULL DEFAULT 0;

-- Down migration
ALTER TABLE orders DROP COLUMN priority;
```

## 6.2 Entity description

| Table | Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|---|
| orders | priority | integer | No | 0 | <meaning> |

## 6.3 Migration plan

1. Apply backward-compatible migration first (additive only).
2. Deploy code that reads and writes the new field.
3. Backfill historical rows in batches of <N>.
4. Enforce constraints in a later release once backfill is verified.

Backfill volume: <rows>, estimated duration: <time>, batch size: <N>.

---

# 7. UI Changes

| Screen | Change | Components affected | States (empty, loading, error) |
|---|---|---|---|
| <page> | <change> | <component names> | <list> |
| | | | |

Design reference: <Figma link>
Accessibility notes: <keyboard, screen reader, contrast considerations>

---

# 8. Non-Functional Considerations

| Concern | Requirement | How met | How verified |
|---|---|---|---|
| Performance | <p95 target> | <index, cache, query change> | <benchmark test> |
| Security | <requirement> | <control> | <test / review> |
| Observability | <logs, metrics, traces> | <what is emitted> | <dashboard / alert> |
| Scalability | <load target> | <design choice> | <load test> |

---

# 9. Testing Plan

| Level | Scope | Cases | Owner | Automation |
|---|---|---|---|---|
| Unit | <modules> | <count / key cases> | <name> | Yes / No |
| Integration | <boundaries, DB, external APIs> | <cases> | <name> | Yes / No |
| End-to-end | <critical user flows> | <cases> | <name> | Yes / No |
| Performance | <scenarios> | <targets> | <name> | Yes / No |

*Link the detailed test plan if formal sign-off is required: `07_Test_Plan_Template.md` output.*

Edge cases to cover explicitly:

- <edge case>
- <edge case>

---

# 10. Rollout and Rollback

**Rollout**

| Step | Action | Gate |
|---|---|---|
| 1 | Deploy to staging | All tests pass |
| 2 | Enable flag for internal users | No errors for <period> |
| 3 | Enable for <percentage> | Error rate < threshold |
| 4 | Full enable | <criteria> |

**Rollback**

- Trigger conditions: <error rate, latency, business metric>
- Rollback method: <flag off / redeploy previous artifact / reverse migration>
- Estimated time to rollback: <minutes>
- Data rollback: <how to handle writes made during the window, or "n/a — additive only">

---

# 11. Effort and Schedule

| Task | Owner | Estimate (days) | Start | End |
|---|---|---|---|---|
| <task> | <name> | | | |
| <task> | | | | |
| Review and QA | | | | |
| **Total** | | **<days>** | | |

Risks to schedule:

| Risk | Probability | Mitigation |
|---|---|---|
| <risk> | H/M/L | <action> |

---

# 12. Open Questions

| # | Question | Owner | Needed by | Status |
|---|---|---|---|---|
| 1 | | | | Open |

---

# 13. Review Sign-off

| Role | Name | Decision | Date |
|---|---|---|---|
| Tech lead | | Approve / Reject | |
| QA lead | | Approve / Reject | |
| Security (if applicable) | | Approve / Reject | |
| Operations (if applicable) | | Approve / Reject | |

---

# 14. Self-Check Before Review

- [ ] API examples are copy-paste runnable.
- [ ] Migrations include down scripts and a backfill plan.
- [ ] Rollout has gates; rollback has a trigger and a time estimate.
- [ ] Every task has an owner and an estimate.
- [ ] No guidance comments or placeholders remain.

---
END OF DOCUMENT
