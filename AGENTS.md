# AGENTS.md

## Project Manifest — Start Here!

This repository's canonical documentation is the [project manifest](docs/agents/project-manifest/README.md). Read it before touching anything under `store/`.

| Document | Contents |
|---|---|
| [README.md](docs/agents/project-manifest/README.md) | Manifest index — what this repository is, and why some documents (tech-stack, api-surface) don't exist here. |
| [file-tree.md](docs/agents/project-manifest/file-tree.md) | Annotated directory structure — what each folder and file kind under `store/` holds. |
| [constraints.md](docs/agents/project-manifest/constraints.md) | Data ownership, commit conventions, naming rules, and how to work here without access to the `ai-insights` workspace. |
| [curation-log.md](docs/agents/project-manifest/curation-log.md) | Standing decisions behind the manifest's scope, and the dated history of curation passes. |

### Ingestion Path

1. Read `README.md` to understand the manifest's scope.
2. Read `constraints.md` — mandatory before touching any file under `store/`.
3. Consult `file-tree.md` to find where a given kind of file lives.
4. Read the Commit Guide below before committing anything.

## Repository Overview

This repository (`ledger-storage`) is a data store, not a code project. It holds
AI Insights project data, knowledge files and repository registrations, plus the
Parallelizer tool's workspace definitions under `workspaces/` — see
`file-tree.md` in the manifest above for the full annotated layout.

## Manifest Maintenance Rules

| Change Made | Documents to Update |
|---|---|
| A new top-level file or folder kind appears under `store/` | `file-tree.md` |
| The storage layout version changes (e.g. a `.migration-state.json` bump) | `file-tree.md`, `constraints.md` |
| A new commit label, verb, or grouping rule is adopted | This file's Commit Guide (the manifest's `constraints.md` defers to it, not the reverse) |
| A new standing decision is made about the manifest's own scope (e.g. adding a `tech-stack.md`) | `curation-log.md` |

## Efficiency Rules

| What You Need | Search Here First |
|---|---|
| Where a file or folder lives under `store/` | `file-tree.md` |
| Whether you may edit or hand-modify something | `constraints.md` |
| Why a document (tech-stack, api-surface, data-flows) is missing from the manifest | `curation-log.md` |

## Failure Protocol

| Scenario | Action | Priority |
|---|---|---|
| An unfamiliar file or folder appears under `store/`, outside the patterns in `file-tree.md` | Use the most conservative interpretation. Ask before restructuring or deleting anything. | MUST |
| A file that `constraints.md` marks as generated (e.g. `project-ledger.json`, `.meta.json`) appears to need a hand edit | Do not edit it directly. Flag the desynchronization risk and ask how to proceed. | MUST |
| The manifest is silent on a situation not covered by `file-tree.md` or `constraints.md` | Flag the gap. Do not invent a convention — draft one for review instead. | MUST |
| A change cannot be validated against the schemas that produce this data (no `ai-insights` workspace access) | Proceed with the most conservative reading of `constraints.md`, and note the limitation. | SHOULD |

## Commit Guide

Derived from the existing commit history.

### Format

```
{Label}: {Short description}.
```

- Single-line subject, 72 characters or fewer, ending with a period.
- No body; no plan references.
- Optional sub-scope after the label with the tool name, e.g.
  `Projects: SLOK: Added projects.`
- Agent-created commits end with the attribution trailer required by the
  session (e.g. `Co-Authored-By: ...`).

### Labels

| Label | Use for |
|---|---|
| `Projects` | Changes under `store/<tool>/…` (project folders, `.meta.json`) |
| `Knowledge` | `store/.knowledge/*-insights.json` |
| `Repos` | `store/.repositories.json` |
| `Tasks` | `store/.tasks/tasks.json` |
| `Workspaces` | `workspaces/**` (Parallelizer workspace settings and custom workspace files) |

### Verbs

- `Imported {Name}` – bulk migration of an existing tool's data.
- `Added {Name} projects` – new project folders.
- `Updated …`, `Archived older projects`, `Upgraded ids to UUIDs` – later changes.

### Grouping Rules

- One commit per data domain: projects, knowledge, repos, tasks and workspaces are never mixed.
- One commit per tool's project set.
- Register a repository (`Repos:`) before adding its projects.

### Avoid

- Typos (e.g. `Inisghts`) and double spaces after the colon.
- Unlabeled messages such as `Create …` or `Update README.md` (GitHub web UI defaults).
- Inconsistent naming: use `App Framework` and `AI Insights` the same way every time.
- Merge commits caused by committing on the remote's web UI.
