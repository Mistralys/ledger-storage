# Project Manifest — Ledger Storage

This is the canonical map of the `ledger-storage` repository for AI agents. Read
this before touching anything under `store/`.

## What This Repository Is

`ledger-storage` is a **data store, not a code project**. It holds workflow
support files for the [AI Insights](https://github.com/Mistralys/ai-insights)
agentic development system: project ledgers, repository-level knowledge, and
orchestrator run logs for every repository the AI Insights workflow has been used
on. Nothing under `store/` is written by hand — it is produced by the AI Insights
MCP server, GUI, and Python orchestrator running in a *separate* workspace
(`ai-insights`), which may not be checked out alongside this repository.

A second, unrelated area, `workspaces/`, holds the workspace settings and custom
workspace file definitions of the Parallelizer workspace management tool.

Because agents (particularly the Git Committer) may work in this repository in
isolation, with no access to the `ai-insights` codebase that produces this data,
this manifest exists to explain what each file and folder represents without
requiring that context.

## Documents

| Document | Contents |
|---|---|
| [file-tree.md](file-tree.md) | Annotated directory structure — what each folder and file kind holds. |
| [constraints.md](constraints.md) | Conventions this repository follows: what agents may and may not do to the data here. |
| [curation-log.md](curation-log.md) | Standing decisions and the dated history of manifest curation passes. |

There is no `tech-stack.md` or `api-surface.md` in this manifest — the
repository contains no runtime, no source code, and no public API to describe.
See `curation-log.md` for the standing decision behind this omission.

## See Also

- [../../../AGENTS.md](../../../AGENTS.md) — the Git commit guide (labels, format, grouping rules) for this repository.
