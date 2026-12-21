---
name: code-review-and-hardening
description: Conducts two-stage review during /build or PR review: (1) Spec compliance, scope discipline, and code simplicity; (2) Multi-axis code quality, security hardening, and query/rendering performance, lazy-loading detailed checklists from references/ when relevant.
---

# Code Review, Simplification & Hardening

Perform a fast, rigorous two-stage review before committing or merging changes.

## Stage 1: Spec Compliance, Scope & Simplicity

1. **Acceptance Criteria & Checklist Verification:** Verify 100% of `spec.acceptance_criteria`, `detailed_spec_md`, `checklist_json` (including mid-session `FB-*` feedback items), and `spec.out_of_scope` boundaries against actual diff (`git diff`). Output an explicit **AC-by-AC Verification Matrix** (`AC/FB id` → `PASS`/`FAIL` + `file:line` or command evidence).
2. **Scope Discipline:** Ensure zero unrelated refactors, zero deleted comments outside the task, zero leftover debug statements, and no staged `.ai/workspace.md` symlinks or `.env.*` files.
3. **Enforce Simplicity:**
   - Flag duplicated logic, unnecessary abstractions, deep nesting (>3 levels), or long functions that should be split into focused helpers with early returns.
   - Preserve exact behavior when simplifying—re-run verification after any cleanup edit.

## Stage 2: Quality, Security & Performance Gates

Evaluate the diff across 5 axes: **Correctness**, **Readability**, **Architecture**, **Security**, and **Performance**.

- **Hard Blockers (Must Fix Before Merge):**
  - Missing authN/authZ or tenant/owner isolation checks; trusting client-provided IDs/roles without server verification.
  - Raw SQL injection, unvalidated user input, leaked internal notes/admin emails/PII/publisher domains in API responses or CSV exports.
  - Suppressed checks (`@ts-ignore`, `eslint-disable`, `test.skip`), hardcoded secrets, or stale/unverified test claims.
  - Unbounded queries, N+1 loops, missing ClickHouse/Postgres pre-filtering or ReplacingMergeTree `argMax` deduplication where required.
- **On-Demand Checklists (Read only when touched):**
  - Auth, wallet/payment, CSV export, file upload, webhooks, or untrusted input → read `../../references/security-checklist.md`.
  - Large datasets, ClickHouse/SQL aggregations, pagination, or bundle/Core Web Vitals → read `../../references/performance-checklist.md`.
  - Overall release bar → `../../references/definition-of-done.md`.

## Output Format

Report findings clearly separated into the **AC-by-AC Verification Matrix**, **Blocking Issues** (with `file:line` and concrete fix), and **Minor Suggestions**, followed by a clear **Pass / Needs Fix** verdict.
