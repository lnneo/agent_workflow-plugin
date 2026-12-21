---
description: Stage 1 (read-only) — Supports Mode Spike/Research (Backlog/code/docs investigation, estimate, Q&A without locking Spec) and Mode Lock Spec (Internal Feature Scope + Tech Spec + Executable Spec into handoff MCP). Allowed on any branch.
---

Execute the `spec` skill for the developer's request:

1. Read `.ai/workspace.md` (if present), check `handoff` MCP state (`handoff_get_task`), and load Backlog ticket context via `backlog-writer` (`get_issue -> get_issue_comments -> get_document/wiki -> get_related_issues`) when a ticket/URL applies.
2. Perform strictly read-only inspection (`codegraph` / `rg`, minimal file reads) across affected projects (`FE`, `BE`, `Infra`), checking official docs via `api-and-docs-design` (`context7`) when external APIs/SDKs are involved. Never edit or create repo files.
3. Choose mode by intent:
   - **Mode `Spike / Research`** *(investigate, est, Backlog-vs-code audit, Q&A, "no code")*: present structured findings, gaps, estimate/Q&A (using `backlog-writer` for any Backlog draft), and optionally save an `in_progress` snapshot (`handoff_save_handoff_snapshot` with `mark_shipped: false`) without locking `spec_json`.
   - **Mode `Lock Spec`** *(preparing implementation)*: align assumptions & choices with the developer, confirm `playwright_target` (`scratch/` vs `*-te` repo vs app repo if permitted), draft **Internal Feature Scope** + **Tech Spec** with numbered `AC-*` (do NOT load `../../references/b2b-proposal-template.md` unless explicitly requested), run Goldfish Review & Comprehension Check on complex/high-stakes tasks, present the concise **Executable Spec**, and persist `spec_json`, `detailed_spec_md`, and initial `checklist` via `handoff_confirm_spec` once approved.
