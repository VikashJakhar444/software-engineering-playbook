# ARCHITECTURE DOCUMENT TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# 1. Document Control

| Field | Value |
|---|---|
| System / Initiative | <name> |
| Version | 1.0 |
| Status | Draft / In Review / Approved |
| Author | <name> |
| Reviewers | <list> |
| Approver | <Architecture Board / CTO> |
| Last updated | <YYYY-MM-DD> |
| Related RFC / ADRs | <links> |

---

# 2. Context

## 2.1 Business Context

*Explain in one paragraph why this system exists and which business capability it serves. Reference the PRD or strategy document.*

<Business context paragraph>

## 2.2 Technical Context

*Describe the current state: what exists today, what constrains the design, and what is changing.*

- Existing systems affected: <list>
- Technology constraints: <list>
- Integration points: <list>
- Scale expectations: <numbers>

## 2.3 Glossary

| Term | Meaning |
|---|---|
| <term> | <definition> |

---

# 3. Goals and Non-Goals of the Architecture

**Goals**

- G1: <e.g., support 10x growth without redesign>
- G2: <e.g., reduce deploy blast radius to one service>
- G3: <e.g., meet SOC 2 evidence requirements>

**Non-goals**

- NG1: <e.g., multi-region active-active in this phase>
- NG2: <e.g., replacing the billing system>

---

# 4. Stakeholders

| Stakeholder | Role | Interest | Engagement |
|---|---|---|---|
| <team / person> | Decision maker | <what they care about> | Approve |
| <team / person> | Maintainer | <day-to-day impact> | Consult |
| <team / person> | Consumer | <dependency> | Inform |

---

# 5. Architecture Views

*Use the C4 model. Start at Level 1 and only descend where a reader needs detail. Diagrams may be Mermaid, images, or links to the diagram source — the source must be editable by the team.*

## 5.1 Level 1 — System Context

*The system as a black box, its users, and its neighbors. One diagram, minimal boxes.*

```mermaid
graph LR
  User["User / Client"] --> System["<System Name>"]
  System --> ExtA["<External system A>"]
  System --> ExtB["<External system B>"]
  Admin["Administrator"] --> System
```

| Neighbor | Interaction | Protocol | Data exchanged |
|---|---|---|---|
| <user> | <what they do> | <HTTPS / gRPC> | <payload> |
| <external system> | <purpose> | <REST / queue> | <payload> |

## 5.2 Level 2 — Container View

*Major deployable units: web app, mobile, API, databases, queues, caches. One diagram plus a table of responsibilities.*

```mermaid
graph TB
  Web["Web App (SPA)"] --> API["API Service"]
  Mobile["Mobile App"] --> API
  API --> DB[("Primary DB")]
  API --> Cache[("Cache")]
  API --> Queue[["Message Queue"]]
  Worker["Worker Service"] --> Queue
  Worker --> DB
```

| Container | Responsibility | Technology | Scaling | Data owned |
|---|---|---|---|---|
| API Service | <responsibility> | <stack> | <horizontal / vertical> | <none / datastore> |
| Primary DB | <data owned> | <engine> | <replication / shard> | <entities> |

## 5.3 Level 3 — Component View

*Decompose the container where design decisions live. Include only components a reader must understand to change the system safely.*

```mermaid
graph TB
  Router["API Router"] --> Auth["Auth Component"]
  Router --> Orders["Orders Component"]
  Router --> Billing["Billing Component"]
  Orders --> Repo["Repository Layer"]
  Repo --> DB[("Primary DB")]
  Billing --> Payments["Payment Gateway Adapter"]
```

| Component | Responsibility | Key interfaces | Owner |
|---|---|---|---|
| Auth Component | <responsibility> | <methods / events> | <team> |
| Orders Component | | | |

## 5.4 Data View (optional but recommended)

- Data stores: <list with classification>
- Data flow: <where data originates, transforms, and rests>
- Retention and residency: <constraints>

---

# 6. Decision Summary

*One line per major decision. Link each to its full ADR. This table is the map; ADRs are the territory.*

| # | Decision | Rationale (one line) | ADR |
|---|---|---|---|
| D1 | <e.g., Postgres over DynamoDB for relational workload> | <reason> | ADR-014 |
| D2 | <e.g., synchronous REST between A and B> | <reason> | ADR-015 |
| D3 | | | |

---

# 7. Cross-Cutting Concerns

## 7.1 Security

- Authentication: <mechanism>
- Authorization: <model, e.g., RBAC with resource scopes>
- Data protection: <encryption in transit / at rest, key management>
- Threat model reference: <link>

## 7.2 Observability

- Logging: <standard, fields, retention>
- Metrics: <golden signals tracked, dashboards>
- Tracing: <sampling, propagation standard>
- Alerting: <link to alert catalog>

## 7.3 Reliability

- Failure modes and mitigations: <table>
- Retry, timeout, and circuit-breaker policy: <summary>
- Backup and restore posture: <link to Backup SOP>

## 7.4 Performance and Scaling

- Expected load: <numbers>
- Bottlenecks identified: <list>
- Scaling strategy: <horizontal / read replicas / caching>

## 7.5 Compliance and Privacy

- Regulations in scope: <GDPR / HIPAA / PCI / SOC 2>
- Data classification handling: <summary>
- Evidence and audit trail: <where recorded>

---

# 8. Risks and Mitigations

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R1 | <risk> | H / M / L | H / M / L | <action> | <name> |
| R2 | | | | | |
| R3 | | | | | |

---

# 9. Evolution and Open Questions

*Architecture documents are living. State what would trigger a revision.*

Revision triggers:

- A decision in section 6 is reversed.
- Load exceeds stated expectations by 2x.
- A new regulatory requirement applies.

Open questions:

| # | Question | Owner | Needed by |
|---|---|---|---|
| 1 | | | |

---

# 10. Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Technical lead | | Approve / Reject | |
| Security | | Approve / Reject | |
| Architecture Board | | Approve / Reject | |

---

# 11. Self-Check Before Review

- [ ] Context, container, and component views present with editable diagram sources.
- [ ] Every major decision links to an ADR.
- [ ] Cross-cutting concerns all addressed, including security and observability.
- [ ] Risks have owners and mitigations.
- [ ] No guidance comments or placeholders remain.

---
END OF DOCUMENT
