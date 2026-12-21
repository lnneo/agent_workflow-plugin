---
name: init
description: Interactive workspace onboarding (/init) to create or update .ai/workspace.md (FE/BE/Infra, deploy_order, verify_commands, verify_fallback, e2e_prereqs, playwright_target) and run optional initial /handoff-sync. Trigger automatically via Suggested Command Confirmation when starting in a workspace without .ai/workspace.md or when asked to set up or onboard a project ("khởi tạo workspace", "setup dự án mới", "tạo workspace.md").
---

# Init (Interactive Workspace Onboarding)

Configure `.ai/workspace.md` for the 4-command workflow through a concise guided Q&A.

## Rules

- **Interactive Q&A first:** Ask the developer to confirm each group (`ask_question` when available) rather than guessing project roles, fallback commands, or E2E targets silently.
- **Smart defaults:** Scan repo remotes, build files (`package.json`, `build.gradle*`, `pyproject.toml`), Playwright configs / `*-te` sibling repos, and existing `.ai/workspace.md` first.

## Process

1. **Quick Discovery (Read-Only):**
   - Check `.ai/workspace.md` or `WORKSPACE.md`, git repos, default branches (`develop`/`main`), test/typecheck/lint/build scripts, and any sibling E2E repos (`*-te` or `e2e/`).
2. **Interactive Q&A with Developer:**
   - **Q1 — Workspace & Projects:** Confirm `workspace` slug/name, projects (`slug`, `role`, `path`, `default_branch`), and `deploy_order` (`infra -> backend -> frontend`).
   - **Q2 — Verification, Fallbacks & Playwright:** Confirm `verify_commands`, optional `verify_fallback` (e.g., native `JAVA_HOME` JDK command when Docker test containers hit OOM/swap), `e2e_prereqs` (tunnel domain, Mailpit port, `.env` path), and default `playwright_target` (`scratch` | `*-te` repo | app `e2e/` | `confirm-per-task`).
   - **Q3 — Initial Handoff Sync:** Ask whether to backfill branches and commits into `handoff` MCP via `/handoff-sync` right after saving `.ai/workspace.md`.
3. **Write Manifest & Sync:**
   - Write `.ai/workspace.md` with YAML frontmatter (`workspace`, `name`, `deploy_order`, `projects`) and Markdown sections (`Architecture Notes`, `Verification Commands`, `Playwright E2E`, `Deploy Notes`).
   - Run `/handoff-sync` (Sync mode) if confirmed.
