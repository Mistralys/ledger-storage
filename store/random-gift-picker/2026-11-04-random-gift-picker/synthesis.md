# Synthesis: Random Gift Picker

### Outcome Summary

The Random Gift Picker was built as a single-event PHP 8.4 and vanilla JS web app in which each participant picks a card and is shown their randomly assigned gift recipient exactly once, never themself and never a dead end. All 31 work packages completed with every stage passing, 188 passing tests, 0 failures and 0 security findings, delivering five UI languages, a token-driven Default theme, an English-only admin page, locked JSON storage and hand-written effects. Five human actions (live Apache deploy and deny-rule check, real data entry, native-speaker translation skim, card-name list review) and a set of low-priority hardening items remain open.

### Metrics

| Metric | Result |
|---|---|
| Work packages | 31 of 31 COMPLETE, 0 pending |
| Final stages passed | 144 (31 implementation, 31 QA, 20 security-audit, 31 code-review, 31 documentation); every WP has all configured stages passing |
| Failed stages | 1: WP-008 code-review (blocking), resolved in one rework round |
| PHPUnit | 188 passed, 0 failed (last recorded in WP-029 to WP-031; grew from 1 test in WP-001 through 68, 91, 116, 131, 139, 165, 176, 178, 180, 181) |
| Security issues | 0 Critical/High/Medium in all 20 security audits; Low/Info hardening observations only |
| Blocking review issues at close | 0 |
| Coverage percentage | Not recorded (no coverage tool configured; no static analysis configured either) |
| Test dimensions | Exhaustive draw oracle for 2 to 8 persons, 8-process concurrent draw stress test (mutation-verified), HTTP-level tests against the PHP built-in server, structure tests for CSS/JS/deny rules, five-language key parity |

#### Aggregated failures and blockers

- **WP-008 code-review FAIL (blocking, high):** `AppUrl::host()` ended its host regex with `$`, accepting `a.com\n` and producing `http://a.com\n/...`. QA flagged it (medium), Security flagged it (non-blocking), the Reviewer made it blocking. Fixed with a `\z` anchor and two test cases; the re-run of implementation, QA, security and review all passed.
- No other failed pipeline, no unresolved blocker and no open security finding.
- Project-level incidents (all resolved, tooling only, severity low): the integrated browser dropped the Escape key and hung real POST fetches against `php -S` (WP-027, WP-029); parallel `replace_string_in_file` calls on one file truncated `README.md` (WP-030).

### Strategic Recommendations

- **Caller-owned transaction seam is the core design asset.** Repositories take a `JsonStore` and never open a transaction; `DrawService` and `SetupService` wrap several repositories in one exclusive-lock `JsonStore::transaction()`, staged writes commit only if the callable returns, and wrong-shaped files raise `StorageException` instead of reading as empty. Keep this when adding anything that writes.
- **Separate the pure rule from the transactional shell.** `DrawService::candidates()` is pure and checked by a brute-force oracle over all draw orders; the same shape (injectable random source, seeded determinism) is used in `CardLayoutService`. Reuse for any future allocation logic.
- **Guard-first endpoint shape.** Method, content type, same-origin and CSRF checks run before any storage access, typed failure enums map to fixed client messages, and no input or path is ever echoed (`SetupActions`, `api.php`, `preferences.php`). Reuse for new endpoints.
- **Stateless per-request overlay.** `AppContext::preview()` applies the welcome-step language/theme preview with an allowlist and stores nothing.
- **Trust-boundary regexes must use `\z`, not `$`.** The same trailing-newline weakness surfaced in `AppUrl::host()` (blocking), `Config::validateThemes`, `JsonStore::FILE_NAME_PATTERN` and `RequestGuard`. Apply `\z` (or `D`) to all of them in one pass.
- **Parity tests must read raw sources.** The language parity tests read `lang/<code>.php` directly, so the English fallback cannot mask a missing key, and new languages are covered automatically from `Config::LANGUAGES`.
- **Verify deny rules on the real server.** The built-in server ignores `.htaccess`; the deny rules are proven only at file level until Human Action 2 runs on live Apache.
- **Keep the live `data/` directory untouched during agent work.** The walkthrough used a temp `GIFT_PICKER_CONFIG` and read-only GETs on Apache; later cycles must do the same.

### Code Insights

#### Developer

- **WP-002/WP-003:** `Config::load()` returns an immutable instance and rejects unknown override keys; `JsonStore` stages writes and commits after the callable returns, and an empty JSON object decodes to `[]` (treat an empty array as an empty map).
- **WP-005:** The card-name generator uses a fixed 3-letter start and a 2 to 4 letter end, so each style's name space is exactly countable and the longest name is 15 characters without rejection sampling; any pool edit must be re-run through `testNoBlocklistedSubstrings`.
- **WP-009:** All-digit person IDs become integer array keys at runtime; `Assignment->drawerId` stays a string and callers must cast. Empty assignment and layout maps are stored as `[]`, not `{}`.
- **WP-012:** Card colour bands (lightness 64 to 72%) were guarded by a 3:1 contrast test; QA measured a minimum of 3.47:1 against `#14142b`.
- **WP-013:** `layout.php` template contract (variables, `$content` via `ob_start`, form fields `return`/`lang`/`theme`, CSS hooks); `theme-color` is a fixed map from `color_scheme`, duplicating the Default backdrop token.
- **WP-016/WP-022:** `AppContext` replaces global state and `themes()` falls back to `Config::THEMES`, so the participant error page renders even with a broken override file.
- **WP-021/WP-023:** `SetupActions` plus `SetupMessages` hold all admin POST handling; reset needs the exact checkbox value `1`, checked server-side.
- **WP-025/WP-026:** Backdrop and card styles are driven by flat custom properties in one `[data-theme]` block; nested `backdrop-filter` does not blur behind its backdrop root, so the meta-nav dropdown uses an opaque fill; the JS hook contract (`--card-color`, `--mx/--my`, `--rx/--ry`, `.is-flipped`, `.confetti-piece`) is documented above `.card-grid`.
- **WP-027/WP-028:** `t()` substitutes placeholders in one pass with a function replacer so names with `$&` or `{NAME}` stay literal; tilt reacts to mouse pointers only; the confetti layer is also removed by a timer because `animationend` cannot fire when animation is disabled.
- **WP-029:** `composer serve` now runs `Composer\Config::disableProcessTimeout` first; it previously killed the dev server after 300 s.
- **WP-030:** The README now has operator sections first; the deploy step reads "deploy without `vendor/` and `.git/`" because `src/autoload.php` makes the app independent of Composer's autoloader.

#### QA

- **WP-001:** Deny rules are verified at file level only (the built-in server ignores `.htaccess`); `DenyRulesTest` is one monolithic method.
- **WP-002/WP-008:** Trailing-newline acceptance in `Config` theme regexes and `AppUrl::host()` (the latter became the WP-008 blocker).
- **WP-004/WP-009:** `GridSpec::cardCount()` is uncapped above 60 and callers must enforce `MAX_PERSONS`; `CardLayoutRepository::save()` has no card-shape validation; no test for cross-repository rollback.
- **WP-011/WP-014:** The all-digit ID path in `DrawService` has no committed test; the concurrency mutation (flock removed) is caught on Windows through rename failure, not the logical assertions, and is unverified on Linux/macOS.
- **WP-015:** Only `\p{Cc}` is rejected in person names; zero-width and bidi format characters (U+200B, U+202E) pass and allow visually identical duplicates.
- **WP-024/WP-025:** Bracketed IPv6 hosts make participant links silently degrade to relative; text on the animated backdrop has a thin contrast margin where blobs overlap (about 4.0:1 muted, 3.5:1 link in the worst case).
- **WP-026:** The sibling dim rule out-ranks `.is-flipped`, so a flipped card can dim while another is hovered; the grid is not made inert after a draw.
- **WP-027/WP-028/WP-029:** Client behaviour has only static string-presence tests; browser-only checks (Escape, touch, reduced-motion, screen reader) were manual and QA did not independently re-run them.

#### Security Auditor

- All 20 audits swept the 14 audit areas with no Critical, High or Medium finding. Recorded Low/Info observations: case-sensitive `FilesMatch`, `AllowOverride` fail-open, 8.3 aliases, 0600 data-file permissions, orphan `*.tmp` cleanup, `ParseError` not wrapped in `StorageException`, `display_errors` not forced off, no audit trail for destructive admin actions, no failure or refusal logging, `X-Forwarded-Proto`-derived link scheme, exclusive lock taken on read paths, Basic-auth deployment assumption, `gp_prefs` must stay non-authoritative.

#### Reviewer

- **Gold nuggets:** caller-owned transaction seam (WP-009); pure `candidates()` with brute-force oracle (WP-011); injectable seeded random source (WP-012); raw-file parity tests (WP-010); no-JS per-entry forms in `meta-nav.php` (WP-013); guard-first endpoint with lazy person-existence callable (WP-018); `AppContext::preview()` overlay (WP-022); guard-first dispatch with typed failure-to-message mapping (WP-023); matrix-style corruption test (WP-029).
- **Applied fix-forward:** comment-only clarifications in `assets/css/app.css` (`:root:root` fallback specificity, confetti `animationend` under reduced motion).
- **Maintainability:** duplicated person-exists closure in `welcome.php` and `preferences.php`; `PICK_PATTERN` duplicates `Person::isValidId`; `EntryPointTest` duplicates `HttpServer` code; `SetupPageTest` is large; array-order-sensitive theme comparison in `AssetsTest`.

#### Documentation

- README gained sections for configuration, deployment, request handling, templates, languages, card names, draw API, setup page, styling and themes, app.js and cards; `tool-description.md` was brought in line with five languages and the Default theme.
- Remaining doc debt: the README mixes the operator guide with a ~538-line developer reference; Browser-verification limits are recorded only in the ledger; `usage-scenarios.md` has no concurrent-draw scenario and SC33/SC52 wording does not reflect that inputs are locked after draws.

### Deferred & Follow-Up Items

#### Human actions (out-of-scope for agents, required before real use)

| Item | Type | Source | Detail |
|---|---|---|---|
| Deploy to Apache, create `.htpasswd` and `AuthType Basic`, confirm `AllowOverride` | out-of-scope | plan, Human Action 1 | The README documents the prerequisites (`AuthConfig`, `FileInfo`, `Options`); the Basic-auth snippet was verified by inspection only (WP-030 QA). |
| Request data, `src`, `templates`, `lang`, `tests`, `composer.json`, `.git/config` and `assets/` on the deployed server (SC58) | out-of-scope | plan, Human Action 2; WP-001 | Needs live server; set `data_dir` outside the web root if any file is reachable. |
| Enter the real person list and event label in `setup.php` | out-of-scope | plan, Human Action 3 | Private data. Do not leave test data in the shared `data/`. |
| Native-speaker skim of fr, de, cs, es | out-of-scope | WP-010; Human Action 4 | Register differs (informal de/es, formal fr/cs); French uses plain spaces before `?` and `:`. |
| Review card-name syllable pools, templates and blocklist | out-of-scope | WP-005; Human Action 5 | Pool edits must be re-run through `testNoBlocklistedSubstrings`. |

#### Deferred hardening and refactors (low unless stated)

| Source | Agent | Item | Priority |
|---|---|---|---|
| WP-002, WP-003, WP-008 | Reviewer | Add `\z`/`D` to theme code/key regexes, `JsonStore::FILE_NAME_PATTERN` and `RequestGuard` regexes with tests; wrap override-file `ParseError` in `StorageException` | low (consistency) |
| WP-003 | Reviewer | 0600 permissions on data files; stale `*.tmp` cleanup; multi-file commit is not atomic | low |
| WP-009 | Reviewer | Validate card shape in `CardLayoutRepository::save()`; shared read-section/is_array helper if a fifth data file appears; emit `{}` for empty maps | medium (validation) |
| WP-015 | QA, Reviewer, Security | Reject look-alike/bidi format characters (U+200B, U+2060, U+FEFF, U+202A to U+202E, U+2066 to U+2069) but not ZWJ/ZWNJ; full case folding for duplicate detection | medium |
| WP-016 | Security, Reviewer | Log exception class on failure; force `display_errors` off in bootstrap; test the `headers_sent()` path | low |
| WP-017 | Reviewer | Shared-lock read transaction in `JsonStore`; `HttpServer` temp dir 0700; fold `EntryPointTest` server code into `HttpServer` | low |
| WP-019, WP-022 | Developer, Reviewer | Shared person-ID pattern constant; shared person-exists closure; `layoutFor` usable inside a caller's transaction | low |
| WP-029 | Developer, Reviewer | `pick.php` reads in two transactions, so a failing request can still create `layouts.json`; use a single read transaction (deferred) | low |
| WP-023 | QA, Reviewer | Keep a rejected person list in the flash so it need not be retyped; split `SetupPageTest` by concern | low |
| WP-024 | QA | Note why links are relative when the host is implausible (bracketed IPv6); prepare link-text in `setup.php`; drop the never-failing `person-summary` assertion | low |
| WP-013 | Reviewer | Move `theme-color` into the `Config` theme entry; embed only the JS key subset of messages | medium (theme extensibility) |
| WP-025, WP-026 | QA, Reviewer | Recheck muted/link contrast on the backdrop if a theme brightens blobs; profile the idle float on up to 60 `backdrop-filter` cards; lock the grid after a draw or exclude `.is-flipped` from the dim rule | medium |
| WP-027, WP-028 | QA | Client behaviour is covered by static structure tests (`AssetsTest`) and manual browser checks only; one real-keyboard Escape check is still recommended | low |
| WP-029 | QA | Automated row for an oversized (2MB) `api.php` body | low |
| WP-030 | Developer, Reviewer | Move the developer reference out of the README into `docs/`; add a structure test tying README facts (composer scripts, cookie names) to code | medium (maintainability) |
| WP-031 | QA, Reviewer | Merge the overlapping Principles "Revisit layout" and Cards-and-grid "Revisit" bullets (left to the author) | low |
| WP-002 | Developer | Cover the unwritable-directory test on a Linux CI leg; no static analysis or CI configured | low |
| WP-014 | QA | Verify on Linux/macOS that the lock-removal mutation is caught by the logical assertions | low |
| WP-029 | Documentation | Reword SC33/SC52 to "see that it is locked"; record browser-verification limits outside the ledger; add a concurrent-draw scenario | low |

#### Out-of-scope (plan boundaries, for the next cycle if wanted)

Multiple events or history, household exclusion groups, in-tool re-reveal or admin assignment view, application-level authentication, translating or theming `setup.php`, gift-related features, automated JS/browser end-to-end tests, static analysis and CI.

### Next Steps

1. Complete Human Actions 1 to 5 (deploy, SC58 deny check on live Apache, real data entry, translation skim, card-name list review) before running a real event.
2. Plan a small hardening cycle: the `\z` sweep, `CardLayoutRepository::save()` validation, bidi/zero-width name rejection, failure logging, `display_errors` off, and the single read transaction in `pick.php`.
3. Plan a small UX cycle: lock the grid after a draw (or fix the sibling dim rule), keep a rejected person list after redirect, and move `theme-color` into `Config` before a second theme is added.
4. Plan a documentation cycle: split the README developer reference into `docs/`, add a README-versus-code structure test, and add a concurrent-draw scenario to `usage-scenarios.md`.
5. If CI is introduced, add a Linux leg so the unwritable-directory and concurrency-mutation checks run outside Windows.
