# Changelog

All notable changes to `agent-workflow-plugin` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] - 2026-12-05

### Added
- **Suggested Command Confirmation & 4-Situation Routing** in `rules/AGENTS.md` and workflow skill descriptions (`init`, `spec`, `build`, `handoff-sync`): when a prompt omits a slash command outside trivial Q&A, the AI runs a 3-step read-only check and asks confirmation with context-filtered command/mode options.
- **Internal Sub-Modes on Existing 4 Commands:**
  - `/spec`: `Spike / Research` (read-only Backlog/code/docs investigation without locking Spec) and `Lock Spec` (Executable Spec + `handoff_confirm_spec`).
  - `/build`: `Full Build` and `Polish` (post-audit fixes with mandatory re-verification and `handoff_save_handoff_snapshot` refresh).
  - `/handoff-sync`: `Sync` (with slim Git trailer parsing and stale snapshot detection) and `Release Check` (local vs `origin/*` and `develop -> staging -> main` drift check).
- **New Skill `backlog-writer`:** Standardized Backlog MCP intake order, Draft-Before-Post safety, natural `anh/em` comment templates (*Plan & Estimate*, *Research/Spike*, *Q&A/Bug*), `[@User](.../user/<userId>)` + `notifiedUserId` tagging, and ban on Backlog attachment URLs in GitHub PRs.
- **New Consolidated Skill `verify-and-e2e`:** Repo Policy Precedence (`AGENTS.md` / `.cursor/rules/*`), Playwright-first verification with mandatory source-location confirmation (`scratch/`, `*-te`, or app repo), `.webm` video recording on every UI verification pass, `Real Stack` vs `Mocked Preview` transparency, and zero fake-green checks.
- **Consolidated Skills:** `code-review-and-hardening` and `api-and-docs-design`.
- **Manual & Lazy References:** `references/b2b-proposal-template.md` (manual on-demand only) and `references/ci-cd-and-release-checklist.md`.
- **Release Management:** Synchronized version `2.1.0` across `plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, and `tools/mcp/package.json`.

### Changed
- Consolidated **33 skills into 10 focused skills** (`init`, `spec`, `build`, `handoff-sync`, `verify-and-e2e`, `backlog-writer`, `code-review-and-hardening`, `api-and-docs-design`, `frontend-ui-engineering`, `git-workflow-and-versioning`).
- Updated `spec` to use Internal Feature Scope by default instead of B2B sales proposal structure, and strictly forbid creating repo files during `/spec`.
- Updated `git-workflow-and-versioning` to match `feature/* -> develop -> staging -> main` with squash-merge PRs, multi-repo branch parity, `.ai/workspace.md` symlink protection, and slim Git trailers (`Feature:`, `Tests:`).
- Updated `rules/AGENTS.md` to establish **Repo Policy Precedence**, **Handoff MCP Single Source of Truth**, **Handoff Freshness**, `verify_fallback`, and `rg` search discipline.

### Removed
- Removed `sync-from-agent-skills.sh` (plugin is now standalone without upstream `agent-skills` syncing).
- Removed redundant/conflicting standalone skill directories merged into the 10 focused skills or moved to `references/` and `rules/AGENTS.md` (`api-and-interface-design`, `browser-testing-with-devtools`, `ci-cd-and-automation`, `code-review-and-quality`, `code-simplification`, `constraint-driven-development`, `context-engineering`, `context-handoff`, `debugging-and-error-recovery`, `deprecation-and-migration`, `documentation-and-adrs`, `doubt-driven-development`, `idea-refine`, `incremental-implementation`, `interview-me`, `observability-and-instrumentation`, `performance-optimization`, `planning-and-task-breakdown`, `prefer-ripgrep-search`, `proposal-writer`, `security-and-hardening`, `shipping-and-launch`, `source-driven-development`, `spec-driven-development`, `tech-spec-writer`, `test-driven-development`, `using-agent-skills`).

## [2.0.0] - 2026-11-26

### Added
- Baseline v2 release (`e2a9ef5`) with 4 commands (`/init`, `/spec`, `/build`, `/handoff-sync`), `SessionStart` hook, Unified HTTP MCP server (`pg`, `redis`, `handoff`, `backlog`), `/viewer` Cockpit, and 33 upstream-synced skills.
