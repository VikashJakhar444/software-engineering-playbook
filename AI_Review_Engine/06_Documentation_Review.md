# DOCUMENTATION REVIEW

Version: 1.0
Status: Official
Phase: 8 — AI Review Engine
Authority: Mandatory

---

# 1. Purpose

This document defines how the engine verifies that documentation matches code, that APIs are documented, that READMEs stay accurate, and that changelogs do not develop gaps.

---

# 2. Review Surface

The documentation dimension inspects:

| Artifact | Checked Against |
|---|---|
| `README.md` | Repository structure, install/run commands, entry points |
| API reference (OpenAPI/Proto/GraphQL SDL) | Handlers, routes, types actually implemented |
| Inline doc comments | Public symbols exported in the diff |
| `CHANGELOG.md` | Merged PRs since the last release tag |
| Runbooks / `docs/ops/*` | Service config, ports, env vars in code |
| ADRs (`docs/adr/*`) | Architectural decisions visible in the diff |
| Examples under `examples/` | Current public API signatures |

---

# 3. Docs-Match-Code Checks

Procedure:

1. Parse declared commands from README (install, build, test, run).
2. Verify each referenced script exists in `package.json` / `Makefile` / task runner.
3. Verify referenced file paths exist.
4. Verify environment variables named in docs are defined in config code, and vice versa for required variables.
5. Verify default ports, URLs, and flag names match code.

Findings:

- `DOC.STALE_COMMAND` (high): command references a removed script.
- `DOC.MISSING_PATH` (high): documented file does not exist.
- `DOC.ENV_DRIFT` (medium): env var documented but not read, or read but undocumented.
- `DOC.UNDOCUMENTED_ENV` (medium): required env var absent from docs.

---

# 4. API Documentation Completeness

For each public endpoint or exported symbol introduced/modified in the diff:

| Required Element | Severity if Missing |
|---|---|
| Description of purpose | medium |
| Request parameters with types | high |
| Response schema | high |
| Error responses and codes | high |
| Auth requirement | critical (security-adjacent) |
| Example request/response | low |
| Rate limit notes (if applicable) | low |
| Deprecation status and replacement | high when marked deprecated |

The reviewer cross-checks OpenAPI examples against the schema — examples that do not validate are `medium`.

Undocumented parameters that exist in the schema but not in the description are `medium`. Parameters in code but absent from schema are `high`.

---

# 5. README Accuracy

Checklist:

1. Project name and one-line description match the actual purpose.
2. Prerequisites list matches tool versions in CI (`.nvmrc`, `go.mod`, `pyproject.toml`).
3. Quickstart produces a working run in a clean clone (verified nightly in a container).
4. Screenshots are not older than 180 days or are marked as illustrative.
5. Badge statuses (build, coverage, version) resolve.
6. Contributing and license sections exist for public repositories.

Nightly job: clean-clone quickstart execution. Failure creates `DOC.QUICKSTART_BROKEN` (high).

---

# 6. Changelog Gaps

Procedure:

1. Collect merged PRs since the last release tag.
2. Filter user-facing changes (labels: `feature`, `fix`, `breaking`, `deprecation`, `security`).
3. Compare against `CHANGELOG.md` entries for that version.
4. Missing user-facing change → `DOC.CHANGELOG_GAP` (medium).
5. Breaking change without a migration note → `DOC.NO_MIGRATION_NOTE` (high).
6. Security fix without an advisory reference → `DOC.SECURITY_GAP` (high).

Internal-only changes (refactors, CI, tests) are excluded. The reviewer must not demand changelog entries for them.

---

# 7. Inline Documentation Rules

- Public exported symbols without any doc comment → `medium` when newly added.
- Doc comment that contradicts the signature (wrong parameter names, wrong return type) → `high`.
- `@param` entries for non-existent parameters → `low`.
- Copied doc comments on renamed symbols → `medium` (`DOC.COPIED_DOC`).
- Doc comments that restate the code without adding contract or constraint → `low`, advisory.

Never demand doc comments on private internals by default. Configuration may raise the level for library code.

---

# 8. Severity and Mode Summary

| Rule | Severity | Mode |
|---|---|---|
| DOC.AUTH_MISSING | critical | Gating |
| DOC.STALE_COMMAND | high | Gating |
| DOC.QUICKSTART_BROKEN | high | Gating |
| DOC.NO_MIGRATION_NOTE | high | Gating |
| DOC.RESPONSE_SCHEMA_MISSING | high | Advisory |
| DOC.CHANGELOG_GAP | medium | Advisory |
| DOC.ENV_DRIFT | medium | Advisory |
| DOC.MISSING_EXAMPLE | low | Advisory |

---

# 9. Configuration

```yaml
docs_review:
  readme: { enabled: true, quickstart_check: nightly }
  api: { require: [description, params, response, errors, auth] }
  changelog:
    enabled: true
    labels: [feature, fix, breaking, deprecation, security]
  inline:
    require_doc_on_public_additions: true
    require_doc_on_private: false
```

---

# 10. Prohibited

- Do not flag documentation that is intentionally minimal (scripts, spikes) without an opt-out marker.
- Do not demand generated API docs be hand-edited; mark them `GENERATED` and exclude.
- Do not post more than 10 documentation findings per run; summarize the rest.

---

END OF DOCUMENT