# NAVIGATION & INFORMATION ARCHITECTURE

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Navigation Patterns

| Pattern | Use when | Max items | Location |
|---|---|---|---|
| **Top nav** | ≤6 primary destinations, marketing/docs sites | 6 | Sticky, `z-raised`, `bg-surface`, bottom border |
| **Side nav (persistent)** | Application shells, repeated workflows, ≥4 destinations | 8 top-level, 4 per section | `240px`, `bg-surface`, `border-end` |
| **Icon rail** | Dense apps where users are trained; space-constrained | 7 | `72px`, icons + tooltips, expands to 240px on hover/pin |
| **Breadcrumbs** | Content deeper than 2 levels; hierarchical data | Show all, collapse middle to `…` beyond 4 | Below page title, `text-sm`, `text-secondary` |
| **Tabs** | Peer views of the same object (Overview / Activity / Settings) | 6 | Directly under the object header |
| **Command palette** | Keyboard-first power users (Cmd/Ctrl+K) | Unlimited (searchable) | Centered overlay, `z-modal` |
| **Footer nav** | Secondary/legal links only | Unlimited | Page bottom |

Never combine top nav and side nav as two competing primary systems in the same app. Pick one primary; the other may exist only for secondary destinations.

---

# 2. Depth Limits

- **Maximum depth: 3 levels** from the root (e.g., Workspace → Project → Document).
- Level 1: global/product areas (side or top nav).
- Level 2: objects within an area (list views).
- Level 3: detail view of an object (tabs handle internal sections — tabs do not count as a level).
- Anything deeper requires restructuring: promote the level, or flatten into tabs/sections.
- User-created nesting (folders) is capped at 3 with a clear error at the 4th.
- If breadcrumbs exceed 4 entries, the IA is too deep — fix the IA, do not just collapse the trail.

---

# 3. Labeling Rules

- Nav labels are **nouns or noun phrases**: "Projects", "Billing", "Team members".
- Never use verbs as nav labels ("Manage", "Configure").
- Label style: sentence case, no icons-only for primary items, no abbreviations unless universally understood (API, SSO).
- One concept = one term across nav, page title, breadcrumbs, and docs. If the nav says "Projects", the page title says "Projects", never "Workspaces".
- Maximum label length: 20 characters for side nav (truncate with tooltip), 16 for top nav.
- Badges/counts in nav: show only when actionable (unread, pending); hide zeros.
- Never use "Misc", "Other", "Tools", "Resources" as destinations.

---

# 4. Wayfinding

1. **Current location is always visible.** Active side-nav item: `bg-brand-subtle` + `text-brand` + 2px leading indicator bar. Active tab: `text-primary` + 2px bottom border in `brand-bg`. Never color alone — add `aria-current="page"` / `aria-current="true"`.
2. **Page title on every view**: `text-2xl`, top of content area, with optional breadcrumb above it.
3. **Back navigation**: every detail view has an explicit back control (arrow + label) in addition to browser back.
4. **Landmarks**: `<header>`, `<nav>`, `<main>`, `<footer>` — one `<main>` per page; nav regions labeled via `aria-label` ("Primary", "Breadcrumb", "Pagination").
5. **Skip link**: "Skip to main content" as the first focusable element on every page.
6. **Consistent placement**: primary action sits top-right of the page header on every list view. Never move it per screen.
7. **Persistent context**: object name stays visible (page title or sticky header) while inside the object.
8. **Scroll position**: list scroll position is restored when returning from a detail view.

---

# 5. Responsive Behavior

| Element | `< 768px` | `768–1023px` | `≥ 1024px` |
|---|---|---|---|
| Side nav | Drawer (hamburger trigger, `z-drawer`) | Icon rail (72px) | Persistent 240px |
| Top nav | Logo + hamburger; links in drawer | Visible links | Visible links |
| Breadcrumbs | Back arrow only | Full trail | Full trail |
| Tabs | Horizontally scrollable, no wrap | Visible | Visible |
| Command palette | Full-screen sheet | Centered modal | Centered modal |

Drawer nav must trap focus, close on Escape, close on route change, and restore focus to the trigger.

---

# 6. Information Architecture Review

- Card sort or tree test any IA change with ≥5 users before shipping.
- Every destination must be reachable in ≤3 interactions from the home view.
- Search must be reachable from every page (icon in nav header, `/` shortcut).
- Dead ends are defects: every page has a path back to a list or home.

---

# 7. Review Checklist

1. One primary nav system; consistent across all screens.
2. Depth ≤3; breadcrumbs correct with `aria-current`.
3. Labels follow §3 rules; terminology consistent.
4. Active state visible and announced (`aria-current`).
5. Skip link present; landmarks correct.
6. Mobile drawer behaves per §5.
7. Every page reachable in ≤3 interactions.

---
END OF DOCUMENT
