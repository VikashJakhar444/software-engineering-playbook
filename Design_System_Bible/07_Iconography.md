# ICONOGRAPHY

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Grid & Sizing

- Design and ship icons on a **24×24px** viewBox grid.
- Live area: 20×20px centered; keep 2px padding on all sides.
- Keyline shapes: square 18×18, circle ⌀20, rectangle 20×16 — align icon mass to these.
- Rendered sizes (only these are permitted):

| Token | Size | Use |
|---|---|---|
| `icon-sm` | 16px | Inline with `text-sm`, table cells, badges |
| `icon-md` | 20px | Default UI, nav items, list leading icons |
| `icon-lg` | 24px | Standalone actions, empty states |
| `icon-xl` | 32px | Feature tiles, onboarding |

- Never scale an icon with `transform: scale()`. Use the correct size token.
- Never stretch an icon; always preserve aspect ratio (square).

---

# 2. Stroke Rules

| Property | Value |
|---|---|
| Stroke width | 1.5px default; 2px for emphasis/hero icons |
| Stroke cap | `round` |
| Stroke join | `round` |
| Fill | `none` by default; filled variants only for selected/active states |
| Current color | `stroke="currentColor"` — icons inherit text color, never a hard-coded hex |

- One stroke weight per interface. Mixing 1.5px and 2px icons in the same toolbar is a defect.
- Filled and outline styles must never mix within one control group. If a set has both, the active state may switch to filled — that is the only permitted exception.
- Decorative details below 1.5px at 24px are forbidden (they disappear at `icon-sm`).

---

# 3. Style Consistency

- Use the system icon set exclusively. No emoji, no clip art, no third-party sets.
- One family across the product. Icon sets must not be combined.
- Consistent metaphors: same concept = same icon everywhere (e.g., "settings" is always a gear).
- Corner radius on rectangular icons: 2px at 24px grid.
- Optical alignment beats mathematical centering: a play triangle sits 1px right of center.

---

# 4. When to Use Icon vs Text

| Situation | Choice |
|---|---|
| Well-known action (search, close, delete, settings) | Icon alone is acceptable **with** tooltip and `aria-label` |
| Ambiguous or high-stakes action (approve, merge, publish) | Icon + text label |
| Navigation primary item | Icon + text label always |
| Dense toolbar with ≥5 actions | Icon + tooltip |
| Destructive confirmation | Text label always; icon optional |
| Error/warning status | Icon + text; never icon alone |

Rule of thumb: if a user must guess, add text. If a user has seen it 100 times and the metaphor is universal, icon alone with a tooltip is acceptable.

Never rely on an icon alone to convey status — pair with color and text.

---

# 5. Accessibility (`aria`)

- **Decorative icons** (icon repeats adjacent text): `aria-hidden="true"` and `focusable="false"`.
- **Meaningful icons** (icon is the only content of a control): the control gets `aria-label` describing the action; the SVG itself stays `aria-hidden="true"`.
- Never put the label on the `<svg>`; put it on the interactive ancestor.
- Icon + text controls: the text is the accessible name; no `aria-label` needed unless it would be redundant/confusing.
- Focusable SVGs inside buttons must have `focusable="false"` for IE/legacy Edge compatibility.
- Tooltip text is **not** an accessible name substitute; use `aria-describedby` only as supplementary.

```html
<button aria-label="Delete draft">
  <svg aria-hidden="true" focusable="false">…</svg>
</button>
```

---

# 6. Color & Theming

- Icons inherit `color` from their context. Set color via semantic tokens on the parent.
- Disabled icons: inherit the disabled text token plus reduced opacity — do not apply a separate gray hex.
- Status icons: use `success`, `warning`, `danger` text tokens.
- In dark mode, no icon-specific work is needed if `currentColor` is used throughout.

---

# 7. Review Checklist

1. 24px grid, 20px live area, correct size token.
2. 1.5px stroke, round caps/joins, `currentColor`.
3. Single icon family; no emoji.
4. `aria-hidden` on decorative; `aria-label` on icon-only controls.
5. Icon-only controls have tooltips.
6. Meaningful icon paired with text.
7. Optical alignment verified at `icon-sm` (16px).

---
END OF DOCUMENT
