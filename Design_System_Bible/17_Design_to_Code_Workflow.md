# DESIGN TO CODE WORKFLOW

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Handoff Steps

1. **Design ready gate** — Figma frames marked "Ready for dev"; all components instance-based (no detached layers); no unlinked styles; auto-layout on all containers.
2. **Inventory** — engineer lists every component in the design and maps each to the system inventory (§3). Mark each: `existing`, `variant-needed`, `new`, `one-off`.
3. **Token extraction** — all colors, spacing, type styles, radii resolve to tokens. Any unmapped value goes back to design before code is written.
4. **Breakpoint plan** — confirm the responsive behavior per `05_Grid_&_Responsive.md` §5 for each layout pattern. Design must specify or approve.
5. **State coverage** — confirm hover/focus/disabled/loading/error/empty are designed or derivable from standards.
6. **Build** — implement using system components only; new components follow `06_Component_Standards.md`.
7. **Self-QA** — engineer runs the pixel QA checklist (§5) before requesting review.
8. **Design review** — designer reviews the PR against the Figma frame (not screenshots of screenshots).
9. **Visual regression** — baseline screenshots captured; CI compares.
10. **Sign-off** — designer + engineer approve; ticket moves to Done. Sign-off recorded per `19_Visual_QA_&_Regression.md`.

No step may be skipped for feature work. Hotfixes may compress steps 2–5 into a single checklist but must still pass 7–10.

---

# 2. Token Extraction Procedure

1. In Figma, select the frame → run the token export plugin (Style Dictionary or equivalent).
2. Compare the exported values against the token JSON source (`01_Design_Tokens.md` §4.1).
3. Classify each value:
   - **Matches a token** → use the token name in code.
   - **Near-miss** (e.g., 15px vs `space-4` 16px) → snap to the token; note the adjustment in the PR.
   - **Genuinely new** → open an RFC per `00_Design_System_Foundation.md` §4.2. Do not hard-code while waiting.
4. Delete the plugin export artifact; never commit raw design values.
5. Lint rule (`no-raw-color`, `no-raw-spacing`) must be green in CI.

---

# 3. Component Inventory

Maintain a single inventory table (in the Storybook docs or `18_Documentation_&_Storybook.md`):

| Component | Variants | Sizes | States | Owners | Consumers | Status |
|---|---|---|---|---|---|---|
| Button | primary, secondary, ghost, destructive, link | sm, md, lg | all 7 | @design-system | 42 | Stable |
| Combobox | single, multi, async | sm, md | all 7 | @forms | 9 | Beta |

Rules:

- Every component rendered in the product appears in the inventory.
- `Status` values: `Stable`, `Beta` (breaking changes allowed with notice), `Deprecated` (with removal date).
- Quarterly audit: components with zero consumers are proposed for removal.

---

# 4. Handling One-Off Designs

A one-off is permitted **only** when all five conditions hold:

1. No existing component or composition covers the case (evidence: inventory search).
2. The need is not expected to recur in ≥2 future contexts.
3. It uses system tokens for every value.
4. It is documented in the screen's own docs as a one-off with an owner.
5. Design System Owner approves in the PR.

If a one-off is reused even once, it must be promoted to a component in the next sprint. One-offs that survive two quarters without promotion are deleted or promoted — no third option.

---

# 5. Pixel QA Checklist (engineer self-review)

Run at 3 breakpoints (375, 768, 1440) in both themes:

1. Overlay the Figma frame (or use the diff tool); every element within **2px** of the design.
2. All type styles match the scale (size, weight, line height, tracking).
3. All colors resolve to tokens; zero raw values in the diff of the CSS.
4. Spacing matches the 4/8pt grid; no off-scale values.
5. All interactive states render correctly (hover, focus, disabled, loading, error).
6. Focus rings visible on every focusable element, on both themes.
7. Keyboard-only walk of the screen: tab order logical, no traps, escape works.
8. Empty, loading, and error states present.
9. Content at 140% expansion does not overflow or clip.
10. No layout shift when images/data load.
11. Contrast spot-check on the 3 most-used text pairs.
12. Reduced-motion mode: no unexpected animation.

---

# 6. PR Requirements

- Design token lint clean.
- axe-core clean on the changed routes.
- Storybook story for any new/changed component.
- Bible file updated if a standard changed.
- Before/after screenshots attached for visual changes.
- Design review from the owning designer.

---
END OF DOCUMENT
