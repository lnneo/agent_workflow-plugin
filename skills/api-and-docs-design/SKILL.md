---
name: api-and-docs-design
description: Designs stable REST/module contracts, safe schema/API migrations, and grounds third-party/framework implementations in official documentation (Context7, OpenAPI specs, vendor docs) instead of guessing from memory.
---

# API, Migration & Official-Docs Design

Design clean boundaries and ground external API, SDK, and database decisions in verified primary documentation.

## 1. Official-Docs Grounding (`context7` & Primary Sources)

- **Verify before assuming:** Whenever touching an external provider (OpenAPI specs, vendor docs), framework, or library version, inspect dependency manifests first (`package.json`, `build.gradle*`, `pyproject.toml`, `composer.json`), then query `context7` (`resolve-library-id` -> `query-docs`) or pinned OpenAPI/official docs.
- **No unverified claims:** Never cite blogs, Stack Overflow, or memory when official docs disagree with a draft Backlog spec—surface exact parameter names, enum values, units, and retention limits with links.

## 2. API & Interface Contracts

- **Explicit Contracts:** Define HTTP method, path, auth/permission scope, request/response schemas, status codes (`400/401/403/404/409/422/429/503`), pagination/sorting defaults, and deterministic tie-breakers (e.g., pinning `unknown` rows last).
- **Least Exposure (Hyrum's Law):** Return only required fields; never leak internal provider keys, admin emails, or restricted entity names (e.g., publisher domain/URL in advertiser reports/CSVs).
- **Uniform Variant Handling:** Replace brittle special-case `if/elif` chains with mappings/tables (e.g., enum-to-message maps with a safe fallback).

## 3. Safe Schema & API Deprecation/Migration

- **Zero-Downtime Expand/Contract:** Add new nullable columns/fields and dual-write or fallback-read before removing old columns; never edit already-applied migrations (`V<n>__*.sql`).
- **API Evolution:** Keep backward compatibility for existing consumers or version endpoints/flags explicitly; document rollback triggers when deploying across `BE -> FE`.
