# FORMS & VALIDATION PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Form patterns and validation split — client for experience, server for truth — producing forms that are fast, accessible, and impossible to bypass.

---

# 1. The Validation Split (Non-Negotiable)

| | Client | Server |
|---|---|---|
| Purpose | Instant feedback, UX | Security and correctness |
| Can be bypassed | Always (devtools) | — |
| Rules | Friendly duplicates of server rules | THE rules |

**Never** client-only validation for anything that matters (auth, money, data integrity). Server re-validates everything; client validates for speed and guidance.

---

# 2. Validation Timing

- **On blur / on submit** for most fields — validating every keystroke from the first character ("Email is invalid" while typing) is hostile.
- **On change after first error:** once a field has failed, re-validate on change (user is fixing it — show live progress toward valid).
- **Async uniqueness checks** (username/email): debounce ≥300ms, show "checking…" state, handle race (last response wins), never block submit on stale async.
- **Submit:** validate all; focus first invalid field; summary at top with links to each invalid field (critical for long forms).

---

# 3. Error Presentation

- Field-level error directly under the field, tied via `aria-describedby` + `aria-invalid`.
- Error text states the fix: "Password needs12+ characters" not "Invalid input."
- Server errors map to fields when possible (server returns field: message structure); unmapped errors → form-level banner.
- Never rely on color alone (red text + icon + message).
- Clear error when field becomes valid — don't make users resubmit to clear stale errors.

---

# 4. Field Patterns

- **Labels:** visible label above input (placeholder is NOT a label — it disappears on input, fails a11y).
- **Required:** visible marker + `required` attr; optional fields marked optional (better than marking all required).
- **Input types:** `type="email/tel/url/number/date"` — gets mobile keyboards + native validation basics.
- **Autocomplete attributes:** name, email, address, cc — password managers and browsers depend on them.
- **Character limits:** show counter when approaching limit (e.g., at80%), hard-stop at max with clear feedback.
- **Format-as-you-type** (phone, card): visual formatting only; store raw — validation on the raw value.

---

# 5. Dependent Fields

- Show/hide or enable/disable fields based on prior answers (country → state list; "other" → text input).
- Hidden fields: excluded from validation AND submission (not just CSS-hidden — unmount or skip in payload).
- Changing a parent field resets dependent values explicitly (stale dependent data is a classic bug: country changed, state still old).

---

# 6. Submission States

```
idle → submitting → success | error
```

- **Submitting:** disable double-submit (button disabled + guard), spinner in button, keep values visible.
- **Success:** navigate, or inline success with cleared/confirmed form per UX; DO NOT clear the form before server confirms.
- **Error:** values preserved (users never retype), error shown, retry = resubmit (idempotency key for risky ops to avoid duplicates on flaky networks).
- **Timeout/ambiguous outcome:** treat as unknown — idempotency key lets client retry safely; without it, check server state before re-sending (duplicate orders otherwise).

---

# 7. Multi-Step Forms

- Progress indicator (step X of Y) with step names; steps clickable only for completed ones.
- Draft persistence: server-side per session or local storage — refresh/crash must not lose input (users assume autosave; make it true).
- Validation per step on "Next" — don't let users reach the end with errors from step1.
- Review step before final submit for high-stakes flows (application, checkout).
- Back navigation preserves entered data.

---

# 8. Schema Validation (Code-Level)

- One schema (zod/class, JSON schema, framework validators) shared client + server where stack allows — single source of truth for rules.
- Server validates at the boundary (route handler) — before business logic, before DB.
- Output types derived from schemas (TypeScript inference) — no drift between validator and types.
- Unknown fields: strip (default) or reject — decide explicitly; mass-assignment bugs come from lax parsing.

---

# 9. Anti-Patterns

- Placeholder-as-label; color-only errors.
- Client-only validation.
- Clearing forms on error or before server success.
- Validating on every keystroke from character one.
- Hidden-but-submitted fields (tampering + stale data).
- One giant unvalidated JSON blob endpoint with validation "somewhere in the middle."
- Alert() for errors (inaccessible, destroys context).

---

# 10. Verification

- Devtools bypass test: client validation disabled → server still rejects invalid payloads (every form).
- Keyboard + screen reader pass: errors announced, focus moves to first error on submit.
- Double-click submit → exactly one record created (idempotency proven).
- Network-failure test: submit on offline → values intact, clear retry path.
- i18n check: error strings externalized (not hardcoded) if product localizes.

---

END OF DOCUMENT
