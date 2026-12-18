# Synthesis: Zephyr Bank Receipts Viewer M3 - Release

### Outcome Summary

Zephyr became a distributable product: a headless Zephyr.exe --self-check mode, a portable self-contained publish with a ZIP verifier, and a GitHub release workflow guarded by a changelog tag check were delivered, together with the M1/M2 hardening leftovers (path-free messages, unexpected-error log, hardened PDF launcher, stable account selection). The README was rewritten as a user landing page with developer content relocated to docs/, and the changelog and docs were consolidated; the final gate (zero-warning build, tests, tooling tests, format, verified publish) passed. The release workflow itself could not be run locally and the release is left to the user.

### Metrics

- 15 of 15 work packages COMPLETE; all pipeline stages passed (no missing stages, no rework).
- Final gate (WP-015 QA): build 0 warnings / 0 errors; Core 503 and App 259 tests pass; tooling tests 92 pass, 0 fail (1 opt-in publish test skipped unless ZEPHYR_TEST_PUBLISH=1); `cli format` clean; `cli publish` built and verified Zephyr-1.0.0-win-x64.zip.
- Security audits (WP-002, 003, 005, 006, 007, 009, 010, 011): 0 issues each; npm audit clean for adm-zip 0.6.1 and yaml 2.9.1.
- Code reviews: 0 blocking issues across all WPs.
- Failures/blockers: none.

### Strategic Recommendations

- Prove privacy by construction: `ExceptionText.Describe` never embeds `Exception.Message` (type switch, no regex), and user-visible App messages use generic localized text with detail going to the crash log.
- Inject seams (run, readVersion, spawn, runInspect, getVersion capture/resolve) so release tooling is unit-testable without dotnet or network; reuse for future tooling.
- A YAML-parsing structural test (step order, env-only tag, no `${{` in run, no tag/release/push steps) is a reusable pattern for other CI files.
- Pass the user-controlled release tag only via `env:`; use preinstalled `gh` rather than third-party release actions.
- `JunctionFactAttribute` (capability probe in constructor setting Skip) works around xunit 2.9.3's lack of dynamic skip.
- The App assembly was renamed to `Zephyr` (RootNamespace `Zephyr.App`) so the output is Zephyr.exe; keep this in mind for any path or namespace assumptions.

### Code Insights

**Developer**
- WP-002: flag token dropped and rest forwarded as string[] to InspectRunner; unexpected-failure path covered only via a pre-cancelled token.
- WP-003: adm-zip 0.6.1 chosen; default `runInspect` has no unit seam.
- WP-004: AssemblyName=Zephyr rename (high priority decision); getVersion gained optional seams.
- WP-007: FileTooLargeException at the loader re-read now shows generic I/O text.
- WP-008: Program.Main and CrashUnexpectedErrorLog each build a CrashLogWriter on the same path; could share one.
- WP-009: no direct tests for FilterPanelViewModel preset-failed and MainViewModel account-open/ReportError fallbacks.
- WP-010: unexpected failures provoked by swapping `.zephyr` for a file (StoreSabotage); duplicated typed-catch ladder between the two RunAsync methods.
- WP-011: unreadable-means-link policy duplicated between ShellLauncher and ReceiptFolderScanner.IsLink.
- WP-012: RestoreSelection must clear before assigning because Account is a record.

**QA**
- No test launches the real Zephyr.exe with --self-check except through the publish/verify path; the release workflow's first real run is the true end-to-end proof.
- Release-workflow test's no-push check is a wording denylist; stale ZIPs of other versions are not removed from artifacts/.
- Missing: tests for RefreshAccounts with no prior selection; CrashUnexpectedErrorLog file output and AppServices registration.

**Security Auditor**
- No verdict-affecting findings. Info only: crash log may contain local paths (stays in per-user data dir); minor TOCTOU residual in ShellLauncher.

**Reviewer**
- ToInspectArguments is a dense LINQ one-liner; duplicate suppress-flag try/finally in MainViewModel; second Validate call in ShellLauncher.OpenPdf is redundant; cli.test.mjs exact-set test mixes sync assertions with a Promise chain.

**Release Engineer**
- v1.0.0 WIP kept (no git repo/tags); tagging and publishing left to the user.

**Documentation**
- AGENTS.md names ViewModelGuard.RunAsync while some view models use private RunAsync catch-alls; wording could be aligned.
- docs/architecture.md Core reference section overlaps Layers and Inspect contract sections.

### Deferred & Follow-Up Items

| Type | Source | Agent | Description | Priority |
|---|---|---|---|---|
| Deferred | WP-009 | Developer/QA/Reviewer | Fault-injection tests for FilterPanelViewModel preset-failed and MainViewModel account-open/ReportError generic fallbacks | medium |
| Deferred | WP-014/WP-015 | QA/Documentation | Deduplicate docs/architecture.md Core reference against Layers and Inspect contract sections | low |
| Deferred | WP-011 | Reviewer | Drop redundant second Validate in ShellLauncher.OpenPdf; share the unreadable-means-link helper with ReceiptFolderScanner.IsLink in Core | low |
| Deferred | WP-010 | Developer/Reviewer | Shared mapper for typed store/tag exceptions to localized text (duplicate RunAsync ladders); log origin could name the action | low |
| Deferred | WP-008 | Developer | Share one CrashLogWriter between Program.Main and CrashUnexpectedErrorLog | low |
| Deferred | WP-012 | Reviewer | Helper for duplicated suppress-flag try/finally; RefreshAccounts early return when _accounts is null | low |
| Deferred | WP-002 | Developer/Reviewer | Test seam for injecting a throwing self-check stage; replace ToInspectArguments LINQ with foreach | low |
| Deferred | WP-003 | Developer/QA | Test seam for default runInspect (captureInspect arguments) | low |
| Deferred | WP-006 | QA/Reviewer | Allowlist rather than denylist for workflow run commands if release.yml grows | low |
| Deferred | WP-013 | Reviewer | Make the cli.test.mjs exact-set test async and drop hardcoded count | low |
| Deferred | WP-004 | QA | buildPackage does not remove a ZIP of a different version from artifacts/ | low |
| Deferred | WP-005 | QA | check-release-tag throws a stack trace through the cli-menu on mismatch (noisy in CI) | low |
| Out-of-scope | WP-006/WP-015 | Release Engineer | Publishing the first release (tag matching changelog version, remove WIP marker via Changelog Curator) and README walkthrough are Human Actions; workflow unverified until then | high |
| Deferred | WP-012 | QA | Tests for RefreshAccounts with no prior selection and registry throwing mid-rebuild | low |

### Next Steps

- User: finalize the v1.0.0 changelog header, run `cli check-release-tag`, publish a GitHub release with a matching tag and confirm the workflow uploads the ZIP; verify a downloaded ZIP with `cli verify-package`.
- Planner: seed the next cycle from the deferred table, starting with the fault-injection tests (WP-009) and the small cleanups in ShellLauncher, MainViewModel and the shared crash-log writer.
- Consider verifying the SmartScreen note and Quick Start against a real downloaded release.
