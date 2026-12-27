# ACCESSIBILITY STANDARDS

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. WCAG 2.1 AA Checklist

| # | Criterion | Level | Requirement |
|---|---|---|---|
| 1 | Non-text contrast | AA | UI components & meaningful graphics ≥ 3:1 |
| 2 | Contrast (text) | AA | Normal text ≥ 4.5:1; large text ≥ 3:1 |
| 3 | Reflow | AA | No 2-D scrolling at 320px width (400% zoom) |
| 4 | Text spacing | AA | No loss of content with increased line/paragraph spacing |
| 5 | Resize text | AA | Text resizable to 200% without loss |
| 6 | Keyboard | AA | All functionality via keyboard, no traps |
| 7 | Focus visible | AA | Visible focus indicator on every focusable element |
| 8 | Focus order | AA | Logical, meaningful tab order |
| 9 | Bypass blocks | AA | Skip link to main content on every page |
| 10 | Page title | AA | Unique, descriptive `<title>` per view |
| 11 | Link purpose | AA | Link text describes destination (or `aria-label` provided) |
| 12 | Labels / instructions | AA | Every input has a programmatic label |
| 13 | Error identification | AA | Errors in text, associated with the field |
| 14 | Error suggestion | A | Correction suggested where known |
| 15 | Status messages | AA | Announced via `role`/`aria-live` |
| 16 | Language | AA | `lang` on `<html>`; language changes marked |
| 17 | Consistent navigation | AA | Nav repeated in same order across pages |
| 18 | Consistent identification | AA | Same icon/label for the same function |
| 19 | Name, role, value | AA | Custom controls expose correct role/state |
| 20 | Role of landmarks | AA | Correct HTML landmarks; one `<main>` |
| 21 | Headings | AA | Sequential, descriptive heading hierarchy |
| 22 | Images | AA | `alt` for informative; empty `alt` for decorative |
| 23 | Motion | AAA-target | `prefers-reduced-motion` respected (org policy) |

Target: 100% AA on automated checks; 100% manual verification of criteria 6–8, 12–15, 19 before release.

---

# 2. Keyboard Navigation

- **Tab** moves focus forward through interactive elements in DOM order; **Shift+Tab** backward.
- **No keyboard traps**: focus must always be escapable via Tab, except inside a modal (Escape closes it).
- **Escape** closes: modals, drawers, dropdowns, popovers, tooltips, command palette.
- **Arrow keys** navigate within composite widgets: radio groups, tab lists, menu items, listboxes, toolbars.
- **Enter** activates buttons/links; **Space** activates buttons, checkboxes, switches (and scrolls pages).
- **Home/End** jump to first/last item in lists, grids, and tab strips.
- **Skip link** "Skip to main content" is the first focusable element on every page.
- Focus never moves to an element hidden by `display: none`; dynamic focus moves (route change, dialog open) must be intentional and announced.
- Custom widgets must implement the keyboard pattern for their ARIA role (see WAI-ARIA Authoring Practices).

Minimum target: every task in the product completable with keyboard only, verified in QA.

---

# 3. Focus Visible

```css
:where(a, button, input, select, textarea, summary, [tabindex]):focus-visible {
  outline: 2px solid var(--color-focus-ring);
  outline-offset: 2px;
}
```

- Never remove focus styles. If the default outline is replaced, the replacement must be ≥ 3:1 against adjacent colors and ≥ 2px thick.
- `:focus-visible` only (no persistent ring on mouse click), **except** for inputs where the ring shows on click too.
- Focus ring must be visible on every background the element can occupy (light, dark, brand surfaces) — verify all three.
- Focus is never hidden behind sticky headers (use `scroll-margin-top`).

---

# 4. ARIA Basics

Use native HTML first. ARIA is a last resort.

| Situation | Correct approach |
|---|---|
| Icon-only button | `<button aria-label="Delete">` |
| Toggle button | `aria-pressed="true|false"` |
| Expandable section | `<button aria-expanded aria-controls>` |
| Modal | `role="dialog" aria-modal="true" aria-labelledby aria-describedby` |
| Toast | `role="status"` (polite) or `role="alert"` (urgent) |
| Current nav item | `aria-current="page"` |
| Form error | `aria-invalid="true"` + `aria-describedby` |
| Loading | `aria-busy="true"` |
| Tabs | `role="tablist|tab"` + `aria-selected` + `aria-controls`; roving tabindex |
| Custom listbox/combobox | Follow the ARIA 1.2 combobox pattern exactly |

Prohibitions:

- No `role` that contradicts the native element (e.g., `role="button"` on a `<div>`).
- No `aria-label` overriding visible text (label in, label out — visible text must be in the accessible name).
- No `aria-hidden="true"` on focusable elements.
- No `alt` duplication of adjacent visible caption on decorative images.
- No `aria-live` region that is populated before it exists in the DOM (create the region, then set text).

---

# 5. Color-Not-Alone Rule

- Every status uses **color + icon + text** (see `13_Data_Display.md` §5).
- Form errors use color + icon + message text.
- Chart series use color + direct label or distinct marker shape.
- Links in body copy are underlined, not color-only.
- Required fields use `*` or "(optional)" text, not red alone.
- Selection state uses a check indicator or border, not just a background tint.

Verification: apply a grayscale filter to the screen; every state, status, and distinction must still be readable.

---

# 6. Testing Method

| Layer | Tool | Frequency | Gate |
|---|---|---|---|
| Static lint | eslint-plugin-jsx-a11y, axe lint rules | Every commit | Blocking |
| Automated | axe-core / Lighthouse / axe in CI on Storybook + top 20 routes | Every PR | Blocking (0 critical/serious) |
| Keyboard pass | Manual: complete 5 core flows keyboard-only | Every release | Blocking |
| Screen reader | NVDA + Firefox (Windows), VoiceOver + Safari (macOS/iOS) | Every release | Blocking |
| Contrast audit | Contrast checker on 5 sampled screens per theme | Every release | Blocking |
| Zoom/reflow | 400% zoom, 320px viewport | Every release | Blocking |
| Reduced motion | OS setting enabled, full flow walk-through | Every release | Blocking |
| User testing | Assistive-tech users on major flows | Quarterly | Findings tracked to closure |

Definition of done for any screen: automated axe clean + keyboard pass + grayscale check + contrast pass on both themes.

---
END OF DOCUMENT
