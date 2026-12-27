# COMPONENT STANDARDS

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Anatomy of a Component

Every component is defined by six dimensions. A component missing any dimension is incomplete.

| Dimension | Definition | Example (Button) |
|---|---|---|
| Anatomy | Structural parts | Container, label, icon-start, icon-end, spinner |
| Variants | Visual/purpose styles | primary, secondary, ghost, destructive, link |
| Sizes | Scale options | sm, md, lg |
| States | Lifecycle conditions | default, hover, focus, active, disabled, loading, error |
| Props | Public API | `variant`, `size`, `loading`, `disabled` |
| Accessibility | ARIA, keyboard, contrast | role, tabindex, aria-busy, focus ring |

---

# 2. States

Required state handling for every interactive component:

| State | Requirement |
|---|---|
| Default | Baseline; must pass contrast for its text/bg pair |
| Hover | Visible change within 100ms; never color-only for icon-only controls — add a tooltip or label change |
| Focus | `outline: 2px solid var(--color-focus-ring); outline-offset: 2px` — always visible, never removed |
| Active / pressed | Scale or shade shift; must be distinguishable from hover |
| Disabled | `opacity: 0.5` minimum plus `cursor: not-allowed`; `aria-disabled="true"`; **not** `pointer-events: none` if the element must remain discoverable |
| Loading | Replace or augment label with spinner; set `aria-busy="true"`; block re-submission; keep the element's width stable |
| Error | Pair `danger-text` border/icon with an error message; set `aria-invalid="true"` and `aria-describedby` to the message |

Rules:

- Every state must be represented as a Storybook story.
- A state that changes only color must add a shape/icon/text change for non-color signaling.
- Loading state must never change component dimensions (prevents layout shift).

---

# 3. Composition Rules

- Components compose; they do not fork. If Button needs a new look, add a variant — do not clone the component.
- Prefer composition over configuration: `Card.Header`, `Card.Body`, `Card.Footer` over 12 boolean props.
- Limit public props: a component with more than 12 public props needs decomposition.
- Slots/children are preferred over prop drilling of arbitrary content.
- Layout belongs to the consumer, not the component. Components never set their own page margins.
- Data fetching is never inside a presentational component.
- Controlled vs uncontrolled: support both only when the component holds user-entered state (inputs). Otherwise controlled only.

---

# 4. Do / Don't

| Do | Don't |
|---|---|
| Reuse the system Button for every action | Ship a one-off `<button class="blue-btn">` |
| Use semantic tokens for all colors | Hard-code `#3b82f6` |
| Show focus rings on keyboard focus | Remove `outline: none` |
| Handle loading, disabled, and error states | Ship a component that only works in the happy path |
| Name props by intent (`open`, `selected`) | Name by DOM (`isVisible`, `className2`) |
| Keep one component per visual concept | Maintain `ButtonV2`, `ButtonNew`, `ButtonLegacy` |
| Test keyboard-only operation | Rely on hover for essential actions |
| Use a11y attributes from the standards doc | Invent ARIA roles ad hoc |

---

# 5. API Naming for Props

Format: camelCase boolean props are positive and unprefixed (`disabled`, `loading`, `selected`).

| Category | Convention | Examples |
|---|---|---|
| Booleans | Positive, no `is-`/`should-` prefix | `open`, `disabled`, `loading`, `required`, `compact` |
| Negation | `show*` / `hide*` only for visibility toggles | `showHeader`, `hideOnMobile` |
| Variants | Noun from a closed enum | `variant="primary"` |
| Size | `size` with closed enum | `size="sm"` |
| Callbacks | `on` + PastTense event | `onSelect`, `onDismiss`, `onChange` |
| Content | Noun, accepts node | `label`, `title`, `description`, `icon` |
| Data | Plural noun for lists, singular for one | `items`, `user` |
| Controlled value | The state itself, no `-Value` suffix | `value`, `selectedId` |
| Styling escape hatch | `className` only, last prop | `className` |

Closed enums are mandatory for `variant`, `size`, `tone`, `placement`. Free-form strings for these are defects.

---

# 6. Component Lifecycle Checklist

Before a component enters the system:

1. Two or more real consumers exist (or an approved roadmap item).
2. All states implemented and storyed.
3. Keyboard and screen-reader tested.
4. Tokens only; no hard-coded values.
5. Documented in Storybook with props table, usage notes, do/don't.
6. Visual regression baselines captured.
7. Named according to §5 and added to the component inventory (`17_Design_to_Code_Workflow.md`).

---
END OF DOCUMENT
