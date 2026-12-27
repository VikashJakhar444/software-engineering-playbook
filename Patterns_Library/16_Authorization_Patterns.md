# AUTHORIZATION PATTERNS

Version: 1.0
Status: Official
Phase: 9 — Patterns Library
Authority: Mandatory

---

# Purpose

Patterns for granting access after identity is proven — RBAC, ABAC, ReBAC, policy engines — enforcing least privilege everywhere.

---

# 1. Model Selection

| Model | Decision logic | Best for |
|---|---|---|
| RBAC | Roles map to permission sets; users get roles | Most apps; simple, auditable |
| ABAC | Decisions from attributes (resource, env, action) | Fine-grained, contextual rules (time, device, sensitivity) |
| ReBAC | Relationships between entities (friend, owner, org-member) | Social graphs, collaborative docs, sharing |
| Hybrid | RBAC base + ABAC conditions + relationship checks | Real-world enterprise products (common) |

Start RBAC. Add attributes when role-count explodes ("editor-for-region-X-during-oncall" roles are an ABAC smell). Add relationships when sharing/ownership is core (Google Docs model).

---

# 2. RBAC Done Right

- Roles: few, named by function (viewer, editor, admin, owner) — not by person or team.
- **Least privilege default:** new features deny until permission explicitly added; audit for permissions granted but unused.
- **Role hierarchy** carefully — inherited permissions must be documented; over-broad inheritance is the classic privilege-escalation path.
- Permission naming: resource:action (project:write, invoice:delete) — consistent verbs across resources.
- Admin ≠ owner: separate billing-admin, security-admin, member-admin — "admin" monoliths force over-granting.
- Review: role-permission diff in every PR that touches authz config (CODEOWNERS gate).

---

# 3. ABAC Rules

Decision = f(subject, resource, action, environment):

```
allow if resource.owner == subject.id
  or subject.role has resource.action
  or (subject.dept == resource.dept and action in [read, write] and env.time in business_hours)
```

Rules:

- Policies as data/config with versioning — not scattered conditionals in handlers.
- Deny by default; explicit allow required.
- Test policies with a decision table (subject × resource × expected verdict) — every policy change ships with cases.
- Performance: policy evaluation on hot path must be cached/bounded (evaluate once per request, not per row — fetch filtered sets where possible).

---

# 4. ReBAC Patterns

- Model edges explicitly: `user --member_of--> org`, `user --owner--> doc`, `doc --parent--> folder`.
- **Inheritance:** folder permissions flow to children — handle edge cases: moved documents, copied documents (copy semantics must be defined), revoked access mid-session.
- **Expiry on edges:** sharing links with expiry; grants that die automatically.
- Query cost: transitive relationship traversal is graph work — depth limits + materialized paths or dedicated graph store when deep.
- Revoke must be immediate across derived access (cache invalidation on edge change is mandatory — stale share = leak).

---

# 5. Enforcement Points (Defense in Depth)

1. **API layer** — every endpoint: authenticate → authorize BEFORE business logic. Deny is the default response.
2. **Data layer** — row-level filters/RLS as second wall (authz bugs then leak less).
3. **UI** — hide actions users can't take (UX, not security — never trust it alone).
4. **Background jobs** — jobs carry actor context; authorization re-checked at execution (permission may have changed since enqueue).
5. **Cross-tenant** — tenant check separate from role check; both required.

**Rule:** authorization in the handler that touches data — not only in routing middleware (route-level checks miss object-level IDOR).

---

# 6. Object-Level Checks (IDOR Defense)

```
❌ GET /invoices/12345 → load invoice → return
✅ GET /invoices/12345 → load invoice scoped to (tenant, membership) → if null:404/403
```

- Scope every object query by owner/tenant membership — the query IS the check.
- IDOR is the top API vulnerability class — test with cross-account access in every authz test suite.
- Enumeration resistance: consistent403/404 policy (404 hides existence; pick one and apply consistently).

---

# 7. Service-to-Service

- Machine identity (mTLS, signed service tokens) — never shared static API keys in code.
- Services act with their own roles; user context passed through for user-initiated actions (on-behalf-of), with the downstream re-authorizing — delegation tokens carry actor + scope, not blanket trust.
- Internal network is not a security boundary — authenticate anyway.

---

# 8. Audit & Governance

- Log authorization DENIES on sensitive resources (deny-spikes = probing or config bug).
- Privilege changes (role grants, policy edits) audited: who, what, when, approved-by.
- Quarterly access review: owners attest memberships; automated removal for dormant accounts.
- Break-glass admin: time-boxed, dual-control, fully audited — never a standing superuser.

---

# 9. Anti-Patterns

- Checking permissions only in UI/routing.
- Role "superadmin" used for day-to-day ops.
- Authorization config edited without tests (policies are code).
- Trusting client-supplied role/tenant fields.
- Catch-all allow for "internal" networks.
- Permission checks after expensive side effects (email sent, then check → leak).

---

# 10. Verification

- Authz test matrix: every role × resource action → expected verdict, in CI.
- Cross-tenant/cross-user access attempts fail for all object endpoints (automated).
- Policy change review gate works (attempt unauthorized policy merge → blocked).
- Deny-log monitoring live; quarterly access review on calendar with completion evidence.

---

END OF DOCUMENT
