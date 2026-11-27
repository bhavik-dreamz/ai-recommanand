# Step 9 — Implementation environment, QA, deployment and public App Store release

Status: proposed implementation/release plan. No app, credentials, hosting or Shopify approval yet.

## 9.1 Developer setup (T01–T03)

1. Clone repository; create a feature branch; read AGENTS.md, PROJECT_SPEC.md and docs/TASKS.md. Preserve existing docs; do not scaffold into a separate nested project without deciding root layout.
2. Install Git, supported Node LTS, package manager chosen by official template, Shopify CLI, PostgreSQL and optionally Docker for local database. Check current CLI prerequisites and commands. Confirm developer account, development store and app access; user completes OAuth/browser login and secret entry. Never ask them to paste credentials into chat.
3. Inspect current CLI help, scaffold official React Router TypeScript template in a temporary sibling directory if existing docs prevent initialization, then merge generated files into repo without overwriting docs or initializing competing Git history. Example command (verify flags/version): npm init @shopify/app@latest; select React Router and TypeScript when offered. Record CLI/template version and commit lockfile. Use generated package scripts; no fabricated scripts.
4. Configure local .env and .env.example with placeholders only. DATABASE_URL, Shopify API key/secret/app URL, environment and scoped ingest signing configuration; adapt to actual scaffold. .gitignore excludes .env and local secrets, logs, node_modules, build artifacts; allow .env.example. Store production secrets in host secret manager.
5. Configure PostgreSQL and Prisma provider, preserve Shopify official session model; create tenant/shop/settings migrations in T02. Run generate/migrate dev against disposable/local DB, migrate deploy for reviewed production migrations. Never reset production or push destructive schema. Verify migration SQL, constraints, rollback strategy. Add durable job worker in T03; choose queue via ADR, avoid Redis initially.
6. Start Shopify app dev using generated script or shopify app dev; install in dev store, verify embedded auth and fresh install. If login unavailable, run local checks and leave manual step pending.

## 9.2 Engineering quality and CI

Use TypeScript strict, formatter/linter, unit tests and integration tests (choose tool compatible with scaffold, proposed Vitest for units and Playwright for E2E; record ADR/dependency versions). Add CI with frozen lockfile installation, lint, typecheck, unit, disposable PostgreSQL migration + integration tests, build; Shopify extension build using supported CLI. No secrets in fork workflows or fixtures. Dependency audit and secret scanning; review actual vulnerabilities. Require PR reviews and branch protection when enabled; no automatic production deploy until approved.

Test matrix:
- Auth/install/reinstall/uninstall, invalid/expired admin token, forged webhook/proxy, tenant A/B isolation across every table/route/cache/job.
- Catalog/order pagination, throttling, partial sync, retries, stale events, cancellations/refunds, market availability.
- Tracking consent, sandbox network, replay/rate limits, duplicate concurrency, deletion, no raw personal logs.
- Recommendation deterministic formula, missing signals, cold start, incompatible, merchant rule conflict, fallback reason, real storefront prices.
- Widget across supported themes/mobile/a11y, network failures, cart variant and add behavior, no auto charges.
- Analytics arithmetic, attribution no-data, multi-currency, billing lifecycle and entitlement bypass.
- Retention/backup restore, secret rotation, worker crash recovery, incident runbook, rollback.
- End-to-end two development stores, realistic synthetic data only. Use actual evidence and mark untested paths.

Proposed performance budgets (not guarantees): 20 events/32 KiB per ingestion batch; p95 API acceptance/recommendation <300ms in defined load scenario; measure page JS weight, LCP/CLS/INP before/after on representative themes, no meaningful regression. Propose 100 shops * 500 visitors/day * 10 events = 500k events/day average ~6/sec, peaks must be tested separately (e.g. 50/sec ingestion and 20/sec recommendation read for a 15-min initial benchmark). Measure actual database/index/backup costs; tune queue and cache after profiling. Monitor p95/p99, errors, queue lag, webhook age, sync freshness, DB connections, storage, billing reconciliation, privacy jobs.

## 9.3 Production architecture and deployment

Select hosting and monthly budget with owner (not decided). Portable target: HTTPS app process + worker process from same image, managed PostgreSQL private network, connection pool limits, optional Redis later, secret manager, structured logs/metrics, backups. No vendor lock-in necessary. Separate development/staging/production Shopify app configs, DBs and credentials. Use immutable versioned deploys, health/readiness routes that reveal no sensitive information, resource limits and autoscaling where measured. Avoid serverless worker if job lifetime/connection limits incompatible.

Deployment checklist:
1. Review app scopes, data use, privacy policy, security threat model and ADRs; verify approvals and selected stable API version.
2. Create staging DB, backup/restore test, apply migrations, start app+worker, install staging app in two test stores, run E2E.
3. Provision production DB and secrets, HTTPS domain and Shopify app URLs/redirects, verified webhook destinations and network declarations. Configure allowed external endpoints and proxy. No hardcoded dev URLs.
4. Build release with locked deps, migrate deploy using reviewed backward-compatible expand/contract migrations, deploy app+worker; run smoke checks. Use Shopify CLI app deploy for configuration/extensions per current docs; this does not host the backend. Verify release/version and activation in dev/staging; never deploy extensions assuming code hosting is done.
5. Enable production capability only after security/privacy/billing/live tests pass and approvals obtained. Roll back app/extension to compatible prior versions if needed; migration rollback via reviewed forward fix or restore under approved incident plan. Never restore deleted data without reapplying erasure.
6. Use feature flags and limited eligible merchant pilot, monitor errors/latency and support; gradual rollout. Pause ingestion or recommendations safely on incidents while privacy deletion continues. Use contextual fallback or empty UI.
7. Document runbook: on-call/support owner, alerts, severity, restore RPO/RTO targets (proposed daily backup + PITR if available, RPO <=24h, RTO <=4h subject to measured hosting), secrets rotation, queue dead-letter reprocess, uninstall cleanup, dependency/API-version upgrade cadence.

## 9.4 Shopify App Store readiness

Verify WIDGET_TEMPLATE_BUILDER.md security requirements: no merchant-written runtime HTML/JS/CSS/Liquid, trusted versioned extension assets, structured config, context escaping, actual two-theme testing. Current Shopify security requirements also include declared network access (public storefront app deploy/submission enforcement Dec 1 2026), IP allowlisting (public apps requirement Nov 20 2026), and expiring offline tokens (new app requirements Dec 1 2026; public-app delisting Jan 1 2027 per current guidance). At T01–T03 verify official SDK token refresh/rotation, hosting fixed egress/IP allowlist and network declarations; recheck dates and enforcement at implementation and before release. See https://shopify.dev/docs/apps/build/security .

Merchant documentation release gate: follow DOCUMENTATION_STANDARD.md; verify actual store-owner setup, every exposed setting, plan gates, troubleshooting and disable/undo steps. Publish only verified released help, ensure contextual links and search work, add real release notes and safe support workflow. No fabricated screenshots or instructions.

Review ADMIN_UI_AND_SETTINGS.md for premium gates and optional app directory. Keep cross-promotion disabled pending explicit placement/policy review; never promote via storefront/checkout/admin extensions, Sidekick or other-app listing content. Verify standard attribution policy and required merchant access to collected data for every plan. External AI is not required at launch; follow AI_PROVIDER_AND_COSTS.md before any later activation.

Use public distribution, supported GraphQL Admin API, official extensions and Shopify billing. Requirements evolve; verify current App Store checklist before submission. No automatic approval claimed.

- Complete app name/branding and support email, accurate listing title/description/screenshots, plan pricing/trial/limits, clear feature availability, privacy policy/terms/support links and data-handling disclosure.
- Request only required access scopes and protected customer data with documented purpose. Provide mandatory privacy webhook URLs, authenticate requests and demonstrate data request/redact/uninstall handling. Honor data minimization/retention and customer permissions.
- App install/uninstall/reinstall must work without manual theme edits. Embedded UI coherent and responsive, onboarding clear, theme block instructions, fallback/empty states and no errors. Ensure no broken links or misleading AI, compatibility, conversion or discount claims.
- Shopify App Pricing configuration/test flow (or approved exception). Use the Free/Pro/Pro Max matrix and limits in SUBSCRIPTION_PLANS.md; verify all advertised features and owner-approved pricing/trial/quotas before listing. No off-platform charges. Checkout features not advertised until supported and approved.
- Provide reviewer instructions with exact reproducible flows on test store, test products/order scenarios, credentials only via Shopify's approved review process, screenshots/video of real working features. Do not use production customer data.
- Run automated app checks, security/quality requirements, current App Store review requirements and optional Built for Shopify requirements separately. Resolve findings; submit and handle reviewer feedback. No production approval or timeline guaranteed.

Official sources: https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements ; https://shopify.dev/docs/apps/launch/built-for-shopify/requirements ; https://shopify.dev/docs/apps/launch/protected-customer-data ; https://shopify.dev/docs/apps/build/compliance/privacy-law-compliance ; https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing ; https://shopify.dev/docs/apps/build/online-store/theme-app-extensions .

## 9.5 Definition of MVP release

A merchant can install, see sync progress, configure and activate at least one widget, see eligible recommendations with correct products/variants/prices, optionally enable permitted tracking, see deduplicated metrics, manage rules and plan, and uninstall safely. FBT depends on approved order access and sufficient evidence. Personalization depends on consent and verified transport/identity design. Missing optional capability is disclosed and falls back honestly. No unsupported placement or AI claim. All launch blockers resolved; test results recorded. Deferred features explicitly listed in README/roadmap. Owner authorizes release.

## 9.6 Decision register / owner handoff

Before T01: developer account/dev store access, choose local tooling; before T03: job queue; before T05/T07: pixel scope and security/transport review; before T10: order access approval; before T12: market/visitor binding and theme compatibility; before T13: attribution correlation and Shopify plan configuration; before T14: hosting, budget, name, prices, privacy policy/support, production credentials and release approval. Document ADRs with context, options, decision, consequences and verification. Do not block unrelated local work on later decisions. Do not invent credentials, approval or commercial prices.
