# CONCURRENCY PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# 1. Purpose

Concurrency patterns coordinate parallel work without races, deadlocks, or unbounded resource use. Every pattern here has a failure mode — know it before adopting.

---

# 2. Producer-Consumer

**Intent:** Decouple the rate of work generation from work processing via a bounded queue.

**Context:** Import pipelines, log shipping, image processing, event ingestion.

**Problem:** Producers outrunning consumers causing unbounded memory growth, or consumers idling while producers block.

**Solution:**

```python
q: queue.Queue[Job] = queue.Queue(maxsize=1000)

def producer():
    for job in source():
        q.put(job)            # blocks when full → natural backpressure

def consumer():
    while True:
        job = q.get()
        try: process(job)
        finally: q.task_done()
```

**Consequences:**

- Gains: rate decoupling, backpressure via bounded queue, simple failure isolation.
- Costs: queue becomes a buffer of hidden latency; unprocessed backlog on failure.

**Rules:**

1. Queue must be bounded. Unbounded queues convert failures into OOM.
2. Shutdown must drain or discard explicitly — define the policy.
3. Consumer exceptions must not kill the loop silently (`09`: never swallow).

**Anti-pattern link:** Unbounded queue as "the fix" for slowness — it hides overload until crash (`22` load shedding pairs with this).

---

# 3. Worker Pool

**Intent:** Pre-create N workers that pull tasks from a shared queue, bounding concurrency.

**Context:** Parallel HTTP fetches, CPU-bound batch jobs, DB connection usage.

**Problem:** Spawning a thread/task per item causing resource exhaustion.

**Solution:**

```python
async def worker(q: asyncio.Queue, sem: asyncio.Semaphore):
    while True:
        job = await q.get()
        async with sem:
            try: await handle(job)
            finally: q.task_done()

# start min(cpu_count * 2, 50) workers — tune with measurement
```

**Consequences:**

- Gains: bounded resource usage, steady throughput, simple scaling by pool size.
- Costs: queue contention at high rates, straggler effect (one slow job blocks a worker).

**Rules:**

1. Pool size is a tuning parameter — set from measurement, not folklore.
2. Per-task timeouts required; one hung task must not pin a worker forever.
3. Prefer language-native pools (Go worker pools, asyncio, executor services).

**Anti-pattern link:** Pool size = number of items (pool degenerates into unbounded spawning).

---

# 4. Reader-Writer Lock

**Intent:** Allow concurrent readers, exclusive writers.

**Context:** In-memory caches, config registries, in-process indexes where reads dominate.

**Problem:** A simple mutex serializing all reads when 95% of operations are reads.

**Consequences:**

- Gains: high read throughput.
- Costs: writer starvation risk, complexity, deadlocks with lock ordering.

**Rules:**

1. Prefer lock-free or copy-on-write structures when feasible (immutable snapshots).
2. Never upgrade read→write atomically unless the primitive supports it explicitly.
3. In Go, use `sync.RWMutex` but measure — short critical sections often favor plain `Mutex`.

**Anti-pattern link:** Holding the read lock across I/O — writers starve indefinitely.

**Alternatives:** Copy-on-write with atomic pointer swap (usually simpler and faster for read-heavy maps).

---

# 5. Actor

**Intent:** Encapsulate state within actors that process messages sequentially; communicate only via message passing.

**Context:** Highly concurrent domains where shared mutable state is the core problem (game servers, connection handling, simulation).

**Problem:** Locks spread across many objects producing deadlock and ordering bugs.

**Consequences:**

- Gains: no shared mutable state, per-actor serialization makes reasoning local, distribution-transparent design.
- Costs: message overhead, at-least-once delivery concerns, debugging across mailboxes, supervision design required.

**Rules:**

1. Actors must be single-threaded in their handling — never block on external calls without a pattern for it.
2. Design supervision: what happens when an actor fails (restart, escalate, stop).
3. Messages are immutable.

**Anti-pattern link:** Actors calling each other synchronously and waiting — recreating distributed locks inside the actor model.

**Alternatives:** Channels + goroutines, event loops, queue-based workers for most business systems.

---

# 6. Future / Promise

**Intent:** Represent a value that will become available later, enabling composition of async operations.

**Context:** Parallel independent calls (fan-out), parallel RPC aggregation.

**Problem:** Serial awaits on independent work, wasting latency.

**Solution:**

```python
user_f = fetch_user(uid)
orders_f = fetch_orders(uid)
prefs_f = fetch_prefs(uid)
user, orders, prefs = await asyncio.gather(user_f, orders_f, prefs_f)
```

**Consequences:**

- Gains: latency = max(independent calls) instead of sum; combinators (then/catch/all).
- Costs: error aggregation complexity, cancellation propagation, unhandled rejections.

**Rules:**

1. Every future needs an error path — `gather(..., return_exceptions=True)` then decide.
2. Set deadlines on the aggregate, not only per call.
3. Never fire-and-forget without a supervisor for critical work.

**Anti-pattern link:** Serial awaits on independent calls; or a `.catch(() => {})` that swallows failures (see `09`).

---

# 7. Double-Checked Locking — Pitfalls

**Intent (historical):** Avoid lock cost on the fast path by checking before and after acquiring the lock.

**Why it is dangerous:**

1. In languages with weak memory models, the second check can observe a partially constructed object without a proper memory barrier.
2. It is easy to write incorrectly (first check outside lock without `volatile`/`atomic`).
3. The performance win has largely vanished with modern synchronization primitives.

**Correct alternatives:**

```java
// Java: use a static holder class or enum singleton — JVM guarantees safe init
class RegistryHolder { static final Registry REGISTRY = new Registry(); }
```

```python
# Python: module-level init or threading.Lock around creation
```

```go
// Go: sync.Once
var once sync.Once
once.Do(func() { inst = newThing() })
```

**Rule:** never hand-roll double-checked locking. Use `sync.Once`, holder-class idiom, lazy statics, or a lock always taken.

**Anti-pattern link:** This IS the anti-pattern; listed here because it keeps reappearing in interviews and legacy code. See also `24_Anti_Patterns.md`.

---

# 8. Decision Table

| Situation | Pattern |
|---|---|
| Rate mismatch between stages | Producer-Consumer (bounded) |
| Many similar tasks, limited resources | Worker Pool |
| Read-dominated shared data | RWLock or copy-on-write |
| Complex shared-state concurrency | Actor / message passing |
| Parallel independent async calls | Future/Promise with gather |
| Lazy global initialization | sync.Once / holder class — never DCL |

---

# 9. Universal Rules

1. Bounded resources everywhere: queues, pools, semaphores.
2. Every concurrent operation has a timeout.
3. Prefer message passing over shared state when crossing ownership boundaries.
4. Document lock ordering if more than one lock is ever held.
5. Prove correctness with race detectors/stress tests, not review alone.

---

END OF DOCUMENT