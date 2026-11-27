# Instructions for coding agents

## Mission and current state

Build a public, multi-tenant Shopify product recommendation app in small, verified increments. This repository currently contains design documents only. Do not assume any feature is implemented.

## Required reading order

- README.md and docs/TASKS.md.
- PROJECT_SPEC.md (consolidated full specification); read relevant sections, not necessarily the entire snapshot for every task.
- docs/ARCHITECTURE.md and the relevant Step 5–9 modular document before implementation; shopify-ai-recommendation-app.md is the original Steps 1–4 baseline.
- Modular docs are editable source of truth; later step-specific requirements supersede historical baseline. Regenerate PROJECT_SPEC.md after meaningful specification edits.

If requirements conflict, identify the conflict. Prefer the latest approved implementation document over the historical baseline for implementation details. Never silently change the product scope. Record material decisions in docs/decisions/NNNN-short-name.md.

## Workflow

1. Inspect repository status, existing files, package scripts, lockfile, and current task.
2. Select only the requested task, or first unchecked task whose dependencies are complete. Summarize plan and intended file changes.
3. Verify Shopify API names, permissions and template conventions against official documentation and installed SDK types. Do not invent APIs. Pin a supported stable API version.
4. Implement the smallest complete vertical slice. Preserve existing scaffold and user changes. Do not generate unrelated features, rewrite the stack, or restructure working code.
5. Add unit and integration tests for the change. Run actual available checks; report commands, pass/fail/blocked status, and remaining risks. Do not fabricate results.
6. Update docs/TASKS.md only after acceptance criteria pass; mark blocked items explicitly. Document migrations and setup changes.
7. Present a short change summary, test results, and next task. Commit only when asked or explicitly authorized; never force-push or deploy without approval.

## Coding conventions

- TypeScript strict mode; use the generated React Router template and its supported Shopify admin UI components.
- Keep routes thin; validate input at the boundary; place domain logic in services and queries in repositories.
- Mark server-only modules with .server.ts or the scaffold's equivalent. Never import Prisma, secrets or Admin API clients into browser or extension bundles.
- Use runtime schemas (e.g. Zod, after dependency approval) and inferred types. Avoid unchecked casts and any.
- Prisma migrations are versioned and reviewed. Never reset a shared database or use destructive migrations without explicit approval.
- Use Decimal for money, UTC timestamps, Shopify GIDs as strings. Do not guess IDs from variant/product relationships.
- Use structured error codes, sanitized logs, bounded retries, and idempotent jobs.
- Use test fixtures containing fictional IDs and products only. Never commit .env, merchant tokens, customer records or raw telemetry.

## Non-negotiable tenant isolation and privacy

- All store-owned records have shop_id; tenant context comes from authenticated Shopify admin/webhook/app proxy requests, never arbitrary body or query input.
- A browser event is an untrusted observation. A public pixel installation identifier or signed capability is not proof of shopper identity or genuine activity. Limit it to write-only telemetry for one tenant and protect against abuse; never let it authorize reads or purchases.
- Scope every database operation to the verified tenant; enforce composite uniqueness and foreign keys. Test cross-tenant attacks.
- Verify Shopify webhook signatures using official authentication helpers before parsing or processing; use duplicate-safe inbox processing.
- Gate tracking by merchant settings and actual Shopify privacy permissions. No tracking before permission, no fingerprinting, no raw personal data in analytics. Do not use a client-provided customer ID as identity proof.
- Implement uninstall and mandatory data request/redaction workflows before production. Ensure cache invalidation and retention cleanup.
- Use app proxy authentication for storefront reads; Shopify session tokens for admin requests. Check Shopify network declarations and security review requirements.
- Order data and revenue are authoritative only after verified Shopify server-side reconciliation.

## Architecture rules

- Preserve modular monolith; no microservices, Redis, vector DB or external model calls until task requires them.
- PostgreSQL is source of truth. Background jobs are durable, bounded, idempotent, tenant-scoped.
- Recommendations degrade to contextual or catalog-only results when history or consent is unavailable.
- Do not expose personalized responses through shared public caches.
- Never send customer activity or personal data to an AI provider without an explicitly approved design and appropriate permissions.

## Additional implementation guardrails

- T01–T14 are sequential; do not implement deferred Phase 2/3 features during MVP. No production billing, hosting, app submission or deployment without owner approval. Use current Shopify App Pricing when supported; do not invent commercial prices.
- Product ranking scores are heuristic relevance, not purchase probabilities. Never claim FBT, compatibility, personalization, discounts or attributed revenue without qualifying evidence. No automatic optional cart additions.
- Storefront market availability, variant and live price must be checked using supported Shopify context. No checkout theme blocks; separate eligible extensions are future scope.
- Record actual implementation evidence and blockers in docs/TASKS.md. Keep master snapshot synchronized after documentation changes. If a later decision is not yet approved, use an explicitly labeled dev-only placeholder or defer that capability.

- Read docs/SUBSCRIPTION_PLANS.md for any gated feature or billing work. Use typed FREE/PRO/PRO_MAX feature and quota catalog; fail closed on unknown paid entitlement. Never trust plan/price from client, bypass quotas, sell unfinished AI features or activate live pricing without owner approval. Privacy/security/deletion remain available on every plan.

- Read docs/ADMIN_UI_AND_SETTINGS.md before merchant UI work; use shared four-state feature gate, disabled premium controls, hidden unreleased/ineligible features, resumable setup and widget builder, accessible reports and validated settings. Required data access/privacy never paywalled. Keep optional Explore Our Apps hidden until policy review and verified owner-provided listings.
- Read docs/AI_PROVIDER_AND_COSTS.md before AI work. MVP local algorithms must run without OpenAI API key/network. Managed API is Phase 2 only with server-side developer key, approved budget and catalog-only data; no merchant BYOK in MVP, no personal data to provider, no unapproved API calls.

## Mandatory merchant documentation

- Read docs/DOCUMENTATION_STANDARD.md and docs/merchant/README.md before implementing or changing any merchant-facing module, setting, report, rule, widget, plan or integration.
- In the same change, update the affected merchant guide with actual menu path, prerequisites, plan, settings labels/defaults/ranges, step-by-step setup, save/verify, disable/undo and troubleshooting. Add stable contextual help IDs and update coverage registry. Use docs/templates/MODULE_GUIDE_TEMPLATE.md for new modules.
- Verify the guide against actual UI and settings schema; record real evidence and status. Never publish planned or unverified instructions as available. Update release notes only for verified releases, and task evidence with guide paths/checks. If no merchant-facing change, state why documentation is not applicable.
- Missing or inaccurate merchant help is a task completion blocker. Keep privacy/data access help available on every plan. No fake screenshots, secrets or customer data in docs. Build help search, contextual links and read-only health diagnostics as scoped in T12–T14.

- Follow docs/ADMIN_SEARCH_AND_DISCOVERY.md. Every merchant-facing setting/page/feature/report gets a searchable typed registry entry or documented exclusion, exact navigation/field anchor, synonyms, entitlement state and help link. Search must be app-specific, read-only, tenant-safe and not imitate Shopify global admin search. Test direct field navigation and update merchant help in the same PR.

- Read docs/WIDGET_TEMPLATE_BUILDER.md before widget/design work. Treat dynamic tags as typed component IDs, not interpolated HTML. Never accept or serve merchant HTML, JS, Liquid or raw CSS, never use innerHTML/eval for template rendering. Use fixed extension assets and validated structured data. Validate market price/variant, eligibility, tenant, plan and version; keep preview no-telemetry. Update token registry, merchant guide and search mappings in same PR.

- P2-04 Smart Merchandising is approved Phase 2 scope only; read docs/PHASE_2_SMART_MERCHANDISING.md before implementation. Do not add to MVP, expand scopes prematurely, disclose cost/margin to shoppers or send them to external AI. Enforce relevance floor, hard eligibility, capped boost and verified merchant permissions; update search and merchant documentation.

- P2-05 Campaign Manager is approved Phase 2 scope only. Read docs/PHASE_2_CAMPAIGN_MANAGER.md before work. Enforce server-time schedule, deterministic single winner, consent and plan gates, trusted template rendering and unchanged baseline configuration; no price/theme mutations, automatic cart additions or unsupported audience inference. Update merchant guide/search and verify actual tests.

- P2-03A Smart Bundles is approved Phase 2 only; read docs/PHASE_2_SMART_BUNDLES.md. Use native Shopify fixed/customized bundle primitives and supported discount mechanisms; validate untrusted cart selections and actual pricing, respect platform capability and other apps, no automatic optional paid items or raw code. Verify resource lifecycle/downgrade, actual cart/checkout and merchant docs. P2-03B experiment design separate.

- P3-03 Smart Customer Segmentation is approved Phase 3 only; read docs/PHASE_3_CUSTOMER_SEGMENTATION.md. Require verified tenant subject identity, approved data and applicable live consent; unknown is not a first-time customer. No fingerprinting, sensitive trait inference, cross-shop profiles, external AI on customer data, shopper-visible membership or unauthorized price changes. Use bounded typed rules, contextual fallback, deletion propagation and aggregate privacy protections. Update merchant guide and search mapping.

## Definition of done

Working implementation, relevant tests and documented commands, safe tenant/privacy behavior, no secrets, task acceptance verified. If local Shopify credentials or dev-store access are unavailable, say exactly what cannot be tested and leave the live acceptance item open.
