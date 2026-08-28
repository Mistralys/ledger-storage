# Plan

## Summary

Add a warn-only, build-time guardrail that flags an oversized `personas/changelog.md` entry
before it lands — the same failure mode `scripts/lib/philosophy-tone.js` was built to catch for
Operating Philosophy tone drift, but for changelog verbosity. A new pure-function module,
`scripts/lib/changelog-size-check.js`, inspects only the newest (top-of-file) changelog entry and
warns when it exceeds mechanical line/bullet/sentence thresholds calibrated against this
workspace's real history — the ~33-line/~20-bullet `v3.31.0` entry (legitimate) and the
323-line/~60-bullet pre-condensed `v3.32.0` draft (the violation this check exists to catch). The
check is wired into `scripts/build-personas.js`'s existing unconditional warning section, so it
runs automatically both during `node scripts/cli.js build-maintain` and during the pre-commit
hook's `node scripts/build-personas.js --check` step — no new CLI command or `.githooks/pre-commit`
edit is required.

## Architectural Context

`scripts/build-personas.js` is the thin wrapper that delegates the actual persona-file assembly to
`@mistralys/persona-builder`, but it also owns a series of workspace-specific validation/lint
blocks that run around that delegation:

- Two **hard-fail** blocks that always run (`CHECK` or not): the `{{agent_slug_*}}` cross-reference
  validator (inline in `build-personas.js`) and `validateInsightFieldsInDirs()` from
  `scripts/lib/insight-validation.js`.
- One **warn-only** block that always runs: `checkPhilosophyToneInDirs()` from
  `scripts/lib/philosophy-tone.js`, scanning all three suites' `src/content/` directories plus
  `personas/shared/partials/`.
- A version-sync step that syncs `personas/package.json` from the first `## v` heading in
  `personas/changelog.md` — but this one is gated `if (!CHECK)` (real builds only).

Every one of these lint blocks follows the same shape: read input with `fs`, call a pure
`check*()`/`validate*()` function imported from `scripts/lib/`, and print a formatted
`console.warn`/`console.error` block if the result is non-empty. `scripts/check-version-sync.js`
is architecturally distinct — it is a standalone top-level script (own shebang, own
`process.exit` calls) invoked as its own line in `.githooks/pre-commit`, not through
`build-personas.js`, and it has no `scripts/lib/` extraction or test file.

`personas/changelog.md` is documented in root `AGENTS.md` → Changelog Convention (rule 8) as
summary-only: each persona already carries a full YAML `changelog:` field with rationale, so this
file should contain one outcome-oriented bullet per affected persona/theme, no mechanism or
rationale detail. Nothing currently enforces this mechanically; the `v3.32.0` entry grew to 323
lines / ~60 bullets before a manual condense brought it to the current 21 lines / 9 bullets.

## Approach / Architecture

Introduce `scripts/lib/changelog-size-check.js` as a new pure-function module, structurally
parallel to `scripts/lib/philosophy-tone.js`:

- `extractLatestChangelogEntry(markdown)` — locates the first `^##\s+v\d+\.\d+\.\d+` heading (the
  same "first heading = newest entry" convention `check-version-sync.js`'s
  `readChangelogVersion()` already relies on), and returns its version string, 1-based start/end
  line numbers, and its body lines (trimmed of trailing blank lines, stopping at the *second*
  version heading or EOF). Returns `null` when no version heading exists.
- `checkChangelogEntrySize(markdown, filename, options = {})` — calls the extractor, then applies
  three mechanical checks against the single newest entry only:
  1. **Total line count** of the entry vs. `MAX_ENTRY_LINES`.
  2. **Bullet count** — top-level lines matching `^-\s+` (indented continuation lines from
     ~100-char wrapping are folded into their parent bullet's text, not counted separately) vs.
     `MAX_BULLETS`.
  3. **Sentences per bullet** — each bullet's folded text is split into sentences using the same
     quote/inline-code-stripping approach as `philosophy-tone.js`'s `sentences()` helper (a fresh,
     local copy — no cross-module import, keeping the two lint modules independent), compared
     against `MAX_SENTENCES_PER_BULLET`.
  Returns an array of warning strings (`[]` = clean), each formatted `${filename}:${line}: ...`
  matching `philosophy-tone.js`'s message shape.
- Thresholds are named exported constants (`MAX_ENTRY_LINES`, `MAX_BULLETS`,
  `MAX_SENTENCES_PER_BULLET`) with `options` overrides for test injection, following the same
  "constants + options override" shape used elsewhere in `scripts/lib/`.

Wire this into `scripts/build-personas.js` as a new, final, unconditional block (after the existing
philosophy-tone block), reading `personas/changelog.md` directly and printing a `[WARN]` block with
a trailing guidance paragraph — the same shape as the philosophy-tone integration. No `CHECK`/
`STRICT` gating: the check always runs, and always warns (never fails the build), matching the
task's stated inclination and the philosophy-tone precedent for heuristic content-quality checks.

## Rationale

- **Warn-only, not hard-fail:** A mechanical line/bullet/sentence count cannot judge prose quality
  — a legitimate large release (e.g. `v3.31.0` at 33 lines / ~20 bullets) can be genuinely
  multi-persona without being verbose, while a small entry could still smuggle in rationale detail
  within few, long bullets. `check-version-sync.js`'s hard-fail model fits a binary, unambiguous
  fact (two numbers matching); this is a subjective quality signal, which is exactly what
  `philosophy-tone.js` was designed for. Failing the build on a heuristic would force false-positive
  overrides and erode trust in the guardrail, whereas surfacing it as a warning lets the author (or
  a reviewing persona) make the final call, same as tone drift today.
- **Scope to the newest entry only, not the whole file:** Historical entries are immutable and
  several already exceed a "9 bullets" ideal (e.g. `v3.31.0`, `v3.26.0`) without being wrong for
  their moment in time — re-flagging them on every build would be permanent, unactionable noise.
  Scoping to the first heading mirrors `check-version-sync.js`'s existing convention and matches
  the actual failure mode: catching an entry that is *about to land*, not auditing history.
- **Wire into `build-personas.js`, not a new script or hook line:** `build-personas.js --check` is
  already the first line of `.githooks/pre-commit`, so hooking in there gives pre-commit coverage
  for free. A new standalone script (à la `check-version-sync.js`) would need its own
  `.githooks/pre-commit` line and its own `scripts/cli.js` command to reach parity — extra wiring
  with no benefit, since this check is a content lint (needs to parse the changelog body) and not a
  fact comparison (which is what justifies `check-version-sync.js` living outside `build-personas.js`
  in the first place).

## Considered Alternatives

| Decision | Chosen Shape | Alternatives Considered | Trade-Off Summary |
|----------|--------------|--------------------------|--------------------|
| Enforcement strength | Warn-only (heuristic), never fails the build | Hard-fail like `check-version-sync.js` | A hard line/bullet ceiling would block legitimate large multi-persona releases (`v3.31.0` is already 33 lines) on a purely mechanical count; warning preserves author judgment while still surfacing the signal, per the task's own stated inclination. |
| Integration point | New block inside `scripts/build-personas.js`'s existing unconditional warning section | (a) Standalone `scripts/check-changelog-size.js` + new `.githooks/pre-commit` line + new `scripts/cli.js` command, mirroring `check-version-sync.js`; (b) shell/grep logic added directly to `.githooks/pre-commit`, mirroring the existing "changelog drift" advisory | (a) adds three new wiring points for zero added coverage, since `build-personas.js --check` already runs pre-commit. (b) can only see staged *file names*, not content — insufficient to count lines/bullets/sentences, and isn't unit-testable, unlike a `scripts/lib/` module. |
| Check scope | Only the first (newest) `## v` entry in `personas/changelog.md` | Scan every entry in the file every build | Several legitimate historical entries (`v3.31.0`, `v3.26.0`) already exceed an ideal size; scanning all of them would produce permanent, unactionable warnings. Scoping to the newest entry matches the actual failure mode and mirrors `check-version-sync.js`'s "first heading" convention. |
| Threshold basis | Three mechanical counts: entry line count, bullet count, sentences-per-bullet | Single "max lines" count only | A single line-count ceiling can be gamed by cramming many short bullets or one long paragraph; combining all three catches verbosity that manifests as either more bullets *or* longer, multi-sentence bullets, matching the two ways the real `v3.32.0` violation grew (both bullet count and per-bullet detail). |

## Pattern Alignment

- Follows `scripts/lib/philosophy-tone.js`'s exact module shape: pure functions, no `fs` writes, no
  `process.exit`, single-file + batch-friendly signatures, warning strings formatted
  `${filename}:${line}: ...`.
- Follows `scripts/build-personas.js`'s established pattern of appending a new, unconditional,
  scoped `{ ... }` block for each new lint check, placed after the existing blocks, printing a
  `[WARN]` header plus a fixed guidance paragraph.
- Departs from `scripts/check-version-sync.js`'s standalone-script-with-`process.exit` shape
  deliberately — that shape is reserved for hard, mechanical fact comparisons (changelog version
  vs. manifest version), not prose-quality heuristics. Using it here would require the check to
  either always fail (wrong, per Rationale) or silently swallow its own warnings (no
  standalone-script precedent exists for a warn-and-continue exit code in this codebase).
- Does **not** add an entry to the `personas/docs/agents/project-manifest/` manifest — confirmed
  (via search) that `philosophy-tone.js` and `insight-validation.js` are not referenced anywhere in
  that manifest either; internal `build-personas.js` lint blocks are documented exclusively in root
  `AGENTS.md`'s "Root-Level Tooling" table. This plan follows that same precedent rather than
  introducing a new documentation surface for build-time lints.

## Detailed Steps

1. Create `scripts/lib/changelog-size-check.js`:
   - Export `MAX_ENTRY_LINES = 60`, `MAX_BULLETS = 25`, `MAX_SENTENCES_PER_BULLET = 2` as named
     constants.
   - Implement `extractLatestChangelogEntry(markdown)` — split into lines, find the first
     `^##\s+v\d+\.\d+\.\d+` heading, capture its version number, and collect lines up to (but not
     including) the next such heading or EOF, trimming trailing blank lines. Return
     `{ version, startLine, endLine, lines }` (1-based line numbers) or `null` if no heading found.
   - Implement an internal bullet collector that walks the entry's body lines (skipping the
     heading line itself), starting a new bullet on each `^-\s+(.*)$` match and folding
     subsequent non-bullet, non-blank lines into the current bullet's text (continuation-line
     wrapping) until the next bullet, a blank line, or the end of the entry. Track each bullet's
     starting line number for warning messages.
   - Implement a local `sentences(text)` helper (self-contained copy of the approach in
     `philosophy-tone.js`: strip inline code spans and quoted spans, then split on
     `/(?<=[.!?])\s+/`) — do not import it from `philosophy-tone.js`, keeping the two lint modules
     independent per Pattern Alignment.
   - Implement `checkChangelogEntrySize(markdown, filename, options = {})`: call the extractor; if
     `null`, return `[]`. Otherwise check entry line count, bullet count, and per-bullet sentence
     count against the (optionally overridden) thresholds, pushing one warning string per
     violation. Bullet-count and line-count violations reference the entry's `startLine`;
     sentence-count violations reference the specific bullet's line number.
2. Add a new final block to `scripts/build-personas.js` (after the existing philosophy-tone
   block), structured like it:
   - Import `checkChangelogEntrySize` from `./lib/changelog-size-check.js` at the top of the file,
     alongside the existing `checkPhilosophyToneInDirs` import.
   - Read `personas/changelog.md` (guard with `fs.existsSync` first), call
     `checkChangelogEntrySize(text, 'personas/changelog.md')`, and if warnings are non-empty print
     a `[WARN]` header, each warning line, and a trailing guidance paragraph that cites AGENTS.md's
     Changelog Convention rule 8 (summary-only, one line per persona/theme, no rationale) and
     points at the persona's own integrated changelog as the place for full detail.
   - Run this block unconditionally (no `if (CHECK)` guard), same as the philosophy-tone block.
3. Create `scripts/tests/changelog-size-check.test.js`, mirroring
   `scripts/tests/philosophy-tone.test.js`'s structure (in-memory fixtures via a small helper,
   `describe`/`it` blocks per exported function) — see Test Plan for the specific cases.
4. Add a new row to root `AGENTS.md`'s "📊 Project Statistics" → "Root-Level Tooling" table for
   `scripts/lib/changelog-size-check.js`, in the same prose style as the existing
   `scripts/lib/philosophy-tone.js` row (what it exports, where it's wired in, warn-only
   rationale, and that it is scoped to the newest entry only). Apply the same addition to the
   generated `CLAUDE.md` mirror is **not** done by hand — flag it for regeneration instead (see
   Documentation Updates).
5. Optionally append a short parenthetical to Changelog Convention rule 8 in root `AGENTS.md`
   noting that this is now partially automated (warn-only, newest-entry-only) — keep to one
   clause, do not restate the rule.
6. Add a `Build:` bullet to the next `personas/changelog.md` release entry describing the new
   checker, following the file's own summary-only convention (one outcome-oriented line, no
   mechanism detail) — the same treatment `v3.32.0` gave the philosophy-tone checker's own
   addition ("Build: Added a philosophy tone checker that flags imperative-voice principles
   build-wide.").
7. Run `node scripts/build-personas.js --check` from the workspace root and confirm the new block
   executes without warnings against the current (already-condensed) `v3.32.0` entry, then
   temporarily verify it *does* warn against a synthetic oversized entry (manual smoke test, not
   committed).

## Dependencies

- None beyond what already exists in the workspace (`fs`, `path` — both already used by
  `philosophy-tone.js`). No new npm packages.

## Required Components

- New file: `scripts/lib/changelog-size-check.js`
- New file: `scripts/tests/changelog-size-check.test.js`
- Modified file: `scripts/build-personas.js` (new import + new final warning block)
- Modified file: `AGENTS.md` (root) — Root-Level Tooling table row, optional rule-8 annotation
- Modified file: `personas/changelog.md` — one new `Build:` bullet in the next release entry

## Assumptions

- The convention that the newest changelog entry is always the first `## v` heading in the file
  continues to hold (verified true for all 72 current entries, and already relied upon by
  `check-version-sync.js`).
- No nested/sub-bullets exist under top-level changelog bullets (verified across sampled entries);
  the bullet collector does not need to handle multi-level lists.
- `--strict` mode (`STRICT` in `build-personas.js`) is not extended to elevate this check to a
  hard failure — it currently has no effect on `philosophy-tone.js` either, and this plan
  preserves that asymmetry rather than introducing new `STRICT` behavior as a side effect.

## Constraints

- Must not modify `.githooks/pre-commit` — coverage is already achieved via the existing
  `build-personas.js --check` line.
- Must not fail the build under any circumstances (no `process.exit` in the new module or its
  call site) — this is a hard requirement carried over from the task's stated inclination and the
  `philosophy-tone.js` precedent.
- Must not hand-edit `CLAUDE.md` — it is a generated mirror of `AGENTS.md`.
- Scoped to `personas/changelog.md` only — `mcp-server/changelog.md` and `orchestrator/changelog.md`
  are not summary-only in the same sense (per AGENTS.md Changelog Convention) and must not be
  touched by this check.

## Out of Scope

- Enforcing the "≤ 100-char lines" house-style rule (a separate, unrelated formatting convention
  already stated in AGENTS.md rule 5) — not requested and not part of the size/verbosity failure
  mode described in the task.
- Any check on `mcp-server/changelog.md` or `orchestrator/changelog.md`.
- Elevating this check to a hard failure, or adding a `--strict`-gated fail mode — explicitly
  deferred; can be revisited later if the warn-only version proves consistently ignored.
- A `scripts/cli.js` command or `.githooks/pre-commit` line dedicated to this check — intentionally
  avoided per the Considered Alternatives analysis.
- Auto-fixing or auto-condensing an oversized entry — the check only warns; condensing remains a
  manual (or persona-assisted) editorial task.

## Acceptance Criteria

- `node scripts/build-personas.js --check` (and a real build) runs the new check unconditionally
  and prints no warnings against the current `personas/changelog.md` (its newest entry, `v3.32.0`,
  is already within thresholds).
- Feeding the module a synthetic entry shaped like the pre-condensed `v3.32.0` draft (many bullets,
  long multi-sentence bodies) produces at least one warning per violated threshold (line count,
  bullet count, and/or sentences-per-bullet).
- Historical entries other than the first are never referenced in any warning output, regardless
  of their own size.
- `npx vitest run scripts/tests/changelog-size-check.test.js` passes.
- No existing test in `scripts/tests/` regresses (`npx vitest run scripts/tests/`).
- The build never exits non-zero because of this check alone.

## Testing Strategy

Pure unit tests against the exported functions using in-memory fixture strings, exactly matching
`scripts/tests/philosophy-tone.test.js`'s approach (no file I/O, no CLI invocation in tests). Cover
the extractor in isolation, then the combined checker's three threshold dimensions, including
boundary values (exactly at the max = no warning; one over = warning) and the "only the newest
entry matters" scoping rule.

## Test Plan

- `scripts/tests/changelog-size-check.test.js` — `extractLatestChangelogEntry`: returns `null` for
  a markdown string with no `## v` heading — covers the "no entry found" guard (Acceptance
  Criterion: never throws/warns on malformed input).
- `scripts/tests/changelog-size-check.test.js` — `extractLatestChangelogEntry`: returns the first
  entry's version, line range, and body when multiple `## v` headings are present — covers the
  "scope to newest entry only" acceptance criterion.
- `scripts/tests/changelog-size-check.test.js` — `extractLatestChangelogEntry`: correctly excludes
  a second, larger historical entry from the returned body — covers "historical entries never
  referenced" acceptance criterion.
- `scripts/tests/changelog-size-check.test.js` — `checkChangelogEntrySize`: an entry at exactly
  `MAX_ENTRY_LINES` produces no line-count warning; one line over produces exactly one — covers
  the line-count threshold boundary.
- `scripts/tests/changelog-size-check.test.js` — `checkChangelogEntrySize`: an entry with exactly
  `MAX_BULLETS` bullets produces no bullet-count warning; one bullet over produces exactly one —
  covers the bullet-count threshold boundary.
- `scripts/tests/changelog-size-check.test.js` — `checkChangelogEntrySize`: a bullet with exactly
  `MAX_SENTENCES_PER_BULLET` sentences produces no warning for that bullet; one sentence over
  produces exactly one, referencing that bullet's own line number — covers the
  sentences-per-bullet threshold and per-bullet line attribution.
- `scripts/tests/changelog-size-check.test.js` — `checkChangelogEntrySize`: a wrapped
  (continuation-line) bullet is folded into one bullet, not counted as two — covers the
  "~100-char wrapping doesn't inflate bullet count" case observed in real entries (e.g. the
  Recipe Curator bullet in `v3.24.0`).
- `scripts/tests/changelog-size-check.test.js` — `checkChangelogEntrySize`: a realistic clean entry
  (shaped like the current `v3.32.0`, 9 single-sentence bullets) produces `[]` — covers the
  "no false positives on the target shape" acceptance criterion.
- `scripts/tests/changelog-size-check.test.js` — `checkChangelogEntrySize`: `options` overrides
  (`maxLines`, `maxBullets`, `maxSentencesPerBullet`) take effect — covers testability/tunability
  without touching the exported defaults.

## Documentation Updates

- `AGENTS.md` (root) → "📊 Project Statistics" → "Root-Level Tooling" table: add one new row for
  `scripts/lib/changelog-size-check.js`, prose-matching the existing `philosophy-tone.js` row
  (exports, wiring point in `build-personas.js`, warn-only rationale, newest-entry-only scope).
- `AGENTS.md` (root) → "📝 Changelog Convention" → rule 8: optionally append a short clause noting
  automated warn-only support now exists (do not restate the rule; one clause only).
- `personas/changelog.md`: add one `Build:` bullet to the next release entry describing the new
  checker (outcome-only, matching the file's own enforced convention).
- `CLAUDE.md` (root): **not** hand-edited — flag for regeneration via `node scripts/cli.js
  ctx-generate` whenever `AGENTS.md` next gets rebuilt; not a hard blocker for this plan's
  completion since CLAUDE.md regeneration is already a documented, separate workspace-maintenance
  step.
- `personas/docs/agents/project-manifest/*.md`: no update — confirmed via research that
  `build-personas.js`'s internal lint blocks (including `philosophy-tone.js` and
  `insight-validation.js`) are not documented there; this plan follows that existing precedent.
- Root `README.md`: no update — confirmed it does not duplicate the Root-Level Tooling table.

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| **Thresholds are still arbitrary and may false-positive on a legitimately large but well-summarized release.** | Warn-only design means a false positive costs one line of console noise, not a blocked commit; thresholds are named constants with `options` overrides, making a future recalibration a one-line change plus a test update. |
| **The naive sentence splitter (regex on `.!?` boundaries) may miscount sentences containing abbreviations, decimals, or version numbers (e.g. "v3.2").** | `philosophy-tone.js`'s existing `sentences()` helper already ships with this same limitation in production and has proven acceptable as a heuristic; the new local copy inherits the same known, accepted trade-off — document it in a one-line code comment rather than building a full sentence tokenizer. |
| **A future contributor might expect this check to also run as a standalone `scripts/cli.js` command, since `check-version-sync.js` has one.** | Documented explicitly in Considered Alternatives and Out of Scope why no standalone command was added; the `AGENTS.md` tooling-table row will state the wiring point (`build-personas.js`) so the absence is discoverable, not silent. |
| **Bullet-folding logic (merging wrapped continuation lines) could misfire on an edge case not present in current history (e.g. a bullet followed immediately by a sub-list).** | No sub-lists exist anywhere in the current 72-entry history (verified in research); the Test Plan includes an explicit wrapped-line fixture. If a future entry introduces a sub-list, the warn-only nature means the worst case is a miscount in a warning message, not a build failure. |
