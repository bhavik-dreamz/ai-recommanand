# Shopify AI Product Recommendation App

Public multi-tenant Shopify app for product discovery, personalized recommendations, related/similar products, frequently bought together, complementary products, and smart upsell/cross-sell.

**Status: complete MVP planning specification (Steps 1–9). Application code not started; 0/14 implementation milestones complete.**

## Start here

- [PROJECT_SPEC.md](PROJECT_SPEC.md) — complete consolidated development specification, including all planning steps, architecture and agent workflow.
- [AGENTS.md](AGENTS.md) — shared coding-agent instructions.
- [CLAUDE.md](CLAUDE.md) — Claude Code entry point.
- [docs/TASKS.md](docs/TASKS.md) — sequential build roadmap and acceptance criteria.

## Merchant Help Center

- [Store owner manual and guide index](docs/merchant/README.md) — step-by-step setup, widget settings, privacy, reports, billing and troubleshooting (planned drafts until verified).
- [Mandatory documentation standard](docs/DOCUMENTATION_STANDARD.md) — every merchant-facing code change must update its guide, settings reference and contextual help.

- [Find settings & features](docs/merchant/FIND_SETTINGS.md) — planned merchant guide for direct setting navigation.

- [Merchant widget design guide](docs/merchant/WIDGET_TEMPLATE_BUILDER.md) — planned dynamic element and layout settings.

## Modular sources

- [Original Steps 1–4](shopify-ai-recommendation-app.md) (historical baseline)
- [Architecture](docs/ARCHITECTURE.md)
- [Step 5: Customer tracking](docs/STEP_05_CUSTOMER_TRACKING.md)
- [Step 6: Recommendation engine](docs/STEP_06_RECOMMENDATION_ENGINE.md)
- [Step 7: Storefront and admin](docs/STEP_07_STOREFRONT_AND_ADMIN.md)
- [Step 8: Analytics and billing](docs/STEP_08_ANALYTICS_AND_BILLING.md)
- [Merchant admin UI, settings and reports](docs/ADMIN_UI_AND_SETTINGS.md)
- [Widget visual and advanced template builder](docs/WIDGET_TEMPLATE_BUILDER.md)
- [App-wide settings search and feature discovery](docs/ADMIN_SEARCH_AND_DISCOVERY.md)
- [AI provider strategy and costs](docs/AI_PROVIDER_AND_COSTS.md) — no API key needed for MVP; managed API later
- [Subscription plans: Free, Pro and Pro Max](docs/SUBSCRIPTION_PLANS.md) — proposed pricing, feature matrix, usage limits and billing contract
- [Step 9: Release and operations](docs/STEP_09_RELEASE_AND_OPERATIONS.md)

Modular documents are the editable source of truth; PROJECT_SPEC.md is a combined snapshot. Later step-specific decisions supersede earlier baseline proposals. Preserve the original Steps 1–4 file. Update affected modular document and regenerate consolidated snapshot when specifications change.

- [Phase 2: Smart Merchandising & Profit Optimization](docs/PHASE_2_SMART_MERCHANDISING.md) — approved future scope, not MVP.

- [Phase 2: Smart Recommendation Campaigns](docs/PHASE_2_CAMPAIGN_MANAGER.md) — approved future scope, not MVP.

- [Phase 2: Smart Product Bundles & Mix-and-Match](docs/PHASE_2_SMART_BUNDLES.md) — approved future scope, not MVP.

- [Phase 3: Smart Customer Segmentation & Audience Builder](docs/PHASE_3_CUSTOMER_SEGMENTATION.md) — approved future scope; not MVP/Phase 2.

## Separate project proposal: SaaS Control Center

- [Independent multi-database management portal](docs/platform/PROJECT_SPEC.md) — database-first Next.js plan for monitoring multiple apps, separate from the recommendation MVP. [Cursor-ready project folder](docs/platform/README.md), [Next.js architecture](docs/platform/NEXTJS_ARCHITECTURE.md). [Connector design](docs/platform/DATABASE_CONNECTORS.md), [operator guide](docs/platform/OPERATOR_GUIDE.md), [task roadmap](docs/platform/TASKS.md). Planning handoff only; intended for its own private repository and deployment.

## Build with Claude Code or Codex

Clone repo, open root, start coding agent, and prompt: "Read AGENTS.md, PROJECT_SPEC.md and docs/TASKS.md. Implement T01 only, verify the scaffold and stop before T02." Do not build every feature in one turn. Use a Shopify developer account, development store, supported CLI/Node and local PostgreSQL. User must complete credentials/login and later commercial decisions. Never commit secrets or real customer data.

Proposed stack: official Shopify React Router template, TypeScript, PostgreSQL/Prisma, Shopify GraphQL Admin API, Web Pixels and Theme App Extensions; PostgreSQL-backed durable jobs. Redis/pgvector/external AI deferred until justified. Shopify App Pricing preferred for new public apps where supported. Proposed launch plans: Free ($0), Pro ($9.99/month), Pro Max ($29.99/month); owner approval, cost testing and Shopify configuration pending. Current repository is public; consider making it private before commercial implementation.
