# DESIGN TOKENS

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Purpose

Tokens are the atomic values of the system. If a value is not a token, it does not appear in a stylesheet. Tokens decouple intent from raw value, enabling theming, auditability, and one-line brand changes.

---

# 2. Token Tiers

| Tier | Name pattern | Example | Changed by | Example value |
|---|---|---|---|---|
| Primitive (global) | `--<namespace>-<scale>` | `--color-blue-500` | Design System Owner only | `#2563eb` |
| Semantic (alias) | `--<category>-<role>` | `--color-bg-surface` | Design System Owner | `var(--color-white)` |
| Component (local) | `--<component>-<part>` | `--button-bg` | Component maintainer | `var(--color-brand-600)` |

Rules:

- Components consume **semantic** or **component** tokens only. Never a primitive.
- Semantic tokens never point to a raw hex/px value; they alias primitives.
- Component tokens alias semantic tokens, never primitives directly, unless the value is genuinely unique to that component (then document why).

---

# 3. Naming Conventions

Format: `tier-category-role-modifier`

```
--color-bg-surface-raised
--color-text-primary-muted
--space-4
--radius-md
--font-weight-semibold
--duration-fast
--z-index-modal
```

- All lowercase, hyphen-separated.
- Role words come from a fixed vocabulary: `primary`, `secondary`, `muted`, `inverse`, `success`, `warning`, `danger`, `brand`.
- Modifiers are ordered after the role: `-hover`, `-active`, `-disabled`, `-subtle`, `-raised`.
- Never encode raw values in names (`--color-blue-light` is forbidden; use `--color-brand-300`).

---

# 4. Formats

## 4.1 JSON (source of truth)

```json
{
  "color": {
    "bg": {
      "canvas": { "value": "{color.neutral.0}" },
      "surface": { "value": "{color.neutral.50}" }
    }
  }
}
```

## 4.2 CSS custom properties (generated output)

```css
:root {
  --color-bg-canvas: #ffffff;
  --color-bg-surface: #f8fafc;
  --space-4: 1rem;
  --radius-md: 6px;
}
```

## 4.3 Format rules

- Spacing, radius, duration: `px` for radius and borders, `rem` for spacing and font sizes.
- Never emit unitless numbers for spacing.
- Colors: lowercase hex with alpha as 8-digit (`#2563ebff`) or `rgb()` with slash alpha.
- Generate all three outputs (JSON, CSS, TS constants) from one source. Hand-editing generated files is forbidden.

---

# 5. Theming via Tokens

Themes are re-declarations of **semantic** tokens only. Primitives are theme-invariant.

```css
[data-theme="dark"] {
  --color-bg-canvas: var(--color-neutral-950);
  --color-text-primary: var(--color-neutral.50);
}
```

Never swap primitives under a theme selector. Never duplicate component tokens per theme.

---

# 6. Workflow: Adding a Token

1. Confirm no existing token covers the need (search JSON source).
2. Add the primitive first (if a new raw value is required), with a name from the scale.
3. Add the semantic alias that maps role → primitive.
4. Regenerate outputs. Commit JSON and generated files together.
5. Add a visual example to the relevant Bible file.
6. If the token is component-scoped, add it under the component's token block and note it in `18_Documentation_&_Storybook.md`.
7. Version bump: new semantic token = minor; changed value = major with migration note.

---

# 7. Prohibitions

- No raw hex, px, or named colors outside the token JSON.
- No `!important` on token-driven declarations.
- No token with a value used by fewer than one consumer without a documented owner.
- No deleting a semantic token in a minor release.

---
END OF DOCUMENT
