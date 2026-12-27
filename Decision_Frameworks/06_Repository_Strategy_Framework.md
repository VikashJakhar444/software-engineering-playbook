# REPOSITORY STRATEGY FRAMEWORK

Version: 1.0
Status: Official
Phase: 5 — Decision Frameworks
Authority: Mandatory

---

# Purpose

Choose monorepo vs polyrepo from team topology and tooling reality — both work; both fail when adopted for the wrong reason.

---

# 1. Definitions

- **Monorepo** — multiple projects/components in one repository, deployed independently.
- **Polyrepo** — one repository per deployable/unit, integrated via packages or services.

This decision covers CODE repositories. Service runtime boundaries are decided by the Architecture Style framework — a monorepo does not imply a monolith, and a polyrepo does not imply microservices.

---

# 2. Decision Inputs

1. Number of deployables and their release coupling (released together or independently?)
2. Team count and how teams share code (do they consume each other's libraries?)
3. CI minutes budget and build times at current growth
4. Desire for atomic cross-project changes (change API + consumer in ONE commit?)
5. Access control needs (who may see which code?)
6. Tooling appetite: can the team invest in build tooling (Nx/Turborepo/Bazel-class) and keep it healthy?

---

# 3. Screening

| Signal | Points to |
|---|---|
| Atomic cross-repo changes are frequent and painful | Monorepo |
| Shared libraries consumed by many apps (design system, utils) | Monorepo (or private packages — middle path) |
| Strong team/service isolation with compliance walls | Polyrepo |
| Independent release cadences wildly different | Either works — polyrepo simpler if tooling budget low |
| Team <10 with few deployables | Monorepo (simple, no package publishing overhead) |
| No appetite for build tooling investment | Polyrepo with private registry |

---

# 4. Comparison Criteria

| Criterion | Weight | Notes |
|---|---|---|
| Change atomicity need |25 | How often do cross-project changes need one review/commit? |
| Tooling & CI cost |20 | Monorepo requires incremental build/cache investment |
| Team autonomy & isolation |20 | Independent teams shipping without touching each other's code |
| Code sharing ergonomics |15 | Direct imports vs publish-consume cycle |
| Access control |10 | Fine-grained permissions easier in polyrepo |
| Onboarding simplicity |10 | One clone vs N clones |

---

# 5. Monorepo Requirements (If Chosen)

Non-negotiables — monorepo without these becomes slow misery:

- Affected-only builds/tests (change detection; never run everything on every commit)
- Remote build/test caching
- Clear directory conventions and ownership per project
- CI pipelines that scale with affected scope, not repo size
- Optional: CODEOWNERS for isolation within the repo

If the team will not maintain this tooling, choose polyrepo instead.

---

# 6. Polyrepo Requirements (If Chosen)

- Private package registry for shared code (or accept duplication consciously)
- Versioning and changelog discipline for shared packages
- Dependency update automation (renovate/dependabot-class)
- Contract testing between consumers and providers (API/schema)
- A map document: which repo contains what (onboarding cost is real)

---

# 7. Middle Path (Frequently the Right Answer)

Monorepo for FRONTEND/shared UI + separate repos for independent backend services, or a "repo per bounded context" that groups related code without going full mega-repo.

Evaluate per boundary group rather than one global rule. Record exceptions with rationale — silent inconsistency is worse than documented variance.

---

# 8. Decision Rules

- Atomic changes are a daily pain → monorepo (invest in tooling).
- Tooling investment refused → polyrepo; stop fighting the constraint.
- Shared libraries across >3 apps → at minimum a private registry with fast publishing.
- Compliance wall between codebases → polyrepo, no debate.
- Scores tie → choose polyrepo (lower tooling risk) and revisit when cross-repo pain is measurably frequent.

---

# 9. ADR Contents

- Change-atomicity and team-topology evidence
- Tooling budget statement (who maintains build tooling, how many hours/month)
- Weighted scores
- Chosen strategy + directory/versioning conventions
- Review trigger: CI time pain, cross-repo change frequency, or team count doubling

---

# 10. Verification

- CI time on typical change stays within target (measure; monorepo without affected-only fails here fast).
- Shared code changes land in ONE review cycle (atomicity realized) or the pain metric drops (polyrepo realized).
- New engineer finds and builds the relevant project in <30 minutes.
- Ownership boundaries visible (CODEOWNERS or repo map) and respected in practice.

---

END OF DOCUMENT
