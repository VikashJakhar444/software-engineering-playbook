# FORMS & INPUTS

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Input Anatomy

Every field is built from five parts, in order:

1. **Label** — always present, always visible (placeholders are not labels).
2. **Input control** — text field, select, textarea, etc.
3. **Help text** — optional guidance, below control.
4. **Error message** — appears below control, replaces help text on error.
5. **Character counter** — only where a limit exists.

Spacing: label → control `space-1` (4px); control → help/error `space-1`; between fields `space-6`.

---

# 2. Input States

| State | Visual | ARIA |
|---|---|---|
| Default | `border-default`, `bg-surface` | — |
| Hover | `border-strong` | — |
| Focus | `border-brand` + focus ring (`2px solid --color-focus-ring`, offset 2px) | — |
| Filled | Same as default; `text-primary` | — |
| Disabled | `opacity: 0.5`, `cursor: not-allowed`, `bg-canvas` | `disabled` |
| Read-only | `bg-canvas`, no border change, `cursor: default` | `readonly` |
| Error | `border-danger`, `aria-invalid="true"` | `aria-describedby` → error id |
| Success (optional) | `border-success` + check icon | `aria-describedby` → hint id |

Rules:

- Never remove the focus ring. Never use `outline: none` without a replacement.
- Placeholder text uses `text-muted` and must never be the only label.
- Field height: `sm` 32px, `md` 40px, `lg` 48px. Textarea min-height 96px.
- Input padding-inline: `space-3`. Inputs are `radius-md`.

---

# 3. Labels, Help, and Error Patterns

- Label text: sentence case, imperative where it's an action ("Email address", "Search projects").
- Every control has a programmatically associated `<label>` (or `aria-label` when visually hidden).
- Help text explains *how* or *why*, not *what* the field is: "Use your work email so we can match your SSO account."
- Error messages are specific and actionable, never "Invalid input":
  - Bad: `Invalid input.`
  - Good: `Enter a date in the format MM/DD/YYYY.`
  - Good: `That email is already registered. Sign in instead.`
- Error text is `text-danger` with an error icon; color is never the only signal.
- One error summary block at the top of the form when submission fails; each entry links to its field.

---

# 4. Validation Timing

| Rule | Timing |
|---|---|
| Required presence | On blur, then on every change after first error |
| Format (email, URL, date) | On blur |
| Cross-field (password match, end > start) | On change of either field once both are touched |
| Async (username availability) | On blur, debounced 400ms, with a "Checking…" state |
| On submit | Validate everything; focus the first invalid field; show error summary |
| Never | Validate on every keystroke before first blur (premature errors) |

Do not disable the submit button as a validation strategy. Let users submit and receive errors.

---

# 5. Required vs Optional

- Mark **optional** fields with `(optional)` in the label. Assume required by default.
- If a form has more optional than required fields, mark required with `*` plus the word "required" in `aria-required`.
- Never use an asterisk without an explanation somewhere on the form.
- Destructive or irreversible inputs (delete confirmations) require typed confirmation, not just a checkbox.

---

# 6. Select vs Radio vs Checkbox Decision

| Need | Control |
|---|---|
| Choose exactly one from ≤5 visible options | **Radio group** (always all options visible) |
| Choose one from >7 options, or options are searchable | **Select** (native `<select>` or system Combobox) |
| Choose one where options are a single well-known value set (country, currency) with search | **Combobox** |
| Toggle a single independent setting on/off | **Switch** (only when the change takes effect immediately) |
| Choose one or more from a list (tags, permissions) | **Multi-select combobox** |
| Opt in/out of one item | **Checkbox** |
| Bulk select in a table | Checkbox in header + row checkboxes |
| Agree to terms | Checkbox, never a switch |

Rules:

- Never use a select for 2–3 options; use radios.
- Never use checkboxes for mutually exclusive choices.
- Radio/checkbox groups: 24×24px hit area minimum, 8px vertical gap between options.
- Group with `<fieldset>` + `<legend>`; legend is the group label.

---

# 7. Accessibility

- Programmatic label association is non-negotiable (`<label for>` or wrapping).
- Error state: `aria-invalid="true"` + `aria-describedby` pointing to the error element's `id`.
- Error messages: `role="alert"` on newly inserted errors (submit-time), not on inline blur errors.
- Required: `required` + `aria-required="true"`.
- Grouped controls: `fieldset`/`legend` or `role="radiogroup"` with `aria-labelledby`.
- Autocomplete tokens are mandatory for personal data fields: `autocomplete="email"`, `"tel"`, `"name"`, `"street-address"`, `"cc-number"`.
- Input types: `type="email"`, `type="tel"`, `type="url"`, `type="number"` where appropriate — but never `type="number"` for things that aren't arithmetic (IDs, phone numbers, zip codes).
- Touch targets ≥ 44×44px including label hit area.
- Keyboard: radios navigate with arrow keys (native), tab moves between groups; switches respond to `Space`.

---

# 8. Review Checklist

1. Visible label on every control; placeholder is never the label.
2. All states implemented: default, hover, focus, disabled, error.
3. Validation timing matches §4.
4. Control type matches the §6 decision table.
5. Errors are specific, actionable, announced.
6. `autocomplete` tokens set on personal-data fields.
7. Keyboard-only completion of the full form works.
8. axe `label`, `aria-*`, `color-contrast` rules pass.

---
END OF DOCUMENT
