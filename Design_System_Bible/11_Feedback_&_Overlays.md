# FEEDBACK & OVERLAYS

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Decision Rules: Toast vs Modal vs Inline Banner

| Criterion | Toast | Modal | Inline banner |
|---|---|---|---|
| Needs user response? | No | **Yes** | Sometimes |
| Blocks current work? | No | Yes | No |
| Lifespan | 4–8s auto-dismiss (errors: persistent) | Until dismissed | Until resolved / permanently |
| Position | Top-right (or bottom on mobile), above `z-toast` | Centered, `z-modal` with backdrop | In-flow, top of page/section |
| Max concurrent | 3; queue beyond | 1 at a time | 1 per region |
| Content limit | 1 sentence + optional action | Title, body, actions | Title + 1–2 sentences + optional action |

**Rules:**

- **Modal** only when the user cannot meaningfully continue until they respond (confirm delete, unsaved changes, mandatory choice).
- **Toast** for transient confirmations of user-initiated actions ("Draft saved", "Invite sent").
- **Inline banner** for persistent system or page-level information (maintenance notice, degraded status, form-level errors).
- Never use a toast as the only record of an error. Never use a modal for information the user can dismiss without consequence — use a banner.
- Never stack a modal on a modal. Use an inner sheet or replace content.

---

# 2. Confirm Dialogs (Destructive Actions)

Requirements for any irreversible or destructive action:

1. Title states the action and the object: **"Delete project ‘Apollo’?"**
2. Body states the consequence concretely: "This permanently deletes 14 files and cannot be undone."
3. For high-stakes deletion, require typed confirmation of the object name.
4. Default focus lands on the **safe** action (Cancel), never the destructive one.
5. Destructive button: `variant="destructive"`, visually distinct, placed **rightmost** only if that is the platform convention — otherwise left; never adjacent-identical to Cancel.
6. Escape closes the dialog without executing the action.
7. Backdrop click closes (does not execute) for non-critical dialogs; for critical flows, backdrop click is ignored.
8. Return focus to the invoking trigger on close.
9. Never phrase destructive confirmation as a Yes/No question. Phrase it as an action.
10. Loading state on confirm: button shows spinner, dialog cannot be dismissed mid-request.

---

# 3. Loading States

| Duration | Pattern |
|---|---|
| < 200ms | No indicator (perceived as instant) |
| 200ms – 1s | Inline spinner within the control (button spinner), keep layout stable |
| 1s – 10s | Skeleton screen for content regions; spinner for actions; `aria-busy` |
| > 10s | Progress indicator with percentage or elapsed time + "Still working…" message |
| Unknown / indefinite | Indeterminate progress bar + cancel option where feasible |

Rules:

- Skeletons must match the final layout's dimensions exactly (zero layout shift on load).
- Never show a full-page spinner when a skeleton will do.
- Disable re-submission while a request is in flight; show `aria-busy="true"`.
- Optimistic UI is permitted only for reversible actions (like, pin, reorder) with rollback on failure.

---

# 4. Empty States

Every list, table, and data view needs four empty-state variants:

| Variant | Trigger | Content |
|---|---|---|
| First-use | Zero items, never used | Illustration, one-sentence explanation, primary CTA |
| No results | Filters/search yield nothing | "No results for ‘{query}’", suggest clearing filters, secondary CTA |
| No permission | Access denied | Explanation of why + how to request access |
| Error | Load failed | Error message, Retry button |

Rules:

- Never render an empty table body with just headers.
- Empty states are left-aligned in data views, centered in full-page views.
- Copy: state the situation, then the next action. No jokes in error/permission states.
- Illustration optional; text + CTA is the minimum.

---

# 5. Toast Specifications

- Position: `top-inline-end` on desktop, `bottom-center` on mobile; `z-toast`.
- Auto-dismiss: success/info 5s, warning 8s, error persistent (with dismiss).
- Pause on hover/focus; resume on leave. Timer must pause when the window is unfocused.
- Max 3 visible; additional toasts queue. Queue drains at one per 500ms.
- Include an action button only when the action is time-sensitive and reversible (Undo).
- `role="status"` + `aria-live="polite"` for success/info; `role="alert"` + `assertive` for errors.
- Never place critical information only in a toast (it disappears).
- Container must be keyboard reachable: each toast's dismiss button is in the tab order.

---

# 6. Modal Specifications

- Widths: `sm` 400px, `md` 560px, `lg` 720px. Never full-width on desktop.
- Backdrop: `rgba(0,0,0,0.5)` light, `0.7` dark; click-to-close behavior per §2.
- Focus trap inside dialog; `role="dialog"` `aria-modal="true"`; `aria-labelledby` → title, `aria-describedby` → body.
- Escape closes (unless the dialog is blocking an irreversible in-progress operation).
- Scroll lock on body; preserve scroll position on close.
- Mobile: full-height sheet, bottom-aligned, drag handle optional, swipe-down to dismiss for non-critical only.
- Enter activates the primary action only when focus is not in a textarea.

---

# 7. Review Checklist

1. Overlay type matches the §1 decision table.
2. Destructive confirmations follow all 10 rules in §2.
3. Loading pattern matches duration tier; no layout shift.
4. All four empty-state variants exist for every data view.
5. Toasts are announced, capped at 3, pause on hover.
6. Modals trap focus, label themselves, return focus on close.
7. No information exists only in a transient overlay.

---
END OF DOCUMENT
