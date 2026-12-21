---
description: Interactive workspace onboarding (/init) to configure .ai/workspace.md (FE/BE/Infra, verify_commands, verify_fallback, e2e_prereqs, playwright_target) and optional initial /handoff-sync.
---

Execute the `init` skill interactively:

1. Inspect the current workspace briefly (git repos, `package.json` / Gradle / `pyproject.toml`, Playwright configs, existing `.ai/workspace.md`) to prepare smart defaults.
2. Ask the developer step-by-step via `ask_question` (or concise prompts) to confirm:
   - Workspace slug/name and projects (`FE`, `BE`, `Infra`, `role`, `repo_path`, `deploy_order`)
   - Verification commands (`verify_commands`, optional `verify_fallback` e.g. native JDK if Docker OOMs), `e2e_prereqs` (tunnel/Mailpit/.env), and default `playwright_target` (`scratch` vs `*-te` repo vs `e2e/`)
   - Whether to run `/handoff-sync` immediately after writing `.ai/workspace.md`
3. Write `.ai/workspace.md` and run `/handoff-sync` if confirmed.
