# File Tree — Ledger Storage

Annotated directory structure. Generated data folders that repeat the same shape
for every registered repository or project are shown once, as a pattern, rather
than listing each of the (constantly growing) actual instances.

```
ledger-storage/
├── AGENTS.md              — Git commit guide: labels, format, grouping rules for this repo.
├── CLAUDE.md              — Includes AGENTS.md for Claude Code.
├── README.md              — One-paragraph project overview.
├── LICENSE
├── .claude/
│   └── agent-memory/      — Per-agent scratch/memory folders (e.g. `git-committer/`,
│                            `agents-md-curator/`), created on demand when an agent
│                            works in this repo standalone via Claude Code.
├── workspaces/            — Workspace definitions written by the Parallelizer
│   │                        workspace management tool (see below).
│   └── .workspace/
│       ├── store.json         — Store descriptor (`Kind: "paralizer-store"`, `Id`, `Name`,
│       │                        `Description`, `SchemaVersion`).
│       └── projects/
│           └── {project-id}/
│               ├── project.json       — One workspace project: its `Repositories` and its
│               │                        `Workspaces` (e.g. `STABLE`, `DEV`), each with
│               │                        descriptions, timestamps and optional `CustomFiles`
│               │                        definitions.
│               └── workspace-files/
│                   └── {WORKSPACE}/{custom-file-id}/
│                                  — Content of a custom workspace file defined in
│                                    `project.json` (e.g. `.ai-insights-workspace.json`).
└── store/                 — The data store itself. Everything below is generated.
    ├── .repositories.json     — Registry of every repository known to AI Insights:
    │                            `id` (the folder name used under `store/`), `label`,
    │                            `folder_names` (aliases matching a working-copy directory
    │                            name to an `id`), and a `vision` block (short/mid/long-term
    │                            goals for that repository).
    ├── .migration-state.json  — Marks the storage layout version (`storage_version: 2` =
    │                            per-repository namespaced layout, i.e. one folder per
    │                            registered `id` under `store/`, each holding its own
    │                            project folders).
    ├── .tasks/
    │   └── tasks.json             — Cross-repository task list managed by AI Insights:
    │                                `version`, `last_updated`, and a `tasks` array (each
    │                                with `id`, `text`, `tags`, `priority`, `completed`,
    │                                `reference`, `color`, and timestamps).
    ├── .knowledge/
    │   ├── global-insights.json     — Cross-repository insights (`scope: "global"`).
    │   └── {repo-id}-insights.json  — Insights scoped to one repository
    │                                  (`scope: "repository"`); one file per repository
    │                                  that has any recorded.
    └── {repo-id}/             — One folder per registered repository, named after its
        │                       `.repositories.json` `id` (e.g. `ai-insights/`, `cli-menu/`).
        └── {slug}/            — One folder per project/plan run, named after the plan's
            │                    date-prefixed slug (e.g. `2026-09-28-agent-picker-resume-entry/`).
            │                    A rework of an existing project appends `-rework-{N}`.
            ├── plan.md               — The plan document that was implemented.
            ├── project-ledger.json   — Root index: work package list, status, synthesis flag.
            ├── .meta.json            — Enrichment cache mirroring project-ledger.json's
            │                          summary fields (title, status, timestamps, duration,
            │                          summaries) — kept for fast listing without reading
            │                          every work package file.
            ├── synthesis.md          — Final synthesis / outcome report for the project.
            ├── WP-{NNN}.json         — One file per work package: its acceptance criteria,
            │                          pipeline results, and reviewer notes.
            └── orchestrator/         — Present only for projects run through the Python
                ├── logs/             — orchestrator (as opposed to an IDE agent session).
                │                      JSONL run logs, one per run attempt, named
                │                      `{timestamp}-{slug}.jsonl`.
                └── dialogues/ or     — Captured agent dialogue per work package and stage,
                    chunks/           — as Markdown (`dialogues/`) or streamed JSONL
                                       (`chunks/`), depending on which capture mode was
                                       active for that run.
```

## Notes

- `workspaces/` is a separate storage area from `store/`: it holds the workspace
  settings and custom workspace file definitions of the Parallelizer tool, not
  AI Insights data. Its layout is owned by that tool; the tree above describes
  only what is currently known.
- Folder and file names for a given project are assigned by the AI Insights MCP
  server (e.g. `ledger_initialize_project`, `ledger_complete_pipeline`) and the
  orchestrator's log writer — never by hand. See `constraints.md`.
- Not every project folder has every entry above. A project run as an IDE agent
  session (not through the orchestrator) has no `orchestrator/` subfolder; a
  project with a single run has no `-rework-{N}` sibling folder.
