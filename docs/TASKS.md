# Development task tracker — complete MVP roadmap

All implementation tasks are unchecked. Steps 1–9 are now documented; there is no application code. Complete one task at a time, record evidence, and stop before next task unless explicitly authorized. T01–T14 are the MVP path; later phases are optional.

| ID | Task | Dependencies | Acceptance |
|---|---|---|---|
| T01 | Scaffold official Shopify React Router TypeScript app; lockfile, env example, scripts, gitignore | None | Build and local setup checks pass, docs preserved, dev-store install verified or explicitly pending |
| T02 | PostgreSQL, Prisma, official Shopify session storage, shops/settings, tenant boundaries | T01 | Migrations on disposable DB; auth and two-tenant isolation tests |
| T03 | Durable worker/job inbox, webhook auth, install/uninstall lifecycle, compliance skeleton | T02 | Duplicate-safe retry/leases, verified webhooks, disable/uninstall gates |
| T04 | Catalog, product variants, collections, publication/availability sync | T03 | Initial + delta + reconciliation, partial sync safe, tests |
| T05 | Pixel extension and idempotent provisioning | T04 | Supported scopes/privacy settings, dev-store connected state |
| T06 | Event adapters, validation and consent gate | T05 | Minimal allowlisted fields, no pre-consent tracking, tests |
| T07 | Ingestion transport, visitor/session IDs, event persistence/dedupe | T06 | Live sandbox transport spike and race/tenant/abuse tests; no unsafe customer linkage |
| T08 | Tracking controls, privacy request/redaction, retention, operational metrics | T07 | Withdrawal/disable/uninstall/deletion/revocation tested |
| T09 | Tracking live acceptance | T08 | Two dev stores, network/consent and privacy scenarios pass; evidence |
| T10 | Order sync and financial reconciliation (permission-gated) | T04,T09 | Approved scope verified or catalog-only fallback explicitly documented; eligible lines, refunds/cancel tested |
| T11 | Candidate generation, ranking, relationship jobs and fallback | T10 | All Step 6 MVP algorithms unit/integration tested; deterministic, tenant safe, cold-start; no consent -> contextual |
| T12 | Embedded merchant UI, onboarding/widget wizards, settings, locked premium states, rules, Theme App Extension and proxy | T11 | Two themes/stores, market/variant and cart tests, no unsafe identity/price; tracking link spike or contextual fallback |
| T13 | Analytics/report center, reconciled attribution, Free/Pro/Pro Max plans, entitlements and quotas | T12 | Metrics accuracy, three-plan feature/limit and lifecycle tests, atomic quotas; revenue unavailable when linkage not verified |
| T14 | CI, staging/production readiness, App Store submission preparation | T13 | Release checklist and tests pass, approval/hosting/pricing/launch decisions recorded; user authorizes production actions |

## Progress checklist

- [ ] T01
- [ ] T02
- [ ] T03
- [ ] T04
- [ ] T05
- [ ] T06
- [ ] T07
- [ ] T08
- [ ] T09
- [ ] T10
- [ ] T11
- [ ] T12
- [ ] T13
- [ ] T14

## Optional after MVP

- [ ] P2-01 — Managed product embeddings + pgvector per AI_PROVIDER_AND_COSTS.md; provider/model/privacy/budget ADR and offline evaluation
- [ ] P2-02 — Collaborative filtering and stronger preference profiles; consent, density and deletion tests
- [ ] P2-03A — Smart Product Bundles & Mix-and-Match Builder per PHASE_2_SMART_BUNDLES.md; native Shopify primitives, selection/discount rules, merchant UI, plan gates, analytics, search/help and actual cart/checkout tests (owner-approved Phase 2 scope)
- [ ] P2-03B — A/B testing and attribution improvements (separate experiment design; original P2-03 remainder)
- [ ] P2-04 — Smart Merchandising & Profit Optimization per PHASE_2_SMART_MERCHANDISING.md; inventory, business goals, bounded ranking, confidential cost, plan gating, reports and merchant guide (owner-approved Phase 2 scope; no MVP implementation)
- [ ] P2-05 — Smart Recommendation Campaign Manager per PHASE_2_CAMPAIGN_MANAGER.md; schedules, overlap resolution, widget overrides, entitlements, attribution, search/help and testing (owner-approved Phase 2 scope; no MVP implementation)
- [ ] P3-01 — Visual/semantic search and predictive models (new design/review)
- [ ] P3-02 — Eligible checkout/thank-you extensions and approved discounts (new design/review)
- [ ] P3-03 — Smart Customer Segmentation & Audience Builder per PHASE_3_CUSTOMER_SEGMENTATION.md; rule engine, verified identity/consent, audience assignment, aggregate reports, entitlements, search/help and privacy tests (owner-approved Phase 3 only)

## Work breakdown and required documents

T01–T04: ARCHITECTURE.md, Step 4 baseline, STEP_09_RELEASE_AND_OPERATIONS.md. T05–T09: STEP_05_CUSTOMER_TRACKING.md. T10–T11: STEP_06_RECOMMENDATION_ENGINE.md. T12: STEP_07_STOREFRONT_AND_ADMIN.md, ADMIN_UI_AND_SETTINGS.md, AI_PROVIDER_AND_COSTS.md (local status only). T13: STEP_08_ANALYTICS_AND_BILLING.md, SUBSCRIPTION_PLANS.md and ADMIN_UI_AND_SETTINGS.md reports/upgrade gates. Enforce plan gates during T05–T12; implement authoritative Shopify reconciliation and quota ledger in T13 (earlier tasks may use typed dev fixtures, not live access). T14: STEP_09_RELEASE_AND_OPERATIONS.md. PROJECT_SPEC.md is a consolidated snapshot for reading offline; modular documents are authoritative for editing. Regenerate master snapshot after meaningful doc updates; do not manually maintain two conflicting specs.

## Additional acceptance gates

T12: all primary and secondary pages, complete setting inventory and setup/builder flows; disabled premium fields, hidden ineligible features, no external API key required, cross-tenant and accessible UI tests. T13: report filters, chart/tabular fallback, currency and freshness, mandatory data access on all plans, verified attribution or unavailable, quota and upgrade/downgrade tests. T14: current Shopify review for attribution, promotions and optional Explore Our Apps; keep directory disabled unless approved and owner supplies actual listings. P2-01: explicit budget, secret manager, catalog-only data policy, local fallback, no live calls before authorization. BYOK remains deferred.

## Merchant documentation acceptance (every task)

Follow DOCUMENTATION_STANDARD.md. Every merchant-facing change updates the relevant docs/merchant guide, settings defaults/ranges and help mapping in the same PR; verify actual instructions and record guide paths/status. No task complete with missing/inaccurate required help. No user-facing change -> record reason N/A. T01 add docs link/coverage check foundation as compatible; T12 searchable Help Center, contextual help, widget health checker and app health summary; T13 verify billing/report articles and plan/limit defaults; T14 publication review, troubleshooting/support reference and release notes. No feature availability claims before verified release.

## Admin search and usability acceptance

T12 includes ADMIN_SEARCH_AND_DISCOVERY.md: app-specific Find settings page and local Settings filter, typed settings/help registry, synonym/typo matching, safe field navigation, tenant widget-name search, quick actions, bounded favorites/recent destinations where supported. T13 adds report/billing search targets and verifies plan locks. T14 verifies accessibility, all links and platform review. Every merchant-facing task updates search mapping or records justified exclusion; no new external AI dependency. Phase 2 preset templates, bulk edits, rollback, campaigns and merchant AI assistant remain optional.

## Widget template builder acceptance

T12 implements WIDGET_TEMPLATE_BUILDER.md: visual builder, Pro+ advanced structured template editor, token/component registry, responsive preview, validation, authenticated versioned persistence and app-owned extension renderer. No raw HTML/CSS/JS/Liquid. Test XSS, invalid schema, entitlement downgrade, variant/market price, explicit cart interaction, preview parity and accessibility; update merchant guide/search mappings. T13 verifies entitlement enforcement. T14 verifies Shopify storefront security/review; reusable template library deferred Phase 2.

## Task evidence template

Task ID, status (pending/in progress/blocked/done), date, commit, changed files, decisions, migration impact, merchant guide paths/verification or justified N/A, commands run, test results, live/manual evidence, unresolved risks, next task. Mark done only when acceptance verified; no credentials/dev-store access -> document exactly what remains pending. Do not skip blocked prerequisites without explicit reviewed alternative.

## First prompt

Read AGENTS.md, PROJECT_SPEC.md and docs/TASKS.md. Implement T01 only. Use current official Shopify template and preserve docs. Verify actual available checks and identify missing user setup. Stop before T02. Do not mark untested work complete.
