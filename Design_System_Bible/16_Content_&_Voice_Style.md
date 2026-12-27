# CONTENT & VOICE STYLE

Version: 1.0
Status: Official
Phase: 6 — Design System Bible
Authority: Mandatory

---

# 1. Voice

Our voice is **clear, direct, and calm**. We write like a competent colleague: we say what happened, what it means, and what to do next.

| We are | We are not |
|---|---|
| Concise | Chatty, jokey |
| Specific | Vague, euphemistic |
| Actionable | Blaming the user |
| Confident | Exclamation-marked |
| Plain | Corporate or technical jargon |

Tone adjusts by context, voice does not:

- **Success**: brief, factual. "Project created." (not "🎉 Awesome! Your project was successfully created!")
- **Error**: factual + next step. Never blame. Never "Oops!" for system failures.
- **Empty state**: explain + invite action.
- **Destructive**: serious, explicit about consequences.
- **Marketing**: may be warmer and more expressive; still never hype-driven.

---

# 2. UI Copy Rules

## 2.1 Buttons

- Verb-first, sentence case: `Save changes`, `Create project`, `Invite member`.
- Name the action, not the object generic: `Delete project`, not `OK` or `Yes`.
- Primary button per view = the single most likely next step. One only.
- Destructive buttons state the verb: `Delete`, `Remove`, `Revoke` — never `Confirm`.
- Cancel buttons say `Cancel` (or `Keep editing` when it clarifies).
- Avoid `Submit`. Use the specific action: `Send invite`, `Apply filters`, `Publish post`.
- Loading labels: `Saving…`, `Sending…` — same verb, present participle.

## 2.2 Titles & headings

- Page titles: noun phrase, sentence case, no ending period. `Project settings`.
- Section headings: noun phrase. `Notification preferences`.
- Never title case. Never ALL CAPS.

## 2.3 Labels & field copy

- Labels: noun phrases. `Email address`, `Start date`.
- Placeholders are hints, never labels. `name@example.com`, `MM/DD/YYYY`.
- Helper text: one sentence, explains why/format. Max 2 lines.

## 2.4 Messages

- Error messages: what happened + what to do. Max 2 sentences.
- Success messages: what happened. No exclamation marks.
- Toasts: ≤1 sentence. ≤80 characters where possible.

---

# 3. Error Messages

Pattern: **[What failed] + [why, if known] + [next step]**.

| Bad | Good |
|---|---|
| Error! | Couldn't save your changes. Check your connection and try again. |
| Invalid input | Enter a date in the format MM/DD/YYYY. |
| Something went wrong | We couldn't load this project. Retry, or contact support if it keeps failing. |
| Unauthorized | You don't have access to this project. Ask a workspace admin for access. |
| 404 | This page doesn't exist. Go to Dashboard. |
| Field required | Enter your work email. |
| Password too short | Use at least 12 characters. |

Rules:

- Never expose stack traces, SQL, internal codes, or API paths to users.
- Never blame: no "You entered an invalid…", no "Oops, you broke it!".
- One error message per field. No error storms.
- Global failures (500): "We couldn't complete that. Your work isn't lost — try again." plus a reference ID if available.

---

# 4. Capitalization

- **Sentence case everywhere** in UI: buttons, labels, headings, menus, table headers, toasts.
- Proper nouns keep their casing: GitHub, PostgreSQL, macOS, SSO.
- Acronyms uppercase: API, URL, SQL, ID. Two-letter: OK. Do not capitalize prepositions in titles.
- Code, file names, and identifiers: verbatim, no transformation.
- Badges/status labels: sentence case. `Active`, not `ACTIVE` — exception: uppercase micro-labels at `text-xs` 600 with `+0.06em` tracking are permitted only for eyebrows/overlines.

---

# 5. Pluralization & Numbers

- Use ICU MessageFormat or the platform's plural API — never string concatenation.
- Zero: treat as plural in English ("0 results") unless the copy reads better singular ("No results found" is acceptable as an explicit empty string).
- Numbers: thousands separators in prose (1,240). No separators in tables of IDs/codes.
- Currency: symbol first, no decimals for whole amounts in UI ($49), decimals when cents matter ($49.99). One format per screen.
- Percentages: whole numbers unless precision matters (0.5%).
- Dates in UI: `MMM D, YYYY` (Dec 27, 2026). Tables may use `YYYY-MM-DD` for sortability. Never numeric-only ambiguous forms (12/03/2026) in prose.
- Times: 12-hour with meridiem in prose (`3:45 PM`), 24-hour allowed in logs/tables. Always state the timezone when it's not the user's local.
- Ranges use an en dash: `1–10`, `$20–$30`.

---

# 6. Localization Readability

- Do not build sentences by concatenating fragments; plurals, gender, and word order vary.
- Reserve 30–40% text expansion headroom for buttons and nav labels (German, Finnish). Test at 40% expansion.
- Do not embed text in images.
- Do not use ASCII-art arrows or typographic symbols as the only indicator; use icons with translatable labels.
- Keep dates, numbers, and currency via locale-aware formatters, never hand-formatted strings.
- Text must not be baked into SVGs; use `<text>` nodes or external labels.
- RTL readiness: use logical CSS properties (`margin-inline-start`, `padding-inline`, `inset-inline-end`) instead of `left/right`. Flip icons that indicate direction (chevrons, back arrows) — do not flip informational icons.
- Keyboard shortcuts in copy: format as `<kbd>` and keep locale-specific notes (Cmd vs Ctrl).
- Length limits in tables/toasts should be enforced with truncation, not by cutting sentences in source.

---

# 7. Review Checklist

1. Sentence case throughout; no exclamation marks outside marketing.
2. Buttons verb-first and specific; one primary action per view.
3. Errors follow the what/why/next pattern; no internal details leaked.
4. No concatenated plural/date/currency strings.
5. No text in images; logical CSS properties for RTL.
6. Text expansion tested at 140%.
7. Terminology matches the product glossary (one term per concept).

---
END OF DOCUMENT
