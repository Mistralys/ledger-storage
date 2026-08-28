# Synthesis Report — API Write-Path Transaction & Artefact Integrity

**Date:** 2026-08-27
**Plan:** `2026-08-27-api-write-path-transaction-and-artifact-integrity`
**Status:** COMPLETE

---

## Executive Summary

Fixed a production-blocking transaction defect in the Application Framework's API write path that caused every API-key-authenticated write method to fail, added a JSON error boundary to the API dispatcher to prevent uncontrolled HTML error output, surfaced non-JSON responses as typed errors in the MCP client, repaired the HCP Editor API method export generator that silently yielded zero methods against the v2 index format, and added content-level validation to the nexus-plugins build pipeline to prevent empty generated artefacts from shipping silently.

The plan delivered 7 work packages across 3 repositories (application-framework, hcp-editor, nexus-plugins) with all pipeline stages passing on the first attempt — zero rework cycles.

---

## Metrics

| Metric | Value |
|---|---|
| Work packages | 7/7 COMPLETE |
| Pipeline stages (total) | 32/32 PASS |
| Rework cycles | 0 |
| Security audits | 3 (WP-002, WP-003, WP-007) |
| Critical/High security findings | 0 |
| Medium security findings | 2 (WP-002 — defence-in-depth) |
| PHPStan | Clean (0 errors) across all PHP changes |
| Test results (application-framework) | 522 pass, 0 fail (API suite + DBHelper) |
| Test results (hcp-editor) | 3 pass, 622 assertions (export generator) |
| Test results (nexus-plugins) | 927 pass, 0 fail (892 + 35) |
| New test files | 5 (TransactionScopeTest, JSONResponseTraitTest, APIBootstrapErrorBoundaryTest, APIMethodExportGeneratorTest, extended KeyAuthorizationTest) |
| Files modified/created | ~25 across 3 repositories |

---

## Work Package Summary

### WP-001: Add `DBHelper::runInTransaction()` Scope Helper
Introduced an ownership-tracking scoped transaction helper that starts only when no transaction is active, commits only what it started, and rolls back only its own on failure. Foundational primitive for WP-007. Documented in `constraints.md` as the preferred pattern over `startConditional()`/`commitConditional()`.

### WP-002: Add JSON Error Boundary to the API Dispatcher
Created `ErrorEnvelopeBuilder` as a shared utility class (extracted from the planned trait approach due to PHPStan constraints) and wrapped `$api->process()` in `APIBootstrap::_boot()` with a try/catch that rolls back open transactions and emits a structured JSON error envelope with HTTP 500. The success path is untouched.

### WP-003: Surface Non-JSON API Responses in MCP Client
Added `ApiTransportError` class with sanitized body excerpts (strips script/style blocks, HTML tags; truncates to 600 chars). Changed `callApi()` to text-first parsing so non-JSON responses produce typed, actionable errors instead of opaque parse failures.

### WP-004: Repair HCP Editor API Method Export Generator
Replaced hand-rolled v1 index parsing with `APIMethodIndex` delegation via `APIManager::getInstance()->getMethodIndex()`. Removed dead file-I/O code. Added zero-method floor. Now correctly exports all 58 methods with populated parameters.

### WP-005: Gate Generated Artefact Content in nexus-plugins Build Pipeline
Added two-gate content validation for `api-methods.json`: a post-generation gate in `glossary-plugin.ts` (names the failing composer script) and a pre-ship gate in `build.ts` (prevents bad artefacts from reaching platform trees). Both gates follow the existing `hcp-knowledge.json` precedent.

### WP-006: Distinguish Empty from Missing Data in `api-methods` Tool
Updated `loadApiMethods()` to use a three-state sentinel (undefined → null → empty array) so the tool handler can report a build/configuration fault naming `api-methods.json` when methods exist but are empty, distinct from the missing-file message.

### WP-007: Fix and Isolate Usage-Tracking Transaction in `BaseAPIMethod`
Wrapped `updateLastUsed()` with `DBHelper::runInTransaction()` and a `catch(Throwable)` guard so usage-tracking runs in a scoped transaction that commits immediately and cannot abort an otherwise valid request. Non-vacuous regression test verified — fails when wrapper is removed.

---

## Strategic Recommendations

1. **ErrorEnvelopeBuilder extraction (WP-002):** The decision to extract the error envelope builder into a standalone class rather than a trait method was architecturally sound — it avoided coupling `APIBootstrap` to the API method interface while preserving a single definition of the envelope shape. This pattern should be preferred when shared behaviour needs to work with and without a host instance.

2. **Two-gate defence pattern (WP-005):** Source-side validation (names the failing tool) paired with ship-side validation (prevents bad output) is a reusable pattern for any generated artefact that crosses a process boundary. Future generated artefacts in the build pipeline should adopt this pattern.

3. **Three-tier error classification (WP-003):** The `Error → ApiTransportError → ApiError` hierarchy gives MCP tool handlers precise `instanceof` discrimination. Each error type carries exactly the fields needed for its failure mode. This should serve as the model for error handling in any future MCP tool modules.

4. **Ownership-tracking transactions (WP-001/WP-007):** The `runInTransaction()` helper with its ownership-tracking semantics is a safer alternative to the 25+ hand-copied `startConditional()`/`commitConditional()` sites across the codebase. Consider a phased migration of existing inline patterns to this helper.

---

## Code Insights

### Security Auditor (WP-002)
- **Medium — A05 Information Disclosure:** `APIBootstrap::_boot()` catch block passes `$e->getMessage()` to the JSON envelope. In production, uncaught exceptions may leak internal details (table names, file paths). Recommend: log full Throwable server-side, return generic message to client.
- **Medium — A09 Logging Gap:** The catch-all boundary emits the error to the client but does not log the Throwable server-side. Stack traces from production exceptions will be lost.

### Code Reviewer (WP-002)
- **Medium — KEY_WEIGHTS duplication:** `KEY_WEIGHTS` and `sortKeys()` logic are duplicated between `ErrorEnvelopeBuilder` and `JSONResponseTrait::_sendJSONData()`. A "Must mirror" comment documents the dependency but doesn't enforce it. If the envelope key set grows, consider extracting a shared `ResponseKeySorter` utility.

### Documentation Agent (WP-001)
- **Medium — Doc gap:** `src/classes/DBHelper/Docs/dbhelper-database-abstraction.md` contains no transaction method reference. A dedicated section covering all transaction helpers would benefit future agents.

### Documentation Agent (WP-004)
- **Medium — Stale CTX docs:** The composer module's `architecture-core.md` still references the old direct file reading approach. Auto-corrects when `composer build` regenerates CTX docs.

### Developer (WP-004)
- **Low — Dead parameter:** The `$rootFolder` constructor parameter in `APIMethodExportGenerator` is now unused (was only needed for building the index file path). Kept for backward compatibility since the CLI wrapper passes it.

---

## Deferred & Follow-Up Items

| Source | Agent | Description | Type | Priority |
|---|---|---|---|---|
| WP-002 | Security Auditor | Sanitize exception messages in production error boundary — replace `$e->getMessage()` with a generic client-facing message, log full Throwable server-side | Deferred | Medium |
| WP-002 | Security Auditor | Add server-side exception logging in the API dispatcher catch-all boundary before emitting the JSON response | Deferred | Medium |
| WP-002 | Code Reviewer | Extract shared `ResponseKeySorter` utility to eliminate KEY_WEIGHTS/sortKeys() duplication between `ErrorEnvelopeBuilder` and `JSONResponseTrait` | Deferred | Medium |
| WP-001 | Documentation | Add transaction helpers section to `src/classes/DBHelper/Docs/dbhelper-database-abstraction.md` | Deferred | Medium |
| WP-004 | Documentation | Regenerate CTX docs for the composer module to reflect APIMethodIndex delegation (auto-corrects on `composer build`) | Deferred | Low |
| WP-004 | Developer | Remove dead `$rootFolder` constructor parameter from `APIMethodExportGenerator` if backward compat allows | Deferred | Low |
| WP-007 | Code Reviewer | If the ambient-transaction escape pattern in tests proliferates, extract to a reusable trait on the base test case | Out-of-scope | Low |

---

## Next Steps

1. **Commit and tag:** All changes are ready across 3 repositories. The application-framework changes should be committed and tagged first (WP-001, WP-002, WP-007 are runtime-critical). HCP Editor and nexus-plugins follow.
2. **Run `composer build` in hcp-editor:** This will regenerate the stale CTX docs noted in WP-004 and produce a fresh `api-methods.json` artefact validated by the new content gates.
3. **Error boundary hardening (WP-002 follow-up):** Schedule a follow-up to sanitize production exception messages and add server-side logging in the API dispatcher catch-all. These are defence-in-depth improvements that do not affect correctness but close information-disclosure and monitoring gaps.
4. **Transaction migration audit:** With `DBHelper::runInTransaction()` established, identify the highest-risk `startConditional()`/`commitConditional()` sites for migration — especially those handling user data writes.
