# DATA ACCESS PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

Patterns that isolate application code from persistence concerns and shape how data is read and written.

---

# 2. Repository

**Intent:** Provide a collection-like interface for aggregate access, hiding query details behind domain-oriented methods.

**Context:** Domain-driven designs; multiple persistence backends; need to unit-test domain logic without a database.

**Problem:** SQL scattered through services, persistence leaks into domain logic.

**Solution:**

```python
class OrderRepository(Protocol):
    def next_id(self) -> OrderId: ...
    def save(self, order: Order) -> None: ...
    def by_id(self, oid: OrderId) -> Order | None: ...
    def open_for_customer(self, cid: CustomerId) -> list[Order]: ...
```

**Consequences:**

- Gains: persistence isolation, testable domain, swappable storage.
- Costs: interface can grow into a query language (anti-pattern: "repository with 80 methods"); leaks of ORM lazy-loading.

**Rules:**

1. Methods express domain needs (`open_for_customer`), not table operations (`find_by_status_and_date`).
2. Repositories return domain objects, never ORM entities or rows.
3. One repository per aggregate, not per table.
4. Repository is not the place for business logic.

**Anti-pattern link:** "Generic repository" with `Get(specification)` — a query builder pretending to be a repository; use a query service instead.

---

# 3. Unit of Work

**Intent:** Maintain a list of objects affected by a business transaction and commit all changes as one atomic operation.

**Context:** Aggregates with multiple entity mutations per request; need for transactional boundaries outside the DB layer.

**Problem:** Multiple `save()` calls scattered, partial commits on mid-way failure.

**Solution:**

```python
class UnitOfWork:
    def __enter__(self):
        self.tx = db.begin()
        self.dirty: set[Entity] = set()
        return self
    def commit(self):
        for e in self.dirty: self.tx.merge(e)
        self.tx.commit()
    def __exit__(self, exc):
        if exc: self.tx.rollback()
```

**Consequences:**

- Gains: single commit point, clear transaction boundary, easy rollback.
- Costs: hidden flush order issues, longer transactions (lock duration), thread-scoped context surprises.

**Rules:**

1. One unit of work per request/command boundary.
2. Flush order must respect FK constraints — define it.
3. Never hold a unit of work across external HTTP calls (lock duration explodes).

**Anti-pattern link:** Session-per-connection held for the whole business conversation in a web request.

---

# 4. Data Mapper

**Intent:** Move data between objects and database rows with a dedicated mapper, keeping domain and schema independent.

**Context:** Rich domain models whose shape does not match tables (inheritance, value objects, normalization).

**Problem:** Active Record couples domain logic to persistence; hand-written JDBC/SQL mapping scatters.

**Consequences:**

- Gains: full domain freedom, schema freedom, mapping in one place.
- Costs: mapping code volume; must be maintained as either side changes.

**Rule:** use Data Mapper when the domain model is rich or the schema is shared by multiple applications.

**Alternatives:** ORM (automated mapper), Active Record for simple cases.

---

# 5. Active Record — Trade-offs

**Intent:** Each domain object wraps its own persistence (`order.save()`, `Order.find(id)`).

```python
class Order(ActiveRecord):
    def save(self): ...
    @classmethod
    def find(cls, id): ...
```

**Gains:** minimal boilerplate, fast for CRUD, intuitive for simple apps.

**Costs:**

- Domain logic and SQL coupled — hard to test without DB.
- Business logic migrates into models that also touch the DB.
- Cross-aggregate transactions hide in model methods.
- Schema changes ripple through every model.

**Verdict:** acceptable for internal tools, admin panels, scripts, and prototypes with simple data shapes. Not for rich domain logic or systems with multiple write models.

**Anti-pattern link:** Active Record models accumulating business workflows → anemic-but-chatty models and untestable rules; migrate hot paths to service + Data Mapper/Repository.

---

# 6. CQRS Overview

**Intent:** Separate the command (write) model from the query (read) model, each optimized for its job.

**Context:** Read and write shapes diverge (dashboards vs transactional writes), read-heavy load, or event-sourced writes.

**Levels of adoption:**

| Level | Description | When |
|---|---|---|
| 0 | Same model for both (status quo) | Most apps |
| 1 | Separate read DTOs/views, same DB | Different read shapes, still one store |
| 2 | Separate read store (denormalized, replica) | Scaling reads independently |
| 3 | Separate write store + event log + projections | Event sourcing, extreme scale |

**Consequences:**

- Gains: independent optimization, read scaling, write model stays clean.
- Costs: eventual consistency between sides, more infrastructure, dual-schema maintenance.

**Rules:**

1. Do not adopt Level 2+ for a CRUD app with low traffic — Level 1 covers most needs.
2. Communicate sync-ness to clients (read-your-writes guarantees).
3. Projections must be rebuildable from the write side/event log.

**Anti-pattern link:** CQRS without a consistency story — users see stale data with no explanation.

---

# 7. Read Replicas

**Intent:** Route read queries to one or more replicas of the primary database.

**Context:** Read:write ratios of 10:1+, reporting queries interfering with transactional writes.

**Rules:**

1. **Stale reads are possible** — any read-after-write that must be consistent goes to primary (session pinning or `consistency=strong` flag).
2. Replication lag must be monitored; alert when lag > 2 s (tune to workload).
3. Failover handling: on replica failure, reads fail over to primary with a latency warning.
4. Long analytical queries do not go to replicas serving user traffic — use a warehouse.

**Consistency decision table:**

| Read type | Target |
|---|---|
| Read-after-write (user's own data) | Primary |
| Public listing, feeds | Replica OK |
| Financial balance display | Primary |
| Analytics, exports | Warehouse |

**Anti-pattern link:** "Read your own writes" bugs — user creates an item, list page doesn't show it; fix with primary routing for that request class.

---

# 8. Decision Table

| Situation | Pattern |
|---|---|
| Rich domain, persistence isolation | Repository + Data Mapper |
| Transaction spanning multiple aggregates | Unit of Work |
| Simple CRUD, internal tool | Active Record |
| Reads diverge from writes | CQRS Level 1 → 2 → 3 by need |
| Read-heavy traffic | Read replicas + consistency rules |
| Shared query access without domain | Query service (not repository) |

---

END OF DOCUMENT