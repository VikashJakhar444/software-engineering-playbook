# AUTHENTICATION PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns for proving identity — sessions, JWT, OAuth2/OIDC, passwordless/passkeys, MFA, token refresh — with the trade-offs stated so teams stop arguing from blog posts.

---

# 1. Session vs Token (The Foundational Choice)

| | Server-side session | Stateless token (JWT-class) |
|---|---|---|
| Revocation | Immediate (delete/invalidate server-side) | Hard before expiry (requires denylist/state) |
| Scale | Session store needed (Redis/DB) — still cheap | No session lookups; validation is local |
| Logout everywhere | Trivial | Needs refresh-token revocation server-side |
| Cross-service | Shared session store or gateway | Verify signature anywhere |
| Sizing | Small cookie | Grows with claims — keep claims minimal |

**Reality:** modern systems are hybrids — short-lived access tokens + server-side refresh-token/session state for revocation. Pick the hybrid deliberately.

**Rule:** anything needing immediate revocation (admin, banking, high-risk actions) requires server-side state — pure stateless auth is incompatible with instant logout/ban.

---

# 2. JWT Discipline (If Used)

- **Short expiry:** access tokens1–15 minutes. Long-lived JWTs are revoked only by hoping.
- **Claims minimal:** subject, tenant, roles, session id, expiry, issuer, audience. No PII dumps, no fat profiles (bloat + leak surface).
- **Algorithm:** RS256/ES256 with key rotation (never `alg:none`, never HS256 with a shared secret across services you'd want to isolate).
- **Validate:** signature, issuer, audience, expiry, and NOT-before — every service, every time.
- **Clock skew:** allow ±30–60s; don't set expiry so tight that skew breaks auth.
- **Rotation:** key IDs (kid) in tokens so rotation doesn't invalidate everything at once.

---

# 3. OAuth2 / OIDC (Delegated Auth)

**Use OAuth2 for authorization (delegation), OIDC for identity on top of it.**

For first-party login: OIDC with a reputable identity provider (or standards-compliant implementation) — do NOT hand-roll the protocol.

Flow selection:

- **Authorization code + PKCE** — web apps, SPAs, mobile (PKCE mandatory for public clients).
- **Client credentials** — machine-to-machine (no user), scoped, short-lived.
- **Device code** — CLI/TV-class input-constrained devices.
- Implicit flow — deprecated for most cases; don't start with it.

**Rules:**

- Validate `state`/`nonce` (CSRF/login-fixation defense).
- Redirect URIs: exact-match allowlist (no wildcards).
- Scope least privilege; check scope server-side per endpoint — scope in the token without enforcement is decoration.
- Id token is for identity; access token is for APIs — don't confuse them.

---

# 4. Passwordless & Passkeys

- **Magic links:** single-use, short expiry (≤10 min), rate-limited per account+IP (inbox bombing is a real attack), never reveal account existence.
- **Passkeys/WebAuthn:** phishing-resistant (origin-bound), the strongest current option — support as primary for security-sensitive products; handle device-loss via backup factors (recovery codes, secondary factor).
- **OTP (email/SMS):** SMS is weakest (SIM-swap); acceptable as secondary with rate limits + alerts on OTP-request spikes, not as sole factor for high-risk accounts.

---

# 5. MFA

- Required for: admins, privileged roles, anyone accessing production, high-risk transactions (always), by default for all if the product is B2B security-conscious.
- TOTP app or passkey preferred over SMS.
- Recovery: one-time recovery codes (shown once, hashed at rest), plus an identity-verified admin reset path — without recovery, MFA lockouts become support emergencies.
- Enforce step-up authentication for sensitive actions (re-auth or MFA prompt within session for: password change, key actions, exports).
- Bypass codes: none hardcoded; any emergency bypass is audited and time-boxed.

---

# 6. Token Refresh Patterns

```
Access token: 10 min  (stateless, fast validation)
Refresh token: rotating,60–90 days, server-side tracked
```

**Rotation:** every refresh issues a new refresh token; old one invalidated; reuse of an old refresh token = theft signal → revoke the whole session family (detection, not just hygiene).

**Storage (browser):** httpOnly + Secure + SameSite cookies for refresh (not localStorage — XSS reads localStorage; cookies with proper flags mitigate via httpOnly). Access token in memory only.

**API clients (mobile/CLI):** secure storage (keychain/credential manager); refresh with jittered timing to avoid thundering-herd at expiry.

---

# 7. Logout & Revocation

- **Logout:** clear client state, revoke refresh token/session server-side, clear cookies — all three (clearing cookies alone leaves refresh tokens alive).
- **Logout everywhere:** invalidate session family by user/session id — requires server-side session index (Section1 reality).
- **Account compromise response:** revoke all sessions, force password reset, notify user, audit recent sessions (IP/UA list).
- **Service-side:** short token TTL bounds the blast radius of any revocation gap — state the bound ("revocation within15 min max" as an accepted risk with justification) or add denylist for immediate needs.

---

# 8. Account Lifecycle Rules

- Registration/login errors: uniform message ("invalid credentials") — no user enumeration.
- Password rules: length ≥8 (passphrase-friendly), allow paste, block known-breached passwords (k-anonymity lookup), NO forced periodic rotation without cause (NIST guidance) — rotate on compromise/leak only.
- Lockout: progressive delays + CAPTCHA after thresholds; alert on credential-stuffing patterns; never permanent lockout without admin path (DoS on accounts otherwise).
- Session visibility: show active sessions to users (device, location, last-seen) with individual revoke — standard expectation now.

---

# 9. Anti-Patterns

- Custom crypto or home-grown challenge-response protocols.
- JWTs with hours-to-days expiry for browser SPAs "to reduce refresh calls."
- Rolling state into JWT claims to avoid lookups (unrevocable PII + bloat).
- Trusting `X-User-Id` headers without gateway-enforced authentication.
- Rate limits on login but not on password-reset/OTP endpoints (account-takeover pivots).
- Logging tokens/credentials — redact by policy in logging framework, not by discipline.

---

# 10. Verification

- Revocation drill: logout → old refresh token rejected within documented bound.
- Token-theft simulation: reuse old refresh after rotation → session family revoked + alert.
- Auth flow tested against OIDC conformance checks for the chosen flow.
- Brute-force drill: rate limits engage; accounts not permanently locked; alerts fire.
- Security review of auth code before launch — auth is never "just another feature."

---

END OF DOCUMENT
