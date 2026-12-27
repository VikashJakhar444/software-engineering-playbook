# DARK MODE & THEMING

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Token Strategy for Themes

Themes re-declare **semantic tokens only**. Primitives are theme-invariant.

```css
:root, [data-theme="light"] {
  --color-bg-canvas: var(--color-neutral-0);
  --color-bg-surface: var(--color-neutral-50);
  --color-bg-surface-raised: var(--color-white);
  --color-text-primary: var(--color-neutral-900);
  --color-text-secondary: var(--color-neutral-600);
  --color-border-default: var(--color-neutral-200);
  --color-brand-bg: var(--color-brand-600);
}

[data-theme="dark"] {
  --color-bg-canvas: var(--color-neutral-950);
  --color-bg-surface: var(--color-neutral-900);
  --color-bg-surface-raised: var(--color-neutral-800);
  --color-text-primary: var(--color-neutral-50);
  --color-text-secondary: var(--color-neutral-400);
  --color-border-default: var(--color-neutral-700);
  --color-brand-bg: var(--color-brand-500);
}
```

Rules:

- Every semantic role from `02_Color_System.md` must have a value in **every** theme. A missing role is a build failure.
- Component tokens are never re-declared per theme.
- Never write `[data-theme="dark"] .button { … }` in application CSS. Theme lives at the token layer.
- Non-color tokens (spacing, type, radius, motion) are theme-invariant.

---

# 2. System Preference Detection

Three themes supported: `light`, `dark`, `system`.

1. On first visit, default to `system`.
2. Resolve `system` via `matchMedia('(prefers-color-scheme: dark)')`.
3. Listen for changes; update live without reload when the user has not explicitly chosen.
4. An explicit user choice (`light` or `dark`) always overrides the system preference and is persisted.
5. Persist in `localStorage` under `theme` with values `light | dark | system`.
6. Apply the theme **before first paint** via an inline script in `<head>` to prevent flash of wrong theme (FOUC). Budget: zero visible flash.
7. Set `<meta name="color-scheme" content="light dark">` and per-theme `color-scheme: only light | only dark` so native controls (scrollbars, form controls) match.

Priority order: stored explicit choice → `prefers-color-scheme` → `light`.

---

# 3. Contrast Re-Check

Dark mode contrast is never assumed to mirror light mode.

- Re-measure **every** enforced pair from `02_Color_System.md` §3 against the dark values.
- Known traps: `text-muted` on dark surfaces often falls below 4.5:1; brand tints at 400/500 steps on dark backgrounds can fail for small text.
- Status colors: text uses the 300–500 step; the `subtle` tint backgrounds must be darkened so the paired text still reaches 4.5:1.
- Borders: `border-default` on `bg-surface` is informational; any border conveying input state or focus must reach 3:1.
- Shadows: reduce shadow opacity in dark mode (a light-mode shadow value looks like a halo). Use tokenized `shadow-*` re-declarations, not raw rgba.
- Automated axe contrast checks must pass on **both** themes in CI. A theme with failing contrast blocks release.

---

# 4. Image Treatment

| Asset type | Dark mode rule |
|---|---|
| Product screenshots | Provide a dark variant; never invert programmatically |
| Photos with light backgrounds | Apply a subtle overlay (`rgba(0,0,0,0.2)`) or crop to the subject |
| Logos / brand marks | Use the monochrome or reversed variant; never let a white-background logo float on dark |
| Illustrations | Ship a dark palette variant; illustration background must match `bg-canvas` |
| Icons | No change — `currentColor` handles it |
| Charts | Use theme-aware token series; grid lines and labels switch tokens |
| Avatar photos | Unchanged; add a 1px `border-default` ring for separation |

Never apply CSS `filter: invert(1)` to content images. Never place a pure-white image block directly on `bg-canvas` without a container surface.

---

# 5. Persistence & Sync

- Storage key: `theme`. Values: `light`, `dark`, `system`.
- Apply theme by setting `data-theme` on `<html>`.
- Cross-tab sync: listen for `storage` events so theme changes propagate.
- No theme flash: inline blocking script reads localStorage and sets `data-theme` before render.
- SSR/hydration: server must render the same theme attribute the client will compute, or the app must render into a container that tolerates a theme attribute change on hydration.

---

# 6. Additional Theme Considerations

- **High contrast**: respect `prefers-contrast: more` by promoting `border-default` → `border-strong` and muted text → secondary.
- **Print**: force `light` theme, hide overlays/toasts, expand collapsed sections.
- **Email/notifications**: not themed by this system; they use the brand light palette.
- **Embeds/iframes**: inherit the parent document theme via `data-theme` propagation or default to `light`.

---

# 7. Review Checklist

1. All semantic roles defined in both themes.
2. No component-level theme overrides in app CSS.
3. Pre-paint theme application; zero FOUC.
4. Explicit choice overrides system; persisted and cross-tab synced.
5. Every contrast pair re-measured and passing in dark mode.
6. All images have a defined dark treatment.
7. `color-scheme` meta set; native controls match.

---
END OF DOCUMENT
