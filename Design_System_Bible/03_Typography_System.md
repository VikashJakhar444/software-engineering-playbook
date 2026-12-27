# TYPOGRAPHY SYSTEM

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Type Scale

Ratio-based scale using a 1.200 (minor third) ratio at desktop, clamped for mobile. Base size is `16px` (`1rem`).

| Token | Size | Line height | Letter spacing | Use |
|---|---|---|---|---|
| `text-2xs` | 11px / 0.6875rem | 16px | +0.02em | Badges, legal microcopy |
| `text-xs` | 12px / 0.75rem | 16px | +0.01em | Table meta, captions |
| `text-sm` | 14px / 0.875rem | 20px | 0 | Secondary text, form help |
| `text-base` | 16px / 1rem | 24px | 0 | Body copy, default UI |
| `text-lg` | 19px / 1.1875rem | 28px | −0.01em | Lead paragraphs |
| `text-xl` | 23px / 1.4375rem | 32px | −0.01em | Page titles (compact) |
| `text-2xl` | 28px / 1.75rem | 36px | −0.02em | Page titles |
| `text-3xl` | 34px / 2.125rem | 40px | −0.02em | Section headers |
| `text-4xl` | 41px / 2.5625rem | 48px | −0.02em | Hero / marketing H1 |
| `text-5xl` | 50px / 3.125rem | 56px | −0.03em | Display (marketing only) |

Rules:

- Never use a size outside the scale. If a size is needed, add a token via the token workflow.
- Do not scale font sizes continuously with viewport. Use discrete steps at breakpoints (see §5).
- Minimum rendered text size: `text-sm` (14px). Body copy in long-form reading views: `text-base` minimum.

---

# 2. Font Families

| Token | Stack | Use |
|---|---|---|
| `--font-sans` | `"Inter", "Segoe UI", system-ui, -apple-system, sans-serif` | UI, body, headings |
| `--font-mono` | `"JetBrains Mono", "SFMono-Regular", Consolas, monospace` | Code, IDs, numeric data, keyboard keys |

- One sans family across the product. No second sans for "brand personality."
- Headings use the same family as body; differentiate with size, weight, and color.
- Load only weights used: `400`, `500`, `600`, `700`. Every additional weight is a performance defect.
- `font-display: swap` is mandatory for webfonts.

---

# 3. Line Heights

| Context | Line height | Reason |
|---|---|---|
| Display / headings | `1.15–1.25` | Tighten for authority |
| UI labels, buttons | `1.0–1.2` (single line) | Optical alignment |
| Body text | `1.5–1.6` | Sustained reading |
| Captions, small text | `1.35–1.45` | Compensate for small size |
| Tables (numeric) | `1.4` | Row scanability |

Never set `line-height: 1` on multi-line text. Never use unitless `1.4` on elements mixing sizes; use explicit px line heights from the scale.

---

# 4. Letter Spacing

- Body and UI: `0`.
- Display sizes (`text-2xl`+): negative tracking as specified in §1.
- Uppercase labels (badges, eyebrows): `+0.06em`, weight 600, size `text-xs` or smaller.
- Never apply negative tracking below `text-lg`.

---

# 5. Responsive Scaling

| Breakpoint | Body size | Title step |
|---|---|---|
| `< 640px` | `text-base` (16px) | Step down one level from desktop spec |
| `640–1023px` | `text-base` | Same as desktop |
| `≥ 1024px` | `text-base` | Desktop spec |

- Only display/marketing type scales between breakpoints. UI type stays fixed.
- Use `clamp()` only for marketing hero text: `clamp(2.5rem, 6vw, 4.5rem)`.
- Never let viewport width change form label or button text size.

---

# 6. Readability Rules

- Measure: `45–75ch` for body copy; ideal `66ch`. Exceeding `80ch` is a defect.
- Justified text is forbidden. Left-align body copy.
- Underline links in body copy; do not rely on color alone.
- Never justify headings. Never center body paragraphs.
- Avoid ALL CAPS beyond `text-xs` labels.
- Numerals in tables: `font-variant-numeric: tabular-nums`.
- Avoid more than three consecutive lines of bold in body copy.
- Paragraph spacing: `1em` bottom margin, no first-line indent.

---

# 7. Pairing Rules

| Heading level | Size token | Weight | Color token |
|---|---|---|---|
| H1 (page) | `text-2xl` | 700 | `text-primary` |
| H2 (section) | `text-xl` | 600 | `text-primary` |
| H3 (subsection) | `text-lg` | 600 | `text-primary` |
| H4 (card title) | `text-base` | 600 | `text-primary` |
| Overline / eyebrow | `text-xs` | 600 uppercase | `text-secondary` |

Semantic HTML heading order must be sequential. Skipping levels for visual size is a defect; adjust size via the pairing table instead.

---
END OF DOCUMENT
