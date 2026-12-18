# Constraints & Conventions — Ledger Storage

## Data Ownership

- Every file under `store/` is written by the AI Insights MCP server, GUI, or
  Python orchestrator running in the separate `ai-insights` workspace. Do not
  hand-edit `project-ledger.json`, `.meta.json`, `WP-*.json`,
  `.repositories.json`, `.migration-state.json`, `.tasks/tasks.json`, or any
  `.knowledge/*.json` file
  — these are read and written by code that assumes a specific schema, and a
  hand edit can silently desynchronize `.meta.json` from `project-ledger.json`,
  or break JSON parsing for every project in a repository namespace.
- Every file under `workspaces/` is written by the Parallelizer workspace
  management tool. Do not hand-edit `store.json`, `project.json`, or any file
  under `workspace-files/` — the tool owns their schema (`SchemaVersion`).
- `plan.md` and `synthesis.md` are Markdown, not JSON, but are still generated
  artifacts (a plan import or a synthesis pipeline run) — treat them as
  read-only project history, not editable documentation.

## Commit Conventions

- Follow the root `AGENTS.md` for commit labels (`Projects`, `Knowledge`,
  `Repos`, `Tasks`), grouping rules, and verb choice. Never mix data domains —
  projects, knowledge, repos, and tasks — in one commit.
- Register a repository in `store/.repositories.json` (a `Repos:` commit) before
  committing its first project folder under `store/{repo-id}/` (a `Projects:`
  commit).
- Changes under `workspaces/` use the `Workspaces` label and are committed
  separately from the `store/` domains.

## Naming

- A repository's `store/{repo-id}/` folder name must match the `id` field of its
  entry in `store/.repositories.json` — not any of its `folder_names` aliases,
  which exist only to match a working-copy directory name back to that `id`.
- A project folder's name is the plan's date-prefixed slug (`YYYY-MM-DD-slug`).
  Do not rename an existing project folder: the MCP server and orchestrator
  resolve a project by this exact slug, and a rename breaks that resolution as
  well as any relative paths recorded inside the project's own JSON files.

## Working in Isolation

- This repository has no build, no tests, and no dependencies to install — it is
  inert data. An agent with no access to the `ai-insights` workspace can still
  safely read, commit, and reorganize files here by following `AGENTS.md` and
  this manifest. It cannot, however, validate a change against the schemas that
  produce this data — prefer the most conservative interpretation of any
  ambiguous situation (e.g. an unfamiliar top-level file appearing under
  `store/`) and ask before restructuring anything.
