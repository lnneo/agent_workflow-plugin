---
name: frontend-ui-engineering
description: Builds production-quality, accessible, responsive user-facing UIs aligned strictly with each repository's design system, .cursor/rules/*, and component architecture.
---

# Frontend UI Engineering

Build clean, accessible, design-system-compliant interfaces without inventing conflicting patterns.

## 1. Repository Conventions First (CRITICAL)

- Always read the target FE repository's `AGENTS.md` and `.cursor/rules/*` before designing or editing UI (matching its exact framework, component library, state/API layer, shared packages, typography, form validation, and test rules).
- Reuse existing shared components, formatters (money, percent, count, UTC datetime), modals, and icons instead of building parallel atoms.

## 2. Component & State Discipline

- **Focused Components:** Keep views thin, separate data fetching hooks from presentational components, and prefer composition over bloated prop flags.
- **Right State Tier:** Local `useState` for transient UI, URL `searchParams` for shareable filters/pagination/sort, SWR/React Query for server data, context only for low-churn shared state. Avoid prop drilling beyond 3 levels.
- **Avoid Generic AI Aesthetics:** Match the repository's exact color tokens, spacing scale, border-radius hierarchy, and typography. Test realistic data lengths (truncation, tooltips on disabled/hover controls, empty states, unknown/fallback rows).

## 3. Accessibility & Visual Verification

- Ensure keyboard navigation, visible focus states, semantic labels/ARIA attributes, and proper tooltip wrappers on disabled elements or badges. For deeper WCAG checks, read `../../references/accessibility-checklist.md`.
- Verify every UI change with Playwright + `.webm` video recording (`verify-and-e2e`), confirming `consoleErrors === 0 && pageErrors === 0` and responsive layout without horizontal overflow.
