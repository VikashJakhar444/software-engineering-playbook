# ANTI-PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Known failure patterns — recognized by symptoms, corrected by specific moves. Knowing the anti-pattern's name is the first detection step.

---

# 1. God Object / God Class

**Symptoms:** one class/module knows everything; every change touches it; merge conflicts concentrate; tests for it take minutes.
**Why harmful:** blast radius of any change = whole system; impossible to reason about in isolation.
**Fix:** extract by responsibility (domain slices); depend on interfaces; enforce boundaries with dependency rules in CI.

---

# 2. Golden Hammer

**Symptoms:** every problem solved with the same tool/pattern (microservices everywhere, regex for parsing, inheritance for everything); "because we always do it this way."
**Why harmful:** tool-problem mismatch; complexity where none needed.
**Fix:** explicitly evaluate fit per the Decision Frameworks; require justification naming WHY this tool for THIS problem; reward choosing boring-fit tools.

---

# 3. Copy-Paste Programming

**Symptoms:** near-identical blocks across files; bug fixed in three places but missed in the fourth.
**Why harmful:** drift, multiplied bugs, false confidence (fix only reached some copies).
**Fix:** extract shared function/module NOW (rule of three is a guideline, not a license to wait forever for critical logic); deduplication refactors scheduled like features; linters catch duplication patterns.

---

# 4. Premature Abstraction

**Symptoms:** interfaces for one implementation; "flexible" config for single use; speculative generics.
**Why harmful:** indirection cost paid immediately; wrong guesses fossilize; harder to read than the simple version.
**Fix:** concretize first, abstract on the second real use with the second real variation visible; YAGNI as review culture ("what's the second use case?").

---

# 5. Big Ball of Mud

**Symptoms:** no discernible architecture; changes require reading half the codebase; onboarding measured in months; fear-driven deployments.
**Why harmful:** velocity collapse; key-person risk; incidents hard to diagnose.
**Fix:** strangler-style extraction (see Rewrite vs Refactor); add seams at module boundaries first; freeze new features in the worst zone while refactoring (ruthless but honest); architecture tests to stop the bleeding.

---

# 6. Optimization Without Measurement

**Symptoms:** complex caching/indexing/async added "to be fast"; no before/after numbers; system got slower or more fragile.
**Why harmful:** wasted effort; added failure modes; obscures the real bottleneck.
**Fix:** baseline → change → re-measure with numbers attached to every optimization PR; reject PRs without before/after evidence for perf claims.

---

# 7. The "Temporary" Code

**Symptoms:** TODO/temporary hacks older than six months; flag-ridden special cases; "we'll clean it up next sprint" never scheduled.
**Why harmful:** permanent debt disguised as process; every reader must re-derive the hack's constraints.
**Fix:** every temporary hack gets: owner, ticket, and expiry date — tracked, reviewed like features; expired hacks without tickets get fixed or formally accepted in tech-debt review; "temporary" without a date is just code.

---

# 8. Vendor Lock-In Trap

**Symptoms:** proprietary APIs everywhere; cannot exit without rewrite; pricing power realized at renewal; provider incident = your total outage with no fallback.
**Why harmful:** commercial and technical hostage situations.
**Fix:** apply Develop vs Integrate gates; abstraction only where exit would be catastrophic; tested export paths; contractual price caps (see Vendor Selection).

---

# 9. Silent Failure / Swallowed Errors

**Symptoms:** empty catch blocks; `except: pass`; functions returning null on error; "it should work" debugging.
**Why harmful:** failures become invisible data corruption; debugging without error signals = days.
**Fix:** catch with logging + typed handling; linter rule against empty catch; errors either handled or propagated; alert on error-rate, not just on crashes.

---

# 10. Death by a Thousand Abstractions

**Symptoms:**10 layers between HTTP handler and DB; jumping through5 files to trace one call; "enterprise" structure for a small app.
**Why harmful:** cognitive load, navigation cost, debuggability collapse — abstraction tax with no reuse payoff.
**Fix:** flatten until it hurts twice (rule: prefer direct call until a second implementation or cross-cutting need exists); architecture review asks "what does this layer DO that the next doesn't?"

---

# 11. Scope Creep by Stealth

**Symptoms:** PRs titled "fix" containing features; "while I was here" changes; acceptance criteria drifting during review.
**Why harmful:** unreviewed risk, untested surface, unpredictable delivery.
**Fix:** PR discipline (one intent per PR); scope changes → new ticket + re-estimation; reviewers reject mixed intents; "while here" → follow-up ticket.

---

# 12. Hero Culture

**Symptoms:** certain people get paged always; fixes happen only when X is online; knowledge in DMs; burnout signals.
**Why harmful:** bus factor1; unsustainable; hides systemic gaps behind individual heroism.
**Fix:** incident action items address SYSTEM gaps (runbooks, alerts, tests); rotate on-call; every fix lands as docs+automation so next time anyone can do it; celebrate prevention, not late-night saves.

---

# 13. Rubber-Stamp Reviews

**Symptoms:** approvals in seconds; comments only on formatting; LGTM without reading; review as ceremony.
**Why harmful:** defects slip with false confidence; quality theater.
**Fix:** reviewers state what they checked; small PRs make real review possible; author test: "could a stranger catch the bug in this diff?" — if reviews never catch anything, PRs are too big or reviewers disengaged; sampling audits of review depth.

---

# 14. Cargo Cult Processes

**Symptoms:** ceremonies without outcomes (standups that report to no one, retros with never-closed actions, checklists nobody reads); process copied without understanding its purpose.
**Why harmful:** time drain; cynicism; real controls diluted among fake ones.
**Fix:** every process names its purpose and success measure; kill or fix processes that fail their measure for two cycles; new process requires a trial period with explicit review.

---

# 15. Detection Guide (When Reviewing Code/Design)

Ask these — each maps to an anti-pattern:

- How many places must change for one feature? (duplication / god object)
- What's the second use case for this abstraction? (premature abstraction)
- Where are the before/after numbers? (unmeasured optimization)
- What's the expiry date on this temporary path? (temporary code)
- Who else can operate this without pinging one person? (hero culture)
- What happens if this dependency dies tomorrow? (lock-in)
- What does this layer add that the next doesn't? (abstraction death)
- Which of the15 above did this design review just find? (name it, fix it)

---

# 16. Verification

- Review checklists include the detection questions (Section15).
- Architecture tests enforce boundaries (god-object and ball-of-mud prevention is automated, not remembered).
- Tech-debt register: "temporary" items with dates — reviewed monthly, zero expired silently.
- Duplication metric trended (or sampled) — rising duplication triggers refactoring capacity allocation.
- Anti-pattern names used in review comments — shared vocabulary keeps detection sharp.

---

END OF DOCUMENT
