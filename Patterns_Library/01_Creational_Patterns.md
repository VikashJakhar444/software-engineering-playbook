# CREATIONAL PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

Creational patterns decouple "what gets created" from "who creates it." Use them when construction logic is growing conditional, when objects have many optional parts, or when you need controlled instance lifecycles.

---

# 2. Singleton

**Intent:** Ensure exactly one instance of a class and provide a global access point.

**Context:** A process-wide resource that is genuinely singular: configuration loader, connection pool registry, metrics registry.

**Problem:** Global mutable state, hidden dependencies, and tests that cannot isolate instances.

**Solution:**

```python
class MetricsRegistry:
    _instance = None

    @classmethod
    def instance(cls) -> "MetricsRegistry":
        if cls._instance is None:
            cls._instance = cls()
        return cls._instance
```

**Consequences:**

- Gains: one instance, lazy initialization, single access point.
- Costs: hidden dependencies, test isolation problems, concurrency hazards during init, lifetime tied to the process.

**Verdict — often discouraged.** Prefer:

1. Dependency injection of a plain object (best default).
2. Module-level instance if the language makes modules natural (Go packages, Python modules).
3. Application-scoped container binding.

Use Singleton only when the instance is truly process-global infrastructure and injection is genuinely impractical.

**Anti-pattern link:** Singleton abuse → global state, testability collapse; see `24_Anti_Patterns.md`.

**Alternatives:** DI container, factory with cache, module namespace.

---

# 3. Factory Method

**Intent:** Delegate instantiation of a family of objects to a creator method, letting subclasses (or config) decide the concrete type.

**Context:** The concrete type depends on runtime data (protocol, region, file format) and call sites should not know it.

**Problem:** Call sites accumulating `if type == ...` construction chains that grow with every new variant.

**Solution:**

```python
def build_parser(fmt: str, config: dict) -> Parser:
    match fmt:
        case "csv":   return CsvParser(config)
        case "jsonl": return JsonlParser(config)
        case "parquet": return ParquetParser(config)
        case _: raise ValueError(f"unknown format: {fmt}")
```

**Consequences:**

- Gains: open for new variants, closed for call-site change, single place for construction policy.
- Costs: one indirection layer; the factory itself grows — migrate to a registry when variants exceed ~8.

**Example:** Serializer selection in an ingestion pipeline; notification channel selection (email/SMS/push).

**Anti-pattern link:** The growing `if/else` construction chain is the smell that motivates this pattern; a factory that itself becomes a 500-line `if` chain is the failure mode — switch to a registry map.

**Alternatives:** Registry/dispatch map, dependency injection with named bindings.

---

# 4. Abstract Factory

**Intent:** Provide an interface for creating families of related objects without specifying concrete classes.

**Context:** Products must be consistent within a family (UI kit for light/dark, cloud provider SDKs, storage backends).

**Problem:** Mixing members of different families (an S3 client with an Azure credential provider) produces subtle failures.

**Solution:**

```python
class CloudFactory(Protocol):
    def object_store(self) -> ObjectStore: ...
    def queue(self) -> Queue: ...
    def secrets(self) -> SecretStore: ...

class AwsFactory(CloudFactory):
    def object_store(self): return S3Store(...)
    def queue(self): return SqsQueue(...)
    def secrets(self): return SecretsManager(...)
```

**Consequences:**

- Gains: family consistency, swappable providers, test doubles per family.
- Costs: interface bloat when families grow; adding a product type touches every factory.

**When not to use:** If you need only one product type, Factory Method suffices.

**Anti-pattern link:** Prevents "mixed family" bugs; becomes ceremony when there is only one family forever.

**Alternatives:** Provider module with uniform interface, DI with tagged bindings.

---

# 5. Builder

**Intent:** Construct complex objects step by step, separating construction from representation.

**Context:** Constructors with many optional parameters (5+), or objects needing validation before they exist.

**Problem:** Telescoping constructors, positional parameter errors, partially-initialized objects escaping.

**Solution:**

```python
class QueryBuilder:
    def __init__(self, table: str):
        self._table = table
        self._filters: list[Filter] = []
        self._order: list[str] = []
        self._limit: int | None = None

    def where(self, expr) -> "QueryBuilder":
        self._filters.append(expr); return self

    def order_by(self, *cols) -> "QueryBuilder":
        self._order.extend(cols); return self

    def limit(self, n: int) -> "QueryBuilder":
        self._limit = n; return self

    def build(self) -> Query:
        if self._limit is not None and self._limit < 0:
            raise ValueError("limit must be >= 0")
        return Query(self._table, tuple(self._filters),
                     tuple(self._order), self._limit)
```

**Consequences:**

- Gains: readable call sites, validation at `build()`, immutable result.
- Costs: extra class; mutable intermediate state if not careful — return `self` from a builder that is discarded after `build()`.

**Rule:** prefer a builder when parameters ≥ 5 or when any validation must precede construction. Otherwise use named arguments.

**Anti-pattern link:** Builders that never validate, or builders whose intermediate object is shared across threads.

**Alternatives:** Named/default parameters, functional options pattern (Go), struct literals with defaults.

---

# 6. Prototype

**Intent:** Create new objects by cloning an existing instance (the prototype).

**Context:** Object initialization is expensive (large config, parsed templates) and new instances differ only slightly.

**Problem:** Re-running costly setup for each instance when most fields are identical.

**Solution:**

```python
base = DocumentTemplate(title="Invoice", styles=load_styles())
draft = base.clone()
draft.title = "Credit Note"
```

**Consequences:**

- Gains: cheap creation, preset configurations.
- Costs: shallow-copy bugs (shared mutable members), hidden provenance ("where did this come from?"), debugging difficulty.

**Rules:** deep-copy semantics must be explicit; document which fields are shared. Never use prototypes for objects with identity (entities with IDs).

**Anti-pattern link:** Shared mutable state via shallow copies — a classic source of cross-request contamination.

**Alternatives:** Factory with preset configs, immutable value objects with `with_*` methods.

---

# 7. Decision Table

| Situation | Pattern |
|---|---|
| One instance, process-wide infra | Singleton (reluctantly) or DI singleton scope |
| Type chosen at runtime from 2–8 variants | Factory Method / registry |
| Consistent multi-product family | Abstract Factory |
| 5+ optional parameters or pre-construction validation | Builder |
| Expensive setup, cheap copies | Prototype |
| Simple object, few fields | Plain constructor — no pattern |

---

END OF DOCUMENT