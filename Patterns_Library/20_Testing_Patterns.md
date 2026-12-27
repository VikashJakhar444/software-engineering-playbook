# TESTING PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Proven test-structure patterns — page objects, fixtures, data builders, contract testing, hermetic tests — that keep suites fast, reliable, and trusted.

---

# 1. The Trust Rule

A test suite that cries wolf (flaky) gets ignored; an ignored suite is worse than none — it provides false confidence. **Flakiness is a defect with the same severity as a broken build.** Quarantine flaky tests within24h; fix or delete within the week — never leave them red-and-ignored.

---

# 2. Page Object / Screen Object (E2E)

Encapsulate selectors and interactions behind a page API:

```
loginPage.email.fill('a@b.com'); loginPage.password.fill('...'); loginPage.submit();
dashboard.expectVisible();
```

Rules:

- Tests express intent ("checkout with saved card"), not CSS selectors.
- Selectors live ONLY in page objects — a DOM change touches one file, not30 tests.
- Prefer role/label-based locators (getByRole) over brittle CSS chains.
- Page objects expose user-level actions and assertions — not implementation details.

---

# 3. Fixtures & Test Data Builders

**Fixtures:** static known data for read-only scenarios (seed data, golden files). Version them; keep small.

**Builders (preferred for write scenarios):** fluent factories with sensible defaults + overrides:

```
makeUser({ role: 'admin' })   // defaults filled: unique email, valid password
makeOrder({ status: 'paid' })
```

Rules:

- Unique fields auto-generated per test (emails, usernames) — parallel-safe.
- Tests declare only what they CARE about; defaults handle the rest.
- Never build test data via the production UI in unit/API tests — direct creation or builders.
- Seeding through the same API/commands the app uses (test through contracts, insert bypass only for speed-critical setup with care).

---

# 4. Test Data Lifecycle

- Each test owns its data: create in test, clean after (or use per-test transaction rollback for DB tests).
- Parallel safety: no shared mutable fixtures across concurrently running tests.
- Shared state across tests (test A's output = test B's input) → chain dependency → order-dependent suite → flaky. Make tests independent or merge them explicitly.
- Production data in tests: never (PIA + nondeterminism); synthetic only.

---

# 5. Hermetic Tests (No External Dependence)

Unit/integration tests must run: offline, without third-party APIs, deterministic, in parallel.

- External calls: mock at the boundary (HTTP mock server, in-memory fakes) — NOT deep mocking of internal modules.
- Time: inject clock/time provider — no direct `now()` in logic under test (freeze/advance).
- Randomness: seed-controlled.
- Files/ports: temp dirs, ephemeral ports — no fixed paths/ports (parallel collisions).
- E2E against real services: separate "integration" tier, fewer tests, well-owned environments — not every PR's critical path.

---

# 6. Contract Testing (Microservices)

Consumer-driven contracts: consumer teams declare expectations (request → expected response shape); provider CI runs them against the provider build.

- Catches breaking changes BEFORE deploy — the alternative (staging E2E across services) is slow and flaky.
- Contract = the agreed interface; schema validation on both sides.
- Provider must pass ALL consumers' contracts to deploy a change affecting shared schemas.
- Complement with a thin smoke E2E — contracts prove shape, smoke proves wiring.

---

# 7. Test Pyramid (Pragmatic)

```
        / E2E \        few, critical journeys, stable, slowest
      / Integration \   API + service boundaries, real DB in-memory/testcontainer
    /    Unit tests \   fast, pure logic, majority
```

Rules of thumb (adapt to risk):

- Unit: fast (<ms), thousands OK, no I/O.
- Integration: real DB/message broker in-process — catches ORM/migration issues mocks hide.
- E2E: top5–10 user journeys only (signup, core action, checkout, admin critical); every E2E test must justify its runtime and flake risk.
- Replace a flaky E2E with a contract+integration pair when possible.

**Never** count test quantity as quality — assertion value and scenario coverage matter.

---

# 8. Snapshot Testing Discipline

- Snapshots for stable structures (serialized config, API response shapes, design-token exports) — NOT for pixel-heavy UI without visual review tooling.
- Review every snapshot diff in PR — auto-accepted snapshots (`-u` reflexively) = no review.
- Prune stale snapshots (deleted-component snapshots linger forever otherwise).
- Visual regression (screenshot diffing) for design-system components with masked dynamic regions — run on fixed viewport/fonts.

---

# 9. Anti-Patterns

- Sleeping/waiting fixed durations instead of explicit waits (flakiness generator).
- Testing implementation details (private functions, internal call counts) over behavior.
- Mocking the system under test (mock everything → tests pass, software broken).
- Shared mutable state between tests.
- Skipping/quarantining without owner and expiry date.
- E2E-only coverage (slow feedback, false confidence from passing UI with broken units).
- Assertions like `expect(true).toBe(true)` — padding counts.

---

# 10. Verification

- Suite runs green3 consecutive days without quarantine additions (stability proof).
- Full suite runtime within team budget (PR feedback <10 min target for critical tier).
- Mutation check occasionally: deliberately break code → tests catch it (prove tests have teeth).
- Parallel execution safe: suite passes with `-j` parallelism (no data races).
- Coverage of critical paths documented (what's intentionally NOT tested and why).

---

END OF DOCUMENT
