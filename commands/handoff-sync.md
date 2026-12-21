---
description: Supports Mode Sync (scan Git branches, commits, slim trailers, and stale handoffs into handoff MCP) and Mode Release Check (audit local vs origin/* and develop -> staging -> main drift across all workspace repos).
---

Run the `handoff-sync` skill from the current workspace on the host:

1. Read `.ai/workspace.md` to get `workspace`, `deploy_order`, and all projects (`FE`, `BE`, `Infra`).
2. **Mode `Sync` (Default):** Scan branches, commits, `files_changed`, Git trailers (`Feature:`, `Tests:`), and merge/cherry-pick progression (`develop`, `staging`, `main`) across each repo; send via `handoff_bulk_sync`; flag missing or stale snapshots (where commits/`test_passed` are newer than `handoff_saved`) as well as **Spec Drift** (`detailed_spec_md` / `checklist_json` vs `git diff`), and offer to refresh selected branches.
3. **Mode `Release Check`:** Run `git fetch` across all workspace repos and report a multi-repo drift table (`local` vs `origin/*`, commits on `develop` missing/reverted on `staging`, commits on `staging` missing on `main`, and `deploy_order` readiness) before promoting or cutting `release/*`.
