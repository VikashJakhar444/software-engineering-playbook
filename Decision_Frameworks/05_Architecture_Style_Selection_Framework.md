# ARCHITECTURE STYLE SELECTION FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Choose the architecture style — monolith, modular monolith, microservices, event-driven — from team size, scale, and coupling reality, not from résumé-driven design.

---

# 1. The Default

**Start with a well-structured monolith.**

Most systems that fail at scale fail at organizational complexity before they fail at technical scale. A modular monolith with clean boundaries buys90% of the benefits at20% of the operational cost — and preserves the option to split later along proven seams.

Microservices are an organizational and scaling response, not an aspiration.

---

# 2. Decision Inputs (Answer Honestly)

1. Team size now and at12 months? (shipping units)
2. Independent deploy needs: how often do teams need to release without coordinating?
3. Failure isolation: does one component's failure have to be contained?
4. Scale asymmetry: does one part need100× the resources of others?
5. Data ownership: can components own their data cleanly?
6. Ops maturity: do we have observability, CI/CD, and on-call capable of N services?
7. Regulatory/compliance: do components need separate audit or residency?

---

# 3. Style Screening

| Style | Choose when | Avoid when |
|---|---|---|
| Modular monolith (default) | Small/mid team, cohesive domain, early product | — always the starting point |
| Monolith (simple) | Very small team, prototype, unknown domain | Long-term complexity accrues without module discipline |
| Microservices | Proven scale need, team topology demands independent release, ops maturity exists | Team <20 engineers without platform investment; unclear domain boundaries |
| Event-driven (as style) | Reactive workflows, decoupled producers/consumers, audit-heavy processes | When you need synchronous clarity and simple debugging |
| Serverless/function-centric | Spiky workloads, minimal ops team, glue/integration work | Long-running stateful processes; heavy dependency cold-start sensitivity |

---

# 4. Microservice Gate (All Required)

Do NOT adopt microservices unless ALL are true:

- [ ] Domain boundaries are stable (they haven't churned for multiple quarters)
- [ ] Team topology maps to services (a team owns a service end-to-end)
- [ ] CI/CD deploys any service independently in <30 minutes
- [ ] Distributed tracing and centralized logging exist BEFORE the split
- [ ] Contract testing between services is in place
- [ ] The scaling/isolation benefit is quantified (numbers, not vibes)
- [ ] Someone owns the platform cost (who builds and runs the shared infra?)

Failing even one → modular monolith with defined module boundaries instead.

---

# 5. Boundary Definition (Applies to BOTH)

Whether monolith or services, define bounded contexts:

- Each module/service: one domain concept, one owner, explicit public interface.
- Data ownership: no cross-module table joins in the monolith (use interfaces); no shared databases in services.
- Communication: synchronous calls only across boundaries where necessary; events where the initiator doesn't need the answer.
- Enforce with: lint rules, dependency graphs, contract tests — boundaries decay without enforcement.

---

# 6. Comparison Criteria (for scoring)

| Criterion | Weight |
|---|---|
| Team topology fit |25 |
| Failure isolation / scale need (evidence-based) |20 |
| Operational cost vs team capacity |20 |
| Development speed today |15 |
| Evolution path (can we change course in12 months) |10 |
| Security/compliance boundaries |10 |

---

# 7. Migration Paths

- Monolith → services: split along EXISTING module boundaries that have proven stable; strangler pattern, one service at a time, with rollback at each step.
- Microservices → consolidated: legitimate outcome; merge when boundaries were wrong and coordination cost exceeds isolation benefit (it happens — record it as learning, not failure).
- Event-driven adoption: start with events for background workflows first; keep request/response where users wait.

---

# 8. ADR Contents

- Section2 answers
- Gate results (especially microservice gate)
- Weighted scores per style
- Chosen style + module/service boundary map
- Ops commitments it requires (tracing, CD, on-call)
- Revisit trigger: team size change, scale milestone, or12 months

---

# 9. Verification

- Boundary enforcement is automated (dependency check in CI) — not a wiki rule.
- Deploy independence demonstrated for the chosen granularity.
- On-call load measured at3 months: if service count made incidents worse, revisit.
- New engineer can state the architecture and ownership map after one reading.

---

END OF DOCUMENT
