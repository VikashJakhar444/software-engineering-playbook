# DATA DISPLAY

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Tables

## 1.1 Density

| Density | Row height | Padding | Use |
|---|---|---|---|
| Compact | 32px | `space-2` vertical | Dense admin, logs, financial grids |
| Default | 40px | `space-3` vertical | Standard CRUD lists |
| Comfortable | 48px | `space-4` vertical | Tables with secondary line per row |

Default is `compact` for data-heavy admin, `default` for everything else. Never mix densities in one table.

## 1.2 Alignment

| Column type | Alignment |
|---|---|
| Text / names | Start (left) |
| Numbers, currency, quantities | End (right), `tabular-nums` |
| Dates | Start, ISO-adjacent format with consistent locale pattern |
| Booleans / status | Center or start; always icon + text |
| Actions | End; icon-only buttons with tooltips |

Never center text columns. Never left-align numeric columns.

## 1.3 Pagination vs Scroll

| Rows | Pattern |
|---|---|
| ≤ 50 visible | No pagination; show all, scroll within a bounded container if needed |
| 50–500 | **Pagination** (25/50/100 per page), page numbers + prev/next |
| > 500, server-side | Pagination + optional page-size selector; show total count |
| Wide columns (many fields) | Horizontal scroll **within the table container**, with sticky first column; never scroll the page |
| Infinite scroll | Only for feeds/activity streams, never for admin data with bulk actions |

- Sticky header (`z-raised`) whenever the table scrolls vertically.
- Row hover: `bg-surface-raised` subtle tint; row click opens detail only when the whole row is a link — otherwise only the primary cell is a link.
- Bulk actions appear in a sticky action bar when ≥1 row is selected; show "N selected" with Clear.
- Column visibility control (gear icon) for tables with >7 columns.
- Sortable headers: `aria-sort="ascending|descending|none"`, arrow icon, single-column sort only.

## 1.4 Cell content rules

- Max 2 lines of text per cell; truncate with ellipsis + `title`/tooltip.
- Empty cell → render `—` (em dash), never a blank space.
- Loading → skeleton rows matching final row height exactly.
- Error → inline row error with Retry, not an empty table.

---

# 2. Lists

- **Simple list**: single-line rows, `space-3` padding, divider borders, optional leading icon/avatar (32px) and trailing chevron.
- **Detail list**: two-line rows — primary `text-base` `text-primary`, secondary `text-sm` `text-secondary`.
- **Description list** (`<dl>`): label column `text-secondary` `text-sm`, value column `text-primary`; label column fixed width (160–240px).
- Row actions: hover-revealed on desktop, always-visible "…" menu on touch.
- Lists of >100 items require pagination, virtualization, or search — never unbounded render.
- Grouped lists: sticky group headers (`text-xs` uppercase `text-secondary`, `bg-canvas`).

---

# 3. Cards

- Card = one object or one cohesive unit of content. Never nest cards inside cards.
- Anatomy: optional media (16:9 or 4:3), title (`text-lg` 600), body (`text-sm` `text-secondary`, max 3 lines), footer/actions row.
- Padding: `space-4` mobile / `space-6` desktop. Radius: `radius-lg`.
- Elevation: `bg-surface` + `border-default` flat; hover may promote to `bg-surface-raised` + `shadow-sm` **only if** the entire card is clickable.
- Entire-card click: only when there is exactly one destination. With multiple actions, only the title is a link.
- Grid: equal-height cards via `grid-auto-rows: 1fr`; no content-driven height mismatch within a row.
- Max 3-line title clamp; no text overlap at any width.

---

# 4. Charts

## 4.1 Color

- Use the categorical series palette (6 tokens): `series-1` … `series-6`, ordered by hue distinctness.
- Never assign meaning by color alone; direct-label series on the chart where possible.
- Status colors (success/warning/danger) are reserved for thresholds and variance, not arbitrary series.
- One chart = one palette. Do not reassign series colors across charts in the same dashboard.
- Contrast: every series color must reach 3:1 against `bg-surface`.

## 4.2 Legends

- Legend on top or right; never below when the chart is short.
- Legend labels use `text-sm` `text-secondary`; include the value when the series count ≤3.
- Interactive legend: clicking a series toggles visibility (announce state via `aria-pressed`).

## 4.3 Empty / partial data

- Zero data → empty state per `11_Feedback_&_Overlays.md` §4, not a flat axis.
- Partial data → show available series, annotate the gap; never interpolate silently.
- Data older than the freshness SLA → "Data as of {timestamp}" notice.
- Every chart requires: title, unit of measure, time range, and source/freshness.

## 4.4 Accessibility

- Charts need a text summary (visually hidden or below): trend, key values, anomalies.
- Data tables must be available for any chart (toggle "View as table").
- `role="img"` + `aria-label` on the SVG, with the summary as `aria-describedby`.

---

# 5. Status Indicators

| Element | Use |
|---|---|
| Badge (pill) | Short state labels: `Active`, `Draft`, `Failed` |
| Dot + label | Inline status in tables: 8px dot + text |
| Progress bar | Determinate completion (0–100%) |
| Skeleton | Loading |
| Inline alert | Persistent status requiring attention |

Rules:

- Status = **icon/dot + text label + color**. All three. Never color alone.
- Badge colors: neutral (default), brand (info/active), success, warning, danger — from tokens only.
- Status vocabulary is fixed and defined in the product glossary; no ad-hoc synonyms ("live" vs "published" vs "active").
- Dot size 8px, label `text-xs` 600.
- Animated pulse on status dots: only for real-time states (recording, live), disabled under reduced motion.

---

# 6. Review Checklist

1. Table density consistent; numeric columns right-aligned with tabular numerals.
2. Pagination strategy matches row-count tier.
3. Empty, loading, and error states exist for every data view.
4. Charts have title, units, range, legend, summary, and table fallback.
5. Status always icon + text + color.
6. No card nesting; equal-height grid.
7. axe `aria-sort`, `aria-pressed`, color-contrast pass.

---
END OF DOCUMENT
