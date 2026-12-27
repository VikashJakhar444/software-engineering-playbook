# MICROSERVICES PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns specific to decomposed systems — service discovery, gateways, sidecars, data ownership, distributed transactions — after the microservice gate has been passed.

---

# 1. Preconditions (Read First)

These patterns apply ONLY after the Architecture Style framework's microservice gate passes: stable domain boundaries, team-per-service ownership, CI/CD independence, tracing/logging in place, contract testing live.

Without those, these patterns are cost without benefit. A modular monolith uses pattern8 (data ownership) and5 (contracts) too — they're not exclusive.

---

# 2. API Gateway / Edge

Single entry for clients: routing, TLS termination, authn/authz at edge, rate limiting, request composition for BFF (backend-for-frontend).

Rules:

- Gateway routes to services; it does NOT accumulate business logic (gateway bloat = distributed monolith chokepoint).
- Client-facing contract owned at edge; internal contracts versioned between services.
- BFF per client type (web/mobile) when response shaping differs — keep core services client-agnostic.
- Timeout budgets enforced at gateway (total < client's; per-backend < remaining).

---

# 3. Service Discovery

- Small deployments: DNS-based (service name → resolution via mesh/k8s service) is enough.
- Dynamic environments: registry (consul-class) with health-checked registration — instances register on start, deregister on stop; clients load-balance over healthy set.
- Client-side vs server-side load balancing trade-offs: client-side = fewer hops, smarter routing, client library burden; server-side (gateway/mesh) = simpler clients.
- Health checks: real readiness (dependencies ok), not just process-alive — a started-but-not-ready instance receiving traffic is an incident generator.

---

# 4. Sidecar & Mesh (Infrastructure Patterns)

- **Sidecar:** per-node/per-pod helper for TLS (mTLS), proxying, telemetry — offloads cross-cutting concerns from app code.
- **Service mesh:** consistent mTLS, retries, traffic shifting (canary %), and observability WITHOUT app changes.
- Cost: operational complexity of the mesh itself; adopt when you have enough services to justify (rough: ≥10+ services with uniform traffic policies) — for a handful, libraries + gateway suffice.
- Never let mesh config drift unowned: mesh policies reviewed like code.

---

# 5. Data Ownership (The Hard Rule)

**One service owns its data exclusively. No other service touches its tables — ever.**

- Access via the owning service's API (or published events), not shared DB reads.
- Shared-database integration = hidden coupling: schema change breaks others silently; ownership evaporates; distributed monolith results.
- Cross-service reads: API composition at the edge/BFF, or CQRS projections (materialized views owned by the reader — built from events, not by reading someone else's DB).
- Exception discipline: read-only replicas for analytics must be EXPORTS (events/ETL), never live cross-service queries.

---

# 6. Distributed Transactions

Two-phase commit across services: avoid (blocking, fragile, poor ecosystem support). Prefer:

**Saga:** sequence of local transactions, each with a compensating action on failure.

- Choreography: each service reacts to events and acts/compensates — simple at2–3 steps; control flow becomes implicit and hard to trace beyond that.
- Orchestration: a coordinator drives the flow — clearer control, single point to monitor; preferred for long or complex sagas.
- Design rules: every step idempotent; compensations are real code with tests (not afterthoughts); timeouts per step; saga state persisted (crash-resume); final state visible for support.

**Idempotency keys** on every cross-service call — retries are inevitable.

---

# 7. Contracts Between Services

- Define contract (OpenAPI/protobuf/JSON schema) FIRST; both sides build against it.
- Consumer-driven contracts in CI (see Testing patterns §6) — provider can't break consumers silently.
- Versioning: additive evolution; breaking = new version running in parallel with migration window (never big-bang coordinated deploys — that reintroduces monolith coupling).
- Events: schema registry or versioned topics (see Event-Driven §3).

---

# 8. Cross-Cutting Standards (Platform Team Owns)

Each service independently owned, but these are UNIFORM (platform-provided golden path):

- Observability: standard log fields, metrics, trace propagation (templates/scaffold).
- Authn: services trust gateway-enforced auth but validate tokens; service-to-service mTLS/tokens standard.
- Config & secrets: one pattern (env + secret manager), no per-service snowflakes.
- CI/CD template: lint, test, build, scan, deploy stages with policy gates.
- Health/readiness endpoints standard shape.
- Error envelope + retry/timeout library standard.

Drift between services is the hidden cost of microservices — the platform team's job is making the right way the easy way.

---

# 9. Anti-Patterns

- Nano-services (one function per service — network overhead + ops explosion).
- Shared library that couples release cycles (versioned libraries still couple; prefer contracts).
- Synchronous chains >2 hops in hot paths (latency multiplication + cascading failure).
- "Distributed monolith" — services that cannot deploy independently because of tangled sync calls/data sharing.
- Per-service snowflake tooling (every team's CI different) — onboarding and incident cost explodes.
- Chatty services: aggregate, cache, or merge — each hop costs latency and failure surface.

---

# 10. Verification

- Independent deploy proof: any service ships alone within its CD time target, others unaffected.
- Contract suite green in provider CI for all consumers.
- Data-ownership audit: no cross-service DB access in code (architecture test in CI: dependency rules).
- Chaos test: kill one service → fallbacks/breakers behave; blast radius matches design (not cascade).
- One full trace of a request visible across all services involved (correlation proven).
- New service onboarded via golden path in <1 day (platform health check).

---

END OF DOCUMENT
