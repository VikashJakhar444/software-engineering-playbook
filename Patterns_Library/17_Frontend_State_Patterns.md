# FRONTEND STATE PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Where state lives on the client — local, server, or global — and the patterns that keep it predictable: derived state, optimistic updates, cache management, form state.

---

# 1. The State Decision Tree

1. **Server state** (data from APIs): belongs to a server-state library (React Query/TanStack Query-class, SWR-class) — not global store. It has its own lifecycle: fetching, caching, invalidation, refetch.
2. **UI transient state** (open modal, hover, tab): component-local — `useState`/refs where it lives.
3. **Shared UI state** (theme, sidebar, locale): context or lightweight global store — low frequency, small data.
4. **Form state**: form library — never global store.
5. **Server-derived complex state** (multi-step flows needing coordination): colocate with URL (search params, route state) where shareable/bookmarkable.

**Smell test:** putting fetched API data into a global store (Redux-class) usually means you've built a worse server-state cache — invalidation, dedup, and refetch are already solved by server-state libraries.

---

# 2. Derived State (Never Store)

Computed values (filtered lists, totals, validity) are computed during render or via `useMemo` — stored copies drift and cause bugs.

```
❌ useEffect(() => setTotal(items.reduce(...)), [items])
✅ const total = useMemo(() => items.reduce(...), [items])
```

Same for: flags derivable from props, "isDirty" from original vs current, search results from query string.

---

# 3. Container/Presentational (Component Split)

- **Presentational:** props in, events out; no fetching, no global state — reusable and testable in isolation.
- **Container:** owns data fetching and state wiring; composes presentational children.
- Still valuable with hooks: extract pure presentational components; keep data logic in route/container-level components.

---

# 4. Optimistic Updates

User action → UI reflects immediately → server confirms (or rolls back).

Requirements:

1. **Rollback path** defined: server error → restore previous state + surface honest error.
2. **Race handling:** rapid toggles → either queue sequentially or let latest win with reconciliation on response (version/sequence numbers).
3. **Idempotency:** retries must not double-apply (server-side keys).
4. **Where appropriate:** toggles, likes, reordering, drafts — NOT irreversible/high-stakes actions (payments, deletions of others' data — show real completion).
5. **Server as truth:** refetch/invalidation after confirmation settles any drift.

---

# 5. Server-State Cache Discipline

- **Invalidation over mutation of cache objects:** after create/update/delete → invalidate affected queries (by key pattern), don't hand-patch every cached copy.
- **Key design:** query keys encode the full input (endpoint + params + tenant scope) — `[ 'todos', { status, page, tenantId } ]`. Missing a param in the key = serving wrong cache entry (cross-user leak risk — always scope by user/tenant).
- **Stale-while-revalidate defaults:** show cached instantly, refresh in background — tuned per data type (reference data: long; dashboards: short).
- **Polling/refetch policies:** refetch on window focus for user-facing lists; none for static config.
- **Garbage collection:** limit cache size; unbounded cache = memory leak with extra steps.

---

# 6. Global Store (When Actually Needed)

Use for: cross-cutting UI state, client-side-only domain state (drafts, workflows with no server equivalent), high-frequency updates shared by many components.

Discipline:

- Actions/reducers or slices — predictable transitions; no random mutation from components.
- Store holds minimal data — no server caches inside (double-caching causes sync bugs).
- Selectors to subscribe narrowly (`useSelector(selectTodo(id))`) — subscribing to whole store re-renders everything.
- Persisted slices (auth session, preferences) declare their storage explicitly with versioned migration.

---

# 7. URL as State

Anything shareable/bookmarkable/back-button-able lives in the URL: filters, sort, pagination, selected tab, modal-permalink.

- URL is source of truth for those params; components read from router state.
- Don't duplicate URL state into store "for convenience" — sync bugs guaranteed.
- Deep-link tests: every meaningful URL state combination renders correctly on cold load.

---

# 8. Form State

- Form libraries (react-hook-form, formik-class, or framework-native) — field-level state, validation, submission.
- Server validation errors map back to fields; form-level errors for non-field failures.
- Uncontrolled inputs by default (performance); controlled only when behavior demands it.
- Multi-step forms: persist draft server-side or in storage keyed by session — browser refresh must not destroy progress (users never forgive this).

---

# 9. Anti-Patterns

- useEffect chains fetching data that another effect depends on (cascading effects = race conditions).
- Boolean props explosion (`isLoadingX, isErrorX, isOpenY...` — colocate or derive).
- Global store as a dumping ground for every server response.
- Duplicating state (same value in props, store, and URL — pick one owner).
- Syncing props to state (`setState(props)` patterns) — derive instead.
- Mutating state in place (immutability violations → silent render misses).

---

# 10. Verification

- State inventory documented: every state value has ONE owner (component/store/URL/server).
- Race tests: rapid interactions + slow network (throttled) → UI converges to server truth.
- Cache-key scoping test: user A's data never appears for user B (key includes identity).
- Memory check: long session → no unbounded cache growth (profile store/cache sizes).
- Derived-state audit: zero stored values that are computable (grep for telltale sync effects).

---

END OF DOCUMENT
