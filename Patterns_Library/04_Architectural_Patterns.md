# ARCHITECTURAL PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

Architectural patterns shape the whole system: how code is partitioned, how dependencies flow, and how the system responds to change. Choose one deliberately per bounded context; mixing them without boundaries produces a big ball of mud (`24`).

---

# 2. Layered Architecture

**Intent:** Organize the system into horizontal layers (presentation → application → domain → infrastructure), each depending only on the layer below.

**Context:** CRUD-heavy business applications with clear request/response flows and a single deployment unit.

**Problem:** Business rules tangled with HTTP handlers and SQL, making either one untestable.

**Rules:**

1. Dependencies point downward only. Domain never imports infrastructure.
2. Each layer has its own types (DTO ≠ domain model ≠ persistence row).
3. Cross-layer calls go through the layer immediately below — no skipping.

**Consequences:**

- Gains: simple mental model, testable domain, technology swaps per layer.
- Costs: boilerplate pass-through code, temptation to leak DTOs upward, "anemic domain" if rules live in services.

**When it fits:** Internal admin tools, standard web apps, teams new to the codebase.

**Anti-pattern link:** Layers that skip dependencies ("controller talks directly to repository") — architecture erosion.

---

# 3. Hexagonal (Ports and Adapters)

**Intent:** Place the domain at the center; connect it to the outside world through ports (interfaces) implemented by adapters.

**Context:** Domain logic that must survive changes of UI, database, messaging, and third-party APIs.

**Problem:** Business rules coupled to frameworks, making the core untestable without them.

**Structure:**

```
[UI adapter] → port → [ DOMAIN ] ← port ← [DB adapter]
[CLI adapter] → port →         ← port ← [API client adapter]
```

**Consequences:**

- Gains: domain testable with in-memory adapters, multiple interfaces over one core, framework isolation.
- Costs: more interfaces and mapping code; small apps may find it heavy.

**Rules:**

1. Ports live in the domain layer; adapters outside it.
2. Domain types never appear on a port boundary — map explicitly.
3. One port per capability, not per vendor.

**When it fits:** Core business logic with more than one delivery mechanism, or when framework churn is expected.

**Anti-pattern link:** "Ports" that mirror vendor APIs 1:1 — adapters leaked into the domain.

**Alternatives:** Clean architecture (similar family), MVC with service layer for simpler apps.

---

# 4. Event-Driven Architecture

**Intent:** Model the system around the production, detection, and consumption of events rather than direct call chains.

**Context:** Decoupled domains, async workflows, fan-out to many consumers, audit-friendly flows.

**Problem:** Synchronous call graphs where every new consumer requires modifying the producer.

**Consequences:**

- Gains: loose coupling, natural audit trail, independent scaling of consumers.
- Costs: eventual consistency, harder tracing, schema evolution burden, duplicate delivery handling (`12`).

**Rules:**

1. Events are facts in past tense (`OrderPlaced`), not commands (`PlaceOrder`).
2. Consumers must be idempotent (`06` idempotency keys).
3. Do not use events for flows that require synchronous response.

**When it fits:** Order processing, notifications, search index updates, cross-domain integration.

**Anti-pattern link:** Distributed monolith via events — consumers coupled to producer payload shape; mitigate with versioned schemas (`11`).

**Details:** `11_Event_Driven_Patterns.md`, `12_Messaging_&_Queue_Patterns.md`.

---

# 5. Microkernel (Plugin Architecture)

**Intent:** Separate a minimal core from optional modules (plugins) loaded at runtime.

**Context:** Products with edition variants, extensibility requirements, or third-party extensions (browsers, IDEs, CMS, rule engines).

**Problem:** Features accumulating in the core, forcing every deployment to carry everything.

**Consequences:**

- Gains: extensibility, slim core, independent plugin development.
- Costs: plugin lifecycle management, version compatibility, security review of loaded code, harder debugging.

**Rules:**

1. Define a stable, versioned plugin API — breaking it breaks all plugins.
2. Plugins are sandboxed and explicitly permissioned.
3. Core never depends on any plugin.

**Anti-pattern link:** Plugins reaching into core internals (the API contract erodes in weeks).

---

# 6. Pipe-and-Filter

**Intent:** Structure a process as a chain of filters, each transforming data, connected by pipes.

**Context:** Data processing: ETL, media processing, build systems, request middleware, compilation.

**Problem:** Monolithic transform functions that are untestable and uncomposable.

**Consequences:**

- Gains: composability, per-stage testing, parallelizable stages, clear data contracts.
- Costs: serialization overhead between stages, intermediate data volume, error handling across stages.

**Rules:**

1. Each filter does one transformation with a defined input/output contract.
2. Filters are stateless where possible; state lives in explicit stores.
3. Backpressure must be defined between stages (`22`).

**When it fits:** Streaming and batch data flows; less suitable for chatty interactive transactions.

**Anti-pattern link:** "Smart pipe" — filters that reach back upstream or share hidden state.

---

# 7. Serverless

**Intent:** Run event-driven functions managed by a platform, scaling per invocation and billing per execution.

**Context:** Spiky or unpredictable workloads, glue between managed services, scheduled jobs.

**Problem:** Over-provisioned always-on services for workloads that run minutes per day.

**Consequences:**

- Gains: zero ops for scale, per-invocation cost, auto-scaling.
- Costs: cold starts, execution time limits, distributed debugging, vendor coupling, chatty workflows become expensive.

**Rules:**

1. Functions are stateless; state in external stores.
2. Keep functions short-lived; orchestrate long workflows with a workflow engine (`06` Saga), not nested function calls.
3. Version dependencies carefully — cold-start size matters.
4. Design for idempotency; retries are platform default behavior.

**Anti-pattern link:** "Serverless monolith" — a 2000-line function that should be a service; or nanofunctions with 10 hops per user action.

---

# 8. Decision Table

| Primary need | Pattern |
|---|---|
| Simple business app, single deployable | Layered |
| Domain must survive UI/DB/infra churn | Hexagonal |
| Async decoupling, many consumers | Event-Driven |
| Extensible product with third-party modules | Microkernel |
| Sequential data transformation | Pipe-and-Filter |
| Spiky, stateless, glue workloads | Serverless |

---

# 9. Selection Procedure

1. List top three forces (team size, change rate, deployment model, consistency needs).
2. Eliminate patterns violating a hard constraint (e.g., strong consistency rules out naive event-driven).
3. Pick the simplest remaining pattern.
4. Document the choice and its rejected alternatives in the design doc.
5. Revisit when a force changes materially — not on framework fashion.

---

END OF DOCUMENT