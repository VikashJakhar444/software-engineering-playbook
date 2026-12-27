# UI & DESIGN REVIEW CONFIGURATION

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines how the engine reviews user interface changes against the design system, accessibility requirements, responsive behavior, and visual output.

---

# 2. Review Channels

Four independent channels run for any UI-affecting diff:

| Channel | Input | Tool Class |
|---|---|---|
| A. Token compliance | Source diff | Deterministic + AI |
| B. Accessibility | Source diff + axe results | Deterministic + AI |
| C. Responsive behavior | Source diff + viewport probes | AI |
| D. Visual screenshot | Rendered screenshots | Vision model |

A UI-affecting file is detected by path (`components/`, `*.tsx`, `*.css`, `styles/`) or by import graph distance ≤2 hops from a component root.

---

# 3. Design Token Compliance

The reviewer checks that no raw values bypass the token layer.

**Blocked patterns (High):**

- Raw hex/rgb colors outside `tokens/` or `*.tokens.*`.
- Hard-coded `px` spacing not present in the spacing scale.
- Font sizes not in the type scale.
- Arbitrary `z-index` values outside the approved ladder.
- Inline styles duplicating an existing token.

**Allowed exceptions:**

- `0`, `100%`, `auto`, `transparent`, `currentColor`.
- Layout-specific one-offs documented with `/* design-exception: <ticket> */`.

Example finding:

```
[AI] HIGH DESIGN.RAW_COLOR — src/pages/settings/Panel.tsx:38
Raw color #1A73E8 bypasses the color token layer.
Suggestion: use var(--color-brand-600) from tokens/color.css.
Confidence: 0.94 · Rule DESIGN.RAW_COLOR
```

---

# 4. Spacing Consistency

Checklist applied to changed JSX/markup:

1. Every adjacent sibling gap uses the spacing scale (4, 8, 12, 16, 24, 32, 48, 64).
2. Section padding is consistent with sibling sections in the same view.
3. No magic numbers in `margin`/`padding` outside the scale.
4. Touch targets are at least 44×44 CSS px on interactive elements.
5. Text blocks respect the measure limit (45–75 characters per line for body copy).

Findings below `medium` severity are advisory.

---

# 5. Accessibility Flags

Accessibility checks are split into two tiers.

**Tier 1 — Deterministic (gating on `critical`/`high`):**

- Images without meaningful `alt` (or `alt=""` when decorative is not declared).
- Form inputs without associated `<label>` or `aria-label`.
- Buttons/links with identical accessible names in the same landmark.
- Positive `tabindex` values.
- Interactive elements inside interactive elements.
- Missing `lang` on document root.
- Color contrast below 4.5:1 for text, 3:1 for large text and UI components (computed).

**Tier 2 — AI judgment (advisory):**

- Whether the keyboard order matches visual order.
- Whether error messages are programmatically associated with inputs.
- Whether loading and empty states announce themselves to screen readers.
- Whether focus is trapped correctly in dialogs and restored on close.

Every accessibility finding cites the WCAG 2.2 criterion (e.g., `1.4.3 Contrast (Minimum)`).

---

# 6. Responsive Issues

Probed viewports: 360×640, 768×1024, 1280×800, 1920×1080.

The reviewer flags:

- Horizontal overflow at 360px (measured, not guessed).
- Fixed pixel widths on containers that should be fluid.
- Text truncation without accessible full content.
- Tap targets overlapping at 360px.
- Media query breakpoints that do not match the design system ladder.
- Layout that relies on hover only for essential information.

Findings are advisory except `overflow` at 360px, which is `high`.

---

# 7. Visual Screenshot Review Setup

Procedure:

1. CI builds the PR branch and boots a preview environment.
2. Playwright captures screenshots at the four viewports for every route touched by the diff.
3. Screenshots are hashed against the baseline set in `visual/baselines/`.
4. On mismatch, both images (baseline and candidate) are passed to the vision model with a fixed prompt.
5. The model returns one of: `REGRESSION`, `IMPROVEMENT`, `NEUTRAL`, `UNSURE`.
6. Only `REGRESSION` with confidence ≥0.8 creates a finding. `UNSURE` is logged, never posted.

Vision review prompt contract:

```
You are comparing a baseline UI screenshot with a candidate screenshot from a pull request.
Identify only visual regressions: misalignment, overlap, missing elements, broken layout,
contrast collapse, unintended style change. Ignore content differences that are expected
from the diff. Respond as JSON: {"verdict": "...", "confidence": 0.0, "deltas": [...]}
```

Baselines update only through an explicit human-approved commit to `visual/baselines/`.

---

# 8. Severity Mapping

| Class | Default Severity | Mode |
|---|---|---|
| RAW_COLOR, RAW_SPACING | high | Advisory (gating after precision proven) |
| CONTRAST_FAIL | critical | Gating |
| MISSING_LABEL | high | Gating |
| OVERFLOW_360 | high | Advisory |
| FOCUS_ORDER | medium | Advisory |
| VISUAL_REGRESSION | high | Advisory |
| TOKEN_INCONSISTENCY | low | Advisory |

---

# 9. Configuration Example

```yaml
ui_review:
  tokens:
    enabled: true
    allow_exceptions: true
  accessibility:
    tier1: { enabled: true, gating: [critical, high] }
    tier2: { enabled: true, gating: [] }
  responsive:
    viewports: [360x640, 768x1024, 1280x800, 1920x1080]
  visual:
    enabled: true
    min_confidence: 0.8
    baseline_dir: visual/baselines
```

---

# 10. Prohibited

- No auto-generated "fixes" that restyle components without a human commit.
- No baseline updates from CI.
- No accessibility verdicts without a cited WCAG criterion.
- No dismissal of contrast failures without a documented design decision.

---

END OF DOCUMENT
