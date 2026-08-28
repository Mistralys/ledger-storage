
# Plan

## Plan Audit Cycles
- Audits: 3 — Plan Auditor v1.9.1
- Architectural Reviews: 1 — Plan Architect Reviewer v2.3.1

## Prior Project Context
The parent plan (`2026-08-27-api-write-path-transaction-and-artifact-integrity`) delivered 7 work packages across 3 repositories with zero rework cycles. Its synthesis identified four medium-priority defence-in-depth and code-quality items as deferred follow-ups. Two knowledge base insights (API dispatcher error boundary, `runInTransaction` ownership-tracking) explicitly document the deferred items this plan addresses.

## Summary
Address the deferred and follow-up items from the `2026-08-27-api-write-path-transaction-and-artifact-integrity` synthesis: harden the API dispatcher error boundary against information disclosure and logging gaps, extract a shared `ResponseKeySorter` to eliminate KEY_WEIGHTS/sortKeys() duplication, document DBHelper transaction helpers in the module-level docs, and remove a dead constructor parameter from the HCP Editor API method export generator.

## Architectural Context
The API error boundary lives in `APIBootstrap::_boot()` (`src/classes/Application/Bootstrap/Screen/APIBootstrap.php`), which is the bootstrap screen for all API requests. It wraps `$api->process()` in a try/catch that emits a JSON error envelope via `ErrorEnvelopeBuilder`. The envelope shape is defined in `ErrorEnvelopeBuilder::build()` and must match the key ordering used by `JSONResponseTrait::_sendJSONData()` — currently enforced by duplicated `KEY_WEIGHTS` constants and `sortKeys()` logic with a "Must mirror" comment as the only synchronization mechanism.

The test suite already anticipates a testable extraction of the catch-block logic: `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` carries a class-level `@see APIBootstrap::buildErrorEnvelope()` docblock reference to a method that does not yet exist on `APIBootstrap`.

The framework's established pattern for bootstrap-level exception handling is `Application_Bootstrap::convertException($e)->log()`, which wraps any Throwable in an `Application_Exception` and logs it via the structured error log system. `DeployCallbackBootstrap` already uses this pattern.

## Approach / Architecture
1. **Error boundary hardening:** Extract two `private` methods on `APIBootstrap`: `logThrowable(Throwable $e): Application_Exception`, which logs the full Throwable server-side via the established `convertException($e)->log()` pattern and returns the logged exception, and `buildErrorEnvelope(Throwable $e): array`, which calls `logThrowable()` for its logging side effect and then builds the client-facing envelope — a generic message in production, the original exception message in development (via `Application::isDevelEnvironment()`, chosen over `isDevelMode()` — see Rationale). `_boot()`'s catch block delegates to `buildErrorEnvelope()` instead of inlining the logic, closing the stale `@see APIBootstrap::buildErrorEnvelope()` reference already present in the test suite. Both methods stay `private` — testability is achieved via `ReflectionMethod` invocation (see Rationale and Step 7), the standard Reflection API technique for invoking non-public methods under test (`ReflectionMethod::invoke()` without `setAccessible()`, a no-op since PHP 8.1) — giving AC-01/AC-02/AC-03 direct, independently assertable unit-test seams without widening the class's public surface.
2. **Response key sorter extraction:** Create a `ResponseKeySorter` utility class in `src/classes/Application/API/Response/` that owns the canonical `KEY_WEIGHTS` and `sortKeys()` logic. Both `ErrorEnvelopeBuilder` and `JSONResponseTrait` delegate to it, eliminating the "Must mirror" coupling.
3. **Transaction documentation:** Add a comprehensive transaction methods section to `src/classes/DBHelper/Docs/dbhelper-database-abstraction.md` covering all public transaction methods with signatures and brief descriptions.
4. **Dead parameter removal:** Remove the unused `$rootFolder` property and constructor parameter from `APIMethodExportGenerator`, updating its two callers (CLI script, test class).

## Rationale
All four items address code that was just changed in the parent plan and would benefit from immediate follow-up while the context is fresh. The error boundary hardening closes genuine security gaps (A05 Information Disclosure, A09 Logging Gap) flagged by the Security Auditor. The sorter extraction eliminates a maintenance hazard where a "Must mirror" comment is the only defence against divergence. The documentation and dead parameter items are low-risk housekeeping within the blast radius.

The error boundary logic is extracted into `logThrowable()` and `buildErrorEnvelope()` methods rather than left inline in `_boot()`'s catch block: the test suite already carries a stale `@see APIBootstrap::buildErrorEnvelope()` docblock reference anticipating exactly this seam, and `Application_Bootstrap_Screen::__construct($params)` requires no environment bootstrap, so the extracted methods cost nothing beyond relocating existing logic while making AC-01/AC-02/AC-03 directly unit-testable. `Application::isDevelEnvironment()` is used for the dev/prod check rather than the codebase's other dev-mode function, `isDevelMode()`, because `isDevelMode()` short-circuits to `true` whenever `BaseConfigRegistry::TESTS_RUNNING` is set — true throughout the PHPUnit suite — which would make the production-message branch (AC-01) untestable.

Both extracted methods stay `private` rather than `protected` behind a test subclass: this project family's documented idiom for testing non-public methods is direct `ReflectionMethod::invoke()` without `setAccessible()` (a no-op since PHP 8.1) — see `hcp-editor/docs/agents/project-manifest/testing.md` (L780-L787). `tests/AppFrameworkTests/API/OpenAPI/BuildPipelineTest.php` (L60-L107) independently confirms that `ReflectionMethod` on an arbitrary class-string, with no prior relationship between the test class and the target class, is already a first-class tool in this suite's own tests — though that file only asserts `isPublic()`/`isStatic()` on already-public methods and does not itself invoke a non-public method. No in-repo test currently exercises `ReflectionMethod::invoke()` across a visibility boundary; this plan's Step 7 is the first such example, using standard, well-documented PHP 8.1+ Reflection API behavior. A test subclass would still be a new abstraction with no consumer beyond this one test and no growth trajectory, which the documented Reflection idiom already makes unnecessary.

`Application::isDevelEnvironment()` memoizes its result in `private static ?bool $develEnvironment` for the life of the PHP process, with no reset method on the class. Rather than changing `buildErrorEnvelope()`'s signature to accept the dev/prod flag as a parameter (which would ripple into `_boot()`'s call site for a testability concern only), the test resets the static directly via `ReflectionProperty`, mirroring the identical, already-established pattern in `tests/AppFrameworkTests/API/Keys/KeyParamTest.php::setUp()` (L24-L25), which resets `RequestHelper::$cachedBearerToken` — the same class of process-memoized static — for the same reason (cross-test contamination).

## Considered Alternatives

| Decision | Chosen Shape | Alternatives Considered | Trade-Off Summary |
|----------|--------------|-------------------------|-------------------|
| Error message sanitization | Dev/prod conditional via `Application::isDevelEnvironment()` | Always-generic message; always-detailed message; configuration flag; `isDevelMode()` (rejected — short-circuits to `true` whenever `TESTS_RUNNING` is set, which would make the production branch untestable under PHPUnit) | The dev/prod conditional uses an existing framework API, preserves debugging in development, and closes the disclosure path in production without adding configuration surface. `isDevelEnvironment()` has no test-suite short-circuit, unlike `isDevelMode()`. |
| Sorter extraction | Standalone `ResponseKeySorter` utility class | Make `ErrorEnvelopeBuilder::sortKeys()` public and call it from the trait; move weights to `JSONResponseInterface` | A standalone class is the cleanest single-responsibility unit — it owns weights and sorting without coupling to either the envelope builder or the trait. Making `sortKeys()` public on `ErrorEnvelopeBuilder` leaks an implementation detail. Moving weights to the interface conflates response shape constants with sort ordering. |
| Exception logging mechanism | `Application_Bootstrap::convertException($e)->log()` | `Application::logError($e->getMessage())`; custom log file; `error_log()` | `convertException()->log()` is the established pattern for bootstrap-level exception handling (used in `DeployCallbackBootstrap`), captures the full stack trace in the structured error log, and works with the existing log viewer. `logError()` only captures the message string. |
| Error boundary integration shape | Extract `logThrowable()` and `buildErrorEnvelope(Throwable $e): array` on `APIBootstrap`, called from `_boot()`'s catch block | Inline in `_boot()`'s catch block (matches `DeployCallbackBootstrap`'s precedent); delegate to a new standalone `APIErrorResponder` class | Inlining matches an existing precedent but leaves AC-01/AC-02/AC-03 untestable without a live catch block, and the test suite already carries a stale `@see APIBootstrap::buildErrorEnvelope()` reference anticipating this exact extraction. A standalone class would duplicate `ErrorEnvelopeBuilder`'s single-responsibility role for the same concern. The extracted methods cost nothing beyond relocating existing logic and close all three gaps. Splitting logging into its own `logThrowable()` seam (rather than folding it into `buildErrorEnvelope()` alone) gives AC-03 an independent assertion point (`isLogged()`) without changing `buildErrorEnvelope()`'s `array` return contract. |
| Method testability mechanism | Keep both methods `private`; invoke via `ReflectionMethod` in the test | `protected` visibility + dedicated test subclass of `APIBootstrap` | `ReflectionMethod::invoke()` without `setAccessible()` is standard PHP 8.1+ Reflection API usage and the project family's documented idiom for this (`hcp-editor/docs/agents/project-manifest/testing.md` L780-L787); `BuildPipelineTest.php` confirms `ReflectionMethod` on arbitrary classes is already accepted in this suite (for visibility/staticness assertions), so the mechanism needs no new abstraction. A test subclass would be a new class with a single consumer and no growth trajectory — pure test scaffolding for a codebase that already has a documented idiom for this. |
| `isDevelEnvironment()` memoization in tests | Reset `Application::$develEnvironment` via `ReflectionProperty` in the test | Add a `bool $isDevelEnvironment` parameter to `buildErrorEnvelope()` so the test injects both branches directly | The `ReflectionProperty` reset mirrors an identical, already-established in-repo pattern (`KeyParamTest::setUp()` resetting `RequestHelper::$cachedBearerToken`) and needs no production-code change. Adding a parameter would work but changes `buildErrorEnvelope()`'s signature and `_boot()`'s call site purely to satisfy a test concern, for a class of problem this codebase already has a standing idiom for. |

## Pattern Alignment
- **Bootstrap exception handling:** Follows the `convertException($e)->log()` pattern established in `DeployCallbackBootstrap.php`.
- **Response utility placement:** Follows the `src/classes/Application/API/Response/` namespace where `ErrorEnvelopeBuilder` already lives.
- **Array syntax:** Uses `array()` syntax per project convention (`constraints.md`).
- **Module-level documentation:** Follows the `Docs/` subdirectory pattern established in `src/classes/DBHelper/Docs/`.
- **Error-boundary extraction:** Follows the delegated-method pattern of `AjaxHandler::displayException()` (`src/classes/Application/Ajax/AjaxHandler.php`), which also delegates catch-block error handling to a dedicated method rather than inlining it — chosen here over the `DeployCallbackBootstrap` inline precedent because it yields a unit-testable seam for AC-01/AC-02/AC-03.
- **Non-public method testing via Reflection:** Follows the project family's documented Reflection idiom for invoking private methods under test — `ReflectionMethod::invoke()` without `setAccessible()`, a no-op since PHP 8.1 (`hcp-editor/docs/agents/project-manifest/testing.md` L780-L787) — and the `ReflectionProperty` static-reset idiom already used in `tests/AppFrameworkTests/API/Keys/KeyParamTest.php`; `tests/AppFrameworkTests/API/OpenAPI/BuildPipelineTest.php` further confirms `ReflectionMethod` on arbitrary classes is already an accepted tool in this suite — chosen over introducing a `protected` + test-subclass pair, which this codebase does not otherwise use for this purpose.

## Structural Improvements

| Structure | Observation | Decision | Reason |
|-----------|-------------|----------|--------|
| `ErrorEnvelopeBuilder::KEY_WEIGHTS` + `sortKeys()` | Duplicated across `ErrorEnvelopeBuilder` and `JSONResponseTrait` with a "Must mirror" comment | Promoted to step 3 | Eliminating the duplication removes a maintenance hazard; the envelope key set may grow (pagination, rate-limit headers) and one copy would be forgotten. |
| `APIMethodExportGenerator::$rootFolder` | Stored in constructor but never read after WP-004 refactor | Promoted to step 5 | Dead property adds confusion about the class's dependencies; blast radius is 2 callers in the same repository. |
| `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` | Class docblock already references `{@see APIBootstrap::buildErrorEnvelope()}` — a method that does not exist, anticipating a testable extraction that was never implemented | Promoted to step 4 | Closing the stale reference requires the extraction the docblock already assumes; leaving it unresolved would ship a second rework carrying the same broken doc pointer. |

## Detailed Steps

### Step 1: Create `ResponseKeySorter` utility class

Create `src/classes/Application/API/Response/ResponseKeySorter.php` with:
- A `public const array KEY_WEIGHTS` containing the 5 response key weights (migrated from `ErrorEnvelopeBuilder`).
- A `public static function sortKeys(array $data): array` method containing the sorting algorithm (migrated from `ErrorEnvelopeBuilder::sortKeys()`).

### Step 2: Refactor `ErrorEnvelopeBuilder` to delegate to `ResponseKeySorter`

In `src/classes/Application/API/Response/ErrorEnvelopeBuilder.php`:
- Remove the `KEY_WEIGHTS` constant.
- Remove the `sortKeys()` method.
- Change `build()` to call `ResponseKeySorter::sortKeys($envelope)` instead of `self::sortKeys($envelope)`.

### Step 3: Refactor `JSONResponseTrait` to delegate to `ResponseKeySorter`

In `src/classes/Application/API/Traits/JSONResponseTrait.php`:
- Remove the `KEY_WEIGHTS` constant.
- In `_sendJSONData()`, replace the inline sorting logic with a call to `ResponseKeySorter::sortKeys($data)`.

### Step 4: Extract `logThrowable()` and `buildErrorEnvelope()` on `APIBootstrap` and harden the error boundary

In `src/classes/Application/Bootstrap/Screen/APIBootstrap.php`:
- Add a new `private function logThrowable(\Throwable $e): \Application_Exception` method that calls `Application_Bootstrap::convertException($e)->log()` and returns the resulting `Application_Exception` — giving AC-03 an independently assertable return value (`isLogged()`, see `src/classes/_deprecated/Exception.php` L121) without changing `buildErrorEnvelope()`'s return contract.
- Add a new `private function buildErrorEnvelope(\Throwable $e): array` method that:
  - Calls `$this->logThrowable($e)` to log the full Throwable server-side.
  - Selects the client-facing message: the original `$e->getMessage()` when `Application::isDevelEnvironment()` is `true`, otherwise the generic `'Internal server error'`.
  - Returns the `ErrorEnvelopeBuilder::build(...)` result built from that message, matching the existing call signature and envelope shape.
- In `_boot()`'s catch block, keep `DBHelper::rollbackConditional()` and the `header()`/`echo` calls, but replace the inline logging and message-selection logic with a single call to `$this->buildErrorEnvelope($e)`.
- Both methods stay `private` — they are unit-tested via `ReflectionMethod` invocation, not by widening visibility (see Step 7 and Considered Alternatives).
- This closes the stale `@see APIBootstrap::buildErrorEnvelope()` docblock reference already present in `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` and gives AC-01/AC-02/AC-03 direct unit-test seams (see Step 7).

### Step 5: Remove dead `$rootFolder` from `APIMethodExportGenerator` (hcp-editor)

In `assets/classes/Maileditor/Composer/APIMethodExport/APIMethodExportGenerator.php`:
- Remove the `private FolderInfo $rootFolder` property.
- Remove the `$rootFolder` constructor parameter.
- Update the `@param` docblock.
- Remove the now-unused `use AppUtils\FileHelper\FolderInfo;` import.

Update callers:
- `tools/generate-api-methods-json.php`: Remove `$rootFolder` from the `new APIMethodExportGenerator(...)` call. Keep the local `$rootFolder` variable — it is still used independently for `$outputPath`.
- `tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php`: Remove `FolderInfo::factory(APP_ROOT)` from all three `new APIMethodExportGenerator(...)` calls, and remove the now-unused `use AppUtils\FileHelper\FolderInfo;` import.

### Step 6: Add transaction helpers section to DBHelper module docs

In `src/classes/DBHelper/Docs/dbhelper-database-abstraction.md`, add a "Transaction Management" section documenting all public transaction methods with signatures:
- `startTransaction(): bool`
- `commitTransaction(): bool`
- `rollbackTransaction(): bool`
- `startConditional(): void`
- `commitConditional(): void`
- `rollbackConditional(): void`
- `isTransactionStarted(): bool`
- `runInTransaction(callable $operation, string $operationLabel): mixed`

Include a brief note referencing `constraints.md` for the ownership-tracking rationale.

### Step 7: Add test for the hardened error boundary

In `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php`, add tests that instantiate `new APIBootstrap(array())` directly (no `createEnvironment()` call needed — the methods only touch `Application::isDevelEnvironment()` and logging) and invoke the two `private` methods via `ReflectionMethod::invoke()` — the project family's documented idiom for this (no `setAccessible()`, a no-op since PHP 8.1; see `hcp-editor/docs/agents/project-manifest/testing.md` L780-L787), applied here as this suite's first in-repo example of invoking a non-public method this way:

- **Static-cache handling (resolves the `isDevelEnvironment()` memoization conflict):** In `setUp()`, capture a `ReflectionProperty` for `Application::$develEnvironment` and reset it to `null` before each test — mirroring `tests/AppFrameworkTests/API/Keys/KeyParamTest.php::setUp()`, which resets the identically-memoized `RequestHelper::$cachedBearerToken`. In `tearDown()`, reset it to `null` again so this test never poisons the static for tests that run afterward.
- **AC-01 (production message):** Set `Application::$develEnvironment` to `false` via the reflected property. Invoke `buildErrorEnvelope()` via `ReflectionMethod` with a test exception carrying a distinctive message. Assert the returned envelope's message is the generic `'Internal server error'`, not the original exception message.
- **AC-02 (development message):** Set `Application::$develEnvironment` to `true` via the reflected property. Invoke `buildErrorEnvelope()` via `ReflectionMethod` with the same kind of test exception. Assert the returned envelope's message equals the original exception's message.
- **AC-03 (server-side logging — genuinely verified):** Invoke `logThrowable()` directly via `ReflectionMethod` with a fresh test exception. Assert the returned `Application_Exception`'s `isLogged()` returns `true`. This is the concrete logging assertion that was missing from the original test plan — `buildErrorEnvelope()`'s `array` return value gives no handle on the converted exception, which is exactly why `logThrowable()` is a separate, directly invocable method.
- **AC-05 (key ordering):** Produces an envelope whose key ordering matches the expected order after sorting via `ResponseKeySorter`.

This test resolves the class's existing `@see APIBootstrap::buildErrorEnvelope()` docblock reference for the first time.

### Step 8: Add test for `ResponseKeySorter`

Create `tests/AppFrameworkTests/API/Response/ResponseKeySorterTest.php` with tests:
- Known keys sort according to `KEY_WEIGHTS` order.
- Unknown keys sort alphabetically after known keys.
- `api` key is always last.
- Empty array returns empty array.

### Step 9: Run `composer dump-autoload` in both repositories

Run `composer dump-autoload` in application-framework (new `ResponseKeySorter` class) and hcp-editor (constructor signature change does not add/remove files, but ensure classmap is current).

### Step 10: Run verification tests

- application-framework: `composer test-filter -- APIBootstrapErrorBoundary` and `composer test-filter -- ResponseKeySorter` and `composer test-filter -- TransactionScope`.
- hcp-editor: `composer test-file-unit -- tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php`.

## Dependencies
- Steps 2 and 3 depend on step 1 (sorter must exist before callers delegate to it).
- Step 4 (error boundary extraction and hardening) is independent of steps 1–3.
- Step 5 is independent (hcp-editor repository).
- Step 6 is independent (documentation only).
- Steps 7 and 8 depend on steps 1–4 (test the final state).
- Steps 9 and 10 depend on all implementation steps.

## Required Components
- `src/classes/Application/API/Response/ResponseKeySorter.php` — **new** — shared key sorting utility.
- `src/classes/Application/API/Response/ErrorEnvelopeBuilder.php` — modification — delegate to `ResponseKeySorter`.
- `src/classes/Application/API/Traits/JSONResponseTrait.php` — modification — delegate to `ResponseKeySorter`.
- `src/classes/Application/Bootstrap/Screen/APIBootstrap.php` — modification — extract `logThrowable()` and `buildErrorEnvelope()` methods (both `private`); add logging and sanitize message.
- `src/classes/DBHelper/Docs/dbhelper-database-abstraction.md` — modification — add transaction section.
- `tests/AppFrameworkTests/API/Response/ResponseKeySorterTest.php` — **new** — sorter tests.
- `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` — modification — extend with hardened envelope test.
- `assets/classes/Maileditor/Composer/APIMethodExport/APIMethodExportGenerator.php` (hcp-editor) — modification — remove dead parameter.
- `tools/generate-api-methods-json.php` (hcp-editor) — modification — update constructor call.
- `tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php` (hcp-editor) — modification — update constructor calls.

## Assumptions
- `Application::isDevelEnvironment()` is the correct API for distinguishing dev from production environments in the bootstrap context — confirmed over `isDevelMode()`, which short-circuits to `true` whenever `TESTS_RUNNING` is set (see Rationale).
- The `Application_Bootstrap::convertException($e)->log()` call will succeed in the API bootstrap since `createEnvironment()` has already run.
- The `ResponseKeySorter` class will be auto-discovered by classmap autoloading after `composer dump-autoload`.
- Resetting `Application::$develEnvironment` via `ReflectionProperty` between test cases is safe and side-effect-free — the property holds only a cached boolean with no associated teardown logic, matching the same assumption already relied on by `KeyParamTest::setUp()` for `RequestHelper::$cachedBearerToken`.
- `Application_Exception::log()` sets `logging` to enabled by default (per `src/classes/_deprecated/Exception.php`), so a freshly-converted exception passed to `logThrowable()` in a test will report `isLogged() === true` after the call without additional setup.

## Constraints
- The JSON error envelope shape (key names and key order) must not change — only the `message` value changes in production.
- All PHP files must use `array()` syntax and `declare(strict_types=1)`.
- No PHP enums; no `readonly` properties.

## Out of Scope
- Migration of existing `startConditional()`/`commitConditional()` sites to `runInTransaction()` — large scope, separate project.
- Extraction of ambient-transaction test trait — conditional on future proliferation.
- CTX docs regeneration — auto-corrects on next `composer build`.

## Acceptance Criteria

- AC-01: In production (`isDevelEnvironment() === false`), the API error boundary returns a generic `'Internal server error'` message, not the raw exception message.
- AC-02: In development (`isDevelEnvironment() === true`), the API error boundary returns the original exception message for debugging.
- AC-03: The API error boundary logs the full Throwable server-side via `convertException($e)->log()` before emitting the JSON response.
- AC-04: `ResponseKeySorter` is the single definition of `KEY_WEIGHTS` and the sorting algorithm; neither `ErrorEnvelopeBuilder` nor `JSONResponseTrait` contains its own copy.
- AC-05: The JSON response key ordering is identical before and after the refactor (no behavioral change).
- AC-06: `APIMethodExportGenerator` no longer accepts or stores a `$rootFolder` parameter.
- AC-07: `dbhelper-database-abstraction.md` documents all public transaction methods.
- AC-08: All existing tests pass; new tests cover the sorter and hardened error boundary.

## Testing Strategy
Unit tests verify the `ResponseKeySorter` in isolation (key ordering, unknown keys, edge cases) and the hardened error boundary (generic message shape). The existing `APIBootstrapErrorBoundaryTest` is extended for the envelope with the generic message. The existing `APIMethodExportGeneratorTest` is updated for the new constructor signature. Integration-level testing of the full HTTP error path is not feasible in unit tests — the building blocks are verified individually.

## Test Plan
- `tests/AppFrameworkTests/API/Response/ResponseKeySorterTest.php` (**new**) — Known keys sort by weight; unknown keys sort alphabetically after known; `api` key is always last; empty input returns empty output. Covers AC-04, AC-05.
- `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` (extend) — Instantiates `new APIBootstrap(array())` directly and, via `ReflectionMethod`/`ReflectionProperty` (per the project family's documented Reflection idiom, `hcp-editor/docs/agents/project-manifest/testing.md` L780-L787, and the `KeyParamTest.php` static-reset precedent), asserts: `buildErrorEnvelope()` returns the generic message when `Application::$develEnvironment` is reflectively set to `false` (AC-01) and the original exception message when set to `true` (AC-02); `logThrowable()` returns an `Application_Exception` whose `isLogged()` is `true` (AC-03, genuinely verified — not merely claimed); and the envelope key ordering matches `ResponseKeySorter` (AC-05). Resolves the class's existing `@see APIBootstrap::buildErrorEnvelope()` docblock reference. Covers AC-01, AC-02, AC-03, AC-05.
- `tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php` (update) — Constructor calls updated; existing assertions unchanged. Covers AC-06.

## Documentation Updates
- `src/classes/DBHelper/Docs/dbhelper-database-abstraction.md` — Add transaction management section (step 6). Required by the Documentation agent's WP-001 gap finding.
- No manifest updates needed: no new modules, no dependency changes, no new conventions. The `ResponseKeySorter` class is an internal extraction within an existing module, not a new module.

## Deferred Items

| # | Deferred Item | Origin | Reason Deferred | Notes |
|---|---------------|--------|-----------------|-------|
| 1 | Phased migration of 25+ `startConditional()`/`commitConditional()` sites to `runInTransaction()` | Synthesis §Strategic Recommendations #4 | Large scope affecting many modules across the codebase; requires a dedicated migration plan with per-module verification | Highest-risk sites (user data writes) should be prioritized first |
| 2 | Extract ambient-transaction escape pattern to a reusable test trait | Synthesis §Deferred & Follow-Up Items (WP-007) | Explicitly out-of-scope; depends on whether the pattern proliferates | Reconsider if more than 3 test classes adopt the same escape pattern |
| 3 | Regenerate CTX docs for the composer module | Synthesis §Deferred & Follow-Up Items (WP-004) | Auto-corrects on next `composer build`; not a code change | |

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| **`isDevelEnvironment()` returns unexpected value** in edge-case environments, leaking or hiding messages incorrectly | The method delegates to `Environments::getInstance()->getDetected()` which is well-established. The generic message is the safe default (non-dev). |
| **`convertException($e)->log()` throws** during logging, hiding the original error | The logging subsystem is initialized by `createEnvironment()` before the try block. If logging itself fails, the JSON response is still emitted (logging call precedes the response). |
| **Backward-incompatible constructor change** on `APIMethodExportGenerator` breaks callers | Blast radius is 2 callers (CLI script, test class), both in the same repository, both updated in step 6. |
| **Reflectively resetting `Application::$develEnvironment` mid-suite leaks into other tests** if `tearDown()` is skipped (e.g. a fatal error mid-test) | Reset in both `setUp()` and `tearDown()`, matching `KeyParamTest`'s pattern; the property only ever holds a cached boolean, so a stray leftover value only affects the affected test class's own later runs, not application state. |

## Recommended Workflow
- **Workflow:** standalone
- **Rationale:** Four focused changes within well-understood patterns, all within the blast radius of recently-completed work, touching two repositories with no cross-cutting architectural decisions.
