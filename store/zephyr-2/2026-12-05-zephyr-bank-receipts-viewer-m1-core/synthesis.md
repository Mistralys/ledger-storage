# Synthesis: Zephyr Bank Receipts Viewer M1 Core

### Outcome Summary

Delivered the headless foundation of Zephyr: a Node-based developer CLI (build, test, clean, format, version, test-tools, setup, inspect), the full UI-free Zephyr.Core library (parsing, Societe Generale formats, storage, account session, filtering, statistics, tags, receipt import) and a read-only inspect host. All 27 work packages passed every active pipeline stage, and the Core gate is green (build with zero warnings, 492 .NET tests, 31 tooling tests, format check clean). The inspect output follows the shipped ArchiveSummary shape, which differs from the plan text (missingMonths is a count, problemsBySeverity lists present severities only), and fixture byte-identity could not be verified because the tree is not a git repository.

### Metrics

- Work packages: 27 of 27 COMPLETE; 0 missing pipeline stages.
- Core gate (WP-027 final QA): `cli build` 0 warnings/0 errors; `cli test` 492/492; `cli test-tools` 31/31; `dotnet format --verify-no-changes` clean. Baseline is the empty set (no repo, no pre-existing failures).
- Security audits: all audited WPs PASSED with 0 Critical/High/Medium findings (npm audit: 0 vulnerabilities).
- Rework: only WP-027 required a rework cycle (1 implementation, 1 QA, 1 code-review) for a vacuous regex in `docs.test.mjs`; fixed and mutation-verified.
- Coverage percentage was not recorded by any pipeline.

### Strategic Recommendations

- Pin docs with mutation-verified tests: build regexes from templates with `String.raw`, and confirm the test fails when the documented row is altered (WP-027 review gold nugget).
- Keep the library behind `cli.mjs` and the injectable-runner seam (`deps.mjs` npm stub) as the pattern for testable tooling.
- `getVersion` needs `-t:ZephyrValidateVersion` alongside `-getProperty:Version`; otherwise a missing or malformed changelog returns an empty string (WP-005).
- Shared `InspectRunner` with an internal delegate seam keeps the console host and M3's `--self-check` one-liners that cannot drift (WP-025).
- The `AccountSession` surface is frozen at the Core gate; M2/M3 should consume it unchanged. `Account.FolderPath` was added (nullable, init) because the pinned `OpenAsync` carries no folder (WP-019).

### Code Insights

**Developer**
- cli-menu: `menu.run` ignores a command's return value, so commands must throw (WP-001/005); the library exposes `help`, not `--help`; Node 22 rejects a directory argument to `node --test`, so a glob is used (WP-005).
- Watcher-triggered reloads are full reloads, not incremental; handler-failure problems have an empty RelativePath (WP-019).
- Loader `FileUnreadable` messages may embed absolute paths; only scrubbed in the inspector (WP-025).
- `--verbose` sends human progress to stdout, so stdout is not pure JSON in that mode unless `--output` is used (WP-025).

**QA**
- `cli test <filter>` matching zero tests exits 0 (WP-005).
- A throwing `ProblemsChanged` handler's failure surfaces on the next reload's `ProblemsChanged`; untested (WP-019).
- Cancellation in InspectRunner is reported as an unexpected failure with exit 1 (WP-025).
- No automated test for the `cli.cmd` shim, cli.mjs discovery, or induced real test/format failures (WP-001, WP-005).

**Reviewer**
- Move `WORKSPACE_ROOT` out of `dotnet-command.mjs`; reuse `DEFAULT_PROJECT` in `commands/version.mjs` (WP-005).
- Extract `discoverCommands` from `cli.mjs` for testability (WP-001).

**Documentation**
- README is growing (Developer CLI, Account session, Archive inspection sections) and does not link to AGENTS.md or docs/; README rewrite belongs to M3.

### Deferred & Follow-Up Items

- **Deferred** (WP-027, Developer/QA/Release): Reconcile ArchiveSummary vs plan text (missingMonths integer vs YYYY-MM array; problemsBySeverity PascalCase, present-only vs always-present lowercase) before M2/M3 consume the key table. Priority medium.
- **Deferred** (WP-027, QA/Reviewer): Add a checksum-manifest test to guard fixture byte-identity in a non-git tree. Low.
- **Deferred** (WP-025, QA/Reviewer): Keep ImportProblem messages path-free at source; report cancellation distinctly in InspectRunner; 33 MB sparse-file test is filesystem dependent. Low.
- **Deferred** (WP-005, QA): Fail or warn when `cli test <filter>` runs zero tests; add tests inducing real format/test failures; concise format-failure message instead of stack trace. Low.
- **Deferred** (WP-001, QA/Reviewer): Automated tests for `cli.cmd` shim and command discovery; wrap `run()` return values into `process.exitCode`. Low.
- **Deferred** (WP-019, QA): Test pinning the throwing `ProblemsChanged` handler behavior. Low.
- **Deferred** (WP-019, Documentation): Re-verify the OrphanRelinker known-limitation paragraph once tagging sets ContentKey. Low.
- **Out-of-scope** (WP-027, Documentation): README.md rewrite and links to AGENTS.md/docs (M3). Low.
- **Out-of-scope**: `run` (M2) and `publish`/`check-release-tag` (M3) CLI commands.
- Release (WP-027): v1.0.0 WIP marker retained for the user to finalize.

### Next Steps

- Plan M2 (WPF app, `run` command) on the frozen Core surface; first reconcile the ArchiveSummary divergence decision.
- Plan M3 (README rewrite, publish, release-tag check, `--self-check` byte-equality with inspect).
- Schedule a small hardening pass for the deferred test and tooling items above.
