# Task Breakdown Patterns (Handoff MCP & Checklist Standard)

Lazy-load this reference during `/spec (Lock Spec)` and `/build` when decomposing multi-layer (`Infra -> BE -> FE`) or multi-AC features into `handoff` MCP `checklist` items and `update_steps`.

## 1. Core Rules

- **Single Source of Truth:** Persist all checklist items in `handoff` MCP (`handoff_confirm_spec` / `handoff_update_checklist`) and mirror active progress in the live checklist (`update_steps` on Antigravity; `TodoWrite` or Markdown checklist on Claude Code/CLI). Do **not** create `tasks/plan.md` or `tasks/todo.md` in the repository.
- **100% AC & Feedback Coverage:** Every `AC-*` from the Spec and every mid-session feedback/rule change must map to at least one `ChecklistItem` (`id`, `title`, `ac_ref`, `status`, `notes`).
- **One Verifiable Outcome per Item:** Never bundle 4–5 unrelated changes into a single generic item (e.g., *"Implement backend & frontend"*). Split so each item can be implemented, tested, and marked `done` independently.

## 2. Dependency Order & Vertical Slicing

Follow `deploy_order` (`Infra -> BE -> FE`) and bottom-up dependencies:

1. **Foundation first:** Config/Infra → DB schema/migration → shared types/contracts.
2. **Vertical slices over horizontal layers:** When a feature has multiple user-facing behaviors, slice end-to-end per behavior (API + UI + test) rather than building all backend endpoints blindly before any UI integration.
3. **High-risk / uncertain items early:** Tackle risky integrations, auth/permission boundaries, or unfamiliar external APIs first (fail fast).

## 3. ChecklistItem Quality Standard

Each `ChecklistItem` in `handoff` MCP should follow this structure:

- `id`: Short stable ID (`CHK-1`, `CHK-2`, or `FB-1` for mid-session feedback).
- `ac_ref`: Exact AC or rule reference (`AC-1`, `BR-3`, `FB-1`).
- `title`: Concrete imperative action naming the target module/behavior (e.g., `Add campaign link to ONGOING CAMPAIGNS tooltip`).
- `notes`: Exact files/commands to verify (e.g., `Files: Tooltip.tsx | Verify: Playwright .webm`).

## 4. Anti-Patterns to Avoid

- **Vague items:** `"Fix UI"`, `"Update API"` → always specify *what* changes and *where*.
- **Silent merging:** Combining separate requirements (or separate scaling connections/services) into one item without explicit approval.
- **Unrecorded feedback:** Applying mid-session chat feedback directly to code without adding a `FB-*` item via `handoff_update_checklist` (`items` + `append_spec_note`).
- **Skipping verification:** Marking an item `done` before running its focused test/build/Playwright check.
