# UI INTERACTION PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Interaction patterns for responsive, honest UI — optimistic feedback, loading, pagination, command palettes, drag-drop, undo — with accessibility built in.

---

# 1. Optimistic UI (Feedback Pattern)

User acts → UI updates instantly → server confirms.

- Use for: reversible, low-stakes actions (toggle, like, star, reorder, archive).
- Avoid for: payments, permanent deletions, actions affecting others — wait for server truth.
- Failure: revert + toast with reason + retry affordance — silent rollback is worse than a delay.
- Always show the eventual truth: background refetch reconciles; if server result differs, server wins visually.

---

# 2. Loading States

**Rule: match the shape of what's coming.**

- Known layout → skeleton (grey blocks in final positions) — perceived speed + no layout shift.
- Unknown layout (first visit, variable content) → spinner or progress with copy.
- Action-level (button submit) → button-internal spinner + disabled state — never a full-page loader for one button.
- Background refresh → keep content visible, subtle indicator (no flash of skeleton over existing data).
- Time-based copy: >300ms → show loading state (instant flicker is worse than brief wait); >2s → progress text explaining what's happening.

---

# 3. Empty States (Three Kinds)

1. **First-use empty** — explain what goes here + primary CTA ("Create your first project").
2. **Filtered empty** — "No results for [filters]" + clear-filters action.
3. **Error empty** — failed load ≠ empty: show error + retry, never a friendly empty that lies.

Every list/table/mailer view ships with all applicable empty states — designed, not default text.

---

# 4. Pagination vs Infinite Scroll vs Cursor

| Pattern | Use when | Avoid when |
|---|---|---|
| Page numbers | Tables, admin, jump-to-page needs, SEO | Endless feeds |
| Infinite scroll | Content feeds, browsing | Tasks requiring "find item #47" (footer/anchor nav required) |
| Cursor (load more) | APIs with cursor pagination, chat-like growth | Need random access to page N |
| Virtualized list | >200 DOM rows | Small lists (complexity unwarranted) |

Rules: preserve scroll position on back-navigation (store offset; restore after data); infinite scroll MUST provide keyboard/AT alternatives (focusable "load more" fallback + live region for new items).

---

# 5. Command Palette (Cmd/Ctrl+K)

- Fuzzy search across: navigation, actions, recent items, settings.
- Keyboard-first: arrows navigate, Enter executes, Escape closes; every action has a visible key affordance in results.
- Actions scoped by permissions — unauthorized commands hidden, not errored.
- Performance: local index for static items; debounce remote search; keep first paint <50ms.
- Discoverability: subtle hint in header ("⌘K") after first session.

---

# 6. Drag & Drop

- Always provide non-drag alternatives (move-to menu, keyboard reorder with focus + arrows/Space) — dnd alone excludes keyboard/AT users.
- Visual: dragging state (lift, opacity), valid drop targets highlighted, invalid targets visible but not droppable.
- Touch: long-press to start drag (avoid conflicting with scroll); haptic where available.
- Auto-scroll near edges during drag.
- Server sync: optimistic reorder + rollback on failure; conflict policy when two users reorder concurrently (last-write or versioned — define it).

---

# 7. Undo Patterns

- **Ephemeral undo (5s window):** action executes immediately; toast/inline bar offers Undo for a bounded window (deletes, archive, send-in-trash). Best for speed.
- **Soft delete + trash view:** recoverable indefinitely (or30 days) — stronger for destructive bulk ops.
- **Multi-level undo (editors):** explicit undo stack with redo; stack bounded; document what's NOT undoable (can't undo outside changes).
- Undo actions must be idempotent (double-click undo ≠ double effect).

---

# 8. Selection & Bulk Actions

- Select-all semantics: "select all on page" vs "select ALL matching filter" — make the distinction explicit when bulk count jumps.
- Bulk bar appears on first selection (count + actions + clear).
- Destructive bulk: confirm with exact count ("Delete137 items?"), progress for long runs, cancellable where feasible, result summary (134 done,3 failed with reasons).
- Preserve selection across pagination only if actions work across pages — otherwise clear with explanation.

---

# 9. Focus, Keyboard, Live Regions

- Focus visible on every interactive element (custom styling ≠ removing outline).
- Modals: focus moves in, trapped while open, restored to trigger on close, Escape closes.
- Dynamic content (results loaded, items removed): ARIA live regions announce politely — screen-reader users get the same feedback as visual users.
- Route changes: focus moves to main heading; announce page title.
- Never remove `:focus-visible` styles without replacement.

---

# 10. Verification

- Keyboard-only pass on every new interaction (no mouse, tab order sane, no traps).
- Screen-reader spot-check (VoiceOver/NVDA) for: loading, empty, error, success announcements.
- Throttled-network test: loading states appear at correct thresholds; no layout shift (CLS measured).
- Undo drill: action → undo → original state restored exactly; double-undo safe.
- Drag-drop: alternative path works without pointer (tested).

---

END OF DOCUMENT
