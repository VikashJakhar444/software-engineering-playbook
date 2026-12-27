# PATTERNS LIBRARY INDEX

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

This library is the canonical reference for design patterns used across our systems. Each pattern entry is a decision aid, not an academic exercise.

A pattern is worth writing down only when it captures a recurring trade-off that engineers otherwise get wrong.

---

# 2. Anatomy of a Pattern Entry

Every pattern in this folder uses the same structure:

| Field | Content |
|---|---|
| Intent | One sentence: what problem, in one line |
| Context | Preconditions — when this is even relevant |
| Problem | The forces and constraints in conflict |
| Solution | The structure, with a code sketch |
| Consequences | What you gain, what you pay |
| Example | A concrete use from our codebase or a canonical case |
| Anti-pattern link | The failure mode it prevents or that it becomes when misapplied |
| Alternatives | Patterns considered and why they lost |

An entry missing any field is incomplete and must not be merged.

---

# 3. How to Choose a Pattern

Procedure:

1. **Name the forces.** Write down the two or three constraints in tension (e.g., "consistent writes" vs "available writes").
2. **Classify the problem.** Creational (construction), structural (composition), behavioral (interaction), architectural (system shape), operational (runtime failure modes).
3. **Check the index below** for candidates in that class.
4. **Read the Consequences section first.** If the costs are unacceptable in your context, discard the pattern even if the intent matches.
5. **Prefer the simplest pattern that resolves the forces.** Patterns are a cost, not a goal.
6. **Record the choice** in the design doc with a one-line rationale ("Chose Outbox over 2PC because…").

Decision heuristics:

- One implementation, many variants → Factory or Strategy.
- Cross-cutting concern wrapping behavior → Decorator or Middleware.
- Something must happen when state changes → Observer or Event.
- Work must survive process death → durable queue + idempotency, not in-memory structures.
- Latency/failure of a dependency threatens the caller → Circuit Breaker + Fallback (see `10_Resilience_Patterns.md`).
- You are about to subclass for the third time → Template Method or Strategy, then stop.

---

# 4. Pattern vs Anti-Pattern

A pattern is a proven solution under stated forces. An anti-pattern is a recurring solution that looks attractive and causes harm.

Every pattern links to the anti-pattern it prevents (`24_Anti_Patterns.md`). Several anti-patterns are "pattern applied without the forces" — e.g., Singleton without a lifecycle reason, premature abstraction without a second consumer.

Rule: if you cannot state the forces, do not apply the pattern.

---

# 5. Index — Patterns by File

| File | Coverage |
|---|---|
| `01_Creational_Patterns.md` | Singleton, Factory, Abstract Factory, Builder, Prototype |
| `02_Structural_Patterns.md` | Adapter, Decorator, Facade, Proxy, Composite, Bridge |
| `03_Behavioral_Patterns.md` | Observer, Strategy, Command, State, Template Method, Chain of Responsibility, Iterator |
| `04_Architectural_Patterns.md` | Layered, Hexagonal, Event-Driven, Microkernel, Pipe-and-Filter, Serverless |
| `05_Concurrency_Patterns.md` | Producer-Consumer, Worker Pool, Reader-Writer Lock, Actor, Future/Promise, double-checked locking |
| `06_Distributed_Systems_Patterns.md` | Saga, 2PC, Outbox, Idempotency keys, cross-service Chain of Responsibility, Circuit Breaker |
| `07_API_Design_Patterns.md` | Naming, pagination, filtering, sparse fieldsets, HATEOAS, versioning, error envelope |
| `08_Data_Access_Patterns.md` | Repository, Unit of Work, Data Mapper, Active Record, CQRS, read replicas |
| `09_Error_Handling_Patterns.md` | Error codes vs exceptions, envelope, bulkhead, fail-fast, degradation, translation |
| `10_Resilience_Patterns.md` | Retry, Circuit Breaker, Bulkhead, Timeout budget, Fallback, Rate Limiting |
| `11_Event_Driven_Patterns.md` | Event sourcing, pub/sub vs queue, schema versioning, ordering, eventual consistency |
| `12_Messaging_&_Queue_Patterns.md` | FIFO, DLQ, poison message, priority, delivery semantics, fan-out, competing consumers |
| `13_Caching_Patterns.md` | Cache-aside, write-through, write-behind, invalidation, stampede, key design |
| `14_Search_Patterns.md` | Inverted index, indexing pipeline, fuzzy, faceting, reindexing |
| `15_Authentication_Patterns.md` | Session vs JWT, OAuth2, OIDC, passwordless, MFA, refresh |
| `16_Authorization_Patterns.md` | RBAC, ABAC, ReBAC, policy engines, least privilege |
| `17_Frontend_State_Patterns.md` | State tiers, container/presentational, optimistic updates, server cache, form state |
| `18_UI_Interaction_Patterns.md` | Optimistic UI, skeletons, infinite scroll, command palette, DnD, undo |
| `19_Forms_&_Validation_Patterns.md` | Validation split, schemas, error disclosure, async validation, multi-step |
| `20_Testing_Patterns.md` | Page Object, fixtures, builders, snapshots, contracts, hermetic, pyramid |
| `21_Observability_Patterns.md` | Structured logs, correlation IDs, metric cardinality, spans, SLI/SLO/SLA |
| `22_Scaling_Patterns.md` | Horizontal/vertical, sharding, replicas, load shedding, backpressure, leveling |
| `23_Microservices_Patterns.md` | Discovery, gateway, sidecar, mesh, DB-per-service, distributed transactions |
| `24_Anti_Patterns.md` | God object, golden hammer, copy-paste, premature abstraction, mud, premature optimization, temporary code, lock-in |

---

# 6. Cross-References

- Resilience details for distributed services: `06` ↔ `10`.
- Event ordering and queue semantics: `11` ↔ `12`.
- Caching with scaling: `13` ↔ `22`.
- Error envelope shared by API and error handling: `07` ↔ `09`.
- Authorization checks in API layer: `16` ↔ `07`.

---

# 7. Maintenance Rules

1. New entries require: intent, context, problem, solution sketch, consequences, example, anti-pattern link, alternatives.
2. Entries are reviewed quarterly for staleness against the current stack.
3. Patterns no longer used in the codebase are marked `DEPRECATED` with a successor link, not deleted.
4. No entry may recommend a pattern our platform team has explicitly banned without documenting the ban exception.

---

END OF DOCUMENT