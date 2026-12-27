# SPACING & LAYOUT

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Spacing Scale

Base unit: **4px**. All spacing values are multiples of 4 (the 8pt grid governs layout-level spacing; the 4px unit governs fine adjustments).

| Token | Value | Typical use |
|---|---|---|
| `space-0` | 0 | Reset |
| `space-1` | 4px | Icon-to-label gap, tight inline gap |
| `space-2` | 8px | Between related items in a row |
| `space-3` | 12px | Input padding inline, list item vertical |
| `space-4` | 16px | Default gap between related blocks |
| `space-5` | 20px | Card inner padding (compact) |
| `space-6` | 24px | Card padding, form field spacing |
| `space-8` | 32px | Between sections within a panel |
| `space-10` | 40px | Between major blocks |
| `space-12` | 48px | Page section spacing (mobile) |
| `space-16` | 64px | Page section spacing (desktop) |
| `space-20` | 80px | Marketing section spacing |
| `space-24` | 96px | Hero spacing |

Rules:

- 8pt rule: layout gaps (`gap` in flex/grid, section margins) must be multiples of **8** (`space-2, 4, 6, 8, 10, 12, 16, 20, 24`).
- 4pt allowance: internal component adjustments (icon offsets, badge padding) may use `space-1` and `space-3`.
- No other values. `5px`, `10px`, `14px`, `18px` are defects.

---

# 2. Margin & Padding Rules

- Page-level horizontal padding: `space-4` mobile → `space-6` tablet → `space-8` desktop.
- Card padding: `space-4` mobile, `space-6` desktop.
- Form field vertical rhythm: `space-6` between fields, `space-2` between input and its help text.
- Adjacent siblings inside a container use `gap`, not margins. Margin collapsing is forbidden as a layout mechanism.
- Never set margin on the first child to fake spacing; use container `gap` or `padding`.
- Section separation on a page: `space-12` mobile, `space-16` desktop.

---

# 3. Layout Primitives

## 3.1 Stack (vertical)

```html
<div class="stack stack-4">   <!-- gap: space-4 -->
```

- Use for any vertical flow of siblings.
- Variants: `stack-2` (tight), `stack-4` (default), `stack-6` (sections), `stack-10` (major blocks).
- Stack children are full width by default; add `align-*` for alignment.

## 3.2 Cluster (horizontal, wrapping)

```html
<div class="cluster cluster-2">  <!-- gap: space-2, flex-wrap -->
```

- Use for buttons, badges, tag rows, toolbar items.
- Always wraps. Never use cluster for single-line fixed layouts that must not wrap.
- Vertical alignment: `align-center` default; `align-start` for content of differing heights.

## 3.3 Sidebar

- Pattern: `grid-template-columns: 240px 1fr` desktop; collapses to a drawer below 1024px.
- Sidebar is `bg-surface` with `border-end` using `border-default`.
- Sidebar width options: `240px` (default), `280px` (data-heavy), `72px` (icon rail). No other widths.

## 3.4 Centered container

- `max-width` from the container scale: `48rem` (text), `64rem` (content), `80rem` (app), `120rem` (marketing).
- Always `margin-inline: auto` with horizontal padding; never a fixed pixel width.

## 3.5 Inline / Row

- `display: flex; align-items: center; gap: var(--space-2)`.
- Icon + text rows: gap `space-2`. Icon-only toolbars: gap `space-1`.

---

# 4. Z-Index Scale

A single scale. No ad-hoc z-index values.

| Token | Value | Use |
|---|---|---|
| `z-base` | 0 | Default stacking |
| `z-raised` | 10 | Sticky headers, sticky table headers |
| `z-drawer` | 20 | Side drawer panels |
| `z-dropdown` | 30 | Menus, select popovers |
| `z-overlay` | 40 | Modal backdrops |
| `z-modal` | 50 | Modal, popover surfaces |
| `z-toast` | 60 | Toast notifications |
| `z-tooltip` | 70 | Tooltips |
| `z-max` | 999 | Temporary debug only, must not ship |

Rules:

- Create stacking context deliberately: components that use `z-dropdown` or above must establish their own context.
- Never use negative z-index to place content behind a parent background.
- An element's z-index is set from the scale only. `z-index: 137` is a defect.

---

# 5. Elevation (paired with spacing)

Elevation combines surface step + border + shadow. Do not use shadow alone.

| Level | Surface | Border | Shadow |
|---|---|---|---|
| Flat | `bg-surface` | none | none |
| Raised | `bg-surface-raised` | `border-default` | `shadow-sm` |
| Floating | `bg-surface-raised` | none | `shadow-lg` |
| Overlay | `bg-surface-raised` | none | `shadow-xl` + backdrop |

Shadows use tokens (`shadow-sm/md/lg/xl`). Shadow values must not be written inline.

---

# 6. Spacing Review Checklist

1. Every gap on the screen resolves to a spacing token.
2. Layout gaps are multiples of 8.
3. No negative margins used for layout.
4. No magic z-index values.
5. Card, form, and section paddings match this document.

---
END OF DOCUMENT
