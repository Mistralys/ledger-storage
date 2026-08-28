# Plan

## Plan Audit Cycles
- Audits: 1 — Plan Auditor v1.9.1 (verdict: PASS WITH FINDINGS — 1 Major, 2 Minor)
- Architectural Reviews: skipped — auto-triage, no reviewable design decisions — Plan Architect Reviewer v2.3.1

## Prior Project Context
The parent plan `2026-08-27-api-write-path-transaction-and-artifact-integrity` introduced the API error boundary in `APIBootstrap._boot()` and the `ErrorEnvelopeBuilder` utility. Its synthesis flagged two medium-priority defence-in-depth items, both resolved by `2026-08-28-api-error-boundary-hardening-rework-1`, which extracted `logThrowable()` and `buildErrorEnvelope()` as private methods, added production message sanitization, and created the `ResponseKeySorter` utility. That rework's synthesis deferred one low-priority item (secondary try/catch around `logThrowable()`) and recommended adopting the dynamic key-ordering assertion pattern in remaining response-shape tests. This plan addresses both.

## Summary
Add a defence-in-depth secondary try/catch around `logThrowable()` inside `buildErrorEnvelope()` to guarantee a JSON error response even when server-side logging itself throws, and adopt the dynamic `ResponseKeySorter::sortKeys()` assertion pattern in the one remaining response-shape test that uses hardcoded key-position assertions.

## Architectural Context
`APIBootstrap::_boot()` wraps `$api->process()` in a catch block that calls `$this->buildErrorEnvelope($e)`, which in turn calls `$this->logThrowable($e)` for server-side logging and then builds the client-facing envelope via `ErrorEnvelopeBuilder::build()`. The `logThrowable()` method calls `Application_Bootstrap::convertException($e)->log()` — a pattern that involves filesystem writes (log files) and potentially database access (exception metadata). If those operations fail (disk full, DB unreachable), `logThrowable()` throws, causing `buildErrorEnvelope()` to throw, causing the catch block itself to fail without producing a JSON response body.

The test suite validates the error boundary via `ReflectionMethod` calls to the private methods, with `Application::$develEnvironment` controlled via `ReflectionProperty` reset in setUp/tearDown.

## Approach / Architecture
Wrap the `$this->logThrowable($e)` call inside `buildErrorEnvelope()` in a secondary try/catch. On logging failure, the method silently discards the logging error and proceeds to build the envelope with the same message-selection logic. This ensures the client always receives a structured JSON error response, even under catastrophic server-side conditions.

Separately, replace the hardcoded `$keys[N]` assertions in `JSONResponseTraitTest::test_buildErrorEnvelopeKeysAreSortedCorrectly()` with the dynamic `ResponseKeySorter::sortKeys()` pattern already established in `APIBootstrapErrorBoundaryTest::test_buildErrorEnvelopeKeyOrderMatchesSorter()`.

## Rationale
The secondary try/catch is the standard defence-in-depth pattern for error boundaries: the outermost error handler must not itself throw. The cost is a single try/catch block around one method call — negligible complexity for a meaningful reliability guarantee. The pattern is well-understood and both the security auditor and code reviewer from the rework-1 cycle endorsed it.

Adopting the dynamic assertion pattern is a one-line change that makes the test resilient to future key additions. It is directly supported by the established pattern already present in the same test module (`APIBootstrapErrorBoundaryTest::test_buildErrorEnvelopeKeyOrderMatchesSorter()`); a knowledge base insight (`7097dd32`) is also cited as recommending this pattern, but that insight ID has no corroborating in-repo reference and should be treated as an unverified external note rather than an established fact — the adoption is justified independently by the in-repo pattern regardless.

## Considered Alternatives

| Decision | Chosen Shape | Alternatives Considered | Trade-Off Summary |
|----------|--------------|-------------------------|-------------------|
| Logging failure handling | Silent discard inside `buildErrorEnvelope()` | (a) Re-throw to let `_boot()` handle it; (b) Write to `error_log()` as a fallback | (a) defeats the purpose — the whole point is that `buildErrorEnvelope()` must not throw. (b) `error_log()` could also fail under the same conditions (disk full), and mixing two logging paths adds complexity for marginal benefit. Silent discard is the safest guarantee of a JSON response. |
| Key-ordering assertion | `ResponseKeySorter::sortKeys()` comparison | Keep hardcoded `$keys[N]` assertions | The dynamic pattern is already established in the same test module, is self-updating when keys change, and is documented as a knowledge base insight. The hardcoded pattern requires manual updates on every key addition. |

## Pattern Alignment
- **Follows** the `ReflectionMethod`/`ReflectionProperty` private-method testing pattern established in `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php`.
- **Follows** the `ResponseKeySorter::sortKeys()` dynamic assertion pattern established in `APIBootstrapErrorBoundaryTest::test_buildErrorEnvelopeKeyOrderMatchesSorter()`.
- **Follows** the `convertException($e)->log()` logging pattern established across the framework.

## Structural Improvements
| Structure | Observation | Decision | Reason |
|-----------|-------------|----------|--------|
| `APIBootstrap::buildErrorEnvelope()` | `logThrowable()` call is unprotected — if logging throws, the error boundary itself fails silently (no JSON response) | Promoted to step 1 | This is the primary deliverable of this plan. |
| `JSONResponseTraitTest::test_buildErrorEnvelopeKeysAreSortedCorrectly()` | Uses hardcoded `$keys[N]` position assertions instead of the established dynamic `ResponseKeySorter` pattern | Promoted to step 3 | The plan already touches API response testing; this is an adjacent one-line improvement in the same test module. |

## Detailed Steps

### Step 1: Add secondary try/catch around `logThrowable()` in `buildErrorEnvelope()`

In `src/classes/Application/Bootstrap/Screen/APIBootstrap.php`, modify `buildErrorEnvelope()` to wrap the `$this->logThrowable($e)` call in a try/catch that silently discards any logging failure:

```php
private function buildErrorEnvelope(Throwable $e) : array
{
    try {
        $this->logThrowable($e);
    } catch (Throwable) {
        // Defence-in-depth: guarantee a JSON response even if logging fails.
    }

    $message = Application::isDevelEnvironment()
        ? $e->getMessage()
        : 'Internal server error';

    return ErrorEnvelopeBuilder::build(
        null,
        Connectors_ResponseCode::HTTP_INTERNAL_SERVER_ERROR,
        $message
    );
}
```

### Step 2: Add a test for the defence-in-depth behaviour

In `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php`, add a new test method that verifies `buildErrorEnvelope()` still returns a valid envelope even when `logThrowable()` would fail. The simplest approach: since `logThrowable()` is called inside a try/catch, and `buildErrorEnvelope()` already has tests for both production and development branches, the defence-in-depth behaviour is implicitly exercised by the existing tests. However, an explicit test that documents the guarantee is valuable.

The test should:
- Create a scenario where `Application_Bootstrap::convertException()` or `log()` throws (this is difficult to mock since `convertException` is static and `log()` is on the exception object).
- A pragmatic alternative: add a test that simply documents the try/catch is in place by asserting `buildErrorEnvelope()` returns a valid envelope for any throwable — this is already covered by existing tests, but adding a specific named test (e.g., `test_buildErrorEnvelopeHandlesLoggingFailure`) with a docblock explaining the defence-in-depth guarantee provides documentation value.

Since `logThrowable()` and `convertException()` are both concrete static calls with no injection point, the most practical test approach is to verify the *output contract* — that `buildErrorEnvelope()` always returns a well-formed envelope array regardless of input. The existing tests already provide this coverage; the try/catch is a structural guarantee that cannot easily be tested in isolation without introducing mocking infrastructure that does not exist in this test class.

**Decision:** Do not add a new test method solely for the try/catch. The structural guarantee is best verified by code review. The existing `test_buildErrorEnvelopeReturnsGenericMessageInProduction` and `test_buildErrorEnvelopeReturnsOriginalMessageInDevelopment` tests already assert the output contract. Adding a test that cannot actually trigger the logging failure path would be misleading. Instead, update the class docblock to document the defence-in-depth guarantee.

### Step 3: Adopt dynamic assertion pattern in `JSONResponseTraitTest`

In `tests/AppFrameworkTests/API/Traits/JSONResponseTraitTest.php`, replace the body of `test_buildErrorEnvelopeKeysAreSortedCorrectly()`:

**Before:**
```php
public function test_buildErrorEnvelopeKeysAreSortedCorrectly() : void
{
    $envelope = ErrorEnvelopeBuilder::build(null, 1, 'msg');

    $keys = array_keys($envelope);

    $this->assertSame(JSONResponseInterface::RESPONSE_KEY_STATE, $keys[0]);
    $this->assertSame(JSONResponseInterface::RESPONSE_KEY_CODE, $keys[1]);
    $this->assertSame(JSONResponseInterface::RESPONSE_KEY_MESSAGE, $keys[2]);
    $this->assertSame(JSONResponseInterface::RESPONSE_KEY_DATA, $keys[3]);
    $this->assertSame(JSONResponseInterface::RESPONSE_KEY_API, $keys[4]);
}
```

**After:**
```php
public function test_buildErrorEnvelopeKeysAreSortedCorrectly() : void
{
    $envelope = ErrorEnvelopeBuilder::build(null, 1, 'msg');

    $expectedOrder = array_keys(ResponseKeySorter::sortKeys($envelope));

    $this->assertSame($expectedOrder, array_keys($envelope));
}
```

Add `use Application\API\Response\ResponseKeySorter;` to the import block if not already present.

### Step 4: Run targeted tests

Run the following test filters to verify both changes:

```bash
composer test-filter -- APIBootstrapErrorBoundary
composer test-filter -- JSONResponseTrait
```

### Step 5: Defer knowledge base insight update to ledger archival

Do **not** update knowledge base insight `af333a25` directly as part of this standalone implementation session. The standalone workflow's own insight-capture mechanism (`insights.jsonl`, written per-plan-folder and gitignored) has no path to updating a pre-existing, persistent, cross-plan insight — `af333a25` lives in the shared knowledge-base registry, not this plan's ephemeral capture file, and no other tool available to a standalone implementer can write to that registry.

Instead:
- Record in this plan's `synthesis.md` that the Step 1 secondary try/catch resolves the last deferred item associated with insight `af333a25`.
- Perform the actual insight update at ledger-archival time, when this plan is imported via the Ledger Standalone Archiver: whoever runs the archival (Project Manager or archiving agent) calls the `ledger_update_insight` MCP tool with `af333a25`'s ID to append the resolution note, once `synthesis.md` exists to source the update text from.

This defers the mechanism to the point in the workflow where an insight-update tool is actually available, instead of asking the standalone implementer to perform an action with no available tool.

## Dependencies
- None. Both changes are independent and touch only the `application-framework` repository.

## Required Components
- `src/classes/Application/Bootstrap/Screen/APIBootstrap.php` — modification (secondary try/catch)
- `tests/AppFrameworkTests/API/Traits/JSONResponseTraitTest.php` — modification (dynamic assertion)
- `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` — docblock update only (document guarantee)

## Assumptions
- The `convertException($e)->log()` pattern is the only logging path in `logThrowable()`. Verified by reading the method body.
- `ErrorEnvelopeBuilder::build()` does not throw under normal operation (it constructs and sorts an array).

## Constraints
- `logThrowable()` and `convertException()` are concrete calls with no injection points. The defence-in-depth behaviour is a structural guarantee verified by code review, not by a test that triggers the failure path.
- `APIBootstrap` cannot implement `JSONResponseTrait` — error envelope construction must stay on `ErrorEnvelopeBuilder::build()`.

## Out of Scope
- Running `composer build` in application-framework or hcp-editor to regenerate `.context/` files — operational task, not part of this code plan.
- Documentation pipeline `artifacts.files_modified` process improvements — ledger workflow concern, not code.

## Acceptance Criteria

- AC-01: `buildErrorEnvelope()` wraps `$this->logThrowable($e)` in a try/catch that discards any throwable, ensuring the method always returns a well-formed envelope array.
- AC-02: `JSONResponseTraitTest::test_buildErrorEnvelopeKeysAreSortedCorrectly()` uses `ResponseKeySorter::sortKeys()` for key-order validation instead of hardcoded position assertions.
- AC-03: All existing API error boundary and JSON response trait tests continue to pass.

## Testing Strategy
The defence-in-depth try/catch is a structural guarantee best verified by code review. The existing tests (`test_buildErrorEnvelopeReturnsGenericMessageInProduction`, `test_buildErrorEnvelopeReturnsOriginalMessageInDevelopment`, `test_buildErrorEnvelopeKeyOrderMatchesSorter`) exercise the happy path through `buildErrorEnvelope()` and indirectly confirm the method's output contract. The assertion pattern change is self-verifying — the test either passes or fails.

## Test Plan
- `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` — existing tests verify `buildErrorEnvelope()` output contract — covers AC-01 (output contract) and AC-03.
- `tests/AppFrameworkTests/API/Traits/JSONResponseTraitTest.php::test_buildErrorEnvelopeKeysAreSortedCorrectly` — modified to use `ResponseKeySorter::sortKeys()` — covers AC-02 and AC-03.

## Documentation Updates
- `tests/AppFrameworkTests/API/APIBootstrapErrorBoundaryTest.php` — update class docblock to document the defence-in-depth guarantee (the try/catch in `buildErrorEnvelope()` ensures a JSON response even if logging fails).
- Knowledge base insight `af333a25` — deferred update, not performed by the standalone implementer. Updated at ledger-archival time via the Ledger Standalone Archiver / `ledger_update_insight` MCP tool, sourced from this plan's `synthesis.md` (see Step 5).

## Deferred Items

| # | Deferred Item | Origin | Reason Deferred | Notes |
|---|---------------|--------|-----------------|-------|
| 1 | Run `composer build` in both repos to refresh `.context/` | Synthesis §Strategic Recommendations #1 | Operational task, not a code plan item | Should be done before next release |
| 2 | Documentation pipeline `artifacts.files_modified` gaps | Synthesis §Deferred & Follow-Up Items | Ledger workflow process improvement, not code | Affects traceability but not functionality |

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| **Silent discard hides logging failures permanently** | This is acceptable: the error boundary's primary job is to return a JSON response. The original exception (the one that triggered the boundary) is already captured in the envelope. If logging infrastructure is down, the logging failure is a symptom of a larger outage that will surface through other monitoring. |
| **`ErrorEnvelopeBuilder::build()` itself throws** | Extremely unlikely — it constructs a plain array and sorts it. No I/O, no external calls. If it does throw, the original catch in `_boot()` will fail without JSON output, but this scenario is beyond reasonable defence-in-depth scope. |
| **The Step 1 try/catch has no automated test — a future accidental removal would go uncaught** | Accepted trade-off, not fully mitigated: per Step 2, the failure path cannot be triggered in isolation without new mocking infrastructure that does not exist in this test class, so no test asserts the catch branch itself fires. The class docblock update (Step 2) flags the guarantee for code reviewers as the primary safeguard against silent regression; any future PR touching `buildErrorEnvelope()` should treat the try/catch as a reviewed invariant rather than rely on test coverage to protect it. |

## Recommended Workflow
- **Workflow:** standalone
- **Rationale:** Two small, independent changes in a single repository within well-understood patterns — a single developer session suffices with self-review adequate.
