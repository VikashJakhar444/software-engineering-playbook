# DESIGN SYSTEM FOUNDATION

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Purpose

This folder is the single source of truth for how the product looks, behaves, and feels. It exists to eliminate design drift, accelerate delivery, and guarantee accessibility. Every screen, component, and pull request is measured against these documents.

The Design System Bible is mandatory. Deviations require a written exception approved by the Design System Owner.

---

# 2. Principles

## 2.1 Consistency

- One button exists per intent. Do not invent variants.
- Spacing follows the spacing scale only. No magic pixels.
- Color comes from tokens only. Hard-coded hex values are a defect.
- The same action uses the same label in the same place across all flows.

## 2.2 Accessibility

- WCAG 2.1 AA is the floor, not the goal. Target AAA where practical.
- Every interactive element is keyboard reachable and focus visible.
- Color is never the sole carrier of meaning.
- Contrast ratios are specified per token role in `02_Color_System.md`.

## 2.3 Efficiency

- Design once, reuse everywhere. A new component requires evidence that no existing component covers the case.
- Tokens map 1:1 to code. Handoff contains no unresolvable values.
- Documentation lives next to the component (Storybook), not in slides.

---

# 3. Anatomy of a Design System

| Layer | Document | Question it answers |
|---|---|---|
| Foundation | `00`–`05` | What are the primitives? |
| Components | `06`–`13` | How do primitives combine? |
| Standards | `14`–`16` | What quality bar must pass? |
| Process | `17`–`19` | How do we ship and verify it? |

Layer order matters. Never define a component that contradicts a token rule. Never define a token that contradicts an accessibility rule.

---

# 4. Governance

## 4.1 Roles

| Role | Responsibility |
|---|---|
| Design System Owner | Final say on exceptions, version releases |
| Component Maintainers | One per component; reviews PRs touching it |
| Contributors | Any engineer/designer proposing changes |
| QA | Runs visual regression and accessibility gates |

## 4.2 Change process

1. Open an RFC issue describing the problem, not the solution.
2. Show evidence: at least two call sites need the change, or a WCAG failure exists.
3. Prototype in a branch. Add or update Storybook stories.
4. Update the relevant Bible file in the same pull request.
5. Design System Owner approves. Merge triggers a minor version bump.

## 4.3 Deprecation

- Mark deprecated components in Storybook and in this Bible with a removal date.
- Support period: minimum two minor releases or 60 days, whichever is longer.
- Provide a codemod or migration note for every deprecation.

---

# 5. Adoption Strategy

1. **Inventory** — list all existing UI code; map each item to a Bible section.
2. **Conform** — replace one-off implementations with system components, highest-traffic screen first.
3. **Gate** — add lint rules and visual regression to CI so drift cannot re-enter.
4. **Measure** — track: % screens on system components, open accessibility defects, design review cycle time.
5. **Iterate** — quarterly audit; fold repeated exceptions into new components.

Adoption target: 95% of rendered UI produced by system components within two quarters.

---

# 6. Index of This Folder

| File | Title |
|---|---|
| `00_Design_System_Foundation.md` | Design System Foundation |
| `01_Design_Tokens.md` | Design Tokens |
| `02_Color_System.md` | Color System |
| `03_Typography_System.md` | Typography System |
| `04_Spacing_&_Layout.md` | Spacing & Layout |
| `05_Grid_&_Responsive.md` | Grid & Responsive |
| `06_Component_Standards.md` | Component Standards |
| `07_Iconography.md` | Iconography |
| `08_Motion_&_Animation.md` | Motion & Animation |
| `09_Dark_Mode_&_Theming.md` | Dark Mode & Theming |
| `10_Forms_&_Inputs.md` | Forms & Inputs |
| `11_Feedback_&_Overlays.md` | Feedback & Overlays |
| `12_Navigation_&_Information_Architecture.md` | Navigation & Information Architecture |
| `13_Data_Display.md` | Data Display |
| `14_Accessibility_Standards.md` | Accessibility Standards |
| `15_Imagery_&_Illustration.md` | Imagery & Illustration |
| `16_Content_&_Voice_Style.md` | Content & Voice Style |
| `17_Design_to_Code_Workflow.md` | Design to Code Workflow |
| `18_Documentation_&_Storybook.md` | Documentation & Storybook |
| `19_Visual_QA_&_Regression.md` | Visual QA & Regression |

Read order for new team members: `00` → `01` → `02` → `06` → `14`. All others are reference.

---
END OF DOCUMENT
