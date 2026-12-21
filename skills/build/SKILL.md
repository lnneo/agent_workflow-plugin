---
name: build
description: Stage 2 (working branch required) with two modes: (1) Full Build executing a locked Spec end-to-end (slice plan -> incremental build -> verify & Playwright .webm -> 2-stage review -> commit -> Handoff); (2) Polish for post-audit/review tweaks on an active working branch ("sửa theo review", "chỉnh lại UI", "apply mẫu...", "fix feedback") with mandatory re-verify, .webm recording, and Handoff refresh. When triggered without /build, present Suggested Command Confirmation first.
---

# Build (Stage 2 — Implementation, Polish, Verification & Handoff)

Execute from a locked Spec without pausing for unnecessary intermediate approvals, stopping only if the Circuit Breaker trips (`fix_attempts >= 3`), a requirement changes outside the Spec, or Playwright source location is still unconfirmed.

## Rules

- **Working branch required:** Never edit files or commit on `main`, `master`, `staging`, or `develop`. Stop and confirm switching/creating a working branch (`feature/*`, `fix/*`, `refactor/*`, `chore/*`, `hotfix/*`) across affected repos first.
- **Spec gate:** Fetch the task from `handoff` MCP (`handoff_get_task`). If `spec_json` is missing, stop and run `/spec` first.
- **Repo Policy Precedence:** Obey target repo `AGENTS.md` and `.cursor/rules/*` above generic instructions.
- **Multi-repo discipline:** Stay on the current agent root; edit sibling repos (`FE`, `BE`, `Infra`) via absolute paths in `deploy_order` (`Infra -> BE -> FE`). Never stage `.ai/workspace.md` symlinks or `.env.*` files.
- **Iron Law (Fresh Verification):** Never claim tests pass, a bug is fixed, or a build succeeds without running fresh verification **after the final code edit** and reading its exact exit code and output.
- **Stop-the-Line & Circuit Breaker:** On any failure, pause edits, preserve error evidence, trace root cause (never guess), fix cleanly, and re-verify. If 3 fix attempts fail (`fix_attempts >= 3`), stop and report root cause to the developer.
- **Handoff Freshness:** Every post-build `Polish` edit must re-run relevant checks (plus `.webm` Playwright pass if UI changed) and call `handoff_save_handoff_snapshot` again so the snapshot is never older than the latest commit.
- **Supporting skills (load when applicable):**
  - `verify-and-e2e`: unit/integration tests, `verify_fallback`, Playwright E2E (`.webm` every UI pass).
  - `code-review-and-hardening`: two-stage review (Spec compliance + quality/security/perf).
  - `api-and-docs-design` / `frontend-ui-engineering`: domain implementation standards.
  - `backlog-writer`: if drafting a bug discovery or progress update for Backlog (Draft-Before-Post).
  - `git-workflow-and-versioning`: atomic commits with slim trailers (`Feature:`, `Tests:`).

## Mode Selection

- **Mode `Full Build`:** Initial end-to-end execution of the locked Spec (`Steps 1–5`).
- **Mode `Polish`:** Targeted post-audit or UI/review adjustments on an active working branch (`Step 1 -> targeted edit -> Steps 3–5`). Push back with technical evidence if a review suggestion violates the locked Spec.

## Process

1. **Preflight & Re-Anchor Spec:**
   - Check `git status` and current branch across all affected repos.
   - Read `.ai/workspace.md` for repo paths, `deploy_order`, `verify_commands`, `verify_fallback`, `e2e_prereqs`, and `playwright_target`.
   - Call `handoff_get_task` to re-anchor on `spec_json`, `detailed_spec_md`, and `checklist_json` (even when continuing in the same chat session).
2. **Mandatory Checklist Breakdown & Incremental Execution:**
   - **Always** map 100% of `AC-*` and any pending feedback into the live checklist (`update_steps` on Antigravity; `TodoWrite` or Markdown checklist on Claude Code/CLI) and `handoff_update_checklist` **before** editing code (regardless of file count, including `Polish`; follow `../../references/task-breakdown-patterns.md` for dependency ordering and slice granularity).
   - If touching `> 3` files or `>= 2` repos, also outline a concrete vertical slice plan (exact files + verify command per slice) ordered along `deploy_order`, and log milestones via `handoff_log_activity`.
   - Whenever the developer adds mid-session feedback or changes a rule, immediately record it via `handoff_update_checklist` (`items` + `append_spec_note`) and update the live checklist before continuing. **Never** call `handoff_confirm_spec` with `checklist` on a task that already has `checklist_json` (it overwrites existing `done` statuses).
   - Dispatch parallel repo subagents only when slices across `FE`/`BE` are independent (see `../../references/orchestration-patterns.md`); otherwise build one thin vertical slice at a time, testing each slice before expanding, and mark each checklist item `done` as it completes.
3. **Verify & Playwright E2E (`verify-and-e2e`):**
   - Run all `spec.verify_commands` after the final edit (switching to `verify_fallback` from `.ai/workspace.md` if Docker hits resource limits, and noting this in `known_limitations`).
   - For UI/E2E verification: confirm `playwright_target` if unset (checking `spec.playwright_target` and `.ai/workspace.md`), ensure preflight env/auth/CORS/Mailpit, run Playwright, **record `.webm` video on every UI verification pass**, assert `consoleErrors === 0 && pageErrors === 0`, and log via `handoff_log_activity` (`stage: "build"`, `source: "playwright"`, `action: "playwright.run"`, `status: "success"`).
   - Call `handoff_record_verification` explicitly stating `Real Stack` vs `Mocked Preview`.
4. **Two-Stage Goldfish Review (`code-review-and-hardening`):**
   - Re-read `handoff_get_task` (`spec_json`, `detailed_spec_md`, `checklist_json`).
   - Run an independent fresh-context reviewer subagent (passing **only** the Handoff Spec/Checklist + `git diff`, never chat history) to verify: (1) **Spec Compliance** as an explicit **AC-by-AC Verification Matrix** (100% of ACs, feedback notes, and `out_of_scope`), (2) Quality, Security & Performance.
5. **Pre-PR Gate, Commit, Save/Refresh Handoff & Wrap Up:**
   - Re-read `handoff_get_task` to confirm 100% checklist items are `done` (or explicitly `skipped`).
   - Cross-check `git diff` and the planned PR title/body against `.ai/workspace.md` and local `.env*` files to ensure zero leaked local/dev tunnel domains, hardcoded localhost URLs, or secrets are present.
   - Commit logical slices with slim trailers (`Feature:`, `Tests:`) and call `handoff_record_commit` (`commit_hash`, `files_changed`, `tests_run`).
   - Call `handoff_save_handoff_snapshot` (`mark_shipped: true`) with source-grounded `final_business_logic`, `technical_flow`, `important_references`, `workspace_manifest_path`, `affected_projects`, `known_limitations`, `follow_up_tasks`, and `next_ai_instructions` (including `deploy_order`).
   - Present integration options and wait for explicit developer confirmation before creating any PR: *(1) Keep branch, (2) Open PR (attach `.webm`/screenshots via `gh pr create/edit --attach`, never Backlog URLs), or (3) Merge upon confirmation*.
