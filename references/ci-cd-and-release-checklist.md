# CI/CD & Release Checklist

Lazy-load reference for CI/CD pipeline changes, `release/*` promotions (`develop -> staging -> main`), and production launches.

## 1. CI Quality Gate Pipeline
- Run fast checks first (fail fast): **Format / Lint → Typecheck → Unit Tests → Build → Integration / Playwright E2E**.
- Pin dependency/runtime versions (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, Gradle wrapper) and never hardcode secrets or bypass failing gates.
- Keep environment isolation strict: `local`, `dev`, `stg` never share credentials or mutate `production` data.

## 2. Pre-Release & Promotion Gate (`develop -> staging -> main`)
- Run `/handoff-sync` (**Release Check** mode) across all workspace repos to verify `local` vs `origin/*` parity and surface any reverted or unpromoted PRs.
- Follow `deploy_order` declared in `.ai/workspace.md` (typically `Infra -> BE -> FE`).
- Verify DB migrations (`Flyway` / `Alembic` / `Laravel`) are append-only, backward-compatible (expand-and-contract), and reversible or safe if rolled back.

## 3. Launch & Rollback Readiness
- Confirm required env vars, feature flags, health checks, CORS/DNS/SSL, and error/metric logging (see `observability-checklist.md`) are configured before promotion.
- Define a concrete **Rollback Trigger & Action** (disable feature flag, revert container image/release tag, never drop live data blindly).
- Record release deployments via `handoff_record_deploy` (`dev`, `staging`, `production`).
