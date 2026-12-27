# RELEASE NOTES TEMPLATE

Version: 1.0
Status: Official
Phase: 10 — Project Templates
Authority: Mandatory

---

# Header

| Field | Value |
|---|---|
| Product / Service | <name> |
| Version | <semver, e.g., 4.12.0> |
| Release date | <YYYY-MM-DD> |
| Release owner | <name> |
| Status | Draft / Published |
| Audience | External users / Internal only / Both |

*Copy this file into the release repository or changelog location for each version. Publish within one working day of the release completing.*

---

# 1. Highlights

*Two to four bullets maximum. This is what a customer reads first — plain language, benefit-first, no internal codenames.*

- <benefit in user language>
- <benefit in user language>
- <benefit in user language>

---

# 2. New Features

## <Feature name>

<One or two sentences describing what the user can now do and why it helps.>

**How to use it:** <short instruction or link to docs>

**Availability:** <plan tier, region, or flag condition — if not universally available, say so explicitly>

**Screenshots / examples:** <image link or sample>

---

# 3. Improvements

| Area | Change | Why it matters |
|---|---|---|
| <area> | <what changed> | <user-visible benefit> |
| <area> | | |

---

# 4. Fixes

*List user-visible fixes. Internal-only fixes may be summarized in one line.*

| Issue ID | Description | Severity experienced by users |
|---|---|---|
| <TICKET-123> | <what was broken and is now fixed> | High / Medium / Low |
| <TICKET-456> | | |

---

# 5. Breaking Changes

*Nothing here is acceptable only if there are genuinely no breaking changes. Write "None" explicitly — never omit the section.*

- **What breaks:** <exact behaviour, API, or format that changes>
- **Who is affected:** <client versions, integrations, plans>
- **Why:** <reason the change was necessary>
- **Replacement:** <new behaviour, new endpoint, migration path>
- **Deprecated since:** <version> — **removal target:** <version or date>

---

# 6. Upgrade and Migration Steps

*Write steps a competent operator can follow without contacting support. Number them.*

1. <precondition: backup, version requirement, config change>
2. <action: run command, apply migration, update config>
3. <verification: what to check to confirm success>
4. <post-step: cleanup, flag removal, monitoring>

**Estimated downtime:** <none / N minutes>
**Rollback:** <link to rollback procedure or "reinstall previous version">

*For database migrations, reference the migration ID and the down script.*

---

# 7. Known Issues and Workarounds

| Issue | Impact | Workaround | Tracking ticket | Fix ETA |
|---|---|---|---|---|
| <description> | <who, how badly> | <what users can do meanwhile> | <ticket> | <date or TBD> |

---

# 8. Security Notices

*Include only if applicable. Security fixes should be coordinated with the Security team before publication.*

- <CVE or internal ID> — <summary> — <required user action, e.g., "no action required" or "rotate API keys">
- Patches applied to dependencies: <summary>

---

# 9. Deprecations

| Deprecated | Since | Removal | Replacement | Owner |
|---|---|---|---|---|
| <feature / endpoint / field> | <version> | <version / date> | <what to use instead> | <name> |

---

# 10. Performance and Availability

| Metric | Before | After | Notes |
|---|---|---|---|
| <p95 latency> | <value> | <value> | |
| <error rate> | | | |
| <availability> | | | |

---

# 11. Contributors and Acknowledgements

| Contributor | Contribution |
|---|---|
| <name / team> | <feature, fix, or review> |

*Include community contributors where applicable and confirm they consent to being named.*

---

# 12. Links

- Full changelog: <link>
- Documentation: <link>
- Migration guide: <link>
- Status page: <link>
- Support contact: <link>

---

# 13. Pre-Publication Checklist

- [ ] Version number matches the deployed artifact tag.
- [ ] Highlights written in user language, not internal jargon.
- [ ] Breaking changes section filled (or "None" stated).
- [ ] Upgrade steps tested on a clean environment.
- [ ] Known issues have tickets and owners.
- [ ] Security notices reviewed by the Security team.
- [ ] Screenshots and links verified working.
- [ ] Release owner approved for publication.

---
END OF DOCUMENT
