---
description: Stage 2 (working branch) — Supports Mode Full Build (Plan -> Implement -> Verify & Playwright .webm -> Two-Stage Review -> Commit -> Handoff) and Mode Polish (post-audit tweaks -> re-verify & .webm -> refresh Handoff).
---

Execute the `build` skill for the current task (or specified `task-slug`):

1. **Preflight & Spec Gate:** Verify all affected repos are on a working branch (never `main`, `master`, `staging`, `develop`), read `.ai/workspace.md`, and load the locked Spec from `handoff` MCP (`handoff_get_task`). If `spec_json` is missing, stop and ask to run `/spec` first.
2. **Choose Mode:**
   - **Mode `Full Build`:** Re-anchor on `handoff_get_task` (`spec_json`, `detailed_spec_md`, `checklist_json`), map 100% `AC-*` into the live checklist (`update_steps` on Antigravity; `TodoWrite` or Markdown checklist on CLI) + `handoff_update_checklist` before coding, slice plan ordered along `deploy_order` (`Infra -> BE -> FE`), implement incrementally across sibling repos via absolute paths (respecting Repo Policy Precedence via `verify-and-e2e`, `api-and-docs-design`, `frontend-ui-engineering`), debug with stop-the-line & Circuit Breaker (`fix_attempts >= 3`).
   - **Mode `Polish`:** Apply targeted post-audit/review tweaks on the active working branch, syncing any new feedback via `handoff_update_checklist` (`items` + `append_spec_note`) and the live checklist.
3. **Verify & Playwright E2E (`verify-and-e2e`):** Run `verify_commands` (falling back to `verify_fallback` if Docker OOMs as declared). For UI changes, confirm `playwright_target` if unset, record `.webm` video on **every** UI verification pass, assert `consoleErrors === 0 && pageErrors === 0`, log via `handoff_log_activity`, and call `handoff_record_verification` stating `Real Stack` vs `Mocked Preview`.
4. **Review (`code-review-and-hardening`):** Re-read `handoff_get_task` and run 2-stage Goldfish review (fresh-context AC-by-AC Spec Compliance matrix + Quality/Security/Performance).
5. **Pre-PR Gate, Commit & Handoff (`git-workflow-and-versioning`):** Re-read `handoff_get_task` (100% checklist done/skipped), cross-check `git diff` and PR text against `.ai/workspace.md` + `.env*` to block leaked local/tunnel domains or secrets, make atomic commits with slim trailers (`Feature:`, `Tests:`), call `handoff_record_commit`, refresh `handoff_save_handoff_snapshot` (`mark_shipped: true`), and wait for explicit confirmation before creating any PR.
