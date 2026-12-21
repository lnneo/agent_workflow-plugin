---
name: git-workflow-and-versioning
description: Structures multi-repo Git workflow matching feature/* -> develop -> staging -> main promotion, squash-merge PRs, atomic working-branch commits with slim trailers (Feature:, Tests:), release tagging, CHANGELOG.md maintenance, and lightweight ADR notes.
---

# Git Workflow, Multi-Repo Hygiene & Release Versioning

Maintain clean, reversible Git history on working branches while matching the team's `develop -> staging -> main` promotion and squash-merge model.

## 1. Branching & Promotion Model

- **Protected Branches:** Never edit source files or commit/push directly to `main`, `master`, `staging`, or `develop`.
- **Working Branches:** Branch from `default_branch` in `.ai/workspace.md` (usually `develop`) using `feature/<TICKET>-<slug>`, `fix/<TICKET>-<slug>`, `refactor/<slug>`, `chore/<slug>`; use `hotfix/*` from `staging`/`main` only for urgent production fixes.
- **Fetch Before Branching:** Run `git fetch` before cutting new feature or `release/*` branches to avoid starting behind `origin/*`.
- **Multi-Repo Parity:** When a task spans multiple repos (`Infra`, `BE`, `FE`), use the **same working branch name** across affected repos and open/merge PRs in `deploy_order`.

## 2. Commits & Squash-Merge PR Discipline

- **Atomic Working-Branch Commits:** During `/build`, commit logical verified slices (`feat:`, `fix:`, `refactor:`, `style:`, `test:`, `docs:`, `chore:`) so each increment is easy to review and revert. Keep refactors separate from behavior changes when practical.
- **Squash-Merge PRs:** Merging working branches into `develop -> staging -> main` uses squash-merge PRs per repository convention. Always inspect `git diff --staged` and fill the repository's PR template completely (attaching Playwright screenshots/`.webm` via `gh pr create/edit --attach`, never Backlog URLs).
- **Slim Git Trailers:** Append concise trailers to `/build` commits so `/handoff-sync` tracks metadata automatically:
  ```text
  Feature: <task-slug>
  Tests: <commands run or "not run: reason">
  ```
- **Pre-Commit Hygiene:** Never stage `.ai/workspace.md` symlinks, `.env.*` / `.env.testing*`, scratch Playwright files, build outputs (`dist/`, `.next/`), or secrets.

## 3. Release Tagging, Changelog & Light ADRs

- **SemVer & Release Tags:** For versioned plugins/packages, bump `MAJOR.MINOR.PATCH` consistently across all manifest/package files, record user-facing entries (`Added / Changed / Fixed / Removed`) in `CHANGELOG.md` in the same release change, and tag (`git tag -a vX.Y.Z ...`) for clean version switching.
- **Lightweight ADRs:** Capture key architectural trade-offs and rejected options inside the `/spec` Tech Spec, `handoff_save_handoff_snapshot`, or repo living docs when requested—do not create redundant standalone files unless the repo requires them.
