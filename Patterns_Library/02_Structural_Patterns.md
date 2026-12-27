# STRUCTURAL PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

Structural patterns compose objects and classes into larger structures while keeping those structures flexible. Use them when you need to adapt, extend, or simplify an interface without modifying the original code.

---

# 2. Adapter

**Intent:** Convert the interface of an existing class into another interface clients expect.

**Context:** You must use a third-party library, legacy module, or external API whose interface does not match your domain.

**Problem:** Domain code polluted with vendor-specific types and call conventions.

**Solution:**

```python
class PaymentGateway(Protocol):
    def charge(self, amount: Money, token: str) -> ChargeResult: ...

class StripeAdapter:
    def __init__(self, client: StripeClient): self._c = client

    def charge(self, amount: Money, token: str) -> ChargeResult:
        resp = self._c.charges.create(
            amount=amount.minor_units, currency=amount.currency,
            source=token, idempotency_key=token)
        return ChargeResult(id=resp.id, status=resp.status)
```

**Consequences:**

- Gains: vendor isolation, swappable implementations, testable doubles.
- Costs: one class per integration; mapping logic can hide semantic mismatches (units, timezones, error meanings — test these explicitly).

**Rule:** adapters translate interface AND semantics. If semantics differ irreconcilably, that is a design problem, not an adapter problem.

**Anti-pattern link:** "Leaky adapter" — vendor types escaping into domain code.

**Alternatives:** Anti-corruption layer (broader, for domain models), facade (hides many, adapter converts one).

---

# 3. Decorator

**Intent:** Attach additional responsibilities to an object dynamically by wrapping it.

**Context:** Cross-cutting behavior (logging, auth, compression, caching, rate limiting) that must apply to some but not all instances.

**Problem:** Subclass explosion (`CachingLoggedRateLimitedClient`) and behavior baked into core classes.

**Solution:**

```python
class HttpClient(Protocol):
    def get(self, url: str) -> Response: ...

class LoggingClient:
    def __init__(self, inner: HttpClient, log): self._i, self._l = inner, log
    def get(self, url: str) -> Response:
        t0 = now()
        try: return self._i.get(url)
        finally: self._l.info("http_get", url=url, ms=elapsed(t0))

client = RetryingClient(LoggingClient(AuthClient(BaseClient(), tok), log), retries=3)
```

**Consequences:**

- Gains: compose behavior in any order, single-responsibility classes, selective application.
- Costs: many small objects (debugging stack depth), order matters (retry outside logging vs inside changes semantics), identity/equality confusion.

**Rule:** decide ordering deliberately — retries wrap logging if you want every attempt logged; logging wraps retries if you want one log per logical call.

**Anti-pattern link:** Decorator chains that grow unbounded and unreadable; use a middleware pipeline with explicit ordering when chains exceed 4.

**Alternatives:** Middleware/pipeline, aspect-oriented tooling, function composition.

---

# 4. Facade

**Intent:** Provide a simplified unified interface to a complex subsystem.

**Context:** Clients repeatedly orchestrate 5–10 calls across modules for common workflows.

**Problem:** Duplicated orchestration logic scattered across call sites; subsystem refactors break many callers.

**Solution:**

```python
class CheckoutFacade:
    def __init__(self, cart, inventory, payments, shipping): ...

    def place_order(self, user_id: str, cart_id: str) -> Order:
        cart = self.cart.get(cart_id)
        self.inventory.reserve(cart.lines)
        payment = self.payments.charge(user, cart.total)
        return self.shipping.schedule(cart, payment)
```

**Consequences:**

- Gains: one entry point, orchestration in one place, subsystem hidden.
- Costs: facade becomes a god object if it absorbs business logic — keep it thin; god-object risk in `24_Anti_Patterns.md`.

**Rule:** a facade coordinates; it does not own business rules. If the facade grows branches, extract a service.

**Alternatives:** Service layer, application service in hexagonal architecture (`04`).

---

# 5. Proxy

**Intent:** Provide a surrogate that controls access to another object (lazy, remote, protected, or cached).

**Context:** Expensive object creation, remote calls, access control, or caching must be transparent to callers.

**Problem:** Callers either pay costs they don't need or implement control logic themselves.

**Solution:**

```python
class CachedUserProxy:
    def __init__(self, repo: UserRepo, cache: Cache): ...
    def get(self, user_id: str) -> User:
        hit = self.cache.get(f"user:{user_id}")
        if hit: return hit
        user = self.repo.load(user_id)
        self.cache.set(f"user:{user_id}", user, ttl=60)
        return user
```

**Consequences:**

- Gains: transparent control, open/closed for new control behaviors.
- Costs: indirection surprise (is this call cheap or remote?), identity semantics, error paths through the proxy.

**Variants:** Virtual (lazy init), Remote (RPC), Protection (access control), Cache, Logging, Smart reference.

**Anti-pattern link:** Proxies that silently change semantics (e.g., dropping exceptions) — document control behavior in the interface docs.

**Alternatives:** Explicit service methods, decorators (behavior composition vs access control is the distinguishing intent).

---

# 6. Composite

**Intent:** Compose objects into tree structures and let clients treat individual objects and compositions uniformly.

**Context:** Part-whole hierarchies: file systems, UI widgets, org charts, nested comment threads, expression trees.

**Problem:** Client code full of `if node is leaf ... else ...` recursion.

**Solution:**

```python
class Component(Protocol):
    def render(self, indent: int = 0) -> None: ...

class Leaf(Component):
    def __init__(self, name): self.name = name
    def render(self, indent=0): print("  " * indent + self.name)

class Group(Component):
    def __init__(self, name): self.name, self.children = name, []
    def add(self, c: Component): self.children.append(c)
    def render(self, indent=0):
        print("  " * indent + self.name)
        for c in self.children: c.render(indent + 1)
```

**Consequences:**

- Gains: uniform client code, easy recursive operations (render, cost, serialize).
- Costs: overly general tree — restricting where composites may appear requires extra type checks.

**Rule:** only use when leaves and composites genuinely support the same operations. If a "leaf" operation like `add()` makes no sense on leaves, reconsider (use an explicit visitor or separate types).

**Anti-pattern link:** Composite where `add`/`remove` on leaves throws — a sign of a forced hierarchy.

**Alternatives:** Visitor (for operations over a fixed hierarchy), plain recursive data structures.

---

# 7. Bridge

**Intent:** Separate an abstraction from its implementation so both can vary independently.

**Context:** Two orthogonal dimensions of variation (e.g., message type × delivery channel; shape × renderer).

**Problem:** Class explosion from multiplying the dimensions (`CirclePdfRenderer`, `SquarePdfRenderer`, `CircleSvgRenderer`, ...).

**Solution:**

```python
class Shape:                      # abstraction
    def __init__(self, renderer: Renderer): self.r = renderer
    def draw(self): ...

class Circle(Shape):
    def draw(self): self.r.draw_circle()

class SvgRenderer(Renderer): ...   # implementation
class PdfRenderer(Renderer): ...
```

**Consequences:**

- Gains: independent extension of both dimensions, reduced subclass count.
- Costs: extra indirection; must decide the split point correctly up front.

**When not to use:** If one dimension is stable, a simple subclass hierarchy is clearer.

**Anti-pattern link:** Bridge used where the dimensions are not actually independent — creates abstraction for its own sake (premature abstraction, `24`).

**Alternatives:** Strategy for the varying behavior dimension alone.

---

# 8. Decision Table

| Situation | Pattern |
|---|---|
| Third-party interface mismatch | Adapter |
| Add behavior to selected instances dynamically | Decorator |
| Simplify a multi-module workflow | Facade |
| Control access/lazy/caching transparently | Proxy |
| Tree of interchangeable parts | Composite |
| Two independent variation dimensions | Bridge |

---

END OF DOCUMENT