# Synthesis: Zephyr Bank Receipts Viewer M2 App

### Outcome Summary

The Zephyr WPF desktop application was built on top of the existing Core library across 20 work packages, all complete with every pipeline stage passing. It delivers account add, settings, remove, unavailable-account recovery and switching, Navigate, Search, Yearly, Tags and Import problems tabs, a guarded PDF launcher, an add-receipt widget with collision handling, live updates through a session relay, and English, German and French localization. The exit gate was green on the final tree (build with zero warnings, Core and App tests, tooling tests, format), but the baseline comparison could not be made because the workspace is not a git repository, and WPF rendering was never checked in a running window.

### Metrics

- Work packages: 20 of 20 COMPLETE; all active stages passed, no missing stages.
- Final exit-gate run (WP-019 QA): `cli.cmd build` 0 warnings, 0 errors; Core tests 493/493; App tests 216/216; test-tools 42/42; format clean (709 xUnit tests, 0 failed).
- Security audits (WP-006, WP-009, WP-010, WP-018): all PASS, 0 Critical/High/Medium findings.
- Code reviews: 0 Blocking, 0 Fix-Forward across the sampled packages.
- Coverage percentage: not recorded in the ledger.

#### Failures, blockers and concerns

- Exit-gate baseline AC (WP-019) was not literally satisfiable: no git repository, so no worktree of the base commit. QA and Reviewer ruled it met in substance (final tree fully green).
- Pre-existing Core flake: intermittent `IOException` in `ZephyrJsonStore.WriteAtomic` (`File.Replace`), reported in WP-006 and WP-009; did not recur in later runs.
- No XAML or visual verification of any WPF view, banner, status bar, selector strip or widget; only view-model logic is tested.
- `cli.cmd build` hung in the developer shell in WP-006; verified through `dotnet build` instead.

### Strategic Recommendations

- Injectable-seam command pattern: `runApp(args, {resolve, runProcess})` plus a thin command module that throws on failure, with regex-anchored docs tests that are mutation-verified (WP-002).
- `ShellLauncher` pattern: result enum, injected start delegate, strict-descendant `IsUnderRoot`, membership check against the library plus a re-check at launch (WP-006).
- Generation counter in `MainViewModel.SwitchToAsync` so only the latest account switch installs a session scope; superseded loads dispose their scope (WP-006).
- Keep the selector's `Accounts` openable-only and add a separate `UnavailableAccounts` collection of immutable pre-localized entries (WP-010).
- Settings updates reopen the session scope because an open session keeps its old `Account` (WP-009).
- Watcher events are full reloads, so every screen refreshes from the snapshot on relay `Changed` instead of mutating shared state (WP-019).
- Shared static `ImportText` keeps dialog text identical between the WPF dialogs and tests (WP-018).

### Code Insights

**Developer**
- WP-001: invalid-module error in `tools/lib/commands.mjs` hardcodes the `tools/commands/` prefix.
- WP-006: WPF projects lack implicit `System.IO` using (a global using in the csproj would help); `Dispose` blocks on `DisposeAsync().GetAwaiter().GetResult()`; collision and import dialogs are minimal.
- WP-009: a failed add ends the flow instead of reopening the dialog with entered values.
- WP-010: `StartAsync` uses a dialog for an unavailable last-used account while `RefreshAccounts` is silent.
- WP-018: private fake dialog services duplicate `ScriptedDialogs`.
- WP-019: a store's own write (for example `TagService.CreateAsync`) raises no relay event; several test classes keep private `InlineContext` copies; other `ex.Message` catch-alls (for example `MainViewModel.SwitchToAsync`) can show path-bearing text.

**QA**
- WP-001: missing tests for a module without `run()`, an empty directory, and more than 26 keyless modules.
- WP-002: the real `run()` spawn-error path is only covered transitively.
- WP-006: `IsUnderRoot` lacks UNC and alternate-separator cases.
- WP-010: the switching test asserts on a problem count that depends on fixture content.

**Security Auditor**
- WP-006: symlink and reparse-point hardening in `ShellLauncher` (Low).
- WP-009: raw exception message shown in an error dialog (Low).
- WP-018: non-`ImportException` exceptions can escape `async void` handlers (Low).

**Reviewer**
- WP-006: the two identical `Validate` calls in `OpenPdf` have no gap between them; the real late check is `File.Exists`.
- WP-010: `RefreshAccounts` can null `SelectedAccount` through the two-way ComboBox binding; entry `Reason` is captured at refresh and is not re-localized on a language change.

**Documentation**
- WP-009 and WP-018: `changelog.md` lacks entries for WP-008 (number format, settings dialog, window placement) and for the M2 screens.
- WP-010: the `docs/architecture.md` shell bullet still says "account selector placeholder".
- WP-019: the `README.md` "Localization keys" paragraph is stale (problems not yet translated).

### Deferred & Follow-Up Items

| Source | Agent | Item | Type / priority |
|---|---|---|---|
| WP-019 (plan Deferred Items) | Developer | Core hardening of path-bearing messages (`StatementParser.cs`, `AccountDataLoader.cs` embed `ex.Message`); `ImportProblem.Message` is shown unscrubbed. Documented in `architecture.md`. | Deferred, medium |
| WP-006, WP-009 | QA, Developer | Short retry for transient `File.Replace` `IOException` in `ZephyrJsonStore.WriteAtomic`. | Follow-up, medium |
| WP-006 to WP-019 | QA, Developer | No manual or automated check of WPF rendering (MainWindow, selector strip, AccountDetailsWindow, AddReceiptWidget, ProblemsView, banner, status bar). | Follow-up, medium |
| WP-009, WP-018 | Documentation | `changelog.md` entries missing for WP-008 and the M2 screens. | Follow-up, medium |
| WP-019 | Documentation | Stale `README.md` "Localization keys" paragraph. | Follow-up, medium |
| WP-010 | Documentation | Reword the `architecture.md` selector placeholder bullet. | Follow-up, low |
| WP-010 | Reviewer | Reselect the account by ID after `RefreshAccounts`; unify the startup dialog with the Locate strip; re-localize unavailable reasons on language change. | Follow-up, low |
| WP-019 | Developer | Typed handling instead of raw `ex.Message` in catch-alls (`MainViewModel.SwitchToAsync`, account error dialog); make `TagService` writes raise relay events; consolidate test `InlineContext` and dialog fakes. | Follow-up, low |
| WP-006 | Developer, Reviewer | Async shutdown path in `App.OnExit` instead of blocking `Dispose`; global `System.IO` using; `IsUnderRoot` UNC and symlink hardening. | Follow-up, low |
| WP-001, WP-002 | QA | Extra tooling tests (missing `run()`, empty directory, key overflow, spawn error); derive the error-message prefix from `commandsDir`. | Follow-up, low |
| WP-009 | Developer | Failed add should reopen the dialog with entered values. | Follow-up, low |
| M3 (plan scope) | Planner | `--self-check`, stderr and exit-code behaviour, publish and release. | Out-of-scope for this plan |

Note: WP-003, WP-004, WP-005, WP-007, WP-008 and WP-011 to WP-017 were not individually re-read for observations beyond the passing summary data; their stages all passed.

### Next Steps

- Plan M3 (packaging, `--self-check`, publish, release), which depends on the `VerifyResources` hook and the `run` command now in place.
- Run a manual WPF walkthrough of every screen and dialog before release, and consider a UI smoke test.
- Curate `changelog.md` and fix the stale `README.md` paragraph.
- Stabilise `ZephyrJsonStore.WriteAtomic` with a short retry.
- Schedule the Core path-message hardening and the typed error handling in view-model catch-alls.
- Put the repository under git so future exit gates can run a real baseline comparison.
