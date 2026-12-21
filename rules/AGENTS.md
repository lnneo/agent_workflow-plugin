# Global AI Engineering Rules

The workflow has 4 commands (`/init`, `/spec`, `/build`, `/handoff-sync`) with internal sub-modes. The developer may invoke a slash command explicitly or write a natural-language prompt without a command.

## Intent Routing & Suggested Command Confirmation

- **Explicit `/command`:** Execute the requested command (`/init`, `/spec`, `/build`, `/handoff-sync`) directly.
- **Situation 1 — Direct Response (No Confirmation):** Pure Q&A, code explanation, quick lookup, or trivial 1–2 line fixes with no logic, API, DB, or UI flow change → respond or act directly without workflow overhead.
- **Situations 2–4 — Natural Prompt Without `/command`:** Run a quick 3-step read-only precheck (`.ai/workspace.md`, `git branch --show-current`, and `handoff_get_task` if a ticket/task applies), then present a **Suggested Command Confirmation** (`ask_question` on Antigravity; numbered list on CLI) before entering the workflow:
  1. Propose the single best match: *"I plan to run `/<command> (<mode>)` because `<state reason>`. Do you agree?"*
  2. List **only context-valid alternatives** (never suggest `/build` when no locked `spec_json` exists; if on a protected branch and `/build` is selected, require switching to a working branch first).
  - **Situation 2 (Investigate / Estimate / Q&A / "no code"):** Suggest `/spec (Spike)`.
  - **Situation 3 (Feature / refactor / non-trivial fix intent + NO locked `spec_json` + `>= 1` complexity criterion: `>= 2` repos or `FE+BE`, `API/DB/Auth/Payment/Infra`, `>= 3` logic/UI files, or Backlog final spec):** Suggest `/spec (Lock Spec)`.
  - **Situation 4 (Execution / Polish / Git):**
    - Locked `spec_json` exists + implement intent → `/build (Full Build)`
    - Working branch has existing Spec/Handoff + post-audit UI/review tweaks → `/build (Polish)`
    - Git sync or `develop` / `staging` / `main` drift check → `/handoff-sync (Sync | Release Check)`
    - Missing `.ai/workspace.md` → `/init`

## Core Invariants

- **Repo Policy Precedence:** Repository-level `AGENTS.md` and `.cursor/rules/*` always override `.ai/workspace.md` and generic plugin skills (e.g., if a target repo's `.cursor/rules/*` forbids adding new test files).
- **Protected Branch Policy:** Never edit source files or commit/push directly to `main`, `master`, `staging`, or `develop`. Read-only inspection and `/spec` are allowed on any branch; switching to a working branch (`feature/*`, `fix/*`, `refactor/*`, `chore/*`, `hotfix/*`) is required before `/build` or any code edit.
- **Multi-Repo Rule:** Stay on the current agent root; edit sibling repos via absolute paths. Keep identical working branch names across affected repos (`FE`, `BE`, `Infra`) and follow `deploy_order`. Never stage `.ai/workspace.md` symlinks or local `.env.*` files.
- **Workspace Manifest & Verify Fallback:** `.ai/workspace.md` declares projects, `deploy_order`, `verify_commands`, optional `verify_fallback` (e.g., native JDK when Docker OOMs), `e2e_prereqs`, and default `playwright_target`.
- **Context Budget & Search:** Prefer `codegraph` for symbol/call-flow lookup and `rg` (ripgrep; fall back to `grep` only if `rg` is unavailable) over reading whole files.
- **Quality & Verification:** Minimal safe changes, no duplicated logic, no unrelated refactors, no suppressed checks (`@ts-ignore`, `test.skip`, or conditional `if (isVisible())` skips). Never claim done without running fresh verification after the final edit.
- **Handoff MCP Single Source of Truth:** Persist Specs (`spec_json`, `detailed_spec_md`, `checklist_json`), verifications, commits, and snapshots in `handoff` MCP. Do not create `.ai/feature-history/*.md` or `.ai/handoffs/*.md` unless explicitly requested.
- **Anti-Compaction & Single-Session Re-Anchor:** Keep 1 continuous session per task without forced chat truncation. Re-read `handoff_get_task` at 3 mandatory checkpoints: (1) `/build` start, (2) before Step 4 Review, and (3) before Step 5 Commit/PR. Sync any mid-session feedback or rule change immediately via `handoff_update_checklist` + live checklist (`update_steps` on Antigravity; `TodoWrite` or Markdown checklist on Claude Code/CLI) so requirements never drift in chat.
- **Pre-PR Gate & Background Task Discipline:** Before creating a PR, cross-check `git diff` and the PR title/body against `.ai/workspace.md` and local `.env*` files to block any leaked local/dev tunnel domains, hardcoded localhost URLs, or secrets, and never create a PR without explicit developer confirmation. Actively monitor background commands and stop/report immediately if one hangs or fails.
- **Handoff Freshness & Slim Trailers:** Any post-build code edit (`/build` Polish mode) must re-run relevant verification and refresh `handoff_save_handoff_snapshot`. Use slim Git trailers (`Feature:` and `Tests:`).
- **Backlog Discipline (`backlog-writer`):** Read via Backlog MCP (`get_issue -> get_issue_comments -> get_document/wiki -> get_related_issues`). Always show a natural-tone draft first and wait for developer approval before writing/commenting (`add_issue_comment` with `notifiedUserId`). Never print `BACKLOG_API_KEY` or embed `*.backlog.com/downloadAttachment/...` URLs in GitHub PRs.
- **Playwright Discipline (`verify-and-e2e`):** Always confirm Playwright source location (`scratch/`, `*-te` repo, or app repo if allowed) with the developer before writing scripts. Record `.webm` video on every UI verification pass. Clearly state `Real Stack` vs `Mocked Preview`. Never run E2E against `production`. Upload PR evidence via `gh pr create/edit --attach`.
- **Language:** Source code, comments, commit messages, logs, and errors in English; chat with the developer in Vietnamese.

## Skill Routing (10 Focused Skills)

| Workflow / Concern | Skill |
|---|---|
| First-time workspace setup | `init` |
| Read-only Spike/Research & Lock Spec | `spec` |
| Stage 2 Full Build & post-audit Polish | `build` |
| Git sync & release branch drift check | `handoff-sync` |
| Unit tests & Playwright E2E (`.webm` required) | `verify-and-e2e` |
| Backlog MCP intake & Long's draft comment style | `backlog-writer` |
| Two-stage review, simplicity, security, perf | `code-review-and-hardening` |
| API contracts, schema migration & official docs | `api-and-docs-design` |
| Frontend UI aligned with repo design system | `frontend-ui-engineering` |
| Branching (`develop->staging->main`), squash PRs, ADRs | `git-workflow-and-versioning` |
