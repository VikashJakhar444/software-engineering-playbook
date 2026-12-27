# BEHAVIORAL PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

Behavioral patterns manage algorithms, responsibilities, and communication between objects. Use them when control flow, rules, or reactions to state changes are hardcoding complexity.

---

# 2. Observer

**Intent:** Define a one-to-many dependency so that when one object changes state, all dependents are notified automatically.

**Context:** Multiple react to a single event (UI updates, cache invalidation, audit logging, metrics).

**Problem:** The subject accumulating direct calls to every consumer, coupling it to all of them.

**Solution:**

```python
class OrderSubject:
    def __init__(self): self._obs: list[Callable[[OrderEvent], None]] = []
    def subscribe(self, fn): self._obs.append(fn); return lambda: self._obs.remove(fn)
    def publish(self, ev: OrderEvent):
        for fn in list(self._obs): fn(ev)
```

**Consequences:**

- Gains: subject independent of consumers, dynamic subscription, broadcast.
- Costs: notification order undefined, exceptions in one observer can break others (isolate with try/except per observer), memory leaks if unsubscribe is forgotten.

**Rules:**

1. Isolate observer failures; log and continue (or collect errors).
2. Document ordering guarantees — if order matters, it is not Observer, it is a pipeline.
3. For cross-process consumers, this becomes an event bus (`11_Event_Driven_Patterns.md`).

**Anti-pattern link:** Observer chains that become an implicit, untraceable control flow ("who calls this?"). Prefer explicit pipelines for core business flows.

**Alternatives:** Event bus, pub/sub, direct calls when there is exactly one consumer.

---

# 3. Strategy

**Intent:** Define a family of interchangeable algorithms and make them selectable at runtime.

**Context:** Multiple algorithms for the same task (pricing rules, sorting, compression, retry policies, validation sets).

**Problem:** Algorithm selection scattered as conditionals, or subclasses per algorithm.

**Solution:**

```python
class PricingStrategy(Protocol):
    def price(self, cart: Cart) -> Money: ...

class DefaultPricing:
    def price(self, cart): return cart.subtotal

class VolumePricing:
    def __init__(self, threshold: int, rate: float): ...
    def price(self, cart): ...

class Checkout:
    def __init__(self, pricing: PricingStrategy): self._p = pricing
```

**Consequences:**

- Gains: open/closed, unit-test each algorithm in isolation, runtime selection.
- Costs: clients must know which strategy to pick; small strategies may be overkill (a function value often suffices).

**Rule:** start with a function parameter. Promote to a Strategy class only when the algorithm needs state or multiple methods.

**Anti-pattern link:** Strategy classes that only wrap a single `if` — over-engineering; or the strategy chosen by a 40-line conditional in the caller — move selection to a registry.

**Alternatives:** Function/callback, Table-driven dispatch, Policy engine for authorization (`16`).

---

# 4. Command

**Intent:** Encapsulate a request as an object, enabling queuing, logging, undo, and parameterization.

**Context:** Undo/redo, job queues, transactional operation logs, macro recording.

**Problem:** Operations as raw function references — cannot be stored, reordered, serialized, or undone.

**Solution:**

```python
class Command(Protocol):
    def execute(self) -> None: ...
    def undo(self) -> None: ...

class RenameFile:
    def __init__(self, fs, path, new): self.fs, self.path, self.new = fs, path, new
    def execute(self): self.old = self.fs.read(self.path); self.fs.write(self.path, self.new)
    def undo(self): self.fs.write(self.path, self.old)
```

**Consequences:**

- Gains: undo, queueing, audit trail, delayed execution, composite commands.
- Costs: one class per operation, state management for undo (memory), serialization burden if commands cross processes.

**Rule:** use Command when you need history or scheduling. For simple callbacks, a closure is enough.

**Anti-pattern link:** Commands that capture huge object graphs as state (memory blowup); keep payloads small and reference by ID.

**Alternatives:** Closures, event sourcing (`11`) when the log is the source of truth.

---

# 5. State

**Intent:** Allow an object to alter its behavior when its internal state changes, as if its class changed.

**Context:** Explicit lifecycles: order (draft→paid→shipped→closed), connection (connecting→open→closing), job (queued→running→failed).

**Problem:** Methods full of `if state == ...` that grow combinatorially and allow illegal transitions.

**Solution:**

```python
class Order:
    def __init__(self): self._state = Draft(self)

    def pay(self, payment): self._state.pay(payment)   # delegates
    def ship(self, carrier): self._state.ship(carrier)

class Draft:
    def pay(self, order, payment): ...
        order._state = Paid(self.ctx)
    def ship(self, order, carrier): raise InvalidTransition("draft cannot ship")
```

**Consequences:**

- Gains: transitions localized, illegal operations raise errors, behavior per state readable.
- Costs: one class per state, state explosion when dimensions multiply (use a table-driven FSM instead).

**Rule:** model only states that change behavior. If two "states" behave identically, merge them.

**Anti-pattern link:** The mega-`if` on status fields (a form of God object logic, `24`) — the smell that motivates State.

**Alternatives:** Table-driven transition map, state machine library, enum + switch for ≤3 states.

---

# 6. Template Method

**Intent:** Define the skeleton of an algorithm in a base class, deferring some steps to subclasses.

**Context:** Fixed workflow with variation points: data import (read→validate→transform→write), report generation, test setup.

**Problem:** Copy-pasted workflow structure across variants, diverging over time.

**Solution:**

```python
class ImportPipeline:
    def run(self, source) -> Result:
        raw = self.read(source)
        clean = self.validate(raw)
        out = self.transform(clean)
        return self.write(out)

    def validate(self, rows):  # default impl, overridable
        return [r for r in rows if r.is_valid()]
```

**Consequences:**

- Gains: workflow consistency, variation in one place, easy to add steps.
- Costs: fragile base class — changing the skeleton breaks subclasses; less flexible than Strategy for runtime variation.

**Rule:** keep the skeleton stable, expose hooks with default implementations, document which hooks are optional.

**Anti-pattern link:** Subclasses overriding the skeleton itself (breaking the template) — at that point, use composition (Strategy) instead.

**Alternatives:** Strategy (compose the varying step), pipeline/middleware.

---

# 7. Chain of Responsibility

**Intent:** Pass a request along a chain of handlers until one handles it.

**Context:** Middleware pipelines, support ticket routing, validation stages, logging levels, HTTP handlers.

**Problem:** A single handler that conditionally invokes a sequence of sub-handlers in fixed order with tangled control flow.

**Solution:**

```python
class Handler(Protocol):
    def set_next(self, h) -> Handler: ...
    def handle(self, req: Request) -> Response | None: ...

# Or the flatter form used in practice:
def pipeline(*middleware):
    def wrap(handler):
        for mw in reversed(middleware):
            handler = mw(handler)
        return handler
    return wrap
```

**Consequences:**

- Gains: sender decoupled from receivers, dynamic ordering, easy to insert steps.
- Costs: request may fall through the entire chain (debugging "why did nothing handle it?"), performance if chains are long.

**Rules:**

1. Every chain must terminate with a explicit default handler or a documented fall-through error.
2. Keep chains short (<8) and order explicit.
3. Cross-service chaining becomes distributed request routing (`06`).

**Anti-pattern link:** "Hidden handler" — a chain where nobody can tell who processes a request; mitigate with chain documentation and tracing.

**Alternatives:** Pipeline/middleware (flatter, preferred in web frameworks), direct dispatch.

---

# 8. Iterator

**Intent:** Provide a way to access elements of a collection sequentially without exposing its representation.

**Context:** Traversing custom collections (trees, lazy streams, database cursors, paginated APIs).

**Problem:** Collection internals leaked; traversal logic duplicated at every call site.

**Solution:**

```python
class TreeIterator:
    def __init__(self, root): self.stack = [root] if root else []
    def __iter__(self): return self
    def __next__(self):
        if not self.stack: raise StopIteration
        node = self.stack.pop()
        self.stack.extend(reversed(node.children))
        return node
```

**Consequences:**

- Gains: uniform traversal, encapsulation, lazy evaluation possible.
- Costs: single-use iterators need explicit reset; concurrent modification rules must be defined.

**Rule:** prefer language built-ins (`__iter__`, generators, iterators). Hand-roll only for custom structures.

**Anti-pattern link:** Exposing internal arrays "just for iteration" — breaks encapsulation and invites index-based coupling.

**Alternatives:** Generators, visitor for multi-operation traversal.

---

# 9. Decision Table

| Situation | Pattern |
|---|---|
| Many consumers of one event | Observer |
| Runtime-swappable algorithm | Strategy |
| Need undo, queue, or audit of operations | Command |
| Explicit lifecycle with distinct behavior per phase | State |
| Fixed workflow, varying steps | Template Method |
| Ordered request processing with fall-through | Chain of Responsibility |
| Custom collection traversal | Iterator |

---

END OF DOCUMENT