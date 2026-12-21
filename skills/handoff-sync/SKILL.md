---
name: handoff-sync
description: Synchronize Git branches, commits, slim Git trailers, merge/cherry-pick status, and stale handoff snapshots into handoff MCP (Mode Sync), or audit multi-repo local vs origin/* and develop -> staging -> main drift before merging/releasing (Mode Release Check). Trigger when asked to sync handoff, refresh baseline, or check branch drift across repos ("sync handoff", "kiểm tra lệch nhánh", "check release develop staging main").
---

# Handoff Sync & Release Check

Keep `handoff` MCP SQLite synchronized from the host workspace and audit multi-repo branch promotion parity (`develop -> staging -> main`).

## Mode 1: Sync (Default — `/handoff-sync`)

1. **Read Workspace Manifest:**
   - Load `.ai/workspace.md` (or `WORKSPACE.md`) to extract `workspace`, `deploy_order`, `manifest_path`, and all projects (`FE`, `BE`, `Infra`).
2. **Scan Branches & Commits Locally:**
   - For each repo on the host, run `git`:
     - List branches (`git for-each-ref --format='%(refname:short)' refs/heads`).
     - For each working branch, find `base_branch` / `base_commit` via `git merge-base`, collect commits (`git log --reverse`) with `files_changed` (`git diff-tree --no-commit-id --name-only -r <sha>`), and parse slim Git trailers (`Feature:`, `Tests:`) from commit bodies so `tests_run` is populated accurately.
     - Check promotion state onto `develop`, `staging`, `main`/`master` via `git merge-base --is-ancestor` and `git cherry` (`unmerged`, `develop`, `develop + staging`, `develop + staging + main`).
   - Group matching task slugs across projects using `project_slug` + `related_projects`.
3. **Send Bulk Sync, Detect Stale Snapshots & Spec Drift:**
   - Call `handoff_bulk_sync` once with `{ workspace, projects, tasks }` (including `commits` and `deployments`).
   - Flag any task whose latest `code_shipped` or `test_passed` event is newer than its latest `handoff_saved` event as **stale**.
   - For active tasks with `detailed_spec_md` or `checklist_json` (especially after multiple `Polish` rounds), check `git diff <base_commit>..HEAD` for **Spec Drift** (code changes not reflected in checklist/spec notes or incomplete checklist items) and report them alongside stale snapshots.
4. **Summarize & Targeted Refresh:**
   - Display a concise status table (Project, Branch / Task slug, `synced_status`, commit count, Handoff status: `fresh` / `stale` / `missing`).
   - For developer-selected branches (or if asked to export a standalone `.ai/handoffs/<task>.md` file), inspect `git diff <base_commit>..HEAD` + `codegraph` and call `handoff_save_handoff_snapshot` grounded strictly in current source code. *(Only write `.ai/handoffs/*.md` if explicitly requested by the developer.)*

## Mode 2: Release Check (Multi-Repo Promotion & Drift Audit)

Use before cutting `release/*` or promoting `develop -> staging -> main`:

1. Run `git fetch --all --prune` (read-only) across every project in `.ai/workspace.md`.
2. For each project, compare:
   - `local <branch>` vs `origin/<branch>` for `develop`, `staging`, `main` (ahead/behind counts).
   - Commits on `origin/develop` not yet on `origin/staging`, and commits on `origin/staging` not yet on `origin/main` (flagging any reverted PRs or missing cherry-picks).
3. Present a consolidated multi-repo readiness matrix ordered by `deploy_order`, highlight blockers/drift, and offer to record baseline snapshots or deployments (`handoff_record_deploy`) upon confirmation.
