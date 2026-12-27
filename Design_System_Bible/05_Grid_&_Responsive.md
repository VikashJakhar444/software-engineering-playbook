# GRID & RESPONSIVE

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Breakpoints

Mobile-first. Every base stylesheet targets the smallest width; enhancements use `min-width` media queries.

| Token | Min width | Target |
|---|---|---|
| `sm` | 640px | Large phone / small tablet portrait |
| `md` | 768px | Tablet portrait |
| `lg` | 1024px | Tablet landscape / small laptop |
| `xl` | 1280px | Laptop |
| `2xl` | 1536px | Large desktop |

Rules:

- Never use `max-width` as the primary mechanism except for container-query fallbacks.
- Never introduce a breakpoint between these values. If a layout breaks between two steps, fix the layout, not the breakpoint.
- Breakpoints are layout-only. Typography does not change between them (see `03_Typography_System.md` §5).

---

# 2. 12-Column Grid

- 12 columns, `gap: space-6` (24px) desktop, `space-4` (16px) below `lg`.
- Container widths: `app` = `max-width: 80rem; padding-inline: space-8`; `content` = `64rem`; `text` = `48rem`.
- Column spans must come from this table:

| Layout intent | Columns |
|---|---|
| Full bleed | 12 |
| Hero split (content / media) | 7 / 5 or 6 / 6 |
| Main + side rail | 9 / 3 or 8 / 4 |
| Three equal cards | 4 / 4 / 4 |
| Four equal tiles | 3 / 3 / 3 / 3 |
| Form (narrow, centered) | 6 centered (cols 4–9) |

- Never use fractional widths (`33.333%`) outside the grid system.
- Grid children must not overflow their assigned span; wrapping is preferred over shrink.

---

# 3. Mobile-First Rules

1. Write the single-column layout first with no media queries.
2. Add `md`/`lg` rules only to introduce columns, rails, and side navigation.
3. Below `md`: hide non-essential columns in tables (move to detail view), collapse toolbars into overflow menus, stack form fields full-width.
4. Touch targets: minimum `44×44px` on all interactive elements below `lg`, with ≥8px separation.
5. No horizontal page scrolling at any width. If content cannot fit, restructure it.
6. Fixed-width media must use `max-width: 100%; height: auto`.

---

# 4. Container Queries

Use container queries when a component's layout depends on its container, not the viewport (cards in sidebars, dashboard widgets, embedded panels).

```css
.widget { container-type: inline-size; }
@container (min-width: 420px) {
  .widget__row { display: grid; grid-template-columns: 1fr auto; }
}
```

Rules:

- Container query breakpoints are component-local: `320px`, `420px`, `600px`, `800px`.
- Do not use container queries for page-level layout; use the viewport scale.
- Declare `container-type` on the component root only, never on a descendant.

---

# 5. Common Layout Patterns Per Breakpoint

| Pattern | `< 768px` | `768–1023px` | `≥ 1024px` |
|---|---|---|---|
| App shell | Single column, top nav → drawer | Icon rail (72px) optional | Sidebar 240px + content |
| Data table | Card list or 2 priority columns | All columns, horizontal scroll container | All columns, sticky header |
| Forms | Full-width fields, single column | Single column, max 40rem | 1–2 columns, labels left-aligned (labels top for dense forms) |
| Dashboard grid | 1 column, stacked | 2 columns | 4 / 8 column splits, 3-up tiles |
| Hero | Stacked text over image | 7/5 split | 7/5 split, larger type |
| Breadcrumbs | Hidden (back arrow instead) | Visible | Visible |
| Modals | Full-screen sheet, bottom-aligned | 90% width, centered | Fixed width (sm 400 / md 560 / lg 720), centered |

---

# 6. Responsive Image & Media Rules

- Provide `srcset`/`sizes` for all content images.
- Aspect ratio containers (`aspect-ratio`) prevent layout shift; never rely on intrinsic dimensions alone.
- Video: never autoplay with sound; respect `prefers-reduced-motion`.

---

# 7. Grid Defects (automatic rejection)

- Any `!important` inside a media query.
- A breakpoint value outside §1.
- `float`-based layout.
- Fixed pixel width on a layout container.
- Content overflowing its grid span.

---
END OF DOCUMENT
