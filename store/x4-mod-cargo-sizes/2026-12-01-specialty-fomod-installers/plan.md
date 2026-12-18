
# Plan

## Plan Audit Cycles
- Audits: 2 (Sonnet 5.5 ×2) — Plan Auditor v1.14.0
- Architectural Reviews: 1 (Sonnet 5.5 ×1) — Plan Architect Reviewer v2.6.0

## Prior Project Context
Strategy (`ledger_get_repository_context`): the mid-term vision is keeping the codebase and tooling current, the long-term vision is making the project maintainable by the community. Fewer files to upload and a data-driven packaging path (a new `specialtyShips` entry yields its own installer with no code change) both serve that.

Prior projects (`2026-11-30-specialty-ship-selections`, its rework 1 and 2, `2026-12-01-extra-mixed-role-ships`) built the specialty mechanism this plan repackages: specialty ships are matched by exact macro, routed to `FileCollection::createSpecialty()` collections, rendered as a `SelectExactlyOne` step in the main FOMOD, and today also written as 10 standalone ZIPs. Lessons applied here: parity does not verify FOMOD installer XML, so ModuleConfig.xml is inspected directly (insight `7c7a6f9c`); run `composer dump-autoload` after adding classes; error codes come from the registry in `constraints.md`; the baseline must be captured before editing (AGENTS.md, "Output-parity check for refactors").

## Knowledge Base Reconciliation

| Insight ID | Title | What the plan overtakes | Executed by |
|------------|-------|-------------------------|-------------|
| 2ed5c07a-da56-4883-b006-d88fe912bc12 | Specialty ships: SHIP_TYPE_SPECIALTY is deliberately outside SHIP_TYPES; validate storage before writeFiles() | "each ship goes to exactly one owner plus the AIO ZIP": a specialty no longer has a standalone ZIP; its owners are the main FOMOD's specialty step and its own specialty FOMOD ZIP, and it is never in the AIO ZIPs (already stale on that point). | Ledger Knowledge Curator v1.4.2 (Targeted Reconciliation) |
| 98333fa1-8843-4646-b5ca-328ea30a4492 | docs/nexus-description.bbcode has no generator; edit it by hand together with the .tpl | `docs/nexus-description.bbcode` is gitignored and regenerated from the `.tpl` by `CargoSizeExtractor::writeNexusBBCodeReference()` on every build; this plan edits only the `.tpl`. | Ledger Knowledge Curator v1.4.2 (Targeted Reconciliation) |

## Summary
Replace the ten standalone specialty ZIPs (`cargo-size-specialty-{hyperion|astrid}-{N}x_v{version}.zip`) with one small FOMOD installer ZIP per specialty ship: `cargo-size-fomod-hyperion-v{version}.zip` and `cargo-size-fomod-astrid-v{version}.zip`. Each holds one install step (`SelectExactlyOne`: "Unchanged" plus one option per multiplier) with the files of all multipliers, installs into its own extension folder `cargo-size-specialty-{id}` with its own `content.xml` and content ID, and so can sit next to the main FOMOD, the category ZIPs and the AIO ZIPs. The main FOMOD (including its specialty steps), the category ZIPs and the AIO ZIPs stay byte-for-byte as they are. The standalone specialty ZIPs are removed outright, with no build flag. The plan covers implementation, tests, documentation, the changelog, and the parity baseline handling. The audience for the new ZIPs is users who installed an AIO and want to add one specialty ship; the upload effort drops from 10 files to 2.

## Architectural Context
- `CargoSizeExtractor::writeFiles()` (`src/Mods/CargoSizesMod/Build/CargoSizeExtractor.php`) deletes and recreates `build/v{ver}-for-v{game}/`, calls `writeFilesForMultiplier()` per multiplier, `writeZIPFiles()` (turns `$this->zips` into `cargo-size-{key}_v{ver}.zip`), `writeFomodFiles()` (`new FomodWriter(...)->write()`), the reference files, and `cleanUp()` (removes sub-folders only, so ZIPs stay).
- Specialty results go through `writeFilesForSpecialty()` -> `writeShipFiles()` -> `registerOverrideFile()`, which today writes the override files into `$this->zips['specialty-{id}-{N}x']` (the standalone ZIPs) and into `FileCollection::createSpecialty($specialty, $size, $multiplier)` (the FOMOD collections). Specialties never enter the AIO ZIPs or category collections.
- `FileCollection` (`src/Mods/CargoSizesMod/FOMOD/FileCollection.php`, namespace `Misc\Mods\CargoSizesMod\FOMOD`) holds the per-multiplier specialty collections: input folder `specialty-{id}_x{N}`, `getStepLabel()` = ship label, `getPluginLabel()/getPluginDescription()`, `writeFiles(ZIPHelper)`. `getOutputFolderName()` returns the literal `cargo-size-fomod`.
- `FomodWriter` (`src/Mods/CargoSizesMod/FOMOD/FomodWriter.php`) writes the main FOMOD: `fomod/info.xml`, `cargo-size-fomod/content.xml` (ID `cargo-size-fomod-v{ver}`), `fomod/ModuleConfig.xml` (category steps then one specialty step per ship), all collection files, and the step images from `docs/fomod/`.
- `ContentXMLRenderer` renders `content.xml` from a `Translation` name and description; `Translation` reads `config/translations.json`.
- `BuildParityComparator` keys ZIPs by name without version and reports `MISSING`/`UNEXPECTED`/`ADDED`/`DIFFERS`; `fomod/ModuleConfig.xml` is allow-listed.

## Approach / Architecture
1. **Shared base writer.** Extract an abstract `BaseFomodWriter` (new, `src/Mods/CargoSizesMod/FOMOD/BaseFomodWriter.php`) from `FomodWriter`. It owns the `ZIPHelper`, the image registry, the `write()` skeleton (info, content, ModuleConfig, files, images, save), the XML templates, `escape()`, and the specialty step rendering (`generateSpecialtyStep()`, plugin templates, `registerSpecialtyImage()`). The constant variable parts (ZIP path, extension folder name, content ID, content name and description as `Translation` pair, info.xml name and description, module name) are data, not behaviour, so they travel in a small immutable `FomodIdentity` value object (new, `src/Mods/CargoSizesMod/FOMOD/FomodIdentity.php`, readonly) passed to the base constructor. Only two hooks stay abstract, matching the two-hook `BaseOverrideFile` precedent: `getCollectionsToWrite()` and `generateConfigSteps()`. The base exposes the public `getName()`/`getDescription()` by delegating to the identity.
2. **`FomodWriter` (main)** extends the base, keeps its constructor signature and every output value (`cargo-size-fomod-v{ver}.zip`, folder `cargo-size-fomod`, ID `cargo-size-fomod-v{ver}`, `TYPE_NAME_FOMOD`/`TYPE_DESCR_FOMOD`), and keeps rendering the category steps plus the specialty steps. Its output is unchanged.
3. **`SpecialtyFomodWriter` (new, `src/Mods/CargoSizesMod/FOMOD/SpecialtyFomodWriter.php`)** extends the base for one specialty ship: constructed with that ship's `FileCollection[]`, the multipliers, the output folder and the `DataFolders`. It writes `{outputFolder}/cargo-size-fomod-{id}-v{version}.zip` containing `fomod/info.xml`, `cargo-size-specialty-{id}/content.xml`, `fomod/ModuleConfig.xml` (required install file `cargo-size-specialty-{id}/content.xml`, exactly one `installStep` with the `SelectExactlyOne` group), the folders `specialty-{id}_x{N}/...` for every multiplier, and `fomod/images/specialty-{id}*.jpg`. Options install `specialty-{id}_x{N}` into `cargo-size-specialty-{id}`. The step is named after the ship without the "(n/total)" counter (a one-step installer needs none); the main FOMOD always has many steps, so its names are unchanged.
4. **Destination is the writer's property.** The install destination moves out of `FileCollection::getOutputFolderName()` into the concrete base method `getExtensionFolderName()`, which returns the `FomodIdentity` extension folder (not an abstract hook). The method is removed (two callers, both in `FomodWriter`). A specialty collection thus serves two destinations: `cargo-size-fomod` in the main FOMOD and `cargo-size-specialty-{id}` in its own FOMOD.
5. **Grouping.** `groupSpecialtyCollections()` becomes `FileCollection::getSpecialtyInstancesByID()` (public static, `array<string,FileCollection[]>`), used by the main writer and by the extractor loop that creates one `SpecialtyFomodWriter` per present specialty.
6. **Extractor.** `writeFilesForSpecialty()` keeps creating the storage and flight override files and registering them with `FileCollection::createSpecialty()`, but no longer touches `$this->zips`, `keyNames` or `keyDescriptions`. `getSpecialtyZipKey()` is deleted. `writeFomodFiles()` additionally loops `FileCollection::getSpecialtyInstancesByID()` and writes a specialty FOMOD for each. Order of operations is unchanged (the FOMOD writers still run after `writeZIPFiles()`), and the new ZIPs land next to the other build ZIPs in `build/v{ver}-for-v{game}/`.
7. **Content name and description.** New translation keys `name-specialty-fomod` and `descr-specialty-fomod` (placeholder `%1$s` = ship label, no multiplier) in `config/translations.json` for `en_EN`, `de_DE`, `fr_FR`, with constants `Translation::TYPE_NAME_SPECIALTY_FOMOD` / `TYPE_DESCR_SPECIALTY_FOMOD`. The old per-multiplier `name-specialty`/`descr-specialty` keys and constants lose their only production consumer and are removed.
8. **Empty state is unrepresentable, not guarded.** `FileCollection::getSpecialtyInstancesByID()` groups existing instances, so it never yields an empty bucket, and the extractor only writes a specialty FOMOD for a bucket it returns. `SpecialtyFomodWriter` documents this invariant in its docblock and takes the non-empty list as given; no new error code is allocated (the registry's **Next free code** stays 178015).
9. **content ID and folder.** Both are `cargo-size-specialty-{id}` and unversioned: a newer version of the same specialty FOMOD replaces the folder in place instead of installing next to the old one. (The main FOMOD's versioned ID is left as is, since it must not change.)
10. **Release notes and docs** describe a "Specialty FOMODs" download instead of "Specialty ZIPs".

## Rationale
- A shared abstract base with two writers follows the repository's own `BaseOverrideFile` pattern and gives the third and fourth specialty ship an installer for free (config entry only). A `?SpecialtyShip` flag on the existing writer would grow `if` branches in six places (ZIP name, folder, ID, translations, steps, info).
- Moving the destination to the writer is forced by the requirement that the main FOMOD stays identical while specialty options also install into their own folder; the collection cannot know both.
- The per-ship unversioned content ID reflects the user's decision that each specialty FOMOD is a long-lived add-on next to the AIO.
- Deleting (not flagging) the standalone path follows the user's decision: no consumers exist, so a build flag would be speculative surface.

## Considered Alternatives

| Decision | Chosen Shape | Alternatives Considered | Trade-Off Summary |
|----------|--------------|-------------------------|-------------------|
| Writer structure | Abstract `BaseFomodWriter` + `FomodWriter` + `SpecialtyFomodWriter` | (a) Optional `?SpecialtyShip` constructor argument and `if` branches in `FomodWriter`; (b) a standalone copy of the writer for specialties | (a) spreads six mode checks through one class and mixes two installer shapes; (b) duplicates info/content/image/escape code that must then be kept in sync. The base follows `BaseOverrideFile` and keeps the main FOMOD untouched. |
| Writer variation seam | `FomodIdentity` readonly value object + two abstract hooks (`getCollectionsToWrite()`, `generateConfigSteps()`) | Ten abstract hooks, most returning constants | Eight of ten hooks would be constant literals: mostly one-line overrides, more surface to maintain and to list in `public-api.md`, far from the two-hook `BaseOverrideFile` precedent. Data as an object, behaviour as hooks. |
| Empty specialty state | Invariant of `getSpecialtyInstancesByID()`; no guard, no new error code | New coded exception `ERROR_SPECIALTY_FOMOD_NO_FILES` (178015); reuse an existing code | Only a hand-built writer in a test could reach the guard; a public code, registry row and two tests are weight for a state with no production path. |
| Extractor registration | Split `registerOverrideFile()` into `registerZipFile()` and `registerFomodFile()` | Nullable `$typeKey` | A null encoding "specialty" is implicit; two explicit registrations make the specialty route visible and leave no half-meaningful parameter. |
| Install destination | Concrete base method `getExtensionFolderName()` (from `FomodIdentity`); `FileCollection::getOutputFolderName()` removed | (a) Make `getOutputFolderName()` specialty-aware; (b) pass a destination argument to it | (a) breaks the main FOMOD, which must keep `cargo-size-fomod` for the same specialty collection; (b) keeps a method whose answer depends on the caller. The destination belongs to the FOMOD being written. |
| Standalone ZIP removal | Delete the path outright | Keep behind a build config flag | The user decided: no consumers, no compatibility concern; a flag is dead configuration. |
| ZIP name | `cargo-size-fomod-{id}-v{version}.zip` in the normal build folder | `cargo-size-specialty-{id}-fomod_v{version}.zip`; a sub-folder | Follows the user's suggestion and the main FOMOD's `-v` naming; the parity comparator indexes it separately from `cargo-size-fomod`. Same folder keeps upload handling uniform. |
| Content ID | `cargo-size-specialty-{id}` (unversioned) | Versioned like the main FOMOD (`...-v{ver}`) | A versioned ID makes each release a new extension that X4 treats as a different mod. Unversioned lets an update replace the add-on. |
| Translations | New `name-specialty-fomod` / `descr-specialty-fomod` keys, old keys removed | Reuse `name-specialty` with a placeholder multiplier of `""`; derive text in PHP | Reusing leaves a dangling "x " in the name; PHP strings break the localisation pattern in `config/translations.json`. |
| Step name | Ship label without "(1/1)" | Keep the counter | A one-step installer gains nothing from "(1/1)"; the main FOMOD is unaffected because it has many steps. |
| Parity handling | Fresh baseline before the change, documented expected diff, refreshed baseline after, comparator unchanged | Allow-list the removed ZIPs in the comparator; delete baseline entries by hand | An allow-list would hide real regressions for all future refactors; the diff is a one-time, fully explainable change. |

## Pattern Alignment
- Follows the abstract-base-plus-subclasses layout of `src/Mods/CargoSizesMod/Output/BaseOverrideFile.php`.
- Follows the heredoc template and `escape()` conventions of `FomodWriter.php`; the identical specialty and category plugin templates are merged into one (see Structural Improvements).
- Follows the translation convention (`config/translations.json` keys + `Translation::TYPE_*` constants, `en_EN`/`de_DE`/`fr_FR`).
- Follows the manifest rules in `AGENTS.md` (FOMOD component, error code, translation, output structure rows).
- ZIP naming: the new ZIPs use the main FOMOD's `-v{version}` form, not the category ZIPs' `_v{version}`; justified because they are FOMODs and the user proposed this name.
- Departure: `FileCollection` stays in the namespace `Misc\Mods\CargoSizesMod\FOMOD` (existing oddity documented in `public-api.md`); the new classes use the `Mistralys\X4\Mods\CargoSizesMod\FOMOD` namespace of `FomodWriter`. Renaming the namespace is out of scope.

## Structural Improvements

| Structure | Observation | Decision | Reason |
|-----------|-------------|----------|--------|
| `FOMOD/FomodWriter.php` | Main-FOMOD constants hard-coded across info, content, ModuleConfig, ZIP path | Promoted to step 2 | Needed to host a second FOMOD shape; becomes hooks on a shared base. |
| `FOMOD/FileCollection.php` `getOutputFolderName()` | Hard-coded destination cannot serve two FOMODs | Promoted to step 3 | Destination moves to the writer; the method is removed. |
| `FomodWriter::groupSpecialtyCollections()` | Private grouping needed by a second consumer | Promoted to step 3 | Becomes `FileCollection::getSpecialtyInstancesByID()`. |
| `FomodWriter` literals for ZIP path, folder, ID, names | Constant values that would become many hooks | Promoted to step 2 | Grouped into `FomodIdentity`. |
| `FomodWriter` `SPECIALTY_PLUGIN_TEMPLATE` vs `CONFIG_PLUGIN_TEMPLATE` | Identical text duplicated | Promoted to step 2 | One plugin template in the base; the unchanged-ship templates stay separate (their text differs). Output stays identical. |
| `CargoSizeExtractor::registerOverrideFile()` / `writeShipFiles()` | `$typeKey` threaded through for specialties that no longer have a ZIP key; ZIP and FileCollection registration are coupled | Promoted to step 6 | Split into `registerZipFile()` (ZIP map, AIO) and `registerFomodFile()` (`FileCollection` registration, specialty or category); specialties no longer receive a `$typeKey`. |
| `CargoSizeExtractor::getSpecialtyZipKey()`, specialty `keyNames`/`keyDescriptions` | Dead after the removal | Promoted to step 6 | Deleted. |
| `Translation` `name-specialty`/`descr-specialty` + JSON entries | No production consumer after the removal | Promoted to step 4 | Replaced by the FOMOD-level keys. |
| `BuildParityComparator` / `BaselineCapture` | Would flag the removed ZIPs on every old baseline | Rejected | Reporting `MISSING`/`UNEXPECTED` is correct; allow-listing would weaken the oracle. Handled with a fresh baseline instead (steps 1 and 12). |
| `BuildParityComparator::DEFAULT_BASELINE_DIR` | Default still points at the pristine pre-specialty baseline | Rejected | Out of the blast radius; changing the default affects tests, AGENTS.md and the commands. The new baseline uses `--baseline=work/baseline-specialty-fomod`. |
| `FileCollection` namespace `Misc\...` | Inconsistent with sibling classes | Rejected | Pure rename churn across tests and docs, unrelated to this feature. |
| `docs/nexus-description.bbcode` | Generated, gitignored | Rejected (no hand edit) | Regenerated from the `.tpl` at build. |

## Detailed Steps

1. **Capture the parity baseline and ModuleConfig reference (no dependencies; do this before any edit).** With the source tree untouched, run `composer build:baseline -- --baseline=work/baseline-specialty-fomod`. `work/` is gitignored and not touched by `composer build` (which only wipes `build/v*-for-v*`), so the snapshot survives the run. Then extract `fomod/ModuleConfig.xml` from `cargo-size-fomod-v{ver}.zip` of that baseline into `work/baseline-specialty-fomod/ModuleConfig.reference.xml` (precedent: `work/baseline-specialty-rework/ModuleConfig.reference.xml`). Also record, per specialty and multiplier, the CRC of the ship files inside the baseline standalone ZIPs into `work/specialty-fomod-oracle/specialty-crcs.txt` (one line per ZIP entry: ZIP key, entry path, CRC32). This folder is deliberately outside `work/baseline-specialty-fomod/`, because step 12's `--force` capture runs `BaselineCapture::clear()`, which deletes every `zips/*.zip` of that baseline; the listing is the AC-05 oracle consumed by step 13 and must not be regenerated later. Finally, before any edit, generate the fixed-fixture main ModuleConfig through the existing `SpecialtyFomodTest::buildConfig()` flow (private test helper, `tests/CargoSizesModTests/SpecialtyFomodTest.php`, L372) against the untouched `FomodWriter` (its private `generateConfigXML()`, `FomodWriter.php` L167, is reached the same way the existing tests reach it), strip the random `Example: ...` sentences, and save the result as `tests/files/fomod/main-moduleconfig.expected.xml` (the `tests/files/fomod/` directory is new and must be created). This fixture is created pre-refactor and is never regenerated afterwards; it is the oracle for `testMainFomodModuleConfigIsUnchangedByTheBaseExtraction`. If the build needs extracted game data that is missing, stop and report; do not continue without the baseline.
2. **Add `BaseFomodWriter`** (new, `src/Mods/CargoSizesMod/FOMOD/BaseFomodWriter.php`). Move out of `FomodWriter` the `ZIPHelper` member, `$images`, `write()`, `writeInfoFile()`, `writeContentXML()`, `writeModuleConfig()`, `writeFiles()`, `writeImages()`, `escape()`, `registerSpecialtyImage()`, `generateSpecialtyStep()` with its templates, and the merged plugin template. Members used by tests (`zip`, `images`, `writeImages`, `generateConfigXML`) become `protected` so reflection through the subclass keeps working. Also add the readonly `FomodIdentity` (new, `src/Mods/CargoSizesMod/FOMOD/FomodIdentity.php`) holding the zip path, extension folder name, content ID, content `Translation` name and description, info name and description, and module name; the base constructor takes it and `getName()`/`getDescription()` delegate to it. Define only two abstract hooks: `getCollectionsToWrite()` and `generateConfigSteps()`. The ModuleConfig and info templates read the identity; the required-install-file path is `{extensionFolder}/content.xml`. `generateSpecialtyStep()` takes the step-name suffix so the main writer passes "(n/total)" and the specialty writer passes none. Also move `generateInfoXML()`, `generateContentXML()` and `generateConfigXML()` into the base (they render from the identity and the `generateConfigSteps()` hook; `generateConfigXML()` stays `protected`). `getExtensionFolderName()` is a concrete, non-abstract base method that returns the identity's extension folder; it is not a third hook, and the two former `getOutputFolderName()` call sites use it. Port the `Console` output unchanged.
3. **Refactor `FomodWriter` and `FileCollection`.** `FomodWriter` extends the base, keeps its constructor and public methods (`write()`, `getName()`, `getDescription()`), builds the `FomodIdentity` from the current literals, and keeps the category-step generation. In `FileCollection.php` add `getSpecialtyInstancesByID(): array`, delete `getOutputFolderName()`, and update both former call sites to use the writer's `getExtensionFolderName()`. The specialty option destination in the main FOMOD stays `cargo-size-fomod`.
4. **Translations and content.xml.** Add `name-specialty-fomod` and `descr-specialty-fomod` to `config/translations.json` (`en_EN`, `de_DE`, `fr_FR`, `%1$s` = label; e.g. name "Cargo Sizes - %1$s" and description "Installer to increase the cargo size of the %1$s. Choose a multiplier, or leave the ship unchanged."), add `Translation::TYPE_NAME_SPECIALTY_FOMOD` / `TYPE_DESCR_SPECIALTY_FOMOD` in `src/Mods/CargoSizesMod/Build/Translation.php`, and remove `TYPE_NAME_SPECIALTY`/`TYPE_DESCR_SPECIALTY` plus the `name-specialty`/`descr-specialty` JSON entries. `ContentXMLRenderer` needs no code change (escaping already covers labels).
5. **Add `SpecialtyFomodWriter`** (new, `src/Mods/CargoSizesMod/FOMOD/SpecialtyFomodWriter.php`) building its `FomodIdentity` and implementing the two hooks as described under Approach item 3, plus a static helper `getExtensionFolderFor(string $specialtyID)` (`cargo-size-specialty-{id}`, using `CargoSizeExtractor::MOD_PREFIX`). No error code is added: document in the class docblock that the collection list is non-empty by construction (`FileCollection::getSpecialtyInstancesByID()` never returns an empty bucket). `CargoSizeException`, the `constraints.md` registry (**Next free code** stays 178015) and `CargoSizeExceptionTest` are untouched.
6. **Rewire `CargoSizeExtractor`.** `writeFilesForSpecialty()` stops creating ZIP keys, `keyNames` and `keyDescriptions`; `registerOverrideFile()` is split into `registerZipFile(string $typeKey, BaseOverrideFile $file)` (ZIP map, plus the AIO map for non-specialty files) and `registerFomodFile(int|float $multiplier, BaseOverrideFile $file)` (`FileCollection::createSpecialty()` for specialties, `FileCollection::create()` otherwise); `writeShipFiles()` takes a nullable `$typeKey` only to decide whether `registerZipFile()` is called, and `writeFilesForSpecialty()` passes none, so specialties call only `registerFomodFile()`. Delete `getSpecialtyZipKey()`. `writeFomodFiles()` also loops `FileCollection::getSpecialtyInstancesByID()` and writes one `SpecialtyFomodWriter` per specialty after the main FOMOD (the order of ZIP creation does not matter; specialties with no collections produce nothing, as today). Run `composer dump-autoload`.
7. **Release notes.** In `ReleaseNotesGenerator::formatFooter()` replace the "Specialty ZIPs = Standalone ZIP per multiplier..." line with a "Specialty FOMODs" line: one small installer per named ship (labels), for adding a single ship on top of an AIO or category ZIP, choosing the multiplier in the installer; the AIO line stays "except the specialty ships".
8. **Update the existing tests** (see Test Plan) so none asserts a per-multiplier specialty ZIP, and move the translation usage to the new keys.
9. **Add the new tests** (see Test Plan), including a full-build structural test of each specialty FOMOD and an end-to-end combination test with the main FOMOD and an AIO ZIP.
10. **Documentation.** Update the files in "Documentation Updates" (player guide, README, `.tpl`, building docs, manifest, AGENTS.md).
11. **Changelogs.** Edit `changelog.md` v3.3.0 in place (the version is unreleased: latest tag is `3.2.0`, so no new version is opened): rewrite the intro and the lines that promise a standalone ZIP per multiplier and add the user-facing entries; edit `changelog-builder.md` v1.5.0 the same way. No version bump (`mod-version.txt` stays `3.3.0`). Keep CRLF line endings (use the editor tool, not `sed -i`).
12. **Verify with the parity oracle, then refresh the baseline.** Run `composer test`, `composer analyze`, `composer build`, then `composer build:parity -- --baseline=work/baseline-specialty-fomod`. Expected verdict: `PARITY FAIL: 0 differing, 10 missing, 0 added, 2 unexpected`, with `MISSING` exactly the ten `cargo-size-specialty-{id}-{N}x` ZIPs and `UNEXPECTED` exactly `cargo-size-fomod-astrid` and `cargo-size-fomod-hyperion`; any other line (a category, AIO or main-FOMOD entry reported `DIFFERS`, `ADDED` or `MISSING`) is a regression to fix. Then compare the main FOMOD's `fomod/ModuleConfig.xml` against `ModuleConfig.reference.xml` with the random `Example: ...` sentences removed from both: they must be identical. Finally capture the new reference point: `composer build:baseline -- --baseline=work/baseline-specialty-fomod --force`. This baseline must be re-captured (not re-used) because the old ZIP set no longer exists.
13. **Inspect the generated specialty FOMODs directly** (parity does not cover installer XML; insight `7c7a6f9c`): for each of the two ZIPs, read `fomod/ModuleConfig.xml`, `fomod/info.xml`, `cargo-size-specialty-{id}/content.xml` and the entry list; check one install step, `SelectExactlyOne`, "Unchanged" + five options, destination `cargo-size-specialty-{id}`, images present, and the file CRCs against the listing `work/specialty-fomod-oracle/specialty-crcs.txt` recorded in step 1 (the old standalone ZIPs no longer exist after step 12's `--force` baseline refresh, so the listing is the only reference; the ship storage and flight files for every multiplier must be identical to the old per-multiplier ZIPs).

Dependencies: step 1 first; steps 2-3 before 5 and 6 (`FomodIdentity` is part of step 2); step 4 before 5 (translations) and 8; step 5 before 6 (the extractor instantiates `SpecialtyFomodWriter`); steps 4, 5 and 6 before 9; steps 7-11 after 6; step 12 after 1 and 6-11; step 13 after 12 (and consumes the step-1 CRC listing and fixture).

## Dependencies
- Step 1 (baseline capture) precedes every source change. Steps 12 and 13 consume it and depend on step 1.
- Extracted X4 game data (via `mistralys/x4-core`) must be present for `composer build` and `composer build:baseline`; it already is for prior plans.
- No new Composer dependency.

## Required Components
Existing, modified:
- `src/Mods/CargoSizesMod/FOMOD/FomodWriter.php`
- `src/Mods/CargoSizesMod/FOMOD/FileCollection.php`
- `src/Mods/CargoSizesMod/Build/CargoSizeExtractor.php`
- `src/Mods/CargoSizesMod/Build/Translation.php`
- `src/Mods/CargoSizesMod/References/ReleaseNotesGenerator.php`
- `config/translations.json`
- Tests: `tests/CargoSizesModTests/SpecialtyPackagingTest.php`, `SpecialtyFomodTest.php`, `ContentXMLRendererTest.php`
- Docs: see Documentation Updates

New:
- `src/Mods/CargoSizesMod/FOMOD/BaseFomodWriter.php` (abstract base writer)
- `src/Mods/CargoSizesMod/FOMOD/FomodIdentity.php` (readonly value object with the constant per-FOMOD values; consumers: `FomodWriter` and `SpecialtyFomodWriter`; a further installer shape adds an identity, not hooks)
- `src/Mods/CargoSizesMod/FOMOD/SpecialtyFomodWriter.php` (per-specialty FOMOD writer)
- `tests/CargoSizesModTests/SpecialtyFomodZipTest.php` (structure of each specialty FOMOD ZIP)

Unchanged and reused: `StepPluginImage.php`, `ContentXMLRenderer.php`, `docs/fomod/specialty-*.jpg`, `BuildParityComparator.php`, `BaselineCapture.php`, `BaselineCommand.php`.

## Assumptions
- The user has not published v3.3.0 (latest git tag is `3.2.0`), so its changelog entries are edited in place.
- Real build multipliers stay 2, 4, 6, 8, 10; fractional multipliers (e.g. `1.5`) must keep working (folder `specialty-{id}_x1.5`).
- The existing placeholder specialty images in `docs/fomod/` are used as is; replacing them with real screenshots is not part of this plan.
- The main FOMOD's specialty steps, folders and destinations stay as they are, so a specialty chosen in the main FOMOD and the same specialty installed from its own FOMOD would both write the same macro; this is documented, not prevented.

## Constraints
- Main FOMOD, category ZIPs and AIO ZIPs must remain unchanged (CRC parity; ModuleConfig.xml compared directly).
- Synchronous file I/O, `declare(strict_types=1)`, typed signatures, exceptions extend `CargoSizeException` (`constraints.md`).
- Specialty storage validation still runs before `writeFiles()` deletes `build/`.
- PHP 8.4, PHPUnit 12 attributes (`#[Group]`), classmap autoloading (`composer dump-autoload` after adding classes).
- No Git write commands, no releases, tags or publishing.

## Out of Scope
- Changing the main FOMOD, the category or AIO ZIPs, or removing specialty steps from the main FOMOD.
- A build flag or compatibility shim for the old standalone specialty ZIPs.
- Real installer artwork for Hyperion and Astrid.
- Changing the parity comparator, its default baseline folder, or the `Misc\...` namespace of `FileCollection`.
- Preventing a user from installing the same specialty from both the main FOMOD and a specialty FOMOD.
- GUI changes.

## Human Actions

| # | Action | When | Why an agent cannot do it |
|---|--------|------|---------------------------|
| 1 | Upload the two new specialty FOMOD ZIPs and remove the old per-multiplier specialty files from the Nexus Mods page and GitHub release (if already uploaded) | After the run | Requires the user's Nexus and GitHub accounts. |
| 2 | Review the generated Nexus description and release notes, then tag and publish v3.3.0 | After the run | Releasing and tagging belong to the user. |

## Acceptance Criteria

- AC-01: A build writes exactly one `cargo-size-fomod-{id}-v{version}.zip` per present specialty ship (currently `hyperion` and `astrid`) into `build/v{ver}-for-v{game}/` and no `cargo-size-specialty-*` ZIP.
- AC-02: Each specialty FOMOD's `fomod/ModuleConfig.xml` is well-formed, has `<requiredInstallFiles>` for `cargo-size-specialty-{id}/content.xml`, exactly one `installStep` holding one `SelectExactlyOne` group, a recommended "Unchanged" option with no files, and one "Optional" option per configured multiplier (in multiplier order) that installs `specialty-{id}_x{N}` into `cargo-size-specialty-{id}`.
- AC-03: Each specialty FOMOD's `cargo-size-specialty-{id}/content.xml` is well-formed, has id `cargo-size-specialty-{id}`, a per-ship name and description in all supported languages (no multiplier in them), priority 91, and the DLC dependencies; labels with XML special characters are escaped.
- AC-04: Each specialty FOMOD's `fomod/info.xml` names the specialty ship and carries the mod version.
- AC-05: For every specialty and multiplier, the storage and flight files inside `specialty-{id}_x{N}/` are byte-identical (CRC) to the ship files of the former standalone ZIPs, as recorded in `work/specialty-fomod-oracle/specialty-crcs.txt` in step 1.
- AC-06: A specialty FOMOD contains only its own ship's files, under `specialty-{id}_x{N}/`, plus `cargo-size-specialty-{id}/content.xml`, `fomod/info.xml`, `fomod/ModuleConfig.xml` and its own `fomod/images/specialty-{id}*.jpg` images (images are skipped when a file does not exist).
- AC-07: The main FOMOD, category ZIPs and AIO ZIPs are unchanged: `composer build:parity` against the step-1 baseline reports only the ten removed standalone ZIPs as `MISSING` and the two new FOMOD ZIPs as `UNEXPECTED`, and the main FOMOD's ModuleConfig.xml equals the reference once example sentences are stripped (specialty option destinations are still `cargo-size-fomod`).
- AC-08: A specialty FOMOD installs next to the main FOMOD, a category ZIP and an AIO ZIP without any file path or extension folder in common.
- AC-09: A third entry in `specialtyShips` yields a third specialty FOMOD with no code change.
- AC-10: A specialty with no collections writes no ZIP, and `FileCollection::getSpecialtyInstancesByID()` never returns an empty bucket, so no specialty FOMOD is written from an empty list; no new error code is introduced.
- AC-11: The release notes footer describes the specialty FOMODs and no longer mentions standalone specialty ZIPs per multiplier.
- AC-12: README, player guide, Nexus template, building docs, manifest documents, AGENTS.md and both changelogs describe the new packaging; no document still promises a standalone specialty ZIP per multiplier.
- AC-13: `composer test` and `composer analyze` pass, and the new baseline `work/baseline-specialty-fomod` is refreshed after verification.

## Testing Strategy
Three layers. (1) Unit and structure tests build specialty FOMODs from stubbed `ShipResult`s through the same reflection helpers the existing specialty tests use, and read the written ZIPs. (2) Regression tests prove the main FOMOD and the category and AIO output are unchanged by the refactor. (3) The real-data build is checked with the parity oracle captured before the change plus direct inspection of the generated installer XML, because parity does not verify installer XML.

## Test Plan

New file `tests/CargoSizesModTests/SpecialtyFomodZipTest.php`:
- `testWritesOneFomodZipPerSpecialtyWithExpectedName` - ZIPs `cargo-size-fomod-hyperion-v{ver}.zip` / `cargo-size-fomod-nomad-v{ver}.zip` exist for two specialties (fixture `tests/files/ship-types/specialty-two.json`), none for an absent one - AC-01, AC-09
- `testModuleConfigHasOneSelectExactlyOneStep` - one `installStep`, one group, `SelectExactlyOne`, "Unchanged" Recommended without files, options in multiplier order, plugin names/descriptions - AC-02
- `testOptionsInstallIntoOwnExtensionFolder` - each `<folder source="specialty-{id}_x{N}" destination="cargo-size-specialty-{id}"/>`; required install file path; fractional multiplier `1.5` yields `specialty-{id}_x1.5` - AC-02, AC-08
- `testContentXmlHasOwnIdNameAndDescription` - ID `cargo-size-specialty-{id}`, name/description contain the label and no multiplier, 91 priority, dependencies present - AC-03
- `testContentXmlEscapesLabel` - label `Ship "A" & <B>` renders valid XML in content.xml, info.xml and ModuleConfig.xml - AC-03, AC-04
- `testInfoXmlNamesTheSpecialty` - info.xml name contains the label and version equals `ModInfo::getVersion()` - AC-04
- `testZipContainsOnlyOwnShipFiles` - every non-`fomod/`, non-content entry starts with `specialty-{id}_x`; no other ship's macro appears; entry count equals files per multiplier x multipliers - AC-06
- `testZipFilesMatchTheCollectionOutput` - storage cargo values (14000 / 28000 / 10500 for 2 / 4 / 1.5) and `accfactors` in the flight file match what the removed standalone ZIP test asserted - AC-05
- `testImagesAreIncludedOnlyForTheOwnSpecialtyAndOnlyWhenTheyExist` - `fomod/images/specialty-hyperion*.jpg` present, nothing for `no-such-ship`, no category images - AC-06
- `testMissingFilesForOneMultiplierOmitsItsOption` - a specialty without files for one multiplier has no option for it - AC-02
- `testGroupingNeverYieldsAnEmptyBucket` - `FileCollection::getSpecialtyInstancesByID()` maps each present specialty to a non-empty list and omits absent ones - AC-10
- `testFomodIdentityCarriesTheSpecialtyValues` - the `SpecialtyFomodWriter` identity yields ZIP path `cargo-size-fomod-{id}-v{ver}.zip`, folder and ID `cargo-size-specialty-{id}`, and name/description translations without a multiplier - AC-01, AC-03
- `testSpecialtyWithoutCollectionsProducesNoZip` - extractor flow writes no ZIP when no specialty collection exists, through the split `registerFomodFile()`/`registerZipFile()` routing - AC-10
- `testSpecialtyFomodCombinesWithMainFomodCategoryAndAioWithoutPathCollisions` - union of install destinations and paths of the specialty FOMOD, the main FOMOD (category + specialty step) and an AIO ZIP shares no extension folder and, apart from the intentional main-FOMOD specialty step, no file path - AC-08

Modified:
- `tests/CargoSizesModTests/SpecialtyPackagingTest.php` - replace `testEverySpecialtyHasOneStandaloneZipPerMultiplier` with `testNoStandaloneSpecialtyZipIsWritten` (no key starting `specialty-` after `writeZIPFiles`, but the FileCollection specialty instances still exist); drop `testSpecialtyContentXMLIsValidAndResolvesTemplates` and `testCargoAndFractionalMultipliersUseTheExistingCeiling` (moved into `SpecialtyFomodZipTest`); change `testCategoryOutputIsUnchangedByASpecialty` to assert the category ZIP entries are identical and no `specialty-*` key exists in either build; remove `testContentXMLEscapesSpecialCharactersInLabels` (moved, using the new translation keys); update `testReleaseNotesFooterDescribesSpecialtyZips` to assert `Specialty FOMODs`, the label, `AIO`, and absence of the old line - AC-01, AC-05, AC-07, AC-11
- `tests/CargoSizesModTests/SpecialtyFomodTest.php` - add `testMainFomodSpecialtyOptionsStillInstallIntoCargoSizeFomod` (destination `cargo-size-fomod`, step names carry the "(n/total)" counter), `testMainFomodModuleConfigIsUnchangedByTheBaseExtraction` (compares the generated main config for a fixed fixture with a stored expected XML under `tests/files/fomod/main-moduleconfig.expected.xml`, example sentences stripped), and keep `testMissingImagesAreSkippedInTheZIP` working through the base members - AC-07
- `tests/CargoSizesModTests/ContentXMLRendererTest.php` - switch the label-escaping test to `TYPE_NAME_SPECIALTY_FOMOD` / `TYPE_DESCR_SPECIALTY_FOMOD` - AC-03
- `tests/CargoSizesModTests/SpecialtyExtractionTest.php` - no change expected; run it and fix only if it asserts standalone ZIP keys - AC-01

New test fixture: `tests/files/fomod/main-moduleconfig.expected.xml` (new directory; generated in step 1 from the pre-refactor `FomodWriter`, never regenerated).

Manual, non-PHPUnit verification (steps 12 and 13): parity verdict and ModuleConfig reference comparison against the step-1 baseline, and direct reading of both generated specialty ZIPs - AC-05, AC-07, AC-13.

## Documentation Updates
- `README.md` (L15, L39) - specialty ships come as small installer ZIPs, one per ship, to add on top of an AIO or category ZIP.
- `docs/player-guide.md` ("Specialty ships" section) - replace the per-multiplier ZIP text with the specialty FOMODs: names, the exclusive Unchanged/multiplier choice, installing next to the AIO, and the warning not to select the same ship in the main FOMOD and in its specialty FOMOD.
- `docs/nexus-description.bbcode.tpl` (L22-L24) - "offered as separate downloads" becomes the specialty installer description. `docs/nexus-description.bbcode` is generated and gitignored: do not edit it by hand.
- `docs/building.md` - update the parity section (L205-L228: standalone ZIPs now `MISSING` against pre-change baselines, the two FOMOD ZIPs `UNEXPECTED`, how to take the new baseline `work/baseline-specialty-fomod`), "Specialty ships in the FOMOD installer" (add the specialty FOMOD ZIPs, naming, folder and content ID), and the image section (images are shipped in both the main FOMOD and the ship's own FOMOD).
- `docs/agents/project-manifest/data-flows.md` - Step 8 (specialty FOMOD generation after the main FOMOD), Step 10 ("Specialty ZIPs" block replaced by the specialty FOMOD flow, ownership paragraph rewritten, `registerOverrideFile()` routing), version history.
- `docs/agents/project-manifest/file-tree.md` - add `BaseFomodWriter.php`, `FomodIdentity.php`, `SpecialtyFomodWriter.php`, `SpecialtyFomodZipTest.php`, `tests/files/fomod/main-moduleconfig.expected.xml`; update `FomodWriter`/`FileCollection` comments, the counts table, the `SpecialtyPackagingTest` description, version history and date.
- `docs/agents/project-manifest/public-api.md` - `BaseFomodWriter`, `FomodIdentity` and `SpecialtyFomodWriter` signatures, `FomodWriter` now extends the base, `FileCollection` (`getOutputFolderName()` removed, `getSpecialtyInstancesByID()` added), `CargoSizeExtractor` (`getSpecialtyZipKey()` removed), `Translation` constants.
- `docs/agents/project-manifest/tech-stack.md` - "9. FOMOD Installer Generation": base writer plus main and specialty writers; version and date.
- `docs/agents/project-manifest/constraints.md` - output rule that specialties have no standalone ZIP and each present specialty has its own FOMOD ZIP, version and date.
- `docs/agents/project-manifest/README.md` - FOMOD system class count and statistics, version history.
- `AGENTS.md` - version history row (v1.7) noting the specialty FOMOD packaging; the baseline guidance mentions the new baseline folder where relevant.
- `changelog.md` - v3.3.0 (edit in place): rewrite the intro and the "standalone ZIP per multiplier" lines, add an entry that the specialty FOMODs replace the per-multiplier specialty ZIPs, each installs into its own folder and can be combined with the AIO, and note for early adopters that the old `cargo-size-specialty-{id}-{N}x` extensions should be uninstalled.
- `changelog-builder.md` - v1.5.0 (edit in place): specialty ships now build into one FOMOD ZIP per ship, new `BaseFomodWriter`/`FomodIdentity`/`SpecialtyFomodWriter`, new translation keys, the old standalone specialty build removed, release notes describe the specialty FOMODs.

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| **The base-class extraction silently changes the main FOMOD.** | Baseline captured before any edit (step 1), parity shows no category/AIO/main-FOMOD difference, plus a direct ModuleConfig.xml comparison against the reference and a stored expected-XML unit test (parity allow-lists ModuleConfig.xml). |
| **Specialty files differ from the old standalone ZIPs.** | AC-05 oracle: CRC comparison against the listing `work/specialty-fomod-oracle/specialty-crcs.txt` recorded in step 1 (outside the baseline folder, so the `--force` refresh cannot delete it) and a unit test for cargo values and flight data. |
| **Both the main FOMOD (specialty step) and a specialty FOMOD installed for the same ship write the same macro (priority 91 both).** | Documented in the player guide and changelog; the folders differ, so nothing is overwritten on disk. Not prevented (out of scope). |
| **Users who installed the old `cargo-size-specialty-{id}-{N}x` extension keep it next to the new one.** | Changelog note to uninstall them; no consumers are expected yet, per the user's decision. |
| **X4 handles an unversioned content ID differently from the main FOMOD's versioned ID.** | The category and AIO ZIPs already use unversioned IDs (`cargo-size-{key}`); the new IDs follow that proven pattern. |
| **An empty collection list reaches `SpecialtyFomodWriter` through a future caller.** | The writer would emit a valid FOMOD with only the "Unchanged" option, which is harmless; the grouping invariant is covered by `testGroupingNeverYieldsAnEmptyBucket`. |
| **Reflection-based tests break when members move to the base class.** | Members stay `protected`, not `private`; the affected tests are in the Test Plan and run in step 12. |
| **Old baselines (`work/baseline-ship-types`, `work/baseline-specialty-rework`) now report ten `MISSING` ZIPs.** | Expected and documented in `docs/building.md`; refactors use `work/baseline-specialty-fomod`. |
| **Missing extracted game data blocks the baseline step.** | Step 1 fails fast with a clear report; no source edit starts without the baseline. |

## Recommended Workflow
- **Workflow:** ledger
- **Rationale:** The change reshapes a shared writer into a base class with two subclasses, rewires build routing, and touches tests and a large documentation set, so it benefits from separate implementation, QA and review stages and an early dedicated baseline-capture work package.
