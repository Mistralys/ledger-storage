# Curation Log

Why this manifest looks the way it does, and when it was last verified.
Read freely — Standing Decisions explains the deliberate gaps and conventions.
Written by the Manifest Curator only; no other agent edits this file.

## Standing Decisions

| Date | Decision | Rationale |
|---|---|---|
| 2026-09-30 | No `tech-stack.md` or `api-surface.md` are maintained for this manifest. | The repository is a pure data store — no runtime, no source code, no public API to describe. Requested as a "minimal manifest" by the user. |
| 2026-09-30 | No separate `data-flows.md` is maintained. | Provenance (which AI Insights component writes which file) is covered inline in `file-tree.md` and under Data Ownership in `constraints.md`, judged sufficient for the minimal scope requested. |

## History

### 2026-09-30 · Create · Curator v1.6.2

**Scope:** Whole manifest (README.md, file-tree.md, constraints.md, curation-log.md)
**Commit:** 7c894b3e67e98f77aed77dc91e3797854a5b5850
**Changes:** Created the manifest from scratch: a README index, an annotated file
tree of `store/`'s per-repository/per-project layout, constraints covering data
ownership, commit conventions, and naming, and this log.
**Notes:** No `context.yaml` present at the repository root — CTX delegation does
not apply. The reverted-decision search ran over the repository's full (short,
linear) git history, since no prior log entry existed to bound it; it found no
reverts touching `store/.repositories.json`, `store/.migration-state.json`,
`AGENTS.md`, or `README.md`, so nothing was folded into `constraints.md` from it.
