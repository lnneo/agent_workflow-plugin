---
name: spec
description: Stage 1 (read-only on repo files, allowed on any branch) with two modes: (1) Spike/Research for investigating tickets, estimating, auditing Backlog vs code/docs, or Q&A ("check yêu cầu", "điều tra", "est", "so sánh", "không code"); (2) Lock Spec for aligning scope, writing Internal Feature Scope + Tech Spec, confirming Playwright target, and locking Executable Spec into handoff MCP ("làm task", "triển khai", "chốt spec", "task đã duyệt"). When triggered without /spec, present Suggested Command Confirmation first.
---

# Spec (Stage 1 — Read-Only Analysis, Spike & Executable Spec)

Analyze, align, and—when preparing implementation—lock an **Executable Spec** into `handoff` MCP before any repository files are modified.

## Rules

- **Strictly read-only on repository files:** Never create, edit, or delete repository source files, `docs/ideas/*.md`, or `SPEC-*.md` during `/spec`. Present outputs in chat or as conversation artifacts.
- **Allowed on any branch:** Safe to run on `main`, `master`, `staging`, `develop`, or any working branch.
- **Repo Policy Precedence:** Always inspect target repo `AGENTS.md` and `.cursor/rules/*` during discovery so the Spec reflects real repo constraints (e.g., repos forbidding new FE test files).
- **Internal Feature Scope by default:** Use `references/internal-scope-template.md` and `references/tech-spec-template.md` for engineering specs. **Never** load `../../references/b2b-proposal-template.md` automatically—only read it manually when the user explicitly requests an external B2B sales proposal or SOW.
- **Goldfish Review & Comprehension Check (for complex/high-stakes changes):** When touching `>= 2` repos, auth, payments/wallets, DB migrations, infra, or unfamiliar systems, spawn a fresh-context `research` subagent *before* locking Spec—passing **only** the draft Scope/Tech Spec + referenced file paths (never chat history)—to expose hidden assumptions, edge cases, rollback gaps, and paraphrase the main flow.
- **Supporting skills (load only when applicable):**
  - `backlog-writer`: whenever a Backlog ticket/URL or Backlog draft comment is involved.
  - `api-and-docs-design`: when designing REST/DB contracts, migrations, or checking official vendor/framework docs (`context7`, OpenAPI).
  - `frontend-ui-engineering`: when UI architecture or design-system alignment is needed.

## Mode Selection

- **Mode `Spike / Research`:** User asks to check requirements, investigate codebase/Backlog gaps, estimate effort, compare options, or explicitly says *"chỉ trao đổi / không code"*. Do **not** lock `spec_json`; optionally persist research findings via `handoff_save_handoff_snapshot` (`mark_shipped: false`, status `in_progress`) and/or draft a Backlog comment via `backlog-writer`.
- **Mode `Lock Spec`:** User intends to implement a non-trivial task (or confirms escalation from Spike) without a locked `spec_json`.

## Process

1. **Load Workspace, Handoff & Backlog Context:**
   - Read `.ai/workspace.md` (if present) to identify projects (`FE`, `BE`, `Infra`), `deploy_order`, `verify_commands`, `verify_fallback`, and `playwright_target`.
   - Check `handoff` MCP (`handoff_list_workspaces`, `handoff_list_projects`, `handoff_get_task`).
   - If a Backlog issue/URL exists, invoke `backlog-writer` (`get_issue -> get_issue_comments -> get_document/wiki -> get_related_issues`) and verify Draft vs Final Spec / related concurrent tasks.
2. **Targeted Read-Only Inspection:**
   - Use `codegraph` (or `rg` + bounded `read_file` ranges, 3–5 files initially) across affected repos (`FE`, `BE`, `Infra`).
   - Check repo-level `AGENTS.md` / `.cursor/rules/*` and verify external APIs/SDKs against official docs (`api-and-docs-design`).
3. **Mandatory Alignment (One Focused Pass at a Time):**
   - Never silently assume scope, architecture, or acceptance criteria.
   - Present clearly what exists in code, any **Backlog-vs-Code mismatches**, assumptions, architectural options (pros/cons), and exact open choices.
   - Ask targeted clarifying questions (attached with your best recommendation) until requirements are unambiguous.
   - **If Mode `Spike / Research`:** Deliver the structured findings, estimate, and Q&A (drafting any Backlog comment via `backlog-writer` before posting), save an `in_progress` snapshot if useful, and **stop** without locking `spec_json`.
4. **Draft Stage 1 Documents & Confirm Playwright Target (`Lock Spec` Mode):**
   - Load `references/internal-scope-template.md` and `references/tech-spec-template.md` to produce concise, RFC 2119-precise (`MUST`/`MUST NOT`) Scope + Tech Spec (Mermaid diagrams, API/DB contracts, failure modes, rollback) with explicitly numbered Acceptance Criteria (`AC-1`, `AC-2`, ...).
   - **Confirm Playwright source location** for `e2e_checks` with the developer: (1) `scratch/` (outside app repo), (2) dedicated E2E repo (`*-te` / `e2e/`), or (3) inside app repo (only if repo rules allow).
   - For complex/high-stakes changes, run the **Goldfish Review & Comprehension Check** subagent and resolve any gaps before presenting final sign-off.
   - Present the concise **Executable Spec** (`objective`, `affected_projects`, `out_of_scope`, `acceptance_criteria`, `verify_commands`, `e2e_checks`, `playwright_target`, `target_branch`, `deploy_order`).
5. **Lock Spec in Handoff MCP:**
   - Wait for explicit developer confirmation (`OK` / edits).
   - Once confirmed, ensure workspace/projects exist (`handoff_upsert_workspace`, `handoff_upsert_project`) and call `handoff_confirm_spec` with `related_projects`, `detailed_spec_md` (full Internal Feature Scope + Tech Spec), and initial `checklist` items mapped from `AC-*` (following `../../references/task-breakdown-patterns.md` for multi-layer/multi-AC tasks). Only pass `checklist` on initial lock; for subsequent additions/updates, use `handoff_update_checklist` to preserve existing `done` statuses. Stop and report ready for `/build` on a working branch.
