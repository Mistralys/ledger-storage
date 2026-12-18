# Synthesis: Specialty FOMOD Installers

### Outcome Summary

The ten standalone specialty ship ZIPs were replaced by one small FOMOD installer ZIP per specialty ship (Hyperion and Astrid), each installing into its own unversioned extension folder. This was done by extracting an abstract BaseFomodWriter and FomodIdentity, adding SpecialtyFomodWriter, and rewiring CargoSizeExtractor. The main FOMOD, category ZIPs and AIO ZIPs stayed unchanged, and the final parity check against a fresh baseline passed. The release version stayed at 3.3.0 on the user's instruction, so the already-published 3.3.0 artifacts may differ from the rebuilt ZIPs.

### Metrics

- Work packages: 6 of 6 COMPLETE; all active pipeline stages passed (WP-006 release-engineering failed once on a version blocker, then passed after the user's decision; one rework).
- Tests: final `composer test` 235 tests / 1007 assertions OK (peak 237 / 1042 at WP-004); `composer analyze` (PHPStan) clean.
- Code review: 0 blocking, 0 fix-forward, 0 documentation-forward findings across WP-002 to WP-006.
- Build parity: exact expected diff (0 differing, 10 missing, 0 added, 2 unexpected); after the baseline refresh, PARITY PASS.
- Specialty ZIP inspection: 19 entries each, one step, SelectExactlyOne, "Unchanged" plus x2..x10; all CRCs match the WP-001 oracle (40 oracle entries).
- Build output: 28 files in `build/v3-3-0-for-v9`, no `specialty-*` ZIPs. No new error code (next free code stays 178015).

### Blockers and Failures

- WP-006 release-engineering FAIL (resolved): tag 3.3.0 already existed and its changelog described the old standalone ZIPs. The user decided v3.3.0 stays the target version (that release only affected build tools), so the in-place changelog edits stand and the stage passed on rework.
- Cross-WP regression caught at the exit gate and fixed: BaseFomodWriter's LF line endings changed the main info.xml output.
- No security concerns recorded.

### Strategic Recommendations

- Oracles before edits: capturing the baseline, CRC listing and main ModuleConfig fixture in WP-001 (outside folders that `--force` clears) made the exit gate verifiable and caught a real regression.
- A shared abstract base with two hooks (the `BaseOverrideFile` pattern) means a third specialty ship needs only config and assets, not new writer code.
- Unversioned content ID and folder let a newer specialty FOMOD replace the old one in place, matching the category and AIO pattern.
- Release engineering should check the tag state early; the plan's assumption "3.3.0 is unreleased" was stale.

### Code Insights

**Developer**
- BaseFomodWriter: identity texts are not escaped in the base; SpecialtyFomodWriter pre-escapes them. Escaping in the base would be safer (low).
- BaseFomodWriter: heredoc/nowdoc templates inherit the source file's line endings; emit explicit CRLF (medium).
- FileCollection lives in namespace `Misc\...` unlike its siblings (low, pre-existing).
- `public-api.md` header version was stale (fixed in WP-004).
- Specialty test stubs and Windows path normalisation are duplicated across three test classes (low).
- SpecialtyFomodTest helpers are private; a public fixture builder would help (low).

**QA**
- No automated test compares the main ModuleConfig to `ModuleConfig.reference.xml`; checked manually (low).
- The no-multiplier test uses a loose `x ` substring check (low).
- Footer not tested with multiple specialty labels (low).
- `getSpecialtyInstancesByID()` initially lacked a direct test; covered later in WP-004.
- The CRC oracle file is not plain-sorted; compare by key lookup.

**Reviewer**
- Make generated XML line endings explicit and add a ModuleConfig reference test (medium).

**Release Engineer**
- Version decision deviates from the usual "new WIP entry when the tag has the entry" rule (medium).
- Both changelogs are LF on disk, not CRLF as the acceptance criterion assumed.

**Documentation**
- `docs/agents/project-manifest/README.md` still shows stale FOMOD counts and a Feb 12, 2026 date (low).

### Deferred & Follow-Up Items

| Type | Source | Agent | Description | Priority |
|---|---|---|---|---|
| Deferred | WP-004 | Developer / Reviewer | Move identity-text escaping into BaseFomodWriter instead of per-identity pre-escaping | Low |
| Deferred | WP-006 | Reviewer / QA | Explicit CRLF in generated XML plus an automated main-ModuleConfig reference test | Medium |
| Deferred | WP-004 | Developer / Reviewer | Extract a shared test helper for specialty test stubs | Low |
| Deferred | WP-002 | QA / Reviewer | Replace the `x ` substring check with a stricter regex | Low |
| Deferred | WP-005 | QA | Test footer with multiple specialty labels | Low |
| Deferred | WP-006 | Documentation | Refresh manifest README index (counts, Last Updated date) | Low |
| Deferred | WP-006 | Developer / QA | Exit-gate comparison against a base-commit worktree was skipped (suite was fully green, accepted) | Low |
| Out-of-scope | WP-003 | Developer | FileCollection namespace inconsistency (`Misc\...`) | Low |
| Out-of-scope | WP-006 | Release Engineer | Release actions: tag, publish, Nexus upload; decide whether to re-cut or re-upload 3.3.0 since published artifacts may differ from the rebuilt ZIPs | High (user action) |

### Next Steps

- User action: decide how to publish the rebuilt 3.3.0 (re-cut tag or re-upload), and upload the two specialty FOMOD ZIPs.
- Plan a small hardening cycle: base-level XML escaping, explicit line endings, main ModuleConfig reference test, shared specialty test helper.
- Refresh the manifest README index.
