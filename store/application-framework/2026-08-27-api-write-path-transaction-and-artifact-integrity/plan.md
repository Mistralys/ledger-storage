# Plan

## Plan Audit Cycles
- Audits: 3 — Plan Auditor v1.9.1
- Architectural Reviews: 1 — Plan Architect Reviewer v2.3.1

## Prior Project Context

The framework's mid-term strategic goals include improving test coverage and raising PHPStan strictness; both are directly served by this plan. Three consecutive prior projects (`2026-08-25-api-method-right-grants`, `-rework-1`, `-rework-2`) reshaped this exact area, introducing `APIKeyRights`, swapping the authorization gate in `BaseAPIMethod::authorize()`, and migrating the API method index to schema v2. Two of this plan's four defects are direct consequences of that work: the `updateLastUsed()` call site was added by commit `6f7ffcbd` without a transaction, and the v2 index migration left the HCP Editor export generator parsing the v1 format. The rework-1 outcome summary notes that verification surfaced regressions which were "documented … rather than fixed" — this plan closes that pattern out.

Insight `9098e8fc` ("Unvalidated mirrored configuration parameters produce silent data loss") and `f213b2d6` ("write methods should delegate to the same validation code path") both argue that a component duplicating knowledge of a format owned elsewhere will drift silently, and that the durable fix is to delegate to the owning component rather than repair the duplicate. That reasoning shapes step 6 below.

## Summary

A single production-blocking defect and three diagnostic-integrity defects compound to make every API-key-authenticated write method fail while reporting a self-contradictory error. In the Application Framework, `BaseAPIMethod::_process()` calls `APIKeyRecord::updateLastUsed()` on every authenticated request, which performs a DB write requiring an active transaction; the API dispatcher never opens one, so every write method aborts with `DBHelper_Exception` "A transaction is required". The framework's API dispatcher also lacks an exception boundary, so this renders as an HTML error page with HTTP 200 instead of a JSON error envelope. In nexus-plugins, the MCP API client discards non-JSON bodies and reports `failed: 200 OK`, hiding the real exception. Separately, the HCP Editor's API method export generator still parses the v1 flat index format against a v2 nested file, yielding zero methods while exiting successfully, so `hcp_describe_api_method` ships empty across both plugin trees. This plan fixes the transaction defect at its source, closes the test blind spot that let it ship, adds a JSON error boundary to the API dispatcher, repairs the generator by delegating to the framework's typed index reader, and adds content-level validation so an empty generated artefact can never ship silently again.

## Architectural Context

**Framework API request lifecycle.** `APIBootstrap::_boot()` (`src/classes/Application/Bootstrap/Screen/APIBootstrap.php` L30–L38) enables script mode, disables authentication, creates the environment, and calls `Application::createAPI()->process()`. It starts no transaction and catches nothing. `BaseAPIMethod::_process()` (`src/classes/Application/API/BaseMethods/BaseAPIMethod.php` L204–L207) runs `validate()` → `authorize()` → `updateLastUsed()` → `collectRequestData()` → `collectResponseData()`. `updateLastUsed()` (`src/classes/Application/API/Clients/Keys/APIKeyRecord.php` L142–L153) mutates two record keys and calls `saveChained()`, which reaches `DBHelper::requireTransaction()` via `DBHelper_BaseRecord::save()` (`src/classes/DBHelper/BaseRecord.php` L360).

**Transaction ownership contract.** All 22 HCP Editor write API methods open a transaction only when none is active and, critically, roll it back on the dry-run path — verified in `assets/classes/Maileditor/Comtypes/API/Methods/CreateComtypeAPI.php` (L258–L275) and `UpdateComtypeAPI.php` (L246–L263, with the contract documented at L266–L281). This makes the *absence* of an ambient transaction during `collectResponseData()` a load-bearing precondition, and rules out the obvious fix of wrapping the whole request in a transaction.

**Comparable dispatchers.** `DeployCallbackBootstrap` (L56, L67) and `TestSuiteBootstrap` (L182–L190) both own an explicit transaction; `AjaxMethod::sendResponse()` (`src/classes/Application/Ajax/AjaxMethod.php` L188–L190) closes any open transaction before emitting a response. The API dispatcher matches neither pattern.

**Method index ownership.** `APIMethodIndex` (`src/classes/Application/API/Collection/APIMethodIndex.php`) owns the on-disk format: `SCHEMA_VERSION = 2` (L42), version enforcement with automatic rebuild (L145–L166), typed hydration into `APIMethodIndexEntry` (L172–L187), and a public read API — `getMethodNames()`, `methodExists()`, `getMethodClass()`, `getEntry()` (L64–L106) — plus `getDataFile()` (L253) which owns the path.

**nexus-plugins data pipeline.** `tools/glossary-plugin.ts` (L157–L178) invokes `composer generate-api-methods-json` in the HCP Editor checkout; `tools/build.ts` (L182–L191) copies the result into `dist/server/` and both platform trees; `src/server/tools/api-methods.ts` reads it at runtime via `DATA_DIR`.

## Approach / Architecture

Five coordinated changes across three repositories, sequenced so the production blocker lands first and independently.

**1 — Fix the transaction defect at its source (framework).** Introduce a `DBHelper::runInTransaction(callable)` scope helper that starts a transaction only when none is active, commits only the transaction it started, rolls back only on its own failure, and re-throws. Wrap the `updateLastUsed()` call in `BaseAPIMethod::_process()` in this helper. This confines the transaction to the bookkeeping write, leaving `isTransactionStarted()` false when `collectResponseData()` runs and preserving the dry-run contract intact.

**2 — Make bookkeeping non-fatal (framework).** Usage tracking is not part of the caller's contract. Catch and log failures from the `updateLastUsed()` block rather than letting them abort an otherwise valid, authorized request. This is defence in depth: even if the transaction helper regresses, a bookkeeping fault degrades to a log entry instead of a total outage of the write API.

**3 — Add a JSON error boundary to the API dispatcher (framework).** Wrap `$api->process()` in `APIBootstrap::_boot()` so any uncaught throwable produces a JSON error envelope with HTTP 500 and rolls back any transaction left open, instead of escaping to the HTML error page. The dispatcher's catch block can be reached before any `APIMethodInterface` instance exists — `APIManager::process()`'s "no method specified" path throws before one is created — so the envelope cannot be built by reusing `ErrorResponse` verbatim; that class, and the `JSONInfoSerializer::toArray()` call underlying its `api` key, both require a live method instance. A new static `JSONResponseTrait::buildErrorEnvelope(?APIMethodInterface $method, int $code, string $message, array $data)` degrades the `api` key to `null` when no instance is available, and is called with `$this` from `_sendErrorResponse()` for the existing instance-bound path, keeping that path's output shape unchanged. `_sendSuccessResponse()` and the shared `_sendJSONData()` — the method both `_sendSuccessResponse()` and `_sendErrorResponse()` currently call — are untouched by this rework: `_sendJSONData()` has no valid `$code`/`$message` for the success path and `buildErrorEnvelope()` hardcodes an error state, so only the error-only caller may be rerouted. This is what turned a one-line defect into a multi-hour diagnosis.

**4 — Close the test blind spot (framework).** `APIClientTestCase::setUp()` opens an ambient transaction, which is why the existing `test_updateLastUsedAfterAuthorization()` passes while production fails. Add a test that invokes an API-key method with **no** ambient transaction, asserting success and a usage-count increment. This test fails against today's code and is the regression guard for steps 1–2.

**5 — Repair the export generator by delegating to the index reader (HCP Editor).** Replace the hand-rolled `foreach($indexData as $methodName => $className)` parse with `APIMethodIndex::getMethodNames()` / `getMethodClass()`, obtained from `APIManager::getInstance()->getMethodIndex()`. This removes the generator's duplicated knowledge of the file format and path, so a future schema bump cannot silently break it — the framework reader enforces the version and rebuilds on mismatch. Add a zero-method floor so a total export failure returns `false` and exits non-zero.

**6 — Validate generated-artefact content in the build (nexus-plugins).** Promote the `api-methods.json` guard from existence-only to content-level in both `tools/glossary-plugin.ts` (immediately after the generator runs, where the diagnostic is most actionable) and `tools/build.ts` (as the shipping gate). An artefact with zero methods becomes a build failure rather than a silent degradation.

**7 — Surface non-JSON response bodies (nexus-plugins).** Read the response as text, attempt `JSON.parse`, and on failure throw a dedicated `ApiTransportError` carrying the HTTP status, content type, and a length-bounded body excerpt with HTML tags stripped. This distinguishes "server returned a non-API response — do not retry" from a genuine network failure, and puts the actual exception message in front of the model.

## Rationale

The transaction defect is fixed at the `updateLastUsed()` call site rather than in the dispatcher because the dry-run contract forbids an ambient transaction spanning `collectResponseData()`. Wrapping the request would convert every dry-run into a live write across 22 methods — a far worse defect than the one being fixed, and a silent one.

`runInTransaction()` is introduced rather than reusing `startConditional()` / `commitConditional()` because those commit whatever transaction is active, including one owned by an outer caller. That is the precise hazard here: under test an ambient transaction exists, so `commitConditional()` would commit the test's transaction mid-test and break isolation for every subsequent assertion. Ownership tracking is the whole point of the helper.

The generator delegates to `APIMethodIndex` rather than being taught the v2 shape because teaching it v2 fixes this instance and leaves the next schema bump equally silent. Insight `9098e8fc` records this exact failure mode and prescribes exposing an accessor on the owning component instead of mirroring its internals — the accessors already exist and are version-checked.

Making bookkeeping non-fatal and adding the dispatcher error boundary are treated as requirements, not follow-ups: they are the difference between this class of defect causing a logged warning and causing a total, misdiagnosed outage of the write API. Both are within the blast radius of code this plan already edits.

The dispatcher's error envelope is built via a new static `JSONResponseTrait::buildErrorEnvelope()` rather than reused from `ErrorResponse` directly, because `ErrorResponse` and the `api` envelope key it produces (`JSONInfoSerializer::toArray()`) both require a live `APIMethodInterface` instance that does not exist on every throw path `APIManager::process()` can take — most notably the "no method specified" case. A static builder shared by `_sendErrorResponse()` and `APIBootstrap`'s catch block keeps the envelope shape defined in exactly one place, applying the same anti-duplication principle (insight `9098e8fc`) already used to justify the generator fix in step 6. `_sendJSONData()` — the method shared by both `_sendSuccessResponse()` and `_sendErrorResponse()` today — is deliberately left out of this rerouting: it has no valid `$code`/`$message` on the success call path, and `buildErrorEnvelope()` hardcodes `state => error`, so rerouting the shared method would mark every successful API response as an error.

## Considered Alternatives

| Decision | Chosen Shape | Alternatives Considered | Trade-Off Summary |
|----------|--------------|-------------------------|-------------------|
| Where to fix the missing transaction | `runInTransaction()` scope around the `updateLastUsed()` call in `_process()` | (a) `DBHelper::startTransaction()` + commit wrapping `$api->process()` in `APIBootstrap`; (b) `startConditional()`/`commitConditional()` around the call; (c) drop `requireTransaction()` from `BaseRecord::save()` | (a) breaks the dry-run contract in all 22 HCP Editor write methods by leaving a transaction open across `collectResponseData()` — verified against `UpdateComtypeAPI` L246–L263; (b) commits a transaction the caller may own, breaking test isolation; (c) removes a safety invariant relied on framework-wide. The scoped helper is the only option that fixes the write without changing ambient state observed by callers. |
| Transaction helper shape | New `DBHelper::runInTransaction(callable)` returning the callable's value | Inline `isTransactionStarted()` / `startTransaction()` / commit block at the call site | The inline block is the pattern already hand-copied at 22+ HCP Editor sites and 3 framework sites (`Document.php` L223, `BaseRevisionable.php` L963), each a chance to omit the rollback. One tested helper with a named consumer beats a 23rd copy, and gives the duplicated sites a migration target without this plan having to touch them. |
| Failure policy for usage tracking | Catch, log, continue | Let it propagate (current behaviour) | Usage tracking is authorization bookkeeping, not part of the caller's contract. Propagating turns a metrics write failure into a total write-API outage. Catching narrowly around a known-non-essential side effect is not error-swallowing — the request's actual work still fails loudly if it fails. |
| Envelope construction path for the dispatcher-level JSON error boundary | Static `JSONResponseTrait::buildErrorEnvelope(?APIMethodInterface $method, int $code, string $message, array $data)`, called with `$this` from `_sendErrorResponse()` and with `null` from `APIBootstrap`'s catch; the shared `_sendJSONData()` (used by both `_sendSuccessResponse()` and `_sendErrorResponse()`) and `_sendSuccessResponse()` itself are left unmodified | (a) Reuse `ErrorResponse`'s envelope shape verbatim; (b) hand-roll a second, independent `json_encode()` envelope directly inside `APIBootstrap`'s catch; (c) reroute the shared `_sendJSONData()` through `buildErrorEnvelope()` | (a) cannot run in the no-instance case — `ErrorResponse`'s constructor and the `JSONInfoSerializer::toArray()` call behind its `api` key both require a live `APIMethodInterface`, and `APIManager::process()`'s "no method specified" path throws before one exists; (b) creates a second, uncoordinated definition of the same envelope shape that can drift from `JSONResponseInterface`'s constants — the exact duplicated-format-knowledge failure mode insight `9098e8fc` warns against; (c) `_sendJSONData()` has no valid `$code`/`$message` on the success call path and `buildErrorEnvelope()` hardcodes an error state, so rerouting it would mark every successful response as an error. The static builder mirrors the existing `AjaxMethod::formatJSONError()` precedent and keeps the error-only, instance-bound path's output shape unchanged. |
| Generator repair strategy | Delegate to `APIMethodIndex::getMethodNames()` / `getMethodClass()` | Teach the generator the v2 nested shape (`$entryData['className']`) | Both fix today's break. Delegation also removes duplicated path knowledge and inherits schema-version enforcement plus auto-rebuild, so schema v3 cannot reproduce this. Insight `9098e8fc` prescribes exactly this remedy for mirrored-format drift. |
| Generator failure floor | Return `false` when zero methods were exported | Keep per-method resilience with no floor; or make any single method failure fatal | No floor makes total failure indistinguishable from success (the observed bug). Making any single failure fatal discards the deliberate resilience that stops one broken class aborting a 58-method export. A zero-count floor preserves resilience while making total failure loud. |
| Where to gate empty artefacts in nexus-plugins | Both `glossary-plugin.ts` (post-generation) and `build.ts` (pre-ship) | Only `build.ts` | The build-time check catches it before shipping but reports it far from the cause. Checking immediately after the generator runs names the failing composer script in the message. Two gates, two different diagnostics; the artefact crossed three silent gates in the observed failure. |
| Non-JSON error surfacing | Dedicated `ApiTransportError` with status, content type, and bounded body excerpt | (a) Keep the bare `Error`, add the body to its message; (b) return the raw body unbounded | (a) leaves callers unable to distinguish a misconfigured server from a transient network fault, which is what caused the observed retry loop; (b) floods the model context and leaks server internals — the observed page exposed the DB name, absolute paths, and the full app log. A typed error with a truncated, tag-stripped excerpt gives the model an actionable message at bounded cost. |

## Pattern Alignment

- **Follows** the conditional-ownership transaction pattern established in `src/classes/Application/Media/Document.php` (L223) and `src/classes/Application/Revisionable/BaseRevisionable.php` (L963) — `runInTransaction()` formalizes that existing shape rather than inventing a new one.
- **Follows** the dispatcher-owns-its-error-handling pattern from `src/classes/Application/Bootstrap/Screen/DeployCallbackBootstrap.php` (L56–L67) and the close-transaction-before-response pattern from `src/classes/Application/Ajax/AjaxMethod.php` (L188–L190).
- **Follows** the static, instance-independent JSON error envelope pattern already established by `AjaxMethod::formatJSONError()` (`src/classes/Application/Ajax/AjaxMethod.php` L244–L274); `JSONResponseTrait::buildErrorEnvelope()` applies the same shape to the API dispatcher's own error boundary instead of requiring a live method instance. Only `_sendErrorResponse()` is rerouted through this builder; the shared `_sendJSONData()` and `_sendSuccessResponse()` are unmodified, since the success path has no `$code`/`$message` to supply and `buildErrorEnvelope()` hardcodes an error state.
- **Follows** the existing framework test convention of a per-test ambient transaction (`tests/AppFrameworkTestClasses/ApplicationTestCase.php` L93–L101) — step 4 adds one deliberate exception to it, scoped to a single test and justified by the fact that the ambient transaction is what hid the defect.
- **Follows** the HCP Editor convention that every Composer generator has a unit test under `tests/MailEditorTests/Composer/<GeneratorName>/` — verified siblings `ModulesOverviewGeneratorTest`, `KeywordGlossaryGeneratorTest`, `ModuleJsonExportGeneratorTest`, `SystemOverviewGeneratorTest`. `APIMethodExport/` is the only generator with no test directory; step 6 closes that gap.
- **Follows** the nexus-plugins convention that required build inputs fail loudly (`tools/build.ts` L158–L162 for `hcp-knowledge.json`); step 8 aligns `api-methods.json` with that precedent.
- **Follows** the `ApiError` typed-error pattern in `src/server/api-client.ts` (L38–L84); `ApiTransportError` is its sibling for transport-level faults.
- **Departure:** `api-methods.json` moves from warn-and-continue to fail-the-build. Justified because `AGENTS.md` §4 already makes a configured HCP Editor a mandatory build precondition via `requireHcpEditorPath()` — so a *successful* generator run producing zero methods is a genuine fault, not a tolerable degraded mode. `module-data.json` keeps its current warn-only policy; changing it is out of scope.

## Structural Improvements

| Structure | Observation | Decision | Reason |
|-----------|-------------|----------|--------|
| `src/classes/DBHelper/DBHelper.php` | No ownership-tracking transaction scope helper exists; the conditional pattern is hand-rolled at 25+ sites, and `startConditional()`/`commitConditional()` commit transactions the caller may not own | Promoted to step 1 | Directly required: the fix needs exactly this semantic, and no existing helper provides it safely. Named consumer is step 2. |
| `src/classes/Application/API/BaseMethods/BaseAPIMethod.php` | `updateLastUsed()` is a bare side effect mid-`_process()` with no transaction and no error isolation; a bookkeeping failure aborts the whole request | Promoted to steps 2–3 | Root cause of the outage. Both the transaction scope and the failure isolation belong here. |
| `src/classes/Application/Bootstrap/Screen/APIBootstrap.php` | No exception boundary; uncaught throwables render an HTML error page with HTTP 200, unlike every sibling dispatcher | Promoted to step 4 | Within blast radius, and the specific reason this defect was misdiagnosed as an MCP client fault. |
| `tests/AppFrameworkTestClasses/API/APIClientTestCase.php` + `KeyAuthorizationTest.php` | The ambient `setUp()` transaction makes the production condition unreachable, so a directly relevant existing test passed while production failed | Promoted to step 5 | A blind spot that already allowed one shipped regression will allow the next one. |
| `assets/classes/.../APIMethodExportGenerator.php` — index parsing | Hand-parses a versioned format owned by `APIMethodIndex`, duplicating both the shape and the path; drifted silently at the v1→v2 migration | Promoted to step 6 | Delegating removes the duplication that caused the defect and inoculates against schema v3. |
| `assets/classes/.../APIMethodExportGenerator.php` — success criteria | Per-method `catch(Throwable)` has no floor, so "all 58 methods failed" reports as success with exit code 0 | Promoted to step 7 | The reason three downstream gates passed an empty artefact. |
| `assets/classes/.../APIMethodExport/` — test coverage | The only Composer generator in the project with no unit-test directory | Promoted to step 8 | Convention gap on the exact file being changed; the schema-drift case is trivially testable with a fixture. |
| `tools/build.ts` + `tools/glossary-plugin.ts` | Both judge the artefact by existence / child exit code, never by content | Promoted to steps 9–10 | Two of the three silent gates the empty artefact crossed. |
| `src/server/api-client.ts` | Discards non-JSON bodies and reports `failed: 200 OK`; conflates server misconfiguration with transient network failure | Promoted to steps 11–12 | Directly caused the misdiagnosis and the observed retry loop. |
| `src/server/tools/api-methods.ts` | Cannot distinguish "file missing" from "file present but empty"; reports a build fault to the model as a normal empty result | Promoted to step 13 | One-line message improvement in a file already in scope; prevents the same misread recurring. |
| 22 HCP Editor API write methods with duplicated conditional-transaction blocks (`assets/classes/Maileditor/{Comtypes,Mails}/API/Methods/`) | All 22 hand-roll the same `isTransactionStarted()` / `startTransaction()` / commit-or-rollback block that `runInTransaction()` now encapsulates | Rejected | Outside the blast radius — all 22 are correct as written and none is modified by this plan. Migrating them is a 22-file change touching every dry-run path, warranting its own plan with its own QA cycle. Recorded in Deferred Items. |
| `src/classes/Application/Media/Document.php` (L223), `BaseRevisionable.php` (L963), `Upload.php` (L143), `User/Storage/DB.php` (L117) | Framework-internal sites with the same hand-rolled conditional pattern | Rejected | Not touched by this plan; migrating them is unrelated risk in unrelated subsystems. Recorded in Deferred Items. |
| `tools/build.ts` — `module-data.json` guard | Same existence-only weakness as the `api-methods.json` guard | Rejected | Adjacent but not implicated in this failure, and its correct content floor is not established. Tightening it without knowing the valid-empty case risks breaking builds. Recorded in Deferred Items. |

## Detailed Steps

### Phase 1 — Framework: fix the blocker (application-framework)

1. **Add `DBHelper::runInTransaction()`** to `src/classes/DBHelper/DBHelper.php`, near the existing transaction methods (after `commitConditional()`, ~L856). Signature: `public static function runInTransaction(callable $operation, string $operationLabel) : mixed`. Behaviour: record whether `isTransactionStarted()` was already true; if not, call `startTransaction()`; invoke `$operation`; if this call started the transaction, `commitTransaction()` and return the operation's value; on `Throwable`, roll back **only if this call started the transaction**, then re-throw. Never commit or roll back a transaction it did not start. Document the ownership contract and note explicitly that this differs from `startConditional()`/`commitConditional()`.

2. **Wrap the usage-tracking write** in `src/classes/Application/API/BaseMethods/BaseAPIMethod.php` (L204–L207). Replace the bare call with a `runInTransaction()` invocation so the write executes inside a transaction that is committed immediately and leaves `isTransactionStarted()` false afterwards. Preserve the existing `?->` null-safety on `getKey()`.

3. **Isolate usage-tracking failures** in the same block. Catch `Throwable` around the `runInTransaction()` call, log via the existing `$this->log()` (the class uses `Application_Traits_Loggable`, L37) naming the method and the failure, and continue processing. Add a short comment recording that usage tracking is deliberately non-fatal. Do not widen the catch to cover `authorize()` or any later stage.

4. **Add a static, instance-independent envelope builder, then the JSON error boundary.** In `src/classes/Application/API/Traits/JSONResponseTrait.php`, add `use Application\API\APIMethodInterface;` to the trait's `use` block (the file currently imports `JSONMethodExample`, `ErrorResponse`, `ParamValidationResults`, `ArrayDataCollection`, and `JSONConverter`, but not `APIMethodInterface`), then add `public static function buildErrorEnvelope(?APIMethodInterface $method, int $code, string $message, array $data = array()) : array`, returning the same key set `_sendErrorResponse()`'s current output has today — `RESPONSE_KEY_STATE => RESPONSE_STATE_ERROR`, `RESPONSE_KEY_CODE`, `RESPONSE_KEY_MESSAGE`, `RESPONSE_KEY_DATA`, plus `RESPONSE_KEY_API => $method?->getInfo()->toArray()` (`null` when no instance is available) — mirroring the existing static, instance-independent precedent `AjaxMethod::formatJSONError()` (`src/classes/Application/Ajax/AjaxMethod.php` L244–L274). Update **only** `_sendErrorResponse(ErrorResponse $response)` to build its envelope via `self::buildErrorEnvelope($this, $response->getErrorCode(), $response->getErrorMessage(), $response->getErrorData())` in place of its current call to `_sendJSONData()`, then itself emit that envelope via `header('Content-Type: application/json')` and `echo JSONConverter::var2json($envelope)` — mirroring the emission sequence below for `APIBootstrap`'s catch block — keeping that path's output shape unchanged. Leave `_sendJSONData()` and `_sendSuccessResponse()` completely untouched: `_sendJSONData(string $state, array $data)` is the single method both `_sendSuccessResponse()` and `_sendErrorResponse()` call today, `_sendSuccessResponse()` has no `$code`/`$message` to supply, and `buildErrorEnvelope()` hardcodes `RESPONSE_KEY_STATE => RESPONSE_STATE_ERROR` — rerouting the shared method would mark every successful API response as an error. Then, in `src/classes/Application/Bootstrap/Screen/APIBootstrap.php` (L30–L38), wrap the `$api->process()` call in try/catch for `Throwable`. In the catch: call `DBHelper::rollbackConditional()` to discard any transaction left open, log the exception, and build the envelope via `JSONResponseTrait::buildErrorEnvelope(null, 500, $exception->getMessage())` — passing `null` because no `APIMethodInterface` instance is guaranteed to exist at this dispatcher level (verified: `APIManager::process()`'s "no method specified" path throws before one is created) — then emit it via `header('Content-Type: application/json')`, `http_response_code(500)`, and `echo JSONConverter::var2json($envelope)`. Note that `BaseAPIMethod::process()` is `: never` and ends in `Application::exit()`, so the catch is reached only on genuine failure paths.

5. **Add the no-ambient-transaction regression test.** In `tests/AppFrameworkTests/API/Keys/KeyAuthorizationTest.php`, add `test_updateLastUsedWithoutAmbientTransaction()`. Create the API key fixture inside the ambient transaction, then commit or otherwise leave that transaction so `DBHelper::isTransactionStarted()` is false, assert that precondition explicitly, invoke `processReturn()` on a granted method, and assert both a successful response and a usage-count increment of exactly 1. Clean up the committed fixture in the test (the `tearDown()` rollback will no longer cover it). Add a class-level docblock note explaining that this test deliberately runs outside the ambient transaction because that ambient transaction is what masked the original defect.

### Phase 2 — HCP Editor: repair the generator (hcp-editor)

6. **Delegate index reading to the framework.** In `assets/classes/Maileditor/Composer/APIMethodExport/APIMethodExportGenerator.php`, replace the manual file read and `foreach($indexData as $methodName => $className)` loop (L74–L101) with `APIManager::getInstance()->getMethodIndex()`, iterating `getMethodNames()` and resolving each class via `getMethodClass($methodName)`. Delete the now-dead `$indexPath` concatenation, the `file_get_contents` / `json_decode` block, and their three fatal-return branches, since the index reader owns path resolution, schema-version enforcement, and rebuild-on-mismatch. Keep the per-method `try/catch(Throwable)` resilience, the `ReservedParamInterface` exclusion, and the existing output shape (`{ generatedAt, methods[] }`) unchanged. Update the class docblock, which currently describes reading `storage/api/method-index.json` directly.

7. **Add the zero-method floor.** In the same `generate()` method, after the loop, return `false` with an explanatory `progress()` message when `$methods` is empty while the index reported at least one method name. Distinguish that from a genuinely empty index. `tools/generate-api-methods-json.php` (L47–L52) already exits 1 on `false`, so no CLI change is needed.

8. **Add the generator test.** Create `tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php`, following the structure of `tests/MailEditorTests/Composer/ModuleJsonExport/ModuleJsonExportGeneratorTest.php`. Cover: (a) a normal run exports a non-zero method count with populated `parameters[]`; (b) reserved parameters are excluded; (c) the zero-method floor returns `false`. Run via `composer test-file-unit`.

### Phase 3 — nexus-plugins: diagnostics and artefact integrity (nexus-plugins)

9. **Gate the generator output at source.** In `tools/glossary-plugin.ts`, after the `generate-api-methods-json` invocation (L157–L178), read and parse the produced file and fail loudly when `methods` is absent, not an array, or empty. The message must name the composer script and the HCP Editor path so the cause is unambiguous. Keep the existing non-zero-exit-code branch, which this complements. Add a test case to `tests/glossary-plugin.test.ts` asserting that the post-generation content gate fails with a diagnostic naming the composer script when the produced file has an empty `methods` array.

10. **Gate the artefact before shipping.** In `tools/build.ts` (L182–L191), extend the `api-methods.json` handling from `existsSync` to a content check: parse the file and `console.error` + `process.exit(1)` when `methods` is not a non-empty array, matching the fatal treatment `hcp-knowledge.json` already receives (L158–L162). Perform the check once before the copy loop, so no platform tree receives a known-bad artefact. Add a test case to `tests/build-output.test.ts` asserting the build gate rejects an empty `api-methods.json`.

11. **Add `ApiTransportError`** to `src/server/api-client.ts`, alongside the existing `ApiError` class (L38–L84). Fields: `httpStatus`, `contentType`, and a `bodyExcerpt`. The constructor builds a message stating that the server returned a non-API response, naming the status and content type, and appending the excerpt. Excerpt construction must strip `<script>`/`<style>` blocks and all HTML tags, collapse whitespace, and truncate to a small fixed budget (~600 characters) to bound context cost and limit leakage of server internals.

12. **Surface non-JSON bodies.** In `callApi()` (`src/server/api-client.ts` L180–L191), read the response via `response.text()` first, then `JSON.parse` the string. On parse failure, throw `ApiTransportError` with the status, content type, and excerpt instead of the current status-only `Error`. Keep all existing envelope handling — success, non-success, and the 401/403 remediation hints (L192–L211) — unchanged. Update the `@throws` documentation (L96–L127), which currently misclassifies a non-JSON body as a retryable network failure; that guidance is what drove the observed retry loop.

13. **Distinguish empty from missing data** in `src/server/tools/api-methods.ts`. In `loadApiMethods()` (L56–L76), treat a present-but-empty `methods` array as a distinct condition from a missing file, and have the tool handler (L110–L118) report it as a build/configuration fault naming `api-methods.json`, rather than returning an empty list or the bare `Valid method names are: .` message (L140–L145).

14. **Add tests.** In `tests/api-client-qa.test.ts`, extend the `non-JSON HTTP response handling` block (L466–L479) with: a 200-status HTML body producing `ApiTransportError` (the exact observed case, currently untested since the block only exercises a 503); assertion that the excerpt contains body text and excludes HTML tags; and assertion that the excerpt is truncated at the budget. In `tests/api-methods-tool.test.ts`, add coverage for the empty-`methods` fault message. In `tests/build-integration.test.ts`, extend the two existence assertions (L156–L167) to assert a non-empty `methods` array in both platform trees.

### Phase 4 — Verification

15. **Framework:** `composer test-file -- tests/AppFrameworkTests/API/Keys/KeyAuthorizationTest.php`, then the wider API suite via `composer test-filter -- API`, then `composer analyze`. Confirm step 5's new test fails when steps 1–3 are reverted.

16. **HCP Editor:** `composer dump-autoload`, then `composer test-file-unit -- tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php`, then `composer generate-api-methods-json` and confirm a non-zero method count and exit code 0. Run `composer analyze`.

17. **nexus-plugins:** `npm run build` (must now produce a populated `api-methods.json`), then `npm test`, then `npx tsc --noEmit -p tsconfig.server.json` for the server sources.

18. **End-to-end:** re-run the original failing request — `CreateComtype` with `dryRun=true` for tenant IONOS, com-group 3, alias `devtest_agent_comtype`, variable source SOCCER — and confirm a JSON success envelope. Then verify no comtype was persisted, confirming the dry-run rollback still works with the transaction fix in place. Finally confirm `hcp_describe_api_method` returns a populated method list.

## Dependencies

- Steps 2–3 depend on step 1 (`runInTransaction()` must exist).
- Step 5 depends on steps 1–3 (the test asserts the fixed behaviour).
- Step 7 depends on step 6 (the floor is added to the rewritten loop).
- Step 8 depends on steps 6–7.
- Step 10 depends on step 9 only by convention (independent code paths; either can land first).
- Step 12 depends on step 11 (`ApiTransportError` must exist).
- Step 14 depends on steps 11–13.
- Step 17 depends on step 16: `npm run build` invokes the HCP Editor generator, so a populated artefact requires the generator fix to be in place in the local checkout.
- Step 18 depends on Phases 1–3 being complete.
- **Cross-repo release coupling:** HCP Editor's active `composer.json` pins framework `7.2.5`, which predates the regression. The framework fix must ship in a `7.5.x` tag before any consumer upgrades past `7.5.0`. The local instance consumes the framework via a DEV symlink, so Phase 1 takes effect locally without a release.

## Required Components

**Modified — application-framework:**
- `src/classes/DBHelper/DBHelper.php` — add `runInTransaction()`
- `src/classes/Application/API/BaseMethods/BaseAPIMethod.php` — wrap + isolate the usage-tracking write
- `src/classes/Application/API/Traits/JSONResponseTrait.php` — add static `buildErrorEnvelope()` and a new `use Application\API\APIMethodInterface;` import; route only `_sendErrorResponse()` through it (calling it with `$this`). `_sendSuccessResponse()` and `_sendJSONData()` are unmodified.
- `src/classes/Application/Bootstrap/Screen/APIBootstrap.php` — JSON error boundary
- `tests/AppFrameworkTests/API/Keys/KeyAuthorizationTest.php` — regression test

**Modified — hcp-editor:**
- `assets/classes/Maileditor/Composer/APIMethodExport/APIMethodExportGenerator.php` — delegate to `APIMethodIndex`, add zero-method floor

**New — hcp-editor:**
- `tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php`

**Modified — nexus-plugins:**
- `src/server/api-client.ts` — `ApiTransportError` + text-first parsing + corrected `@throws` docs
- `src/server/tools/api-methods.ts` — distinguish empty from missing
- `tools/glossary-plugin.ts` — post-generation content gate
- `tools/build.ts` — pre-ship content gate
- `tests/api-client-qa.test.ts`, `tests/api-methods-tool.test.ts`, `tests/build-integration.test.ts`, `tests/glossary-plugin.test.ts`, `tests/build-output.test.ts`

**Existing components relied upon (not modified):**
- `src/classes/Application/API/Collection/APIMethodIndex.php` — `getMethodNames()`, `getMethodClass()`, `getDataFile()`
- `src/classes/Application/API/Traits/JSONResponseInterface.php` — envelope key/state constants (`RESPONSE_KEY_*`, `RESPONSE_STATE_*`) reused by `buildErrorEnvelope()`
- `src/classes/Application/API/ErrorResponse.php` — unchanged per-method error path; continues to be consumed by `_sendErrorResponse()`, which now builds its envelope via `buildErrorEnvelope()` directly instead of calling `_sendJSONData()`

## Assumptions

- `APIManager::getInstance()` is available in the `ComposerScriptBootstrap` context used by `tools/generate-api-methods-json.php`; the current generator already calls it (L98) and instantiates method classes with it, so the API manager is initialized under that bootstrap.
- Committing the `api_key` bookkeeping write immediately (rather than as part of a wider request transaction) is acceptable; usage tracking is monotonic and independent of the request's own success.
- No consumer depends on the API dispatcher emitting an HTML error page — the JSON envelope is strictly more useful to every known caller (MCP server, HCP Editor internal calls).
- A method-index entry whose class fails to instantiate remains a warn-and-continue case, not a build failure.

## Constraints

- **No ambient transaction may remain open across `collectResponseData()`.** All 22 HCP Editor write methods depend on `isTransactionStarted()` being false there to honour dry-run; violating this silently converts dry-runs into live writes.
- `DBHelper::startTransaction()` throws when a transaction is already active — all new transaction code must guard with `isTransactionStarted()`.
- Use `array()` syntax, never `[]`, in both PHP repositories (hard project rule).
- Add `use Override;` to any namespaced PHP file using `#[Override]` (insight `c1aca868`; PHPStan enforces this).
- Run `composer dump-autoload` after adding the new HCP Editor test class (classmap autoloading).
- Never run the full HCP Editor test suite (~385 files, ~20 min); use `composer test-file-unit` / `composer test-suite-unit`.
- Run PHPStan only via `composer analyze` — never `vendor/bin/phpstan` directly (memory limit is set in the script).
- Never edit files under `plugins/` or `.claude-plugin/` in nexus-plugins — they are generated output.
- `npm run build` must precede `npm test` in nexus-plugins.
- `src/server/` is excluded from the root `tsconfig.json`; type-check it with `tsconfig.server.json`.
- HCP Editor `composer.json.DEV` is currently active — do not commit `composer.json` or `composer.lock` from this repo (the `pre-commit` hook blocks it).
- Keep `composer.json` and `composer/composer-prod.json` in sync if any script changes (none is planned).

## Out of Scope

- Migrating the 22 HCP Editor write methods (or the 4 framework sites) to `runInTransaction()`.
- Tightening the `module-data.json` build guard.
- The IDOR / tenant-scoping concern recorded in insight `30d67edf`.
- Any change to authorization logic, `APIKeyRights`, or right-grant semantics.
- Redesigning the API response envelope or error-code taxonomy.
- Releasing or tagging any of the three repositories.
- Reducing information disclosure in the framework's HTML error page itself (the JSON boundary makes it unreachable for API requests; the page's own verbosity is a separate concern).

## Acceptance Criteria

- AC-01: `DBHelper::runInTransaction()` starts a transaction only when none is active, commits only a transaction it started, rolls back only its own transaction on failure, re-throws the original throwable, and returns the callable's value.
- AC-02: An API-key-authenticated write method invoked with no ambient transaction completes successfully and increments the key's usage count by exactly 1.
- AC-03: After `updateLastUsed()` runs, `DBHelper::isTransactionStarted()` is false, so dry-run methods still own and roll back their own transaction.
- AC-04: A failure inside the usage-tracking block is logged and does not abort an otherwise valid authorized request.
- AC-05: An uncaught throwable during API processing, and any per-method `_sendErrorResponse()` call, yields a JSON error envelope built via `JSONResponseTrait::buildErrorEnvelope()` — with `api: null` when no `APIMethodInterface` instance exists — with `state: error` (HTTP 500 for the dispatcher-level case), not an HTML page, and leaves no transaction open. `_sendSuccessResponse()`'s output and the shared `_sendJSONData()` are unaffected by this change.
- AC-06: `CreateComtype` with `dryRun=true` returns a JSON success envelope and persists no comtype.
- AC-07: `APIMethodExportGenerator` reads the method index via `APIMethodIndex` and exports all 58 methods with populated `parameters[]`, excluding reserved parameters.
- AC-08: The generator returns `false` and the CLI exits non-zero when zero methods are exported from a non-empty index.
- AC-09: `tools/glossary-plugin.ts` fails with a diagnostic naming the composer script when the generated `api-methods.json` has an empty or missing `methods` array.
- AC-10: `npm run build` exits non-zero when `tools/api-methods.json` has an empty or missing `methods` array, and no platform tree receives the bad artefact.
- AC-11: A non-JSON API response throws `ApiTransportError` carrying the HTTP status, content type, and a tag-stripped body excerpt truncated to the documented budget — and never reports a success status as the failure reason.
- AC-12: `hcp_describe_api_method` reports a build/configuration fault naming `api-methods.json` when `methods` is present but empty, distinctly from the missing-file message.
- AC-13: `hcp_describe_api_method` returns a populated method list against a correctly built plugin tree.

## Testing Strategy

Three layers. **Unit** — the transaction helper's ownership semantics, the error-envelope builder's degradation to `api: null` with no method instance, the generator's index delegation and zero-method floor, and the MCP client's non-JSON handling are all exercised in isolation with fixtures. **Integration** — the framework regression test drives a real API method through `processReturn()` with no ambient transaction, which is the exact production condition; the nexus-plugins build test asserts artefact content in both shipped trees. **End-to-end** — the original failing `CreateComtype` dry-run request is replayed against the local instance, asserting both a JSON success envelope and that nothing was persisted, which is the only check that simultaneously proves the blocker is fixed and the dry-run contract is intact.

Each fix is verified to fail before and pass after: step 15 explicitly requires confirming the new framework test fails with steps 1–3 reverted, since a test that cannot fail is what allowed this regression to ship.

## Test Plan

- `tests/AppFrameworkTests/DBHelper/TransactionScopeTest.php` (new) — `runInTransaction()` starts a transaction when none is active and commits it — AC-01
- `tests/AppFrameworkTests/DBHelper/TransactionScopeTest.php` — does not commit or roll back a pre-existing caller-owned transaction — AC-01
- `tests/AppFrameworkTests/DBHelper/TransactionScopeTest.php` — rolls back its own transaction and re-throws on callable failure — AC-01
- `tests/AppFrameworkTests/DBHelper/TransactionScopeTest.php` — returns the callable's return value — AC-01
- `KeyAuthorizationTest::test_updateLastUsedWithoutAmbientTransaction()` (new) — an API-key method with no ambient transaction succeeds and increments usage count by 1 — AC-02
- `KeyAuthorizationTest::test_transactionClosedAfterUsageTracking()` (new) — `isTransactionStarted()` is false after the usage-tracking block — AC-03
- `KeyAuthorizationTest::test_usageTrackingFailureDoesNotAbortRequest()` (new) — a forced bookkeeping failure still yields a successful response — AC-04
- `tests/AppFrameworkTests/API/Traits/JSONResponseTraitTest.php` (new) — `buildErrorEnvelope(null, ...)` returns `api: null`; `buildErrorEnvelope($method, ...)` returns the same shape `_sendJSONData()` produced before this change — AC-05
- `tests/AppFrameworkTests/API/Traits/JSONResponseTraitTest.php` — `_sendSuccessResponse()`'s output shape and `state: success` are unchanged after the step 4 rework, confirming the success path never routes through `buildErrorEnvelope()` — AC-05
- `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` (new) — an uncaught throwable produces a `state: error` JSON envelope with HTTP 500, `api: null`, and no open transaction, including the no-method-specified case where no `APIMethodInterface` instance is ever created — AC-05
- `tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php` (new) — exports a non-zero method count with populated `parameters[]` — AC-07
- `tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php` — reserved parameters are excluded from the export — AC-07
- `tests/MailEditorTests/Composer/APIMethodExport/APIMethodExportGeneratorTest.php` — returns `false` when zero methods are exported from a non-empty index — AC-08
- `tests/glossary-plugin.test.ts` — the post-generation gate fails with a message naming the composer script on an empty `methods` array — AC-09
- `tests/build-output.test.ts` — the build gate rejects an empty `api-methods.json` — AC-10
- `tests/build-integration.test.ts` (extend L156–L167) — `server/api-methods.json` has a non-empty `methods` array in both Claude and VS Code trees — AC-10, AC-13
- `tests/api-client-qa.test.ts` (extend the `non-JSON HTTP response handling` block) — a 200-status HTML body throws `ApiTransportError`, never reporting `200 OK` as the failure reason — AC-11
- `tests/api-client-qa.test.ts` — the excerpt contains body text, contains no HTML tags, and is truncated to the budget — AC-11
- `tests/api-methods-tool.test.ts` — an empty `methods` array yields a build-fault message naming `api-methods.json`, distinct from the missing-file message — AC-12
- Manual end-to-end (step 18) — `CreateComtype` `dryRun=true` returns a JSON success envelope and persists no comtype — AC-06

## Documentation Updates

Per each repository's `AGENTS.md` maintenance rules:

- `application-framework/docs/agents/project-manifest/constraints.md` — record the invariant that no ambient transaction may span `collectResponseData()` (dry-run contract), and that `runInTransaction()` is the preferred scope helper over `startConditional()`/`commitConditional()` when the caller must not commit a foreign transaction
- `application-framework/docs/agents/project-manifest/testing.md` — document that `APIClientTestCase` opens an ambient transaction in `setUp()`, that this masks missing-transaction defects, and how to write a test that deliberately runs outside it
- `application-framework/changelog.md` — new entry: API write-path transaction fix, JSON error boundary for the API dispatcher, `DBHelper::runInTransaction()`
- `application-framework/src/classes/Application/API/README.md` — document the request lifecycle's transaction expectations, the new dispatcher error boundary, and the static `JSONResponseTrait::buildErrorEnvelope()` used to build the envelope consistently for both instance-bound and no-instance dispatcher-level errors
- `hcp-editor/dev-changelog.md` — new entry: API method export generator repaired for the v2 index schema; empty exports now fail
- `hcp-editor/docs/agents/project-manifest/testing.md` — add the new `APIMethodExport` generator test to the Composer generator test inventory
- `nexus-plugins/changelog.md` — new entry: non-JSON API responses now surface the server error; empty `api-methods.json` now fails the build
- `nexus-plugins/docs/agents/project-manifest/api-surface.md` — add `ApiTransportError` to the exported surface
- `nexus-plugins/docs/agents/project-manifest/constraints.md` — record that generated data artefacts are content-validated, not existence-validated
- `nexus-plugins/docs/agents/project-manifest/testing.md` — note the new build-content and transport-error test coverage
- `nexus-plugins/AGENTS.md` §4 — add a decision-matrix row: a generated data artefact that exists but is empty is a build failure, not a degraded mode
- Regenerate CTX docs where source structure changed: `composer generate-docs` (hcp-editor), `npm run generate-docs` (nexus-plugins), `composer build-docs` (application-framework)

## Deferred Items

| # | Deferred Item | Origin | Reason Deferred | Notes |
|---|---------------|--------|-----------------|-------|
| 1 | Migrate the 22 HCP Editor write API methods to `DBHelper::runInTransaction()` | Structural Improvements (this plan) | Outside blast radius; all 22 are correct as written and untouched here. A 22-file change across every dry-run path needs its own QA cycle. | Strong candidate once `runInTransaction()` has shipped and settled. Would remove ~22 duplicated blocks. |
| 2 | Migrate the framework's own conditional-transaction sites (`Media/Document.php` L223, `Revisionable/BaseRevisionable.php` L963, `Uploads/Upload.php` L143, `User/Storage/DB.php` L117) | Structural Improvements (this plan) | Unrelated subsystems, not touched by this plan. | Low risk individually; bundle with item 1. |
| 3 | Tighten the `module-data.json` build guard to content-level | Structural Improvements (this plan) | Not implicated in this failure, and its valid-empty case is not established. | Revisit alongside any future glossary pipeline work. |
| 4 | Tenant-scoping / IDOR review of the write API surface | Insight `30d67edf` | Pre-existing, unrelated to this failure, and security-review scale. | Recorded in the knowledge base; warrants its own security-focused plan. |
| 5 | Reduce information disclosure in the framework HTML error page | Research brief, nexus-plugins constraints | The JSON boundary (step 4) makes the page unreachable for API requests, removing the acute exposure. | The page still leaks DB name, absolute paths, and the full app log on non-API screens. |

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| **A transaction left open across `collectResponseData()` silently converts all 22 dry-run paths into live writes** | The highest-severity risk in this plan, and silent. `runInTransaction()` commits before returning; AC-03 asserts `isTransactionStarted()` is false afterwards; AC-06 asserts end-to-end that a dry-run persists nothing. Step 18 verifies against the real instance, not only fixtures. |
| **`runInTransaction()` commits a transaction owned by an outer caller, breaking test isolation** | This is exactly why `commitConditional()` was rejected. Ownership tracking is the helper's core contract, with a dedicated test (AC-01) asserting a pre-existing transaction is neither committed nor rolled back. |
| **The new framework test passes for the wrong reason (ambient transaction still active)** | The test asserts `isTransactionStarted() === false` as an explicit precondition before invoking the method, and step 15 requires confirming it fails when steps 1–3 are reverted. |
| **Committed test fixtures leak across tests** now that one test escapes the ambient rollback | The test cleans up its committed fixture explicitly; `ApplicationTestCase::tearDown()` additionally restores `$_REQUEST` and FK checks. Confined to a single test. |
| **The generator's index delegation misbehaves under `ComposerScriptBootstrap`** | The current generator already calls `APIManager::getInstance()` in the same context, so the manager is known-initialized. Step 16 runs the real composer script and asserts a non-zero method count. |
| **Making the nexus-plugins build fatal on empty artefacts blocks builds in environments without a configured HCP Editor** | `AGENTS.md` §4 already makes `hcpEditorPath` mandatory with a hard failure, so a configured HCP Editor is an existing precondition — this aligns `api-methods.json` with that reality rather than adding a new requirement. |
| **The body excerpt leaks sensitive server internals to the model** | The observed page exposed the DB name, absolute paths, and the full app log. The excerpt strips tags and truncates to ~600 characters, and AC-11 asserts the truncation. Full-body passthrough is explicitly rejected. |
| **Cross-repo release skew: a consumer upgrades to 7.5.x before the fix is tagged** | Production is verified unaffected (HCP Editor pins 7.2.5, which predates the regression). The Dependencies section records that the fix must land in a 7.5.x tag before any consumer moves past 7.5.0. |
| **Framework changes regress unrelated API behaviour** | The catch in step 3 is scoped to the usage-tracking block only and does not cover `authorize()` or later stages. Step 15 runs the wider API suite plus `composer analyze`. |
| **The dispatcher's catch block is reached before any `APIMethodInterface` instance exists, so the error envelope cannot be fully assembled** | `JSONResponseTrait::buildErrorEnvelope()` accepts `?APIMethodInterface` and degrades the `api` key to `null` in that case; AC-05 and its dedicated tests cover the no-method-specified path explicitly — the concrete case verified in `APIManager::process()`. |
| **`buildErrorEnvelope()` is wired into the shared `_sendJSONData()` instead of only `_sendErrorResponse()`, marking every successful API response as `state: error`** | Step 4 reroutes only `_sendErrorResponse()`; `_sendJSONData()` and `_sendSuccessResponse()` are explicitly left unmodified. The new `JSONResponseTraitTest` regression test asserts `_sendSuccessResponse()`'s `state: success` output is unchanged after the rework. |

## Recommended Workflow

- **Workflow:** ledger
- **Rationale:** Three repositories, 18 steps, a production-blocking defect on a code path every authenticated API request traverses, and a silent-failure risk to 22 dry-run paths that warrants formal QA and security review stages.

---

AGENT: Planner
STATUS: READY_FOR_PM
RECOMMENDED_WORKFLOW: ledger
RATIONALE: Cross-repository blocker spanning three release paths with a silent dry-run regression risk that needs formal QA, security, and review gates.
