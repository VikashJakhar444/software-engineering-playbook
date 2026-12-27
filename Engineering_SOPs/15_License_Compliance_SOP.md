# LICENSE COMPLIANCE SOP

Version: 1.0
Status: Official
Phase: 11 — Engineering SOPs
Authority: Mandatory

---

# Purpose

Keep software licenses compatible with our distribution model — approved list, review of new dependencies, copyleft handling, and attribution — so compliance is mechanical, not a last-minute legal scramble.

---

# Scope

All third-party code brought into our repositories: packages, vendored code, fonts, images with licenses, snippets pasted from the internet, and AI-generated code with unclear provenance questions.

---

# Roles

- **Engineering** — runs scans, uses approved licenses, flags unknowns.
- **Security/platform** — owns the scanner, the approved list, CI gates.
- **Legal/owner (named person)** — approves exceptions, interprets ambiguity (if no in-house legal: external counsel on retainer OR strict-by-default policy with zero exceptions — pick consciously).

---

# Prerequisites

- [ ] Approved license list published (below) with rationale
- [ ] License scanning tool in CI (SBOM generation on build)
- [ ] Scanner blocks NEW dependencies with non-approved licenses (gate, not report)
- [ ] Attribution file mechanism (THIRD_PARTY_NOTICES) generated automatically

---

# Procedure

## Approved License Tiers

| Tier | Licenses | Policy |
|---|---|---|
| Approved | MIT, BSD-2/3, Apache-2.0, ISC,0BSD, Unlicense | Auto-OK (scanner green) |
| Review | MPL-2.0, LGPL (dynamic linking), EPL, CDDL | Review: file-level copyleft obligations understood and documented |
| Restricted | GPL-2.0/3.0, AGPL (server use) | NOT approved for our product code without written legal approval + architecture assessment |
| Forbidden | Unknown/no license, "non-commercial" licenses, proprietary snippets | Blocked; replace or remove |

When distributing to customers (SaaS counts for AGPL): AGPL obligations attach to network use — treat as Restricted always unless counsel says otherwise.

## Adding a New Dependency

1. Check license tier BEFORE evaluating tech fit (Technology Selection's screening gate includes license).
2. Scanner runs on PR — non-approved fails CI (no merge "just to try").
3. Tier-Review licenses: attach note in PR: license, obligations (e.g., "LGPL dynamic linking — no static linking; notices required"), how we comply.
4. Restricted exception path: written approval (legal/owner) + record in exception register: what, why, obligations, review date.

## Vendored & Copied Code

- Prefer package managers (they carry license metadata) over copy-paste.
- Snippets from Stack Overflow/blogs: same license rules apply (SO content = CC BY-SA — attribution + share-alike implications!); prefer rewriting the pattern yourself.
- Fonts/images/docs: license checked at acquisition; commercial-use terms noted (many "free for personal use" traps).

## Attribution

- Build generates THIRD_PARTY_NOTICES from SBOM (name, version, license, copyright) — ships with distribution per product policy.
- Website/footer attribution where required (e.g., certain fonts/libraries).
- Regenerated automatically each release — manual lists rot.

## Audits

- Quarterly: full-repo scan report — new findings triaged (remove/replace/except).
- Release: SBOM attached to release artifacts (increasingly required by enterprise customers).
- Annual: exception register reviewed — still needed? still compliant? renew or close.

---

# Verification

- CI gate blocks a planted GPL dependency in a test PR (drill evidence).
- SBOM + THIRD_PARTY_NOTICES generated and current for latest release.
- Zero unknown-license dependencies in main (scan report).
- Exception register accurate: every exception has owner + review date (none expired silently).

---

# Rollback / Escalation

- Non-approved license found post-merge → revert the dependency PR (fast containment), replace with approved alternative; if deeply integrated → exception path with legal, time-boxed while replacement built.
- License ambiguity (weird custom license) → default DENY while awaiting counsel; "probably fine" is not a legal opinion.
- Customer/enterprise deal requires specific license terms (e.g., patent indemnity) → route to deal team + counsel; engineering provides SBOM evidence.
- AGPL discovered in deployed product → URGENT: legal notified same day; assess network-use obligations; containment plan (replace or comply) with dated milestones.

---

# Related Documents

- Dependency Upgrade SOP (scanner integration), Technology Selection Framework
- Vendor Selection (commercial terms), Documentation Constitution (attribution)
- Build vs Buy / Develop vs Integrate (license as screening gate)

---

END OF DOCUMENT
