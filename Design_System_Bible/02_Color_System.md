# COLOR SYSTEM

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Palette Structure

Three layers: primitive ramps, semantic roles, component aliases.

- **Primitive ramps**: `neutral` (0–950), `brand` (50–900), `success`, `warning`, `danger`, `info`. Each ramp has steps `50, 100, 200, 300, 400, 500, 600, 700, 800, 900`.
- **Semantic roles**: the only colors components may reference.
- **Component aliases**: `--button-bg`, `--card-border`, etc.

Never reference a ramp step from a component. Always go through a role.

---

# 2. Semantic Roles

| Role token | Purpose | Light default | Dark default |
|---|---|---|---|
| `--color-bg-canvas` | Page background | `neutral.0` | `neutral.950` |
| `--color-bg-surface` | Cards, panels | `neutral.50` | `neutral.900` |
| `--color-bg-surface-raised` | Popovers, menus | `white` | `neutral.800` |
| `--color-bg-inverse` | Inverted blocks | `neutral.900` | `neutral.100` |
| `--color-text-primary` | Headings, body | `neutral.900` | `neutral.50` |
| `--color-text-secondary` | Supporting copy | `neutral.600` | `neutral.400` |
| `--color-text-muted` | Placeholders, captions | `neutral.500` | `neutral.500` |
| `--color-text-inverse` | Text on inverse | `neutral.50` | `neutral.900` |
| `--color-border-default` | Dividers, inputs | `neutral.200` | `neutral.700` |
| `--color-border-strong` | Emphasized outlines | `neutral.400` | `neutral.500` |
| `--color-brand-bg` | Primary action fill | `brand.600` | `brand.500` |
| `--color-brand-text` | Links, brand text | `brand.700` | `brand.300` |
| `--color-success-bg` / `-text` | Positive status | `success.600` / `success.700` | `success.500` / `success.300` |
| `--color-warning-bg` / `-text` | Caution | `warning.500` / `warning.700` | `warning.500` / `warning.300` |
| `--color-danger-bg` / `-text` | Errors, destructive | `danger.600` / `danger.700` | `danger.500` / `danger.300` |

Every surface must declare its intended text role. A surface without a defined text role is a design defect.

---

# 3. Contrast Ratios (WCAG)

Minimums (measured with WCAG 2.1 relative luminance formula):

| Pair | AA | AAA |
|---|---|---|
| Normal text (< 18.66px bold / < 24px regular) on any surface | 4.5:1 | 7:1 |
| Large text (≥ 24px regular, ≥ 18.66px bold) | 3:1 | 4.5:1 |
| UI components and graphical objects (borders, icons, focus rings) | 3:1 | — |
| Non-text content (meaningful images) | 3:1 | — |

Enforced pairs (must pass at AA minimum, target AAA):

- `text-primary` on `bg-canvas` → target 7:1 (AAA).
- `text-primary` on `bg-surface` → minimum 4.5:1.
- `text-secondary` on `bg-surface` → minimum 4.5:1.
- `brand-text` on `bg-canvas` → minimum 4.5:1.
- `border-default` on `bg-surface` → informational only; any input border that conveys state must reach 3:1.
- `danger-text` on `bg-canvas` → minimum 4.5:1.
- Focus ring (`brand.500`) against both adjacent surfaces → minimum 3:1.

A component that fails its pair is blocked from merge. No exceptions without a written accessibility waiver.

---

# 4. Usage Rules

- Maximum two semantic colors per view beyond neutrals (one brand, one status).
- Status colors never fill large background areas; use `subtle` tints (10% opacity of the 600 step) with a strong text/icon pairing.
- Gradients: allowed only for brand hero surfaces. Never behind body text.
- Never use `#000` for text; use `neutral.900`. Never use `#fff` for text on unknown surfaces; use `text-inverse`.

---

# 5. Dark Mode Inversion Rules

Dark mode is a token re-declaration, not an algorithmic inversion.

1. `bg-canvas` moves to `neutral.950`; surfaces lighten upward (`900`, `800`) so elevation reads by lightening, not shadow.
2. Text inverts to the `50`–`100` range; pure white (`neutral.0`) is reserved for one focal element per screen.
3. Brand steps shift down one step (`600` → `500`) to preserve contrast without glowing.
4. Danger/success/warning shift to the `300`–`500` range for text; fills stay at `500` with dark text.
5. Shadows are replaced by a 1px `border-strong` plus a darker surface step. Do not stack both.
6. Re-measure every enforced pair after inversion. Never assume symmetric contrast.

Full strategy: `09_Dark_Mode_&_Theming.md`.

---

# 6. Accessibility Enforcement

- Color is never the sole signal: pair every status color with an icon and a text label.
- Automated check: axe-core rule `color-contrast` in CI on all Storybook stories and the top 20 routes.
- Manual check: sample 5 screens per release with a contrast auditor; record results in the QA log (`19_Visual_QA_&_Regression.md`).

---
END OF DOCUMENT
