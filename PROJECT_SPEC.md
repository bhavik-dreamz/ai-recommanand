# Shopify AI Product Recommendation App — Complete Development Specification

**Version:** 1.9 planning draft | **Date:** 2026-11-27 | **Status:** Steps 1–9 documented, no implementation or live tests.

This consolidated Markdown contains all requirements, logical schema, recommendation algorithms, implementation contracts, privacy controls, release plan and coding-agent instructions. Modular sources in docs/ and the original baseline remain editable sources of truth. Later step-specific decisions supersede earlier historical proposals. All defaults are proposed, not production commitments. Commercial pricing, hosting, protected-data approval and live transport/identity/attribution validation remain open. Start with T01 only.

## Contents

- Part A — Original scope, architecture and logical database (Steps 1–4)
- Part B — Implementation architecture
- Part C — Step 5 tracking
- Part D — Step 6 recommendation engine
- Part E — Step 7 storefront and admin
- Part E1 — Merchant admin UX, settings and reports
- Part E2 — AI provider and cost strategy
- Part F — Step 8 analytics and billing
- Part F1 — Subscription plans: Free, Pro and Pro Max
- Part G — Step 9 release and operations
- Part H — Task roadmap
- Part I — Agent instructions
- Part J — Merchant documentation and Help Center standard
- Part K — App-wide settings search and feature discovery
- Part L — Visual and advanced widget template builder
- Part M — Phase 2 Smart Merchandising & Profit Optimization
- Part N — Phase 2 Smart Recommendation Campaign Manager
- Part O — Phase 2 Smart Product Bundles & Mix-and-Match
- Part P — Phase 3 Smart Customer Segmentation & Audience Builder

## Part A — Original scope, architecture and logical database (Steps 1–4)

### Shopify AI Product Recommendation App

**Historical development baseline — Steps 1–4**  
**Status:** Architecture and requirements draft; implementation not started.  
**Scope:** Public Shopify app, built from scratch, supporting multiple merchants.

#### 1. Project overview

Build a Shopify app that recommends products based on storefront activity, product attributes, purchase history, complementary product relationships and merchant rules. The app should improve product discovery, cross-selling, upselling and average order value, with measurable recommendation performance.

##### 1.1 Objectives

- Track permitted guest and logged-in customer activity.
- Synchronize Shopify products, variants, collections and eligible order data.
- Generate personalized, related, similar and complementary product recommendations.
- Identify frequently bought together products and useful product combinations.
- Provide configurable storefront widgets without editing merchant theme source files.
- Give merchants control over recommendation rules, performance reports and billing.
- Keep each merchant's data isolated and respect customer privacy and consent.

#### 2. Application architecture

```mermaid
flowchart TD
    S[Shopify store] --> P[Web Pixel and storefront widgets]
    S --> A[GraphQL Admin API and webhooks]
    P --> I[Event ingestion API]
    A --> Q[Sync and background jobs]
    I --> D[(PostgreSQL)]
    Q --> D
    D --> R[Hybrid recommendation engine]
    R --> C[Recommendation cache]
    C --> W[Storefront widgets]
    W --> I
    D --> M[Merchant dashboard and analytics]
```

##### 2.1 Proposed technology stack

| Component | Technology |
|---|---|
| Shopify app | Shopify CLI and React Router app template |
| Merchant dashboard | React and Shopify Polaris components supported by the selected template |
| Backend | Node.js / TypeScript |
| Primary database | PostgreSQL |
| ORM | Prisma |
| Product similarity | PostgreSQL + pgvector and embeddings (Phase 2) |
| Caching | Redis, when required |
| Activity tracking | Shopify Web Pixels API and supported custom events |
| Data synchronization | Shopify GraphQL Admin API and webhooks |
| Storefront widgets | Theme App Extensions, app blocks / app embeds |
| Background processing | Durable job queue and workers |
| Advanced ML | Python if justified by future requirements |

Use the current supported Shopify app template and API version at implementation time. Do not assume that every storefront, checkout or customer data capability is available without approval.

##### 2.2 Hybrid recommendation engine

| Method | Input / approach |
|---|---|
| Recently viewed | Recent eligible product view events |
| Similar products | Product category, attributes, tags, title and price; semantic embeddings later |
| Related products | Collections, categories and merchant mappings |
| Frequently bought together | Distinct eligible orders containing product pairs; minimum support and confidence |
| Complementary products | Product compatibility attributes, merchant mappings and co-purchase evidence |
| Behaviour-based | Recent views, searches, cart additions and removals; recency and frequency |
| Trending products | Recent views or sales with time decay |
| Best sellers | Eligible sales counts over a configured time window |
| Cart recommendations | Products compatible with cart contents, excluding items already in cart |
| Upsell / cross-sell | Relevant alternatives or complementary items; price and compatibility checks |
| Collaborative filtering | Similar visitor or customer behaviour within a single store (Phase 2) |
| Buy again | Eligible past purchases, suitable replenishable items |
| Personalized offers | Merchant-configured eligible offers (later phase) |

##### 2.3 Recommendation pipeline

1. Receive shop, widget, visitor/session (if permitted), page and cart context.
2. Retrieve candidates from relevant algorithms and merchant-defined mappings.
3. Filter unpublished, unavailable, incompatible, excluded and duplicate products. Apply market, price and inventory constraints where applicable.
4. Normalize algorithm scores and combine them with configurable weights.
5. Apply merchant boosts and priorities; enforce exclusions over boosts.
6. Return ranked product IDs, reason codes, recommendation request ID and algorithm version.
7. Record actual impressions, clicks and eligible conversions to evaluate results.

Illustrative score (not trained or validated):

```text
score = 0.30 * behaviour_relevance
      + 0.25 * product_similarity
      + 0.25 * co_purchase_relevance
      + 0.10 * popularity
      + 0.10 * merchant_boost
```

Normalize signals to comparable scales and redistribute weights when signals are unavailable. Tune per widget and evaluate against a baseline. Use non-personalized related products or best sellers as a cold-start fallback. Avoid presenting scores as purchase probabilities unless calibrated.

An LLM API is not required for every request. Begin with deterministic ranking and precomputed relationships; introduce embeddings and advanced models later. Never send raw customer activity or unnecessary personal information to an external AI service.

#### 3. Features and merchant dashboard

##### 3.1 Modules

| Module | Function |
|---|---|
| Dashboard | Installation, onboarding, health and performance overview |
| Products | Product, variant and collection synchronization |
| Customer behaviour | Aggregate insights and consent-aware event processing |
| AI recommendations | Candidate generation and ranking |
| Product relationships | Similar, related, complementary and bought-together mappings |
| Product bundles | Suggested combinations; actual cart/bundle mechanics are separate |
| Widgets | Configure storefront placement, design and recommendation type |
| Rules | Merchant-controlled inclusion, exclusion, boosts and restrictions |
| Analytics | Impressions, clicks, add-to-cart, attributed orders and revenue |
| Plans & billing | Subscription lifecycle and entitlements |
| Settings | Configuration, privacy, retention and support |

##### 3.2 Widget configuration

- Heading, recommendation algorithm, layout (carousel/grid/list), number of products.
- Display product image, title, price and optional add-to-cart control.
- Responsive appearance and theme compatibility.
- Hide unavailable products; prevent duplicate recommendations where practical.
- Enable/disable per widget and placement; preview settings.
- Manual product mappings, exclusions, boosts, collection and price restrictions.
- Fallback strategy if the algorithm has insufficient data.

##### 3.3 Storefront placements

| Placement | Suggested widget |
|---|---|
| Homepage | Personalized recommendations, trending, best sellers |
| Product page | Similar, related, complementary, frequently bought together |
| Collection page | Relevant or personalized products |
| Cart page | Cart cross-sell and complementary items |
| Cart drawer | Complementary items, where compatible with the theme |
| Search page | Relevant product suggestions |
| Checkout / thank-you | Future extension, subject to platform and plan eligibility |

Theme integration should use supported app extensions. Cart drawer, checkout, thank-you and other placements need their own compatibility and eligibility checks. A recommendation widget is not automatically a Shopify bundle or a discount mechanism.

##### 3.4 Events to collect

| Internal event | Purpose |
|---|---|
| product_viewed | Product interest |
| collection_viewed | Category interest |
| search_submitted | Purchase intent; sanitize or minimize query data |
| product_added_to_cart | Strong purchase intent |
| product_removed_from_cart | Update preferences |
| checkout_completed | Eligible purchase signal; reconcile with order data |
| recommendation_impression | Actual visible recommendation exposure |
| recommendation_clicked | Recommendation engagement |
| recommendation_added_to_cart | Recommendation engagement / conversion funnel |

Use Shopify's supported standard events where available. Recommendation-specific events require supported custom instrumentation. Guest IDs are pseudonymous, not inherently anonymous; respect privacy settings and consent. Deduplicate events and avoid assuming a guest can always be linked to a logged-in customer across devices.

##### 3.5 Analytics definitions

- CTR = recommendation clicks / impressions.
- Click-to-order rate = attributed orders / recommendation clicks (define eligible population and window).
- Attributed revenue = eligible line-item revenue assigned under an explicit attribution model; account for refunds and currency.
- Show date ranges, widget breakdowns, clicks, conversions and data quality/sync status.
- Attributed revenue is not necessarily incremental revenue. Use A/B testing in a later phase to measure causal lift.

##### 3.6 Development priorities

**Phase 1 — MVP**

- App installation/authentication, tenant isolation, subscriptions and privacy requirements.
- Product/variant/collection synchronization and eligible order data.
- Consent-aware activity tracking, guest sessions and event deduplication.
- Related, similar, recently viewed, frequently bought together and basic behaviour-based recommendations.
- Theme widgets, manual rules, basic analytics and cold-start fallbacks.

**Phase 2 — Advanced AI**

- Semantic product matching using embeddings / pgvector.
- Collaborative filtering, materialized customer preferences, advanced ranking and combinations.
- Improved attribution, A/B testing and automated evaluation.

**Phase 3 — Premium features**

- Predictive purchase behaviour, visual matching, natural-language discovery.
- Personalized offers, automated optimization, advanced reporting and eligible checkout integrations.

#### 4. Database architecture

Use a shared PostgreSQL database with logical multi-tenant isolation. All store-owned records must carry `shop_id`. Every query, foreign key, cache key, job and recommendation request must be tenant-scoped. Use composite foreign keys such as `(shop_id, product_id)` referencing `(shop_id, id)` to prevent cross-tenant references. Consider PostgreSQL row-level security as defense in depth.

##### 4.1 Conventions

- `id`: UUID primary key unless specified; add `UNIQUE(shop_id, id)` on referenced tenant tables.
- `shop_id`: non-null foreign key to `shops.id` on all store-owned tables.
- Shopify GraphQL resource IDs: strings, not numeric IDs.
- Timestamps: timezone-aware (`timestamptz`); use UTC for storage.
- Money: fixed-precision decimal and currency code, never floating point.
- Flexible configurations: JSONB with validated schemas.
- Add `created_at` and `updated_at` to mutable entities as appropriate.
- Fields marked `?` are nullable. Exact lengths, enum values, deletion policies and Prisma mappings will be finalized during implementation.

##### 4.2 Logical schema (24 tables)

The following is a design reference, not an executable SQL or Prisma migration.

| # | Table | Fields (in addition to `id`, `shop_id`, where applicable) | Phase |
|---|---|---|---|
| 1 | `shops` | shopify_shop_id, shop_domain, shop_name, currency, timezone, status, installed_at, uninstalled_at? | 1 |
| 2 | `shopify_sessions` | template-compatible session ID (string PK), encrypted access token, scope, online/offline session details, expires_at?; minimize additional session data | 1 |
| 3 | `shop_settings` | tracking_enabled, personalization_enabled, recommendation_weights (JSONB), retention_settings (JSONB), settings (JSONB) | 1 |
| 4 | `products` | shopify_product_id, title, handle, description, product_type, category?, vendor, tags[], attributes (JSONB), image_url?, min_price, max_price, currency, status, available, updated_at | 1 |
| 5 | `product_variants` | product_id, shopify_variant_id, title, sku?, price, compare_at_price?, inventory_quantity?, available, options (JSONB) | 1 |
| 6 | `collections` | shopify_collection_id, title, handle | 1 |
| 7 | `product_collections` | product_id, collection_id; composite primary or unique key | 1 |
| 8 | `customers` | shopify_customer_id, total_orders, total_spent, currency, last_purchase_at? | 1 |
| 9 | `visitors` | visitor_key, customer_id?, consent_state (JSONB), first_seen_at, last_seen_at | 1 |
| 10 | `visitor_sessions` | visitor_id, device_type?, started_at, last_activity_at | 1 |
| 11 | `customer_events` | source_event_id, visitor_id?, session_id?, customer_id?, event_type, product_id?, variant_id?, collection_id?, search_query?, event_data (JSONB), occurred_at | 1 |
| 12 | `orders` | shopify_order_id, customer_id?, total_amount, currency, order_status, financial_status, ordered_at | 1 |
| 13 | `order_items` | order_id, shopify_line_item_id, product_id?, variant_id?, quantity, unit_price, refunded_quantity, net_amount | 1 |
| 14 | `product_relationships` | source_product_id, target_product_id, relationship_type, similarity_score, purchase_count, confidence_score, calculated_at | 1 |
| 15 | `product_embeddings` | product_id, embedding (vector), model_version, content_hash, updated_at | 2 |
| 16 | `customer_preferences` | visitor_id, preferred_categories (JSONB), preferred_brands (JSONB), preferred_attributes (JSONB), min_preferred_price?, max_preferred_price?, currency?, updated_at | 2 |
| 17 | `recommendation_widgets` | name, heading, widget_type, placement, product_limit, layout, configuration (JSONB), is_active | 1 |
| 18 | `recommendation_rules` | widget_id?, rule_type, conditions (JSONB), actions (JSONB), priority, is_active | 1 |
| 19 | `recommendation_items` | request_id, visitor_id?, widget_id, source_product_id?, recommended_product_id, score, rank, reason, algorithm_version, generated_at, expires_at | 1 |
| 20 | `recommendation_events` | recommendation_item_id, source_event_id, event_type, order_item_id?, attributed_revenue?, currency?, occurred_at | 1 |
| 21 | `analytics_daily` | widget_id, date, currency, impressions, clicks, add_to_carts, conversions, attributed_revenue | 1 |
| 22 | `subscriptions` | shopify_subscription_id, plan_name, status, price, currency, current_period_end? | 1 |
| 23 | `sync_jobs` | job_type, status, cursor?, retry_count, error_message?, started_at?, completed_at? | 1 |
| 24 | `webhook_events` | shopify_webhook_id, topic, status, retry_count, received_at, processed_at? | 1 |

For `shops`, there is no self-referencing `shop_id`. Adapt `shopify_sessions` to the official session adapter instead of assuming a custom schema is interchangeable. A dedicated plan, inventory location, market pricing, attribution or recommendation-request table may be useful as requirements expand. The MVP can defer some proposed tables where simpler storage suffices.

##### 4.3 Main entity relationships

```mermaid
erDiagram
    SHOPS ||--o{ PRODUCTS : owns
    SHOPS ||--o{ VISITORS : owns
    SHOPS ||--o{ CUSTOMERS : owns
    SHOPS ||--o{ ORDERS : owns
    SHOPS ||--o{ RECOMMENDATION_WIDGETS : configures
    PRODUCTS ||--o{ PRODUCT_VARIANTS : contains
    PRODUCTS ||--o{ PRODUCT_COLLECTIONS : belongs_to
    COLLECTIONS ||--o{ PRODUCT_COLLECTIONS : contains
    CUSTOMERS o|--o{ VISITORS : may_link
    VISITORS ||--o{ VISITOR_SESSIONS : starts
    VISITOR_SESSIONS o|--o{ CUSTOMER_EVENTS : contains
    PRODUCTS o|--o{ CUSTOMER_EVENTS : concerns
    CUSTOMERS o|--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS o|--o{ ORDER_ITEMS : references
    PRODUCTS ||--o{ PRODUCT_RELATIONSHIPS : source
    PRODUCTS ||--o{ PRODUCT_RELATIONSHIPS : target
    RECOMMENDATION_WIDGETS ||--o{ RECOMMENDATION_ITEMS : generates
    PRODUCTS ||--o{ RECOMMENDATION_ITEMS : recommended
    RECOMMENDATION_ITEMS ||--o{ RECOMMENDATION_EVENTS : records
    RECOMMENDATION_WIDGETS ||--o{ ANALYTICS_DAILY : aggregates
```

##### 4.4 Relationship types

```text
SIMILAR
RELATED
COMPLEMENTARY
FREQUENTLY_BOUGHT_TOGETHER
FREQUENTLY_VIEWED_TOGETHER
UPSELL
CROSS_SELL
SEMANTIC_MATCH
MANUAL_MATCH
```

Store directional product pairs with a unique constraint on `(shop_id, source_product_id, target_product_id, relationship_type)`. Prevent self-relations. Store relationship evidence and timestamps. For co-purchase ranking, use distinct orders and consider support, confidence and popularity bias. A product pair does not necessarily represent a validated multi-item bundle or physical compatibility.

##### 4.5 Example customer activity

| Visitor | Event | Product / search | Time |
|---|---|---|---|
| V001 | View | Phone | 10:00 |
| V001 | View | Phone | 10:02 |
| V001 | Search | Phone cover | 10:04 |
| V001 | View | Compatible case | 10:05 |
| V001 | Add to cart | Phone | 10:08 |
| V001 | View | Screen protector | 10:10 |
| V001 | Purchase | Phone | 10:15 |

Potential recommendations: compatible case, screen protector, compatible charger and other relevant accessories. Verify product compatibility before recommending. A customer who already purchased a phone may not need another phone immediately.

##### 4.6 Indexes and constraints

| Table | Recommended index / unique constraint |
|---|---|
| shops | UNIQUE(shop_domain); UNIQUE(shopify_shop_id) |
| shop_settings | UNIQUE(shop_id) |
| products | UNIQUE(shop_id, shopify_product_id) |
| product_variants | UNIQUE(shop_id, shopify_variant_id); INDEX(shop_id, product_id) |
| collections | UNIQUE(shop_id, shopify_collection_id) |
| product_collections | UNIQUE(shop_id, product_id, collection_id); INDEX(shop_id, collection_id) |
| customers | UNIQUE(shop_id, shopify_customer_id) |
| visitors | UNIQUE(shop_id, visitor_key) |
| visitor_sessions | INDEX(shop_id, visitor_id, last_activity_at) |
| customer_events | UNIQUE(shop_id, source_event_id); INDEX(shop_id, visitor_id, occurred_at DESC) |
| orders | UNIQUE(shop_id, shopify_order_id); INDEX(shop_id, ordered_at) |
| order_items | UNIQUE(shop_id, order_id, shopify_line_item_id); INDEX(shop_id, product_id) |
| product_relationships | UNIQUE(shop_id, source_product_id, target_product_id, relationship_type); INDEX(shop_id, source_product_id, relationship_type, similarity_score DESC) |
| product_embeddings | UNIQUE(shop_id, product_id, model_version); vector index when needed |
| customer_preferences | UNIQUE(shop_id, visitor_id) |
| recommendation_items | UNIQUE(shop_id, request_id, rank); INDEX(shop_id, expires_at) |
| recommendation_events | UNIQUE(shop_id, source_event_id); INDEX(shop_id, occurred_at) |
| analytics_daily | UNIQUE(shop_id, widget_id, date, currency) |
| webhook_events | UNIQUE(shop_id, shopify_webhook_id) |

Use idempotent upserts and appropriate composite foreign keys. Avoid over-indexing high-write event tables. Partitioning may be useful as volume increases; PostgreSQL partitioning can require changes to uniqueness constraints and deduplication design. Keep an explicit migration strategy.

##### 4.7 Capacity planning

Illustrative workload: 100 stores × 500 daily visitors × 10 events per visitor = 500,000 events/day. With 90 days of retention, this is 45 million activity records. At an assumed 500 bytes per record, the raw payload estimate is 22.5 GB, excluding indexes, row overhead, backups and other tables.

- Retention must be justified and configurable within legal/platform requirements.
- Aggregate older events when permitted; delete raw data on schedule.
- Precompute product relationships with background jobs.
- Cache recommendation candidates or results using tenant-scoped keys and short TTLs; invalidate when relevant inventory, rules or catalog data change.
- Monitor ingestion throughput, queue lag, recommendation latency, storage and error rates.

##### 4.8 Privacy, security and compliance

- Use official authentication flows; encrypt access tokens and secrets.
- Verify webhook signatures using the raw request body and process events idempotently.
- Authenticate merchant actions and validate storefront request context; treat client event payloads as untrusted.
- Respect Shopify customer privacy settings and consent requirements; support withdrawal and deletion.
- Request only necessary API scopes and obtain protected customer data approvals where required.
- Verify current order-history access limits and approvals (including `read_all_orders` if needed); support limited historical data.
- Implement required privacy webhooks: `customers/data_request`, `customers/redact`, `shop/redact`, and uninstall handling.
- Apply deletion to related events, preferences, recommendation records, caches and backups under a documented policy.
- Do not collect names, emails, phone numbers or sensitive identifiers unless justified and approved. Sanitize search terms and free-form payloads.
- Never expose individual customer behaviour or recommendations to another merchant.
- Use rate limiting, secure logs, least-privilege database access and tenant-isolation tests.

#### Historical handoff note (superseded by Steps 5–9)

At the time this baseline was written, the project had completed planning through Step 4. Steps 5–9 below now complete the MVP planning specification. The next planning step is **Step 5: Customer Activity Tracking System**, including pixel installation, guest identification, consent, event payloads, ingestion endpoints, deduplication and session handling.

##### Decisions still to finalize

- Exact app name, pricing tiers, hosting provider and monthly infrastructure budget.
- Shopify distribution, API version, access scopes and review requirements.
- Final Prisma schema and migrations, job queue implementation and retention policy.
- Widget attribution window, compatibility rules and recommendation scoring weights.
- Load testing targets, monitoring and operational support.

##### Official references for implementation verification

- Shopify app development: https://shopify.dev/docs/apps
- GraphQL Admin API: https://shopify.dev/docs/api/admin-graphql
- Web Pixels API: https://shopify.dev/docs/api/web-pixels-api
- Theme App Extensions: https://shopify.dev/docs/apps/build/online-store/theme-app-extensions
- Webhooks: https://shopify.dev/docs/apps/build/webhooks
- Prisma documentation: https://www.prisma.io/docs
- pgvector: https://github.com/pgvector/pgvector

These references are starting points; current API capabilities and policies should be checked before coding. No implementation, live testing, Shopify approval or production deployment has been performed as part of this document.


---

## Part B — Implementation architecture

### Implementation architecture

Status: proposed target, not an existing source tree. This refines Steps 1–4; build in the order in TASKS.md. Steps 5–9 provide detailed contracts and later implementation decisions (including Shopify App Pricing, market-aware rendering, order reconciliation and attribution). They take precedence over early illustrative route and schema proposals.

#### 1. Runtime and boundaries

Use a modular monolith initially: a Shopify React Router application serves authenticated merchant routes, public storefront endpoints, and webhook endpoints; a separate worker process handles synchronization, relationship calculation, retention, and aggregation using a durable PostgreSQL-backed job queue. Choose the queue implementation at T03 and record the decision. Redis and pgvector remain optional Phase 2 improvements.

| Boundary | Responsibility | Trust |
|---|---|---|
| Merchant admin | Settings, widgets, billing, sync status | Shopify admin authentication |
| Web pixel extension | Collect permitted events in Shopify sandbox | Untrusted client observations |
| Theme app extension | Render products; publish widget events | Untrusted client, signed app proxy for server data |
| Ingestion API | Validate, resolve tenant, deduplicate, persist | Write-only scoped pixel capability or verified proxy |
| Webhooks | Catalog/orders/uninstall/privacy | Shopify signature verification |
| Domain services | Tracking, catalog, recommendation, analytics | Server-only, explicit tenant |
| PostgreSQL | Tenant data, indexes, job state | Private network and least privilege |
| Worker | Durable asynchronous jobs | Server-only, tenant-scoped job context |

```mermaid
flowchart LR
  Admin[Shopify admin] --> Auth[Admin routes]
  Pixel[Web pixel] --> Ingest[Event ingestion]
  Theme[Theme widgets] --> Proxy[Verified app proxy]
  Shop[Shopify webhooks] --> Hook[Webhook inbox]
  Auth --> Services[Domain services]
  Proxy --> Services
  Ingest --> Services
  Hook --> DB[(PostgreSQL)]
  Services --> DB
  DB <--> Worker[Background worker]
  Worker --> API[Shopify Admin GraphQL]
  Services --> Rank[Recommendation engine]
  Rank --> DB
```

#### 2. Target repository layout

Adapt generated files rather than replacing the Shopify scaffold. Names below are proposed. Preserve routing conventions generated by the installed React Router template.

```text
/
  AGENTS.md
  CLAUDE.md
  README.md
  shopify-ai-recommendation-app.md
  PROJECT_SPEC.md
  docs/
    ARCHITECTURE.md
    STEP_05_CUSTOMER_TRACKING.md
    STEP_06_RECOMMENDATION_ENGINE.md
    STEP_07_STOREFRONT_AND_ADMIN.md
    STEP_08_ANALYTICS_AND_BILLING.md
    SUBSCRIPTION_PLANS.md
    ADMIN_UI_AND_SETTINGS.md
    ADMIN_SEARCH_AND_DISCOVERY.md
    WIDGET_TEMPLATE_BUILDER.md
    DOCUMENTATION_STANDARD.md
    merchant/                      # store owner guides, planned until verified
    templates/                     # new module guide template
    AI_PROVIDER_AND_COSTS.md
    STEP_09_RELEASE_AND_OPERATIONS.md
    TASKS.md
    decisions/
  app/
    routes/                         # auth, admin, API resource and webhook routes
    shopify.server.ts               # generated Shopify SDK configuration
    db.server.ts                    # single Prisma client
    config/env.server.ts
    lib/
      tenant.server.ts              # verified tenant context
      logger.server.ts
      errors.ts
    modules/
      shops/                        # installation, tenant and settings
      catalog/                      # products, variants, collections
      tracking/
        event.schema.ts             # pure shared-compatible contracts
        normalize.ts
        tracking.service.server.ts
        tracking.repository.server.ts
        identity.server.ts
        session.server.ts
        pixel-install.server.ts
        ingestion-auth.server.ts
      orders/
      recommendations/
        candidates.server.ts
        ranking.server.ts
        filters.server.ts
      widgets/
      analytics/
      billing/
      privacy/
      jobs/
    components/                     # admin-only shared components
  extensions/
    recommendation-pixel/
      shopify.extension.toml
      src/index.ts
    recommendation-widgets/
      blocks/
      assets/
      locales/
      shopify.extension.toml
  prisma/
    schema.prisma
    migrations/
  workers/
    index.ts
  tests/
    unit/
    integration/
    fixtures/
    e2e/
  .env.example
  .gitignore
  package.json
  shopify.app.toml
  [generated React Router / Shopify configuration]
```

Do not create empty modules merely to match the diagram. Add them as tasks require. Extension bundles must not import server modules; share only pure types/validation where tooling supports it.

#### 3. Server contracts and data

Use explicit TenantContext in all services/repositories. TenantContext contains internal shopId plus canonical shop domain obtained from verified installation/authentication; resolve once per request. No global mutable tenant state. Use composite foreign keys including shop_id, unique constraints and explicit tenant filters. Keep Shopify-generated session adapter shape compatible; map shop domains to internal shops at boundary. PostgreSQL transactions protect multi-record writes. Store money as decimal and currency, use UTC, use Shopify GIDs for catalog identity. Treat unknown/deleted product references as nullable or unresolved without inventing products.

| Resource (logical, map to scaffold) | Verb | Authorization |
|---|---|---|
| /app/* | GET/POST | authenticate.admin |
| /api/pixel/events | POST | installation-scoped write-only capability; no reads |
| /apps/recommendations/products | GET | Shopify-signed app proxy; server validates context |
| /apps/recommendations/widget-events | POST | verified proxy, permitted telemetry only; alternatively custom pixel events |
| /webhooks/* | POST | authenticate.webhook |

The external /apps/... prefix is illustrative; resolve the actual configured proxy path, including merchant customization. Verify request signatures, not merely origin headers. Use POST for writes, no writes in GET. Never expose internal UUIDs, secrets, or raw customer data in storefront output.

#### 4. Processing paths

Catalog sync: installation -> initial paginated/bulk GraphQL import -> upsert products/variants/collections -> product webhooks -> incremental refresh and periodic reconciliation. Handle throttling, pagination, retries, deletions and market-specific availability.

Tracking: consent -> normalized browser event -> scoped ingress -> bounded validation -> transactionally deduplicate and persist -> asynchronously aggregate -> future recommendation candidates. Step 5 defines details.

Orders: verified order webhook or approved GraphQL sync -> normalized order and line items -> reconcile updates/refunds/cancellations -> product-pair evidence. Never treat pixel purchase signals as financial truth.

Recommendations: request context -> tenant-scoped catalog candidates -> applicable algorithm -> constraints (availability, publication, compatibility, merchant rules) -> deterministic ranking -> response. Cache contextual candidates only initially; personalized cache requires tenant, visitor, market, widget and consent isolation. No cross-store pooling.

#### 5. Configuration and environments

Use development store first. Template determines actual required environment variables. Document DATABASE_URL, Shopify API key/secret and app URL, plus server-only ingestion signing key/rotation configuration; separate environments. No values in repo. Maintain .env.example with placeholders, and ignore .env*, except example, plus generated secrets, node_modules and local logs. Use HTTPS for app/pixel traffic. Validate configuration at startup.

Keep current supported Node, CLI, template, dependency lockfile and stable Shopify API version recorded. Use generated package scripts (dev/build/typecheck/lint/test as available); add missing quality scripts explicitly. CI runs install with lockfile, lint, typecheck, unit/integration tests with disposable PostgreSQL, build and relevant Shopify security checks.

#### 6. Deployment and scalability

Deploy app and worker separately from same codebase; managed PostgreSQL with backups and restore testing. Choose hosting/budget before production. Use bounded queues, retry with jitter, dead-letter handling, metrics and alerts. Proposed dev targets: max 20 events/32 KiB per request; event acceptance p95 under 300 ms and recommendation p95 under 300 ms in a declared load-test scenario, not guaranteed SLAs. Do not block storefront rendering on analytics.

Review privacy, network declarations, protected data permissions, API limits, billing and App Store requirements before submission. No production launch without live multi-store and privacy acceptance.

#### Plan entitlement boundary

Use typed Free/Pro/Pro Max feature and usage policy from SUBSCRIPTION_PLANS.md. Verify subscription effective state through Shopify App Pricing and enforce feature/limit gates across admin, storefront, ingestion and jobs. Use tenant-scoped atomic quota ledgers; no billing enforcement blocks privacy or security workflows.

#### Admin and AI boundaries

ADMIN_UI_AND_SETTINGS.md defines compact navigation, wizard forms, server-driven feature state, reports and validated settings. Optional Explore Our Apps is hidden by default pending platform review. AI_PROVIDER_AND_COSTS.md defines local-only MVP, optional managed provider adapter later, secret manager, catalog-only inputs and cost budgets. Do not require provider credentials for the local app or accept BYOK in MVP.

#### Help and diagnostics boundary

Repository-owned merchant Markdown, typed guide manifest, authenticated help route with safe rendering/search and contextual setting links. Publish only verified released articles; never expose raw diagnostics. Read-only widget health and app health use existing tenant-scoped services; do not create shopper events or mutate theme/cart. See DOCUMENTATION_STANDARD.md.

#### App search boundary

Typed allowlisted setting/route/help registry, local deterministic ranking, authenticated tenant-scoped widget search endpoint; no raw query logs or customer data. Use supported embedded navigation with field anchors and feature-state filtering. Search is read-only; no external provider required. See ADMIN_SEARCH_AND_DISCOVERY.md.

#### Widget design boundary

Versioned typed template JSON and fixed app-owned component registry per WIDGET_TEMPLATE_BUILDER.md. Merchant edits data, never executable markup; extension assets render via safe text/property APIs and allowlisted styles. Tenant-scoped template versions, plan enforcement, no preview telemetry; no raw HTML/JS/CSS/Liquid.

#### 7. References

- https://shopify.dev/docs/apps/build/build?framework=reactRouter
- https://shopify.dev/docs/apps/build/security/app-server/authenticate-every-request
- https://shopify.dev/docs/apps/build/security/storefront/declare-network-access
- https://shopify.dev/docs/apps/build/online-store/app-proxies
- https://shopify.dev/docs/apps/build/compliance/privacy-law-compliance
- https://www.prisma.io/docs

Verify against the selected stable version during implementation.

---

## Part C — Step 5 tracking

### Step 5 — Customer Activity Tracking System

Status: implementation specification; no code or live dev-store tests yet. Prerequisites: T01–T04 in TASKS.md. This document covers tracking only, not recommendation model training.

#### 5.1 Goal and scope

Capture permitted storefront activity for both guests and known customers, with reliable shop isolation, privacy controls and duplicate handling. Store enough signals to support recently viewed products, preferences, co-view relationships, cart relevance and eventual recommendation attribution. Default to anonymous/pseudonymous browsing; never require login.

MVP: Shopify Online Store app pixel plus authenticated order webhooks. Theme widget custom events are defined now and implemented when widgets exist. Checkout signals are best-effort; confirmed purchases come from Shopify server-side order data. Customer account and non-online-store surfaces are deferred.

```mermaid
sequenceDiagram
  participant V as Visitor
  participant P as Shopify app pixel
  participant I as Ingestion route
  participant D as PostgreSQL
  participant W as Worker
  V->>P: Product interaction
  P->>P: Check permissions and normalize
  P->>I: Bounded event envelope
  I->>I: Resolve installation, validate, rate limit
  I->>D: Atomic dedupe and persist
  I-->>P: Accepted / duplicate
  W->>D: Aggregate eligible events
```

#### 5.2 Step A — Scaffold and install the pixel (T05)

From the scaffolded app root, verify Shopify CLI help and generate a Web Pixel app extension:

```sh
shopify app generate extension --template web_pixel --name recommendation-pixel
shopify app dev
```

Preserve generated extension UID and strict runtime. Add the documented pixel scopes to existing scope configuration, do not replace existing scopes blindly: write_pixels and read_customer_events; add read_pixels if required to query existing pixel state. Check current access-scope and protected data requirements; obtain approval before collecting protected data in production.

Set explicit privacy purposes in extension TOML. Proposed conservative MVP: analytics AND preferences required; no advertising or sale/sharing. Reassess if business use changes.

```toml
[customer_privacy]
analytics = true
marketing = false
preferences = true
sale_of_data = "disabled"
```

Settings fields are generated/declared according to the selected extension schema. Use string fields for endpoint, installation identifier and scoped ingestion capability. These are browser-visible, not secrets. Do not place Shopify access tokens, signing keys or merchant credentials in pixel settings.

Implement an authenticated merchant action and idempotent provisioning service:
1. Resolve installed shop from verified admin context.
2. Verify merchant explicitly enabled tracking and the permissions/scopes are available.
3. Query existing WebPixel state; create with webPixelCreate if absent, update with webPixelUpdate if settings changed. Check GraphQL errors and userErrors.
4. Store pixel ID, provisioning status and last error (sanitized). Use shop-level lock to avoid duplicate provisioning.
5. Merchant disables tracking -> immediately block ingestion server-side, deactivate/delete pixel with supported API, invalidate capability and clear personalization cache. Retry failed deactivation without re-enabling ingestion.
6. Verify Connected state in development store Settings > Customer events. Record actual API version and test evidence.

#### 5.3 Step B — Event allowlist and payload mapping (T06)

Subscribe only to needed standard events with the Web Pixels extension SDK; do not forward entire events or use all_events as the collector. Verify event shapes in installed typings and Shopify references. Map into our versioned internal names.

| Shopify standard event | Internal type | Allowed business fields |
|---|---|---|
| product_viewed | PRODUCT_VIEWED | product GID, variant GID if present |
| collection_viewed | COLLECTION_VIEWED | collection GID |
| search_submitted | SEARCH_SUBMITTED | sanitized bounded query or catalog-derived keywords; omit if unsafe |
| product_added_to_cart | CART_ADDED | product/variant GID, quantity |
| product_removed_from_cart | CART_REMOVED | product/variant GID, quantity |
| cart_viewed | CART_VIEWED | optional bounded product IDs, no cart token |
| checkout_started | CHECKOUT_STARTED | minimal product context if approved |
| checkout_completed | CHECKOUT_COMPLETED | order GID if available and approved, no contact or payment fields |
| page_viewed | PAGE_VIEWED | optional approved page category only; off by default |

Use event.id for idempotency, event.clientId as a pseudonymous source identifier, event.timestamp as observed event time. Do not assume identifiers are stable across browsers, devices, consent resets or surfaces. Shopify API field types can change; build explicit per-event adapters. Resolve product and variant IDs from documented fields or existing catalog; reject ambiguous mapping. Limit custom widget event names to app-owned namespace, e.g. ai_recommendations:impression and ai_recommendations:click; include a server-issued recommendation item reference and product ID only. Custom events are not private channels: no secrets or customer identifiers in them.

Do not collect full URL/referrer, query strings from URL, email, phone, name, address, checkout/payment tokens, IP in app telemetry, user agent fingerprint, raw DOM, or complete checkout objects. Use search sanitization (length cap, strip contact-like strings; fail closed on suspicious content). Prefer derived catalog/category keywords to storing arbitrary search terms.

#### 5.4 Step C — Consent and identity (T06–T07)

Read init.customerPrivacy on pixel initialization. Subscribe to visitorConsentCollected and update the snapshot. Require analyticsProcessingAllowed and preferencesProcessingAllowed for the proposed collector; absent or false -> do not send, queue or retain new events. Shopify also enforces the pixel's declared privacy purposes. Do not bypass this via theme code or local storage.

On withdrawal, stop collection, drop pending local data, stop personalized output and initiate the approved unlink/deletion or retention handling. Implement consent withdrawal on supported storefront privacy integration as needed; do not rely exclusively on a final pixel request (it may fail). A consent snapshot sent by the client is not independently verified proof of consent. Server checks merchant enablement and stored restrictions; use short-lived personalized contexts and fail closed when the current request lacks permitted context. Contextual recommendations remain available.

Identity design:
- Use HMAC(server-side tenant-specific derivation key, canonical shop ID + clientId) for stored visitor_key. Raw clientId is processed transiently; no raw value in logs.
- Unique (shop_id, visitor_key). Same clientId in different stores yields different keys. Plan key rotation and erasure lookup before production.
- Never use old Shopify tracking cookies, fingerprinting, IP or device matching. Do not generate a tracking identifier when consent is missing.
- Guest MVP: keep customer_id null. Link to a customer only after a trusted Shopify identity signal (e.g. verified logged_in_customer_id in a signed app proxy request), with current consent and a carefully tested visitor binding. A proxy signature alone does not prove ownership of an arbitrary clientId. Defer persistent linking until a reviewed binding design and approved access exist.
- Start a server session on first accepted event. Proposed timeout: 30 minutes inactivity. Use server receipt time for session decisions and monotonic last_activity_at; retain bounded client occurred_at separately. Serialize session creation per visitor (row lock or equivalent) to avoid parallel duplicates. Late events must not reopen old sessions or move last_activity_at backwards.
- Cross-device identity merging is out of MVP scope. If browser identifiers are unavailable, do not invent a persistent identity.

#### 5.5 Step D — Transport and ingestion contract (T07)

POST /api/pixel/events (logical route, map to generated framework). The Shopify pixel runs in a sandbox, not an authenticated admin session. Design a separate, write-only endpoint. Shopify does not provide an intrinsic server-verifiable signature for each browser pixel event. A proposed signed installation capability contains issuer, audience=event-ingest, tenant/installation ID, key version, expiration; verify signature and active installation, rotate/revoke it, store no signing key in extension settings. It is **publicly observable/replayable** and limits tenant routing, not genuine event authenticity or individual identity. Rate limit per capability/install and globally, monitor abuse; never let it authorize data reads, billing or order writes. If Shopify's review or actual dev-store transport cannot support the design, stop and record the blocker; prefer a verified app proxy where supported, not a trust downgrade.

For theme widget traffic use Shopify's signed app proxy (verified with authenticate.public.appProxy). Do not assume app proxy works across checkout or pixel sandbox surfaces. Dev-store spike must test HTTPS, sandbox fetch, CORS/preflight, cross-origin custom storefront domain, configured network access, browser restrictions, ad blockers, and expiry/rotation. CORS and Origin checks are not authentication. Avoid cookies for cross-origin pixel ingestion. Declare required external hosts in Shopify app configuration per current rules.

Illustrative JSON (fake values):

```json
{
  "schemaVersion": 1,
  "events": [
    {
      "sourceEventId": "example-event-001",
      "clientId": "example-pseudonymous-id",
      "type": "PRODUCT_VIEWED",
      "occurredAt": "2026-11-27T09:30:00.000Z",
      "consent": {"analytics": true, "preferences": true},
      "productGid": "gid://shopify/Product/10001",
      "variantGid": "gid://shopify/ProductVariant/20001"
    }
  ]
}
```

Send capability using an approved transport (prefer a header if sandbox/CORS allows; never URL query or logs). No shop_id or customer_id accepted in body. Server derives tenant from verified capability; scope all lookups. Use fetch with keepalive for small payloads where supported. Do not delay rendering or checkout for delivery. Prefer small immediate sends; batching is optional and in-memory only initially. Bound retries to transient errors (at most two retries with jitter and while consent remains valid). No infinite queue or local-storage backlog. If expired, stop and await newly provisioned settings, do not self-issue a new credential.

Proposed bounds: 20 events and 32 KiB body per request, source ID/client ID 128 characters initially (verify platform length), query 128 characters, quantity 1–1000, timestamps within 24 hours of server time and not over 5 minutes in future; adjust with measured real payloads. Validate known event-specific fields and schemaVersion. Reject unknown fields and wrong-tenant product references. Unknown catalog product may be stored as unresolved GID when appropriate, never linked to a different shop. Return compact per-event statuses, no sensitive payloads.

| Status | Meaning |
|---|---|
| 200 | Persisted and/or already processed; per-event accepted/duplicate/rejected status |
| 400 | Malformed or unsupported envelope |
| 401/403 | Missing/invalid capability, disabled or inactive installation |
| 413 | Body too large |
| 429 | Rate limited |
| 503 | Temporary storage/service failure; limited retry |

For a valid batch, validate individual events and return bounded statuses; only acknowledge after transaction commits. Log counts and reason codes, not raw inputs. Set no-store on responses. Enforce HTTP method and content type.

#### 5.6 Step E — Persistence, deduplication and processing (T07)

Implement minimum Prisma models incrementally, consistent with Step 4: shops, shop_settings, products/variants (catalog task), visitors, visitor_sessions, customer_events. Additional proposed fields: shop_settings.pixel_id, pixel_status, capability_version; customer_events.received_at, schema_version, product_gid/variant_gid when unresolved. Add restricted consent state metadata, not a raw consent history dump. Store no raw client identifier. Keep customer_id nullable and defer customer profile until required.

Transaction for each eligible event:
1. Assert active tenant and merchant tracking allowed; validate consent gate.
2. Resolve visitor by tenant-scoped HMAC key and upsert, lock visitor for session resolution.
3. Resolve catalog IDs under same tenant; validate variant belongs to product.
4. Deduplicate by unique (shop_id, source_event_id), with namespace if multiple event producers share ID space. Create event and update session only for a newly inserted event.
5. Commit, return status. A duplicate cannot increase counts or refresh session. Handle concurrent uniqueness conflicts by retrying or returning duplicate without side effects.
6. Worker processes durable cursor/job and updates aggregates idempotently; do not execute recommendation calculations in request.

Indexes: UNIQUE(shop_id, visitor_key); UNIQUE(shop_id, source_event_id); INDEX(shop_id, visitor_id, occurred_at DESC); INDEX(shop_id, event_type, occurred_at); INDEX(shop_id, visitor_id, last_activity_at). Enforce tenant-consistent FKs for visitor/session/product/variant. Avoid over-indexing; measure queries.

Initial recommendation signal interpretation (not final scoring):
- Product view: weak interest; capped repeated views.
- Search: explicit intent if safe query matches catalog.
- Cart add: stronger intent.
- Cart remove: reduce current cart affinity, not necessarily product dislike.
- Purchase: suppress unnecessary repeat suggestions; complementary opportunities. Reconcile against verified orders first.

No purchase revenue from unverified pixel. Verified orders and line items are the authoritative input, even when checkout_completed never fires. Use explicit attribution windows later; do not double count order events and pixel events.

#### 5.7 Step F — Privacy lifecycle and operations (T08)

Merchant controls: enable/disable tracking, personalization toggle, pixel status, last successful ingestion, retention setting, aggregate event count and error rate. Do not show a raw customer activity feed with unnecessary identifiers.

Proposed raw event retention: 90 days maximum initially, subject to legal, merchant and platform requirements; use shorter period if appropriate. Schedule batched deletions and aggregate only when permitted. Delete/unlink derived visitor/session data, preferences, recommendation items/events and caches as applicable. Document backup expiry and re-deletion after restore.

Implement authenticated mandatory compliance webhook handlers (customers/data_request, customers/redact, shop/redact) plus app/uninstalled; handle duplicate deliveries and durable processing. On uninstall stop ingestion, revoke capability, cancel shop jobs and prevent data access; follow applicable deletion requirements. Keep only minimal operational audit metadata as permitted. Design a way to locate customer-linked records without storing direct personal information; anonymous records without a lawful linkage cannot be arbitrarily assigned to a person. Never claim compliance solely because these docs exist.

Metrics: accepted/duplicate/rejected counts, error rates, latency, queue lag, retention job health, pixel provisioning status; use tenant-safe labels and avoid visitor IDs. Define caps/alerting and degradation during overload.

#### 5.8 Step G — Testing and acceptance (T09)

| Test | Expected result |
|---|---|
| Pixel installed twice | One configured pixel, no duplicate subscriptions |
| Before consent or after withdrawal | No new tracked activity or personalized output |
| Guest views product | One correctly mapped tenant-scoped event |
| Same event twice concurrently | One event, no duplicate session/aggregate effects |
| Same clientId in shops A and B | Separate visitor keys and records |
| Shop A capability + shop B product | Reject or unresolved safely; never link cross-tenant |
| Forged/expired/revoked capability | Rejected; no write |
| Valid public capability reused | Bounded by dedupe/rate limit; never grants reads or identity |
| Forged customer identity | Not linked |
| 30-minute inactivity boundary | New session only after configured timeout |
| Unknown fields, large payload, invalid type/time | Rejected without raw payload logs |
| Checkout pixel blocked | Verified order still synchronizes |
| Network offline/ad blocker | Storefront continues; bounded retries/no hidden tracking |
| Uninstall/merchant disable | Ingestion disabled, keys revoked, jobs/cache controlled |
| Redaction request + restore | Related permitted data removed and cleanup reapplied |

Unit tests: event mappers, validation, privacy gate, ID derivation, session boundary, capability expiry, error classification. Integration tests with disposable PostgreSQL: transaction/dedup races, tenant constraints, jobs, retention. Manual/E2E on two development stores: pixel connection, actual consent banner, guest flow, cart, supported checkout, browser/network behavior and authenticated webhooks.

Done only when implementation builds, tests pass, live acceptance evidence is recorded, privacy and security review blockers are resolved. If no dev store or credentials, mark live tests pending; do not mark the task complete.

#### 5.9 Official implementation references

- Build/activate pixels: https://shopify.dev/docs/apps/build/marketing/build-web-pixels
- Events: https://shopify.dev/docs/api/web-pixels-api/standard-events
- Privacy: https://shopify.dev/docs/api/web-pixels-api/pixel-privacy
- SDK API: https://shopify.dev/docs/api/web-pixels-api/standard-api
- Custom events: https://shopify.dev/docs/api/web-pixels-api/emitting-data
- GraphQL mutation: https://shopify.dev/docs/api/admin-graphql/latest/mutations/webPixelCreate
- Access scopes: https://shopify.dev/docs/api/usage/access-scopes
- Proxy auth: https://shopify.dev/docs/apps/build/online-store/app-proxies/authenticate-app-proxies
- Network access: https://shopify.dev/docs/apps/build/security/storefront/declare-network-access
- Protected customer data: https://shopify.dev/docs/apps/launch/protected-customer-data
- Mandatory privacy webhooks: https://shopify.dev/docs/apps/build/compliance/privacy-law-compliance

Reviewed public reference material on 2026-11-27; verify exact API version, app review rules, SDK fields and sandbox behavior before implementation. The proposed signed capability transport, retention and session timeout are design choices, not Shopify-mandated defaults.


---

## Part D — Step 6 recommendation engine

### Step 6 — Product intelligence and hybrid recommendation engine

Status: implementation specification; all algorithms and thresholds are proposed and require testing. Prerequisites: T04 catalog, T09 tracking acceptance, T10 orders for co-purchase. Implement catalog-only fallback even if customer/order permissions are unavailable.

#### 6.1 Product requirements and release scope

MVP must support contextual related/similar products, frequently bought together (FBT), complementary/manual matching, recent views (with consent), trending/best sellers, cart cross-sell, and behaviour-based personalization. Implement deterministic scoring, explicit reason codes, merchant rules and fallbacks. Phase 2 adds semantic embeddings, collaborative filtering, richer bundles and experiments; Phase 3 may include visual matching, natural-language discovery, predictive models, personalized discounts and eligible checkout extensions. No paid model API is necessary for MVP. Do not represent rule-based scoring as a trained model.

#### 6.2 Catalog and order prerequisites (T04, T10)

- Import products, variants, taxonomy category, tags, vendor, descriptions (sanitize HTML), options, collections and explicitly configured product metafields using GraphQL Admin API. Use cursor pagination or supported bulk operations for larger catalogs. Stream bulk JSONL; validate completion and counts before applying deletion reconciliation. Track sync generation, source updatedAt, checkpoints and errors. Retry throttling with jitter; use actual GraphQL cost/throttle status; inspect GraphQL errors/userErrors even on HTTP 200.
- Import publication and availability information where allowed; Admin ACTIVE does not imply storefront visibility. Inventory quantity alone is not purchasable status. Resolve current Online Store and market context using supported storefront APIs/Liquid; never display an unlisted or unavailable product as an eligible item. Prefer live storefront presentation for price, currency and selected variant. Avoid assuming single-currency values apply in all markets.
- Request read_products and only additional scopes required by chosen inventory/publication fields. Use official template session adapter and offline authorized access for background tasks. Initial full import plus idempotent product/collection/inventory webhook handling (verify exact topics/scopes); reconcile periodically and invalidate changed candidate caches. Do not delete catalog based on a failed partial sync.
- Orders: read_orders with required protected customer data approval; default historical access is limited, request read_all_orders only if necessary and approved. Import minimal order GID, processed/updated timestamps, eligibility status, currency and line items with product/variant GIDs, quantities, discounted amounts and refunds. Avoid contacts, addresses and payment details. Use authenticated create/update/cancel/refund notifications and refetch authoritative current order where appropriate. Normalize paid/partially refunded eligibility; exclude test, cancelled, fully refunded and non-qualifying orders. Define treatment of partially paid orders (MVP exclude until paid), gift cards and product deletions. Recalculate affected pair contributions on change, never increment blindly on webhook retries.
- Order data unavailable -> disable FBT evidence from orders, use explicitly labeled catalog/co-view suggestions; no invented purchase counts. Use aggregate orders without customer-level linking unless separately reviewed and approved. Catalog-only mode is supported.

#### 6.3 Data and jobs

Use Step 4 tables products, product_variants, collections, product_collections, orders, order_items, product_relationships. Add explicit source_updated_at, catalog_sync_generation and order item net quantity/revenue fields as needed. Add migrations for product_daily_stats (shop_id, product_id, date, distinct_view_sessions, eligible_orders, net_units), product_pair_daily (shop_id, source, target, date, pair_order_count, co_view_sessions), job_runs and/or contribution ledger if needed for replay-safe incrementality. Every table has tenant-scoped unique keys and composite FKs; never introduce a global product lookup by naked Shopify GID.

Keep relationship rows directional, unique (shop_id, source_product_id, target_product_id, relationship_type). Fields: similarity_score [0,1], evidence_count, confidence_score [0,1], evidence_metadata JSONB (aggregate only), algorithm_version, computed_at, valid_until. Add indexes for tenant + source + type + score; enforce source != target. Persist only top K (proposed 50 per source/type), use streaming/chunked computation. For order pairs deduplicate distinct product IDs per order, cap abnormal orders (proposed 50 unique products; skip or review oversized orders rather than arbitrarily bias counts). For co-views use distinct sessions, bounded session windows and distinct product IDs; do not treat repeat refresh as multiple independent votes.

Jobs (proposed cadence, configurable with cost controls):
- catalog delta: events + periodic reconciliation daily;
- pair/popularity aggregates: hourly on dirty shops; rebuild eligible rolling window nightly;
- catalog similarities: on changed products, batched nightly reconciliation;
- retention: daily; invalidate affected derivatives;
- full recompute: merchant-triggered with rate limit; queue job, not HTTP blocking.
Use tenant + job type + window/version idempotency keys, leases, retries, dead-letter, cancellation on uninstall and transactional generation swap. Serve last valid generation during recalculation; never publish partial mixed generations. No scheduled work is running yet.

#### 6.4 Candidate generation algorithms

All candidate queries must filter tenant and use bounded results. Generate independent lists, normalize scores within defined formulas (not relative min-max per tiny candidate set), then deduplicate by product.

A. Similar products (substitutes): category match (0.35), weighted tag Jaccard (0.25), normalized attribute overlap (0.20), title token Jaccard (0.10), price proximity (0.10). Jaccard = size(intersection)/size(union), empty union -> missing signal. Price proximity = exp(-abs(ln(candidatePrice/sourcePrice))) for positive same-currency prices. Missing features are omitted and remaining weights renormalized; require at least category or meaningful attributes and minimum two usable signals, else no similarity score. Use category/collection/tag index to retrieve candidates before calculating. Exclude source itself. Brand is optional signal, not hard match. A score is relevance, not purchase probability.

B. Related products: shared collection/category + tag match, merchant-defined relationships, optional co-view evidence. Shared generic collections ("All", "Sale") are weak and configurable. Do not confuse similarity with compatibility.

C. FBT: N = eligible distinct orders in window; nA, nB = orders containing A or B; nAB = distinct orders containing both. Support = nAB/N, directional confidence = nAB/nA, lift = nAB*N/(nA*nB). If any denominator zero, no score. Proposed minimum nAB >= 3, nA >= 5; smooth confidence = (nAB+1)/(nA+2). FBT score = clamp(0.55*smoothedConfidence + 0.25*clamp(log2(max(lift,1))/3,0,1) + 0.20*min(nAB/20,1),0,1). Prefer lift > 1 for positive association, allow merchant confirmed exceptions. Example N=1000,nA=100,nB=200,nAB=40 -> support .04, confidence .40, lift 2, score ~.50. A->B and B->A differ. Do not infer causation or compatibility. If no eligible pair, fallback must have a different heading/reason; do not claim "frequently bought together" without evidence.

D. Complementary matching: structured merchant/category compatibility rules (e.g. phone model and case model exact match), explicit approved product pairs, co-purchases as candidate evidence only. Require positive compatibility for categories where physical fit/voltage/model/size matters; unknown compatibility suppresses specific compatibility claims. No speculative bundle discounts or automatic cart additions. For apparel "complete the look", use complementary categories, color/style attributes and merchant rules.

E. Popularity: count distinct eligible orders or distinct permitted view sessions per rolling 7/30 days, not raw clicks. Proposed normalized popularity = min(log1p(count)/log1p(referenceCount),1), referenceCount = max(1, shop's eligible product 95th percentile count); store signal provenance. Trending compares recent 7-day daily rate vs prior 23-day rate with smoothing and minimum recent volume. Best sellers use eligible sales, not views; if no orders, label popular products rather than best sellers. Avoid stale/unavailable products.

F. Recently viewed: latest eligible distinct product views for visitor, exclude current product, expire according to retention and active consent; order by latest view; no need for ML. Never expose another visitor's history.

G. Behaviour profile: take at most recent 100 eligible events from last 30 days; time decay exp(-ln(2)*ageDays/7). Proposed weights: view 1 (max 3/product/day), collection view .5, safe search match 2, add cart 4, remove cart -2 (cart affinity only), verified purchase 5 (category affinity; suppress immediate identical recommendation except replenishable products). Aggregate category/tag/attribute preferences with caps and nonnegative normalization. Use at least two distinct meaningful signals before labeling personalized; otherwise contextual fallback. Search matches catalog via safe tokens, never export raw search text. No customer-profile embeddings in MVP.

H. Cart recommendation: for each current cart product retrieve complementary/FBT candidates, exclude products already in cart, require compatibility where relevant. Combine max pair score with mean coverage across cart items, prioritize useful extras, cap duplicate categories. Upsell alternatives apply on product page; do not replace cart item automatically. Customer chooses.

#### 6.5 Hybrid ranker and constraints

Input: authenticated tenant context, widget configuration/version, placement, current product/cart (bounded), market/locale/currency and optional current consent-bound visitor context. Candidate sources: similar, FBT, complementary, popularity, behaviour, manual.

1. Generate per-source candidates (max 50 each; total bounded 200 proposed).
2. Apply hard filters: active, published, purchasable in context, merchant excludes, no duplicate/current product, cart exclusions, compatible where needed, price/category constraints, eligible widget/plan. Unknown live market availability -> fail closed or omit pending storefront validation. Exclusion wins over pin/boost. Manual pin never bypasses hard constraints.
3. Calculate hybrid relevance from scores in [0,1]. Example default product-page automatic widget weights: semantic/catalog similarity .30, complement .20, co-purchase .20, behaviour .20, popularity .10. Redistribute unavailable source weights only across present evidence; missing signal != zero observed relevance. Require a meaningful contextual or behaviour signal to call a result personalized. For FBT-only/similar-only/recently-viewed widgets use their dedicated ranking. Merchant configurable weights bounded and normalized; reject all-zero.
4. Apply bounded manual boost (0 to .15); clamp to [0,1], sort by score descending then stable product GID ascending. Pins occupy configured eligible slots; no duplicate pins. Apply simple diversity cap (max 2 per non-source category where meaningful; relax only for eligible similar-only widget, configurable).
5. Return top N (default 4, max 12). If insufficient, use allowed fallback sequence contextual related -> eligible popularity -> empty. Never add irrelevant products solely to fill count. Include fallback type and honest heading.
6. Generate signed opaque recommendation item reference only for permitted measurement, with tenant/widget/product/generation/expiry and no raw customer identifiers; persist request/items only as justified and consented. Use reason codes, not LLM explanations.

Illustrative example: eligible product with similarity .8, complementary .6, FBT .5, behaviour .7, popularity .4 -> .64 before boost. If behaviour unavailable, weighted remaining sum .50 / .80 = .625. Scores are relative ranking heuristics. Unit tests must verify exact arithmetic; avoid comparing across algorithms as probabilities.

#### 6.6 Serving contract and cache

Internal function recommend(context, widget): returns {requestId?, strategy, algorithmVersion, items:[{productGid, handle, variantGid?, reasonCode, rank, score?, itemRef?}]}. Score is internal/admin diagnostic; not needed on storefront. External API contract is Step 7. No access token, visitor key or private customer data returned. Product rendering uses fresh contextual storefront data; never treat stale DB price as binding.

Cache only contextual candidates initially with key shopId + widgetVersion + algorithmVersion + source/cart digest + market + catalog/rules generation. Proposed TTL 5 minutes; invalidate on catalog, rule, publication, availability and billing changes; recheck eligibility at read. Use in-process cache only for local dev; PostgreSQL precomputed relationships in production; add Redis after measured need. Personalized responses no-store; do not cache by product alone. On timeout, return safe contextual fallback or empty. Use bounded query timeouts; avoid N+1. Use explain analyze and load test before scaling.

#### 6.7 Phase 2/3 optional intelligence

- Product embeddings: build canonical text from title, taxonomy, sanitized description, explicit attributes; never send customer activity or PII. Select embedding provider/model/dimension, cost and data terms via ADR. Use content hash, model version, vector dimension, tenant filter, pgvector cosine similarity, explicit score calibration and re-embedding on changes. Keep current model until backfill validated. Evaluate approximate nearest neighbor recall vs exact scoped search; prevent cross-tenant leakage. No external provider required in MVP.
- Collaborative filtering: per-shop implicit interaction matrix with consented events, eligible order aggregates, time decay; only if sufficient density. Start item-item co-occurrence, later matrix factorization; no pooling merchant/customer data. Evaluate offline time split and cold-start; handle deletion/retraining. No fabricated predictions.
- Bundles: first recommend valid sets of 2–4 complementary items; true bundle SKU/discount creation is distinct, requires Shopify-supported mechanisms and explicit merchant/customer action. No automatic optional charges.
- Visual matching/NL search: separate approved design with image rights, product grounding, output schema, prompt-injection defense and provider privacy. Do not expose customer events to an LLM. Personalized discounts, buy-again, checkout and predictive purchase scoring require separate validation and product approval.
- Experiments: consent-eligible stable assignment, tenant-specific deterministic hash, explicit control, exposure event, predeclared primary metric and stopping rule; avoid misleading uplift from observational data.

- Phase 2 P2-04 Smart Merchandising & Profit Optimization: apply bounded business-goal boost after mandatory relevance and eligibility; inventory, newness, sales velocity, conversion and confidential margin signals. See PHASE_2_SMART_MERCHANDISING.md. No MVP changes or external API dependency.

- P2-05 Campaign Manager: resolve one eligible schedule/version per widget/context before ranking, preserve permanent widget configuration and hard constraints, restore normal results after end. See PHASE_2_CAMPAIGN_MANAGER.md. Phase 2 only.

- P2-03A Smart Bundles: bounded compatible candidate sets, merchant-reviewed publication, native fixed/customized bundle primitives, authoritative Shopify pricing and cart validation. See PHASE_2_SMART_BUNDLES.md. Existing MVP FBT groups unchanged. P2-03B retains separate A/B and attribution work.

- P3-03 audience builder: typed first-party commerce/interest rules, verified permitted subject binding, deterministic audience override, contextual unknown fallback and no audience labels in shopper response. See PHASE_3_CUSTOMER_SEGMENTATION.md; Phase 3 only.

#### 6.8 Verification

Unit fixtures: empty catalog, one product, duplicate tags, missing price, wrong currency, known FBT counts and asymmetry, cancelled/refunded order, incompatible accessories, manual exclusion vs pin, all-zero weights, cold start, no consent, cart duplicates, out of stock, deterministic ordering and fallback labels. Integration: two shops with same GIDs, job retries/rebuild, deletion/invalidation, concurrent catalog updates, market eligibility, API latency. Offline evaluate precision@K/recall@K/NDCG using time-split historical interactions (no future leakage), coverage, diversity and popularity bias; metrics only when sample permits. Launch with safe fallback; improve from measured results, not guaranteed revenue.

References: https://shopify.dev/docs/api/admin-graphql ; https://shopify.dev/docs/api/usage/access-scopes ; https://shopify.dev/docs/apps/launch/protected-customer-data ; https://github.com/pgvector/pgvector . Verify selected API version.

---

## Part E — Step 7 storefront and admin

### Step 7 — Storefront widgets, merchant dashboard and API contract

Status: implementation design. Depends on Step 6 ranking and Step 5 privacy/identity. MVP targets Online Store 2.0; checkout extensions, arbitrary cart drawers and legacy themes are not promised.

#### 7.1 Merchant onboarding and screens

The detailed canonical merchant UI, navigation, setup and widget wizard, premium visibility, settings inventory and reports are in [ADMIN_UI_AND_SETTINGS.md](ADMIN_UI_AND_SETTINGS.md). Use that design over this earlier summary. Explore Our Apps is conditional and disabled pending review; AI Settings uses local engine by default, see [AI_PROVIDER_AND_COSTS.md](AI_PROVIDER_AND_COSTS.md).

Use supported Shopify embedded app template, authenticated admin routes, Polaris components supported by that template, Shopify navigation and contextual save UX. Every server loader/action verifies admin session and shop; never accept arbitrary shop_id. Use offline access for jobs. Keep all screens usable with incomplete sync and no order approval.

| Screen | Components and states |
|---|---|
| Home | Setup checklist, sync health, widget activation, last 30-day aggregate metrics, empty/loading/error states |
| Setup | Connect installation, permissions status, initial catalog sync, explicit tracking enablement, pixel status, plan selection, add block deep link and test |
| Recommendations | Strategy descriptions, product preview, score/reason diagnostics for catalog-only examples, fallback preview |
| Widgets | List/create/edit/duplicate/disable, theme placement instructions, preview, version and updated time |
| Products | Search/paginate catalog, sync status, product relationships, exclude/pin actions |
| Rules | Manual includes/pins/exclusions, compatibility/category/price/collection filters, boost, priority; validation and conflict preview |
| Analytics | Date range, widget/strategy breakdown, attribution definition, currency-aware totals, export of aggregate results if approved |
| Billing | Current Shopify plan/status, entitlements, limits, link to Shopify plan selection; no custom card form |
| Settings | Tracking/personalization toggles, retention, sync status, timezone, support and privacy info |
| Support | Setup instructions, troubleshooting, contact and uninstall/data deletion information |

Onboarding states: INSTALLED -> CATALOG_SYNCING -> CATALOG_READY -> WIDGET_CONFIGURED -> merchant enables block in theme -> READY. Track independently: tracking DISABLED/PROVISIONING/ACTIVE/ERROR, order access MISSING/APPROVED, subscription state, block installation not automatically assumed. Show catalog-only recommendations without optional tracking. Setup does not automatically edit theme or opt shoppers into tracking.

#### 7.2 Widget types and placements

| Type | Heading example | MVP placement |
|---|---|---|
| AUTOMATIC | You may also like | Product, home (contextual fallback) |
| SIMILAR | Similar products | Product |
| RELATED | Related products | Product/collection |
| FBT | Frequently bought together | Product/cart, only evidence-based |
| COMPLEMENTARY | Complete the look | Product/cart |
| RECENTLY_VIEWED | Recently viewed | Product/home, consented |
| PERSONALIZED | Recommended for you | Home/product, only consented meaningful data |
| POPULAR | Popular products | Home/collection |
| BEST_SELLERS | Best sellers | Home/collection, verified order evidence |
| CART_CROSS_SELL | Add to your order | Cart page |
| UPSELL | Explore alternatives | Product, never automatic replacement |

Search page recommendations and cart drawers are later compatibility work. Use Theme App Extensions app blocks and optional app embed only when needed. Blocks placed via theme editor, merchant explicitly activates. Avoid theme source edits, Asset API writes and arbitrary DOM injection. App blocks cannot run in checkout; eligible checkout targets require separate extension and plan/approval checks. Shopify Plus is required for checkout information/shipping/payment step UI extension targets under current docs. Thank-you/order-status/post-purchase have distinct eligibility; defer to a separate design.

#### 7.3 Configuration and rules

Proposed schema extensions to recommendation_widgets: public_key unique per shop, version int, name, strategy, placements, heading/fallbackHeading, layout GRID/CAROUSEL, maxItems 2–12 (default 4), columns desktop/mobile, showPrice, showAddToCart, showImage, hideUnavailable (required true for MVP), enabled, style JSON (validated enums/ranges only), fallbackStrategy, timestamps. Use WIDGET_TEMPLATE_BUILDER.md for visual and advanced structured templates, dynamic tag registry, responsive preview and trusted component rendering. Never accept or deliver merchant-written HTML/CSS/JS/Liquid. Theme block settings choose widget key and safe presentation overrides; backend configuration owns strategy/rules. Block uses unique section/block IDs, CSS scoped to app wrapper, no global styles.

Rules: type EXCLUDE/PIN/BOOST/CATEGORY_ALLOW/COLLECTION_ALLOW/PRICE_RANGE/COMPATIBILITY; scope shop or widget; validate product GIDs against tenant; priority, enabled, version. Condition/action schema discriminated union, reject unknown fields. Exclusions and safety/availability win; allowed filters intersect; pins by priority and stable ID; cap boosts; preview conflicting rules. Optimistic concurrency (expected version) on edits; invalidate cache; audit sanitized change metadata. Default widgets generated idempotently; do not create duplicates on reinstall.

#### 7.4 API design (logical routes, adapt generated routing)

| Route | Verb | Auth / use |
|---|---|---|
| /app | GET | authenticated embedded admin dashboard |
| /app/widgets | GET/POST | list/create/configure widgets, validate ownership/version |
| /app/rules | GET/POST | list and edit rules |
| /app/products | GET | tenant-scoped cursor search |
| /app/settings | GET/POST | tracking and retention |
| /app/sync | POST | enqueue bounded resync |
| /app/analytics | GET | aggregate reports, bounded ranges |
| /app/billing | GET/POST | authoritative plan status / Shopify plan selection |
| /api/pixel/events | POST | Step 5 scoped public ingestion |
| /apps/recommendations/products | GET | authenticated Shopify app proxy, contextual request |
| /apps/recommendations/widget-events | POST | signed proxy or approved custom pixel event flow |
| /webhooks/* | POST | verify Shopify webhook authenticity; durable inbox |

Actual app proxy prefix/subpath is configured and may be customized by merchant. Verify signed query via SDK app-proxy authentication; do not trust shop query/body or Origin alone. Never let proxy signature authenticate an arbitrary user-supplied visitor ID. MVP public GET remains contextual; personalization uses a separately verified consent-bound short-lived visitor capability and POST proxy endpoint only after the binding spike passes. A browser identifier is not proof of account identity. If secure visitor context cannot be established within Shopify's supported sandbox/proxy restrictions, disable persistent personalization and recent views or use explicitly approved local-only consented session behaviour; no workaround using fingerprinting or unauthorized cookies.

Request contextual GET parameters: widgetKey (opaque public config identifier), placement (allowlist), productGid?, collectionGid?, market/country/locale hints, bounded cart product identifiers only if needed. Validate all; derive market context using supported platform data; hints are not authoritative. Do not put customer IDs or raw event IDs in query URLs. Cap parameter lengths and request rates. Server loads active shop, plan, widget config, source product scope and rule generation.

Response example (fictional):
```json
{
  "schemaVersion": 1,
  "strategy": "SIMILAR",
  "algorithmVersion": "heuristic-v1",
  "heading": "Similar products",
  "items": [
    {"productGid":"gid://shopify/Product/10001","handle":"example-shirt","reasonCode":"CATALOG_SIMILAR","rank":1}
  ]
}
```
Public response omits internal scores, IDs and tokens except opaque event reference when permitted. Return empty items for disabled/unavailable; 400 invalid, 403 unauthorized, 429 limited, 503 temporary; widget fails gracefully. Use no-store for personalized or event-bearing responses. Contextual candidate caching internal only initially. All mutations use CSRF/auth protections appropriate to generated app, runtime validation, method restriction, sanitized error codes and audit logs. Admin list pagination (default 25 max 100), analytics max 90-day query initially.

#### 7.5 Storefront rendering and cart behavior

1. Generate theme app extension via verified CLI, preserve generated config/UID. Add Liquid block(s) with heading/container, widget key, current product and safe contextual data. Load app JS/CSS only where active; respect theme editor design mode (no analytics or real customer tracking).
2. Request candidates asynchronously; never block main page rendering. Use AbortController/timeouts and progressive enhancement; no synchronous third-party script.
3. Fetch/present product details in current storefront market via supported locale-aware storefront mechanism (verify availability and API limits); validate handle/URL origin, publication, prices and selected available variants. Use textContent or safe escaping; no innerHTML from untrusted catalog. Do not expose Admin credentials.
4. Render accessible cards: localized price, alt text, focus-visible buttons, proper headings, keyboard carousel, previous/next controls, no auto-scroll by default, reduced motion, responsive grid. Lazy images, reserved aspect ratio to avoid CLS. No product if unavailable. Empty hides block or configured benign message, errors do not break theme.
5. Add to cart only on explicit customer click with valid variant. Use supported locale-aware Shopify Ajax Cart API for Online Store; variant selection for multi-variant products (default link to product if no selection). Handle 422/sold-out, loading and duplicate click protection. Never preselect paid extras or auto-add bundles. Cart drawer refresh is theme-dependent; use documented supported integration or provide cart link rather than brittle global events.
6. FBT group selection (optional MVP): all items unselected except current product if shopper explicitly selected it, clear prices and variants; explicit "Add selected products" action, handle partial or failed add per actual API response; no discount claim unless Shopify applies it. A recommendation group is not a Shopify bundle SKU.
7. When allowed, publish namespaced impression and click events via documented customer event API, or verified proxy transport. Impression only once per item/request after proposed >=50% visible for >=1s (IntersectionObserver, fallback only if meaningful), not merely returned by server; click only on intentional action. Dedup with event ID. Don't transmit events without required permissions. Use signed item reference and bounded expiry, no raw customer identifiers. Order attribution Step 8.

#### 7.6 Tests

Include all WIDGET_TEMPLATE_BUILDER.md template, tag, injection, plan-gate, preview parity and theme tests.

Two dev stores with different themes, mobile/desktop, supported app block and editor preview, uninstall/removal, inactive/expired plan, no consent, no products, market differences, translated currency, multiple variants, sold-out, cart failures, timeout/offline, keyboard/screen reader, XSS payloads in titles/rules, invalid proxy signature, cross-tenant widget key, anonymous cache isolation. Measure storefront performance before/after; no forced layout or blocking script. Record theme support matrix and screenshots from actual tests, not mocks.

References: https://shopify.dev/docs/apps/build/online-store/theme-app-extensions ; https://shopify.dev/docs/apps/build/online-store/app-proxies ; https://shopify.dev/docs/api/ajax/reference/cart ; https://shopify.dev/docs/api/checkout-ui-extensions/latest ; https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements .

---

## Part E1 — Merchant admin UX, settings and reports

### Merchant admin UX, configuration and reporting specification

Status: design only; implements T12/T13 refinements. No screens or functional code exist. This document supersedes the earlier illustrative navigation and settings inventory. Use the generated Shopify App Home framework, current supported Polaris components and App Bridge, not a separate login or imitation Shopify shell.

#### 1. Navigation and page map

Use compact primary navigation within Shopify, with secondary tabs and breadcrumbs/back actions for related routes. Proposed logical route paths; adapt to actual generated routing. Home is default. All pages verify admin auth and shop; server returns effective plan, permissions and feature readiness. No arbitrary tenant identifiers.

| Primary | Secondary page / logical route | Main content | Plan |
|---|---|---|---|
| Home | /app | Setup progress, KPI cards, widget status, catalog freshness, one contextual suggestion | All |
| Home | /app/setup | Guided resumable onboarding | All |
| Recommendations | /app/recommendations | Strategy library, reason labels, product preview | All; strategy gates |
| Recommendations | /app/recommendations/catalog | Products & catalog; search, status, sync, exclusions | All |
| Recommendations | /app/recommendations/insights | Aggregate customer interests and behaviour; no individual identity feed | Pro; advanced Pro Max |
| Recommendations | /app/recommendations/combinations | FBT, complementary, compatibility and manually matched pairs | Pro; advanced rules Pro Max |
| Recommendations | /app/recommendations/rules | Exclusions, pins, boost, price/category restrictions, automation | Free exclusions; Pro rules; Pro Max advanced |
| Widgets | /app/widgets | List, create, edit, duplicate, activate, pause, archive, theme instructions | All; limits |
| Widgets | /app/widgets/new | Step-by-step widget builder | All |
| Widgets | /app/widgets/:id | Settings, preview, theme placement, performance | All; ownership and limits |
| Analytics | /app/analytics | Overview, date/currency filter, metrics | All |
| Analytics | /app/analytics/widgets | Per-widget reports | Basic summary all; advanced Pro Max |
| Analytics | /app/analytics/products | Recommended product performance | Pro Max |
| Analytics | /app/analytics/funnel | Impression/click/cart/verified attribution funnel | Pro; advanced segmentation Pro Max |
| Analytics | /app/analytics/insights | Rule-based actionable suggestions | Pro; advanced Pro Max |
| Analytics | /app/analytics/export | Aggregate CSV export, export history | Pro Max |
| Settings | /app/settings | General, recommendation defaults, display, privacy, sync, integrations | All, contextual gates |
| Settings | /app/settings/ai | Algorithm controls and external AI readiness | All status; custom weights Pro Max |
| Settings | /app/billing | Current plan, usage, comparison, hosted plan selection | All |
| Settings | /app/support | Help, setup docs, contact, diagnostics and deletion information | All |
| Settings | /app/explore-apps | Other developer apps, optional directory | Hidden until policy and owner review |

Use actual installed UI components (page/section/card, tables, fields, badges, banners, tabs, pagination, confirmation, save bar, modal only on action). Responsive one-column stacking on small widths, readable typography, contrast, labeled controls, keyboard focus, descriptive errors, accessible charts with tabular fallback. Brand app independently; do not imitate Shopify or Sidekick. No fake performance data in live views. Mock previews explicitly labeled. Reuse custom components inside supported Shopify design language; do not override Shopify admin global CSS, inject arbitrary HTML/CSS/JS or build a competing shell.

#### 2. Reusable UI architecture

Proposed app/components/admin/: PageHeader, SettingsSection, FormField, EmptyState, InlineError, LoadingState, ConfirmDialog, SaveBarAdapter, PlanBadge, FeatureGate, UpgradeLink, SetupChecklist, MetricCard, UsageMeter, FilterBar, ReportTable, ChartWithTable, WidgetPreview, StatusIndicator, SyncStatus. Reuse generated routing/auth. Design tokens use supported Shopify components; custom storefront design isolated from merchant admin. Localize UI via translation keys; English initially. Number, date, time and currency formatting uses shop context, never mixes currency totals.

Every page must support loading, success, no data, error, permission missing, disabled, stale data and plan-lock states as applicable. Preserve unsaved edits when validation fails. Save with optimistic version and conflict resolution. Destructive operations require confirmation. Prefer inline errors; retry only safe actions. Use real accessibility testing, not just component labels.

#### 3. Premium visibility and upgrade suggestions

Use one shared server policy resolveFeatureState(feature, verifiedShop, plan, prerequisites): AVAILABLE, LOCKED_PLAN, NEEDS_SETUP, HIDDEN. If unimplemented, platform-ineligible (including Shopify Plus-only feature for non-Plus), disabled by owner/review or incompatible surface, HIDDEN takes precedence. If implemented and platform-eligible but current plan lacks feature, show clear disabled form/option with required Pro or Pro Max label and a separate intentional "View Pro plans"/"Upgrade to Pro Max" link. No functional interaction with locked control, no save-then-surprise gate. If plan is sufficient but missing consent/order permission/theme setup, show NEEDS_SETUP with relevant action or fallback, never mislabel as an upgrade requirement. On unknown subscription state, deny paid functionality and show verification pending.

Examples: Free merchant opens FBT -> read-only sample preview and Pro CTA; Pro merchant opens custom weighting -> disabled sliders with Pro Max explanation; no external AI provider -> advanced AI switch hidden until released; quota reached -> reset date plus optional plan comparison, not claim that upgrade guarantees sales. Upgrade flows use Shopify App Pricing only; never automatically charge. Do not advertise unbuilt features. No forced upgrade popup, repeated dismissed marketing, artificial countdown, guilt copy or guaranteed revenue. Persistent plan comparison and contextual locked labels are not transient promotions; separate optional promotional banner dismissals persisted per merchant/admin user where supported, not shared shopper identifiers. Never re-show same or substantially similar dismissed promotion; no auto-open modal. All mandatory privacy/security/access-to-own-data functions free.

Shared server entitlements enforce actual features on loaders, actions, storefront APIs, background jobs and exports; client rendering never grants access. Test direct endpoint bypass, plan downgrade, expired verification, conflicting feature flags and quota reset. See SUBSCRIPTION_PLANS.md.

#### 4. Getting Started wizard

Persist completed steps from verified state; resumable, skip optional steps, no false completion. Do not require extra login or API key. On install show an honest setup checklist.

1. Welcome and goals: choose product discovery, cross-sell, AOV or personalization as preferences (not guaranteed outcomes); confirm current plan.
2. Catalog connection: check scopes, sync progress (products/variants, last run, errors, retry), no manual catalog upload required.
3. Optional data access: show order permission and its purpose; if unavailable, offer catalog-only setup. Explain privacy and tracking separately.
4. Optional customer tracking: explicit merchant enable, pixel provision/check, actual development-store privacy test status, no forced shopper consent; disable option remains.
5. Create first widget: choose allowed strategy; show premium options clearly locked; default Free related products.
6. Configure design/placement: choose widget name, heading, layout and product count; show responsive preview.
7. Activate theme: use supported theme-editor deep link; choose theme, add app block, save in Shopify; return and verify where supported; otherwise ask merchant to confirm actual placement. No direct theme code changes.
8. Test and finish: sample product, eligibility, visible widget, mobile check, privacy and data status, first real event only if permitted. Show analytics pending until real data. Optional plan comparison, not forced.
9. Return to dashboard: show remaining optional tasks and help. Reinstall/plan change must not restart completed setup needlessly.

#### 5. Complete widget builder wizard

Step 1 Basics: internal name, widget type, placement (home/product/collection/cart based on plan and theme), enabled state (draft by default), eligible widget key. Step 2 Algorithm: strategy, fallback strategy and honest fallback heading, source product/context, ranking mode (default, Pro Max custom weights with normalized total), select matching/compatibility rules. Step 3 Targeting: included/excluded collections and products, minimum/maximum same-currency price filter, eligible markets/locale if implemented, skip current product/cart, compatibility, pin/boost as plan permits. Step 4 Layout: grid/carousel, desktop/mobile columns, 2–plan cap items (Free max 4), gap, card radius, image ratio, image/title visibility, localized price, optional add-to-cart, variant handling, arrows, alignment, heading text, approved color inputs. Use constrained CSS variables and trusted component rendering. Design step includes visual element library, Pro+ advanced structured templates and dynamic product tags per WIDGET_TEMPLATE_BUILDER.md; no arbitrary CSS/JS/HTML/Liquid input. Hide unavailable products is always enforced. Step 5 Preview: desktop/mobile/tablet, sample real eligible product selection or labeled fake fixture, preview mode emits no shopper telemetry, empty/error/loading views, plan limit warnings. Step 6 Publish: validate all constraints, save version, activate configuration if within cap, open theme editor, confirm merchant placement and allow pause. Publishing config does not imply block installed. Version rollback via saved previous safe config optional later; preserve settings on downgrade. Separate widget appearance from algorithm config and merchant theme overrides; explicit precedence defaults < widget < allowed block override. Keep server-enforced limits.

#### 6. Settings inventory (all sections)

| Section | Controls / fields |
|---|---|
| General | Shop display name read-only from Shopify, timezone default shop, locale, supported report currency presentation, application enable/pause, setup checklist status |
| Recommendation defaults | Default eligible strategy, fallback strategy/heading, default item count, current-product/cart exclusion, duplicate/category diversity, popularity window (bounded presets), contextual fallback |
| AI and ranking | Mode status (local heuristic / external available later), default weight summary, custom weights Pro Max, candidate/recompute status, explanation of reason codes, semantic enhancement toggle only when implemented/eligible |
| Product filters | Excluded products/collections, include constraints, tags/categories, same-currency price bounds, availability/published enforced, gift-card treatment, eligibility test |
| Combinations | Minimum FBT evidence threshold (bounded safe preset; never allow no evidence), manual pairs, compatible model/size rules, max combination items, no automatic paid additions |
| Personalization | Merchant allow/disable, actual privacy permission status, history window limited by retention/plan, recently viewed controls, consent fallback, no fingerprinting |
| Widget defaults | Heading, fallback heading, layout, desktop/mobile columns, image aspect ratio, spacing, rounded corners, title/price/cart display, safe theme colors, typography inherit, accessibility defaults |
| Storefront activation | App block placement, theme editor links, status verified/unknown, storefront preview, per-widget pause, troubleshooting |
| Tracking and privacy | Tracking enable, pixel status, last event, allowed purposes, retention days (max plan and legal/platform limits), revoke/disable, data access/export and deletion workflows, link to privacy policy; these controls never paywalled |
| Catalog and order sync | Catalog totals and status, last successful sync, job progress/error code, supported resync action with cooldown, approved scopes/order availability, no protected data in diagnostics |
| Analytics | Report date range defaults, currency, attribution definition/window (7 days default; changes versioned, not retroactively invented), timezone, comparison mode, freshness; advanced filters plan-gated |
| Plans and usage | Effective/pending plan, verified status, widget and rule caps, monthly request/event meters, reset time, upgrade/downgrade, provider-hosted billing |
| Notifications | Optional merchant admin notices for sync errors, usage thresholds, setup status; no shopper marketing email. Email channel deferred until sender, opt-in and support policy approved |
| Integrations | Shopify native status, provider mode availability, external AI data disclosure and opt-in if released; merchant BYOK hidden MVP; no API secret displayed |
| Help and data | Documentation, contact, sanitized support diagnostic reference, merchant data access, mandatory privacy request status, uninstall instructions |
| Explore Our Apps | Hidden by default; optional policy-approved directory only, see section 8 |

All forms have explicit defaults, validation and reset-to-default for safe non-destructive settings. Persist shop_settings typed columns for safety-critical toggles, schema-versioned validated JSON for presentation/defaults; never trust arbitrary JSON. Add shop_settings.version and updated_at, onboarding_progress, merchant_notice_dismissals (tenant and admin user where supported), widget configuration versions, optional consented external AI settings later. Do not use merchant-facing settings to control platform-wide secrets or developer feature flags. Privacy withdrawal, uninstall and redaction override enablement and plan.

#### 7. Analytics and reporting center

Build on STEP_08_ANALYTICS_AND_BILLING.md metric definitions and authoritative attribution. No mock values in real dashboard. Default last 7 days Free, last 30 Pro/Pro Max; allowed lookback 7/30/90. Use current shop timezone and currency grouping, comparison to previous equal period only when available, fresh-through timestamp, data completeness/permission/consent note. Date filters and exports enforce limits server-side, avoid silently truncating ranges. No causal claims. Zero vs unavailable distinct.

| Report | Columns/cards and visualizations | Access |
|---|---|---|
| Overview | Impressions, clicks, CTR, attributed cart signals if supported; trend lines, enabled widgets | All basic |
| Revenue | Verified attributed orders, units, net line revenue, click-to-order rate, refunds; line chart, currency selector | Pro+ when linkage verified |
| Widget report | Name, placement, strategy, exposures, clicks, CTR; advanced conversion/revenue by widget, comparison and sorting | Basic all; advanced Pro Max |
| Product report | Product/variant (as eligible), recommendation exposures, clicks, net attributed units/revenue, top recommended items | Pro Max |
| Funnel | Impressions, clicks, cart signals, orders; distinct linked cohort only when verifiable; otherwise separate stage counts without false funnel conversion | Pro+ |
| Customer insights | Aggregated category/price-band interests, recent popular products, session-level aggregate signals, no raw visitor timeline; suppress low sample cells (proposed <10 distinct sessions) | Pro+ |
| Algorithm report | Strategy, algorithm version, fallback rate, sample coverage, CTR, attribution where valid, no fabricated quality or uplift | Pro Max |
| Data health | Catalog/pixel/order sync status, permission, accepted/rejected aggregate counts, freshness and quota | All |
| Actionable insights | Deterministic suggestions e.g. enable a product-page widget if none, insufficient evidence for FBT, fix unavailable products, quota 80%, review weak widget after minimum sample; show underlying metric | Pro+; operational essentials all |
| Export | Download aggregate CSV with filters, date, currency, metric definition and freshness, formula injection prevention, bounded rows/rate | Pro Max (convenience export only) |

Data access obligation is separate from premium convenience exports: provide merchant access to their collected data via secure authenticated data access workflow or approved mechanism on every plan as applicable under Shopify requirements; customer data requests/redaction remain free. Design and verify access mechanism before submission, minimize direct identifiers, never expose another tenant. No premium gating on required access or privacy rights.

Report API: authenticated GET /app/analytics?report=...&from=...&to=...&currency=...&widget=...&sort=...&cursor=... (logical). Validate date, report, sort and filters; tenant-scoped queries; return {range, currency, updatedThrough, completeness, metrics, series, rows, nextCursor}. CSV generated server-side, escape formula prefixes, no untrusted formulas/HTML, no customer IDs in aggregate export. For large export use durable job and short-lived authenticated download, auto-delete; no public URLs. Incomplete attribution displays unavailable, not zero. Distinct order totals not sum of widget counts. See billing/analytics document for dedup and financial rules.

#### 8. Explore Our Apps — conditional directory

Owner wants a page to list their other products/projects. No app names or listing URLs supplied; do not invent them. Candidate location is a user-initiated page inside our own embedded App Home, not an admin UI extension. Shopify explicitly restricts cross-promotion in theme extensions/storefront blocks, admin UI blocks/actions/links, checkout and Sidekick extensions, and references to other apps in App Store listing content. General Built for Shopify promotion guidance requires dismissibility and avoids pressure; this does NOT establish blanket approval for our directory. Obtain current policy/reviewer confirmation before enabling; default developer flag exploreAppsEnabled=false in all environments except local synthetic preview. Hide navigation and route (404) when disabled. Do not submit a hidden unreviewed live feature as a way around review; disclose and review before activation.

If permitted, show opt-in directory under Settings/Help (or link to developer's approved external portfolio if allowed). Each verified listing entry has name, icon (owned rights), short factual description, category, actual approved Shopify App Store listing URL, published status and display order. Use deployment-owned allowlist (not merchant-editable HTML/URL); validate https apps.shopify.com host and approved paths, no referral identifiers/customer data, no automatic install, no deceptive ranking or fake reviews. Cards have explicit "View app listing" link only; merchant chooses to leave/open listing. No embedded cross-app login, store data sharing, automatic install, external purchase or unrelated service promotion. If directory disallowed, omit entirely and use approved separate developer marketing surfaces outside app. Optional promotion banners dismissible permanently for same/similar content. No promotions shown to shoppers.

#### 8.1 Merchant help and health diagnostics

Implement Help & Support > searchable Help Center, contextual Learn more links beside settings, and read-only Widget Health Check plus App Health summary per DOCUMENTATION_STANDARD.md. Guides in docs/merchant remain planned until verified. Check widget configuration, catalog, eligibility, plan/quota, fallback and placement only where verifiable; return unknown when not detectable. No test telemetry or storefront mutation. Keep required privacy/support help available on all plans. Support references are opaque and sanitized; no raw customer data or secrets. Every new module or setting requires updated merchant guide and help mapping in the same change.

#### 8.2 Find settings & features

Implement app-specific search per [ADMIN_SEARCH_AND_DISCOVERY.md](ADMIN_SEARCH_AND_DISCOVERY.md): accessible app destination from Home/Settings/Help, grouped settings/pages/widgets/reports/help, synonyms and typo tolerance, direct field/tab deep links, server-filtered feature states and tenant widget search. Do not recreate Shopify global admin search or intercept its shortcuts. Add local settings filter, quick navigation and bounded favorites/recent destinations as specified. Search is read-only and free; no API provider. Every exposed setting must map to typed registry and merchant help, verified against actual UI.

#### 8.3 Advanced recommendation widget design

See [WIDGET_TEMPLATE_BUILDER.md](WIDGET_TEMPLATE_BUILDER.md) for the visual/advanced design workspace, dynamic product tags, element-level settings, responsive preview, draft/publish and safe downgrade fallback. Generated HTML preview is read-only; runtime layout is typed JSON and trusted extension code. All new fields map to search and help.

#### Phase 2: Smart Merchandising

Recommendations > Smart Merchandising (hidden until released), goal picker, data readiness, thresholds, preview before/after, per-widget overrides and eligible profitability report. See PHASE_2_SMART_MERCHANDISING.md. All cost-sensitive views require verified staff access; no shopper disclosure. No MVP work.

#### Phase 2: Recommendation Campaigns

Recommendations > Campaigns (hidden until released): list/calendar status, six-step scheduling wizard, existing widget targeting, eligible strategy/template overrides, conflict preview, pause/resume/cancel, campaign reports. See PHASE_2_CAMPAIGN_MANAGER.md. No MVP work or direct theme/price changes.

#### Phase 2: Smart Bundles

Recommendations > Smart Bundles (hidden until released): configuration list, fixed/customized eligibility, six-step builder, group rules, compatible product suggestions, actual Shopify publication/discount state, preview and reports. See PHASE_2_SMART_BUNDLES.md. No arbitrary code, automatic paid extras or false discount claims.

#### Phase 3: Smart Customer Audiences

Recommendations > Audiences (hidden until released): preset/custom rule wizard, data readiness, aggregate preview, priority/assignment, contextual fallback, privacy and plan gates, aggregate performance. See PHASE_3_CUSTOMER_SEGMENTATION.md. No individual customer dashboard, unapproved identity linking, external AI or price changes.

#### 9. Admin acceptance checklist

- Every logical page has real loading/empty/error states, mobile and keyboard navigation, tenant verification.
- Setup and builder resume, validation, preview without telemetry, safe theme activation and downgrade.
- Locked feature labelled and visually/functionally disabled; required tier explicit, upgrade intentional, unsupported hidden; direct API tests.
- All settings have defaults and schema validation, protected toggles cannot be overwritten by presentation JSON; changes invalidate caches.
- Report arithmetic, range caps, missing data, currency/timezone, low sample suppression, safe CSV, mandatory data access for all.
- Dismissed promo stays dismissed; Explore Apps absent until verified approval and populated actual links.
- No API credentials in merchant-facing UI, no unsupported external AI mode advertised; fallback works without API.
- Verify current Shopify App Home/Polaris components, current review and Built for Shopify guidance before release.

References (checked 2026-11-27): https://shopify.dev/docs/apps/design/app-structure ; https://shopify.dev/docs/apps/launch/built-for-shopify/requirements ; https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements ; https://shopify.dev/changelog/posts/updated-online-store-promotion-app-store-requirement ; https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing/redirect-plan-selection-page .

---

## Part E2 — AI provider and cost strategy

### AI provider strategy — local recommendation engine, managed OpenAI, optional future BYOK

Status: design. Owner asked whether store owners need to supply API keys. Default decision: **no OpenAI API required for MVP and no merchant API key required.** Developer-managed OpenAI API is recommended for optional advanced AI after implementation, cost testing, owner approval and data-use review. BYOK deferred. No provider account, key or paid API call has been configured.

#### 1. Recommendation engine modes

| Mode | Plan / stage | Execution | Credential |
|---|---|---|---|
| Local catalog heuristic | All MVP | PostgreSQL + TypeScript; similarity, related, recent/popular | None |
| Local hybrid ranking | Pro/Pro Max MVP | Behaviour, co-purchase, compatibility, weighted ranking | None |
| Managed semantic product matching | Proposed Pro Max Phase 2 | Server-side product embeddings + pgvector | Developer's OpenAI project/service-account key |
| Managed catalog enrichment/merchant insights | Optional Pro Max later | Structured catalog-only model output or safe aggregate insight, separately reviewed | Developer-managed key |
| Bring your own key (BYOK) | Deferred optional feature, not required | Tenant-specific provider adapter if approved | Merchant's own API project key |

ChatGPT subscription is separate from API usage. App owner pays API provider for managed usage; include measured API budget in approved Shopify subscription economics. Do not expose shared key to store owners, pass it to frontend or require them to subscribe to ChatGPT. Do not make model calls for every shopper view, recommendation or add-to-cart. Local deterministic ranker is always the core and fallback. No external model is needed for tracking, FBT, upsell, analytics arithmetic, UI or rule-based suggestions.

#### 2. Managed provider architecture

Future app/modules/ai/:
- provider.server.ts: interface embedProducts, optional structured enrichment; fake provider for tests.
- openai-provider.server.ts: official SDK, configured model, timeout and rate limits, server only.
- ai-policy.server.ts: plan + release flag + merchant opt-in + data-use approval + tenant budget gate.
- product-text.server.ts: sanitize canonical catalog-only fields, length cap, content hash.
- embedding.repository.server.ts: shop-scoped pgvector, model version, content hash, dimensions, status.
- ai-jobs.server.ts: durable batched background job, dedupe, retry/backoff, budget reservation.
- ai-usage.server.ts: tokens/requests/estimated actual costs, quota and audit.
No implementation during T01–T14 except optional disabled status UI and interface if needed; do not install SDK or require OPENAI_API_KEY for MVP build.

Server secret manager env OPENAI_API_KEY, OPENAI_EMBEDDING_MODEL, AI_PROVIDER_ENABLED=false, AI_GLOBAL_MONTHLY_BUDGET_USD, AI_PER_SHOP_BUDGET_USD (set approved values before enabling). Use restricted project/service-account key, separate dev/staging/prod projects, rotation, access logs and least privilege. Never use organization admin key for inference. Never log or include key in Shopify settings, Liquid, JS, API responses, repository, prompts or support diagnostics. Missing key/provider disabled -> local mode, not app startup failure. Only approved operator can switch global flags, models, budgets or secrets, outside merchant UI.

Flow: catalog change -> canonical safe text/title/category/approved attributes -> content hash -> tenant-scoped embedding cache check -> approved budget reservation -> batch embedding API request -> validate dimensions/model -> persist pgvector -> local similarity retrieval + hybrid ranking. Precompute async, never block page. Re-embed only content/model change. Product deletion removes vectors and jobs, uninstall/redaction appropriate derived data. No cross-tenant pooling even for identical products. Semantic similarity does not prove compatibility.

#### 3. Data policy and model safety

Only send sanitized approved catalog data; do not send raw customer behaviour, visitor IDs, search queries, orders/addresses, customer profiles, secrets, protected data or free-form merchant logs. Catalog descriptions can contain PII or prompt injection; strip HTML, apply allowed fields/length and sensitive-content screening, treat text as data, reject unsafe content. Do not let an LLM call Shopify APIs, change prices, publish widgets, send notifications or execute instructions embedded in product descriptions. If enrichment later, constrain output to schema/allowed values, ground in actual catalog, validate and require merchant confirmation for material changes. No invented product compatibility.

Review Shopify API terms, protected data and vendor/subprocessor disclosures, merchant agreements, applicable privacy law and OpenAI data controls before activation; obtain required permissions and opt-in where appropriate. API data is not used for model training by default unless opted in, but retention/abuse monitoring and endpoint-specific storage still need review; do not claim zero retention. Disable provider data-sharing opt-ins unless expressly approved. Maintain data flow and deletion policy, region/retention decisions, vendor contract review. If disclosure/approval unavailable, keep external AI off. No use of personal shopper data in external AI for this design.

#### 4. Cost controls and subscription economics

App provider cost is separate from merchant Shopify subscription. Model/price not pinned in planning: verify current model availability, dimensions, input/output token pricing and billing when implementing P2-01. Formula embedding cost = billable input tokens / 1,000,000 × current price per million tokens; for generation add output tokens × corresponding rate and other applicable charges. Example workload only: 1,000 products × 300 tokens = 300,000 input tokens for initial embedding, then only changed products; not a dollar quote. Budget separately for database/vector indexes, workers, provider overhead, support and retries.

Set approved hard application-side caps per tenant and global/monthly, token/request ceilings per job, concurrency, backoff for 429/transient errors, circuit breaker, no unlimited retries. Reserve estimated worst-case cost atomically before call, reconcile actual usage if provider returns it; unknown outcome treated conservatively, expire/reconcile reservations. Provider dashboard budgets may be alerts rather than hard limits; do not rely on them alone. Stop jobs at budget, local fallback still serves within Shopify plan limits. No automatic overage fee or paid upgrade. Separate provider allowance from recommendation-request quota. Show merchant only feature readiness and included usage if relevant, not shared key or internal global spend. Proposed Pro Max $29.99 price does not yet guarantee external API entitlement; launch with custom local ranking until cost/approval validated. Add explicit allowance to SUBSCRIPTION_PLANS.md before advertising managed AI.

Future logical tables ai_usage_daily (shop_id, day, provider/model, purpose, input_tokens, output_tokens, calls, estimated_cost_decimal, currency), ai_job_reservations (tenant/idempotency, estimated cost, state, expiry), ai_provider_configs (tenant mode, consent/disclosure version, status, secret reference only if BYOK added). Composite tenant keys, sanitized metadata, no raw model payload logs. Operator dashboard global health/usage/kill switch separate from merchant routes, RBAC, audit; no merchant access to other shops or provider credentials.

#### 5. Merchant AI Settings UI

MVP show read-only "Built-in recommendation engine — no API key required", strategy descriptions, data readiness (catalog/orders/tracking), last recompute, optional safe rerun, and custom weights Pro Max. Free/Pro custom weights disabled and labeled Pro Max. External AI controls hidden until implemented and platform/provider ready. Do not show nonfunctional "Connect ChatGPT" or ask for keys.

Phase 2 eligible Pro Max: "Enhanced semantic matching" toggle, explain catalog data sent to named provider, included limits, current model/version (read-only), processing status, last sync, failure/fallback, disable control, consent record, on-demand recompute within allowance. Merchant need not provide key. On disable stop new jobs and use local fallback, apply vector retention/deletion policy. No misleading AI quality guarantee.

Optional future BYOK only after explicit separate approval: merchant selects provider, enters restricted key in write-only authenticated form, server tests permitted capability, stores encrypted tenant-scoped secret in secret manager with rotation/revoke, returns masked status only; never echo or log key. Separate project access and billing responsibility clear; no charge to our provider on BYOK failure unless merchant explicitly chooses approved managed mode. Shopify plan entitlements remain; BYOK does not unlock Pro Max for Free or bypass quotas. Review Shopify billing/UX and OpenAI key terms before offering. Default disabled.

#### 6. Tests / milestones

T11 local ranking tests must run with no API key and network disabled. T12 AI settings no secret input or unsupported feature. T13 plan gating with mocked provider status. P2-01 provider ADR and data approval, fake SDK unit tests, content hash/dedup/model dimension, tenant scope, budget race, key missing/rotation, timeout/429, malicious product text, sensitive data rejection, deletion, fallback, cost/load test, real API test only when owner authorizes test credentials and budget. Do not claim model connected without real verification.

References (checked 2026-11-27): https://developers.openai.com/api/docs/guides/api-keys ; https://developers.openai.com/api/docs/guides/your-data ; https://developers.openai.com/api/reference/overview ; https://platform.openai.com/pricing/ ; https://shopify.dev/docs/apps/build/security/credentials-and-data/collect-only-the-data-you-need ; https://shopify.dev/docs/apps/launch/protected-customer-data .

---

## Part F — Step 8 analytics and billing

### Step 8 — Analytics, attribution, subscriptions and merchant controls

Status: design, not implemented. Depends on working widgets and verified orders.

#### 8.1 Metrics definitions

Keep event-level dedupe and aggregate at tenant/widget/strategy/date/currency. Store timestamps UTC; report shop timezone, explicit date bounds. Never sum different currencies as if same unit; show separately or approved documented conversion later.

| Metric | Definition |
|---|---|
| Impressions | Distinct accepted item exposures meeting visibility rule |
| Clicks | Distinct accepted recommendation clicks |
| CTR | Clicks / impressions (show n/a when denominator zero) |
| Attributed cart additions | Verified eligible widget-associated add-to-cart signals, deduped; client observations labeled as such |
| Attributed orders | Distinct eligible reconciled Shopify orders with >=1 attributed line |
| Attributed units | Net eligible attributed line quantity after returns/refunds |
| Attributed revenue | Net discounted eligible line-item merchandise revenue less refunds, excludes tax/shipping, by currency |
| Click-to-order rate | Distinct attributed click IDs resulting in >=1 attributed order / eligible distinct click IDs in defined mature cohort |
| Average order value | Net eligible order revenue / eligible orders; distinguish shop-wide vs attributed orders |

Example: 1,000 impressions, 100 clicks, 5 distinct converted clicks -> CTR 10%, click-to-order 5% (not incremental uplift). Multiple clicks may lead to one order, one click may associate with multiple orders; dedupe conversion cohort. Recent cohorts are incomplete until window matures. Never claim causal lift without controlled experiment.

#### 8.2 Attribution design and limitations

Proposed MVP: last eligible recommendation click for the same product/variant and same consented visitor or securely correlated cart/order context within 7 days; count a line once across all widgets. A view alone does not earn revenue attribution. No cross-device guessing. Use Shopify-supported cart/order correlation only after dev-store spike and privacy review. A signed itemRef proves issued candidate metadata, not purchase or genuine click.

Candidate linkage options (verify actual surface support): explicit opaque attribution marker scoped to tenant/widget/product on customer-initiated cart action, maintained using permitted platform metadata; reconcile against authoritative order lines and signature, do not overwrite merchant properties or leak private IDs into storefront/customer-facing metadata. Alternatively consented first-party visitor correlation only if verifiably bound. Never rely on untrusted checkout_completed alone, undocumented checkout identifiers, or arbitrary customer ID. If reliable linkage is unavailable, show impressions/clicks/cart signals and "revenue attribution unavailable"; do not fabricate revenue or correlate by IP.

Store recommendation request/item/event refs with bounded retention and version. Proposed attribution table: order_line_attributions (shop_id, order_item_id unique per tenant, recommendation_item_id, click_event_id, rule_version, attributed_quantity, net_revenue Decimal, currency, attributed_at, status). Add migrations and tenant FKs. Choose immutable winning click from eligible evidence using time then stable ID tie break, update financial values as order evolves, reverse cancellations and refunds. Reconciliation job processes order changes idempotently. Do not attribute whole order total to one recommended item. Partial refund allocation must use Shopify line-level data when available; if only total known, mark unknown rather than invent allocation. Retain audit provenance per policy; redaction removes or irreversibly aggregates eligible derivatives.

#### 8.3 Aggregation and dashboard

See [ADMIN_UI_AND_SETTINGS.md](ADMIN_UI_AND_SETTINGS.md) section 7 for full report inventory, filters, access and presentation. Required merchant access to collected data and privacy requests must not be gated by premium convenience CSV exports.

Use analytics_daily as materialized aggregate, not financial authority. Worker recomputes affected shop/time bucket from deduped events and attribution rows; transactionally upsert unique shop/widget/date/currency. Rebuild after corrections, timezone changes or deletion. Use distinct order counts across widgets at total level (not summing widget orders). Store strategy/version as dimension where needed. All chart filters tenant-scoped and bounded. Show sync freshness, attribution window, missing consent/permissions, sample counts, no-data and incomplete-period states. CSV export optional, aggregate only, authenticated, safe spreadsheet escaping. No customer-level exports MVP.

A/B testing Phase 2: stable consented randomized assignments, eligible population, control and variant, exposure logging, predeclared outcome, sample-size/stopping plan, confidence intervals, guardrails, no cross-store pooling. Observational metrics not equivalent to causal uplift.

#### 8.4 Billing and entitlement design

The canonical commercial and technical plan specification is [SUBSCRIPTION_PLANS.md](SUBSCRIPTION_PLANS.md). Owner requested Free, Pro and Pro Max. Proposed prices are FREE $0, PRO $9.99/month, PRO_MAX $29.99/month, with proposed 14-day paid trial. Included widgets 2/10/30, monthly recommendation requests 2,000/50,000/250,000, monthly accepted tracking events 10,000/250,000/1,250,000. Pro unlocks hybrid, FBT, personalization, cart and rules; Pro Max adds custom weights, advanced compatibility rules, analytics/export, priority jobs and higher limits. Advanced external AI and checkout are deferred. Privacy/security controls apply to all.

Use Shopify App Pricing when supported, authoritative provider reconciliation, typed server-side entitlements, atomic tenant-scoped quotas, and safe fallback on downgrade, quota or unverified status. No usage charges, automatic upgrades or live billing configuration. Exact feature matrix, schema additions, UTC quota semantics and lifecycle are in the canonical plan document. Proposed commercial terms require owner approval before listing.

Phase 2 P2-05: add campaign/version dimensions to existing deduplicated attribution and reports; record actual exposure context, not order-time inference; handle post-expiry conversions, refunds and fallback separately. No double-counting or causal uplift claims. See PHASE_2_CAMPAIGN_MANAGER.md.

Phase 2 P2-03A: bundle/version dimensions and authoritative order parent/component reconciliation, actual discount allocation, no double counting, verified attribution or unavailable, estimated gross margin only with authorized valid data. See PHASE_2_SMART_BUNDLES.md. P2-03B separate experiment design.

Phase 3 P3-03: aggregate audience/version reports with coverage, overlap and small-cell/differencing protection; verified attribution or unavailable, no individual profiles or raw member exports. See PHASE_3_CUSTOMER_SEGMENTATION.md. Required authorized data access/privacy remain all plans.

#### 8.5 Tests and acceptance

Duplicate exposure/click/order, invalid references, expired window, multiple widgets, multiple currencies, refund/cancel/partial refund, order without pixel, consent withdrawal/deletion, no linkage, timezone boundary, DST, zero denominator, replayed aggregates, two-shop access, billing sandbox/free/upgrade/downgrade/cancel/frozen/unverified, direct endpoint entitlement bypass, reinstall. Verify merchant plan flow in dev store with supported test methods; no actual charges. Document financial metric definitions in UI and README.

References: https://shopify.dev/docs/apps/launch/billing ; https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing ; https://shopify.dev/docs/apps/launch/protected-customer-data ; https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements .

---

## Part F1 — Subscription plans: Free, Pro and Pro Max

### Subscription plans — Free, Pro and Pro Max

Status: proposed commercial launch configuration and implementation specification. Owner requested three tiers. Prices, quotas, trial length and support capacity below are proposed defaults; approve before configuring paid plans or accepting merchants. This supersedes the earlier illustrative Free/Growth/Pro tiers. No billing has been activated.

#### 1. Plans and pricing

| Plan key | Display name | Proposed monthly USD | Trial | Audience |
|---|---|---:|---|---|
| FREE | Free | 0.00 | None; ongoing free plan | New and small stores |
| PRO | Pro | 9.99 | Proposed 14 days | Growing stores |
| PRO_MAX | Pro Max | 29.99 | Proposed 14 days | Larger and established stores |

Monthly recurring subscription only for MVP; no yearly pricing, overage charges, usage-based billing or automatic paid upgrades. Prices are configured in Shopify, not charged by the app. Trial eligibility and effective dates come from Shopify, not a locally invented trial. Do not advertise a trial until configured and verified. Each installed store has its own subscription and entitlements. A public Shopify app plan is unrelated to the merchant's own Shopify platform plan.

Shopify App Pricing is the preferred/default billing method for new public apps where supported; configure the three public plans and trial options through the Shopify app distribution/listing pricing interface. Use Shopify-hosted plan selection and platform-managed charges. Verify exact plan handles, effective contract status, subscription lifecycle events and Partner API Active Subscription/Historical Events for the selected integration. Do not assume legacy Admin GraphQL Billing API subscriptions or APP_SUBSCRIPTIONS_UPDATE cover Shopify App Pricing. Keep test and live plan mappings separate. No card collection or external payment link.

#### 2. Feature entitlement matrix

All permissions are additive: Pro includes Free; Pro Max includes Pro. Availability also depends on implementation completion, app/platform eligibility, merchant settings, data access and shopper consent. A paid plan never bypasses any safety filter, consent or protected customer data permission.

| Feature key | Free | Pro | Pro Max |
|---|---|---|---|
| related_products | Yes | Yes | Yes |
| similar_products (catalog heuristics) | Yes | Yes | Yes |
| recently_viewed (consent-gated) | Yes | Yes | Yes |
| popular_products (eligible view counts) | Yes | Yes | Yes |
| best_sellers (eligible orders) | No | Yes | Yes |
| frequently_bought_together | No | Yes | Yes |
| complementary_products | No | Yes | Yes |
| smart_cross_sell | No | Yes | Yes |
| smart_upsell | No | Yes | Yes |
| hybrid_ranking | No | Yes | Yes |
| behaviour_personalization | No | Yes | Yes |
| cart_recommendations | No | Yes | Yes |
| manual_product_matching | No | Yes | Yes |
| product_exclusions | Yes | Yes | Yes |
| custom_rules (pin, boost, category/collection/price filters) | No | Yes | Yes |
| custom_algorithm_weights | No | No | Yes |
| advanced_compatibility_rules | No | No | Yes |
| basic_analytics (views/clicks/CTR) | Yes | Yes | Yes |
| revenue_attribution (verified order linkage required) | No | Yes | Yes |
| advanced_analytics (widget/strategy/time breakdown) | No | No | Yes |
| csv_export (aggregate only) | No | No | Yes |
| optional_standard_attribution_removal (only if permitted; otherwise not offered) | No | Conditional | Conditional |
| priority_job_processing | No | No | Yes |
| privacy_security_controls | Yes | Yes | Yes |

Required compatibility checks apply to all plans. Advanced compatibility rules mean merchant-configurable rule authoring, not exclusive access to safety checks. For MVP use only Shopify-permitted standard attribution where applicable; do not use App Name Branding in recommendation widgets unless specific Shopify criteria are met. Do not use attribution to promote other apps. Do not sell branding removal unless current Shopify rules expressly allow the distinction; otherwise hide the feature for every tier. MVP widget layouts: grid/carousel and basic styling for all. Free placements: product/home. Pro and Pro Max: product/home/collection/cart, subject to supported themes. Cart drawers, checkout and legacy-theme integrations are not guaranteed.

Pro Max adds meaningful MVP capabilities (custom hybrid weights, compatibility rule authoring, aggregate reporting/export and higher limits) without depending on paid AI APIs. Semantic embeddings/pgvector, collaborative filtering, A/B testing, enhanced bundles, visual matching, natural-language search and eligible checkout upsells are future features; propose Pro Max access after implementation, cost review and owner approval. Keep flags off and do not list these as included in a live plan until ready.

Additional proposed feature gates: visual_widget_builder all plans; advanced_widget_templates and advanced_widget_styles (including dynamic gallery and grouping) Pro/Pro Max; reusable_template_library proposed Pro Max Phase 2 only. See WIDGET_TEMPLATE_BUILDER.md. No arbitrary user HTML/JS/CSS/Liquid on any plan. Downgrade preserves advanced template drafts; serve a validated basic preset or pause. Owner approval pending for allocation.

Phase 2 Smart Merchandising (P2-04, approved for future scope, plan allocation proposed): Free balanced existing ranking; Pro/Pro Max conversion/AOV, inventory-aware, new arrival, overstock and slow-selling goals; Pro Max estimated margin, custom per-widget goals/weights and profitability reports. No external API required. Do not advertise until implemented, tested and commercial terms approved. See PHASE_2_SMART_MERCHANDISING.md.

Phase 2 P2-05 Campaign Manager (owner-approved future scope, allocation proposed): Free none; Pro 5 enabled active/scheduled configurations, one-time schedules, seasonal/collection campaigns, basic priorities, approved design overrides and basic analytics; Pro Max 25 plus recurring schedules, eligible audience targeting, advanced priority and report comparison. Existing quotas and entitlements still apply. See PHASE_2_CAMPAIGN_MANAGER.md. Do not advertise until shipped and pricing approved.

Phase 2 P2-03A Smart Bundles (owner-approved future scope, allocation proposed): Free no advanced bundles; Pro 10 enabled active/scheduled configurations, native fixed bundles, reviewed smart suggestions, supported discounts and basic analytics; Pro Max 50 plus eligible customized mix-and-match, advanced compatibility and reports, P2-04 profit optimization where available. MVP FBT unchanged. Shopify platform plan/capabilities separate from app subscription. See PHASE_2_SMART_BUNDLES.md; do not advertise before verified release.

Phase 3 P3-03 Smart Customer Segmentation (owner-approved future scope, allocation proposed): Free contextual baseline/no audience config; Pro 5 enabled preset audiences, widget assignment and basic aggregate reports; Pro Max 25 plus custom rules, VIP/spend/discount engagement, advanced reports and eligible campaign integration. Existing quotas apply; protected data access, consent and verified identity are separate prerequisites. No advertising, automatic price changes or external AI. See PHASE_3_CUSTOMER_SEGMENTATION.md. Hide until shipped and commercial terms approved.

#### 3. Included limits and quota semantics

| Resource | FREE | PRO | PRO_MAX |
|---|---:|---:|---:|
| Active widget configurations | 2 | 10 | 30 |
| Monthly successful recommendation requests | 2000 | 50000 | 250000 |
| Monthly accepted unique tracking events | 10000 | 250000 | 1250000 |
| Items per widget | 4 | 8 | 12 |
| Active rules | 5 (exclusions only) | 50 | 200 |
| Aggregate reporting lookback (days) | 7 | 30 | 90 |
| Maximum raw activity retention (days) | 7 | 30 | 90 |
| Support | Standard | Standard | Priority (subject to staffed capacity) |

Limits are per installed shop, not per visitor or per widget. No plan-specific product/catalog or order-sync cutoff is proposed; set tested infrastructure support bounds and disclose them, rather than silently syncing only part of a store. Protect all tiers with independent ingress rate limits, payload bounds, concurrency and job budgets. No unlimited claims.

Monthly usage is a calendar month in UTC (not the Shopify billing cycle); dashboard shows exact reset instant. Upgrades or downgrades within a month retain existing consumption; compare against newly effective plan limits. No reset on reinstall within the month where lawfully permitted; never retain identifiable shopper data solely for quota enforcement or defeat redaction. New installations without permissible previous counters start fresh. Tracking quota counts unique accepted customer activity AND recommendation events across producers, not duplicates/rejections; use namespaces. Recommendation quota counts successful nonempty shopper-facing dynamic responses, including cached results, at most once per bounded request/idempotency reference; not admin previews, health checks, errors, empty results or legitimate retries of the same request. Treat untrusted request identifiers as retry hints, bind to tenant/endpoint/context and expire; do not allow a reused ID to create unlimited distinct responses. Apply a separate abuse budget to all calls, including empty/error/preview paths.

For recommendation calls reserve one unit atomically before work, release on empty/error and finalize when returning a nonempty response; durable reservation expiry/reconciliation handles crash ambiguity. A successfully generated response that cannot be delivered due to network loss is counted once and its identical retry is not charged again. For events, dedup and atomically increment accepted counters in the same transaction as insert. Invalid/duplicate events do not consume quota. Concurrency tests must verify limits cannot be exceeded. Avoid a single hot counter bottleneck via measured optimization later, not relaxed correctness.

At 80% and 100% show merchant dashboard warnings and reset date. No automatic charges. At recommendation cap, return empty result with quota status, gracefully hide the app block; existing native Shopify recommendations remain untouched. At tracking cap, stop accepting new telemetry for that month; serving may continue using already permitted retained data, or contextual fallback when consent/context unavailable. Keep privacy deletion, uninstall, security and billing reconciliation available even when all quotas exhausted. Do not bypass limits via alternative routes or queue jobs. Preview is admin-only, bounded and excluded from storefront analytics.

Widget count refers to enabled widget configurations; multiple theme blocks may reference one config, but every actual storefront delivery counts toward usage. Enforce creation/activation and product count; on downgrade keep excess configurations saved but suspend excess active widgets by deterministic order (oldest eligible active configuration first, stable ID tie break) and disallowed strategies/rules; disclose selection and allow merchant to switch retained widgets. Do not silently delete merchant settings. Clamp effective product count while preserving configured count. Apply lower retention to retained data via reviewed deletion jobs; higher retention on upgrade does not restore deleted data. No loss of mandatory privacy controls. For Pro Max background-job priority use fair weighted queues with bounded per-shop concurrency; privacy/security jobs always have required priority independent of plan.

#### 4. Implementation architecture and logical schema (T02 foundations, T13 billing)

Create app/modules/billing/ with server-only plan-catalog, billing-provider adapter, subscription-reconciliation service, entitlement service, usage repository/service and admin routes. TypeScript PlanKey enum FREE/PRO/PRO_MAX; FeatureKey typed union from matrix. Version-controlled plan catalog is the initial source of feature/limit mapping, independent of provider prices. Display verified Shopify prices and terms for actual billing; do not accept a client-supplied price. Store provider handles in environment-specific verified configuration; never use display label as identity. Keep feature flags for unfinished features separate from plan mapping. Example entitlement response to authenticated merchant:

```json
{
  "plan": "PRO",
  "status": "ACTIVE",
  "verifiedAt": "2026-11-27T12:00:00Z",
  "features": {"frequently_bought_together": true, "custom_algorithm_weights": false},
  "limits": {"activeWidgets": 10, "recommendationRequestsMonthly": 50000, "acceptedEventsMonthly": 250000, "itemsPerWidget": 8, "activeRules": 50, "analyticsDays": 30, "rawRetentionDays": 30},
  "usage": {"recommendationRequests": 1200, "acceptedEvents": 5400},
  "usageResetAt": "2026-12-01T00:00:00Z"
}
```

Illustrative response only. Include only fields needed by UI; never expose provider credentials or customer data. Derive entitlements server-side at every relevant request/action/job boundary. Generic UI gating is insufficient.

Logical schema additions/refinements to Step 4:
- subscriptions: existing shop_id + provider, external_subscription_id, provider_plan_handle, plan_key, provider_status, normalized_state, effective_from, effective_until nullable, pending_plan_key nullable, pending_effective_at nullable, trial_end nullable, verified_at, updated_at; preserve history when needed; one effective contract per shop. Never force local status from return URL.
- usage_counters: shop_id, period_start UTC date, metric (RECOMMENDATION_REQUEST/ACCEPTED_EVENT), used, reserved, updated_at; UNIQUE(shop_id,period_start,metric); nonnegative counters.
- usage_reservations: shop_id, period_start, metric, idempotency_key, context_hash, status, units, expires_at, created_at; UNIQUE(shop_id,metric,idempotency_key); bounded retention; no shopper PII in ledger; transactional reserve/finalize/release. For accepted events use the event insert uniqueness and counter transaction rather than separate reservation.
- billing_events: shop_id, provider_event_id (or verified event cursor), event_type, occurred_at, processed_at, status; UNIQUE(shop_id,provider_event_id); sanitized data only, idempotent reconciliation.
- Optional plan version snapshot when policy changes; do not add merchant-custom arbitrary plans in MVP.

All rows use tenant-scoped keys and relationships. Monetary values Decimal and currency, provider-derived. Do not store card details. Add indexes for usage period, expired reservations and billing reconciliation; review retention. Enforce plan with typed requireFeature(shop,feature), getEntitlements(shop), checkLimit and atomic consume/reserve helpers. Integrate at admin writes, storefront read/serve, event ingestion, relationship/analytics jobs, CSV export, retention scheduler. Verify shop installation and privacy first, plan second, feature readiness and quota third. Use consistent reason codes FEATURE_NOT_IN_PLAN, WIDGET_LIMIT, RULE_LIMIT, REQUEST_QUOTA, EVENT_QUOTA, BILLING_UNVERIFIED; no redirect to upsell on storefront. In merchant admin explain upgrade or wait/reset.

#### 5. Subscription lifecycle

1. Install -> authenticate shop -> reconcile authoritative Shopify contract. If no paid contract and free use is permitted, grant FREE. If Shopify requires plan selection, direct merchant to hosted selector first. Unknown provider state must not grant paid features.
2. Merchant clicks Upgrade/Change plan -> authenticated server route provides supported Shopify-hosted plan selection link. Merchant explicitly approves; app does not create charges itself.
3. Return/welcome link -> authenticate and refetch subscription/entitlement from Shopify, never trust plan from query. Display pending if contract not yet effective. Cache verified state briefly (target <=5 min) and reconcile periodically/on supported verified lifecycle events. Clear cache immediately when verified plan change occurs.
4. Upgrade/trial -> activate only actual effective provider entitlement. Shopify determines proration/trial and pending effective times. Keep usage counters. Do not assume all upgrades immediate.
5. Downgrade -> apply only at authoritative effective time, suspend ineligible widgets/rules, preserve configs, adjust retention/quotas, warn merchant. Pending downgrade does not prematurely remove paid access.
6. Cancellation/frozen/expired/unverified -> fail closed for paid features when no current verified effective contract; safe Free fallback when permitted and installed, otherwise hide widgets. Never assume status based only on last local cache. Do not override effective contract during billing outage; report status unknown and retry boundedly.
7. Uninstall -> revoke access, disable jobs and storefront, follow platform billing lifecycle and mandatory deletion. Reinstall -> refetch provider state, do not automatically restore paid access or charge again.

Define normalized internal state FREE, ACTIVE, TRIAL (when provider confirms), PENDING, UNVERIFIED, INACTIVE, UNINSTALLED. Map provider responses explicitly; unsupported states -> UNVERIFIED. Trial and active paid entitlements identical for respective plan only while verified. Do not invent a local grace period or independent trial clock. Respect pending changes and provider-defined effective dates.

#### 6. Merchant UI

Follow ADMIN_UI_AND_SETTINGS.md for four feature states, disabled premium fields, tier-specific upgrade links, dismissible optional promotions and hidden ineligible/unreleased features. AI_PROVIDER_AND_COSTS.md specifies no API key or model dependency for MVP; managed external AI is proposed for Pro Max later, merchant BYOK disabled. Required data access/privacy functions stay available all plans.

Add Plans & Billing page with three cards, price/trial from provider, feature comparison, current/effective plan, upcoming plan change, monthly usage progress and reset time, and Shopify-hosted change-plan CTA. Locked widgets/rules show why they are unavailable and a clear optional upgrade action. No dark patterns, automatic upgrades, hidden charges, misleading savings or "unlimited". Notify at usage thresholds within admin; priority support wording is provisional. Report fallback conditions distinctly (no order data, no consent, no verified attribution, not in plan, quota reached). Do not expose shopper browsing data as a billing feature.

#### 7. Tasks and tests

T02: schema foundation and typed tenant/plan context; no live charges.
T05–T09: enforce consent and plan tracking allowances; development fixtures for all three plans.
T11–T12: enforce strategy, rule, widget and item limits; feature flags; server-side checks on every route. T13: configure Shopify test plans and authoritative reconciliation, usage ledgers, upgrade/downgrade lifecycle, merchant UI and tests. T14: owner approves final commercial terms and listing only after features/caps and support are verified.

Tests: table-driven all plan/feature combinations; unsupported provider status, incorrect plan handle, forged callback/query, cross-tenant request, trial/cancel/pending downgrade, upgrade without quota reset, exact UTC reset, concurrent quota reservation, dedupe and expiry, failed/empty requests, cache hits, cap UI and graceful storefront fallback, disabled tracking/consent, plan change while job running, analytics window bounds, export lock, downgrade config preservation, retention deletion, reinstall/mandatory redaction, test billing with $0 effective charges in eligible development stores. No production billing tests or charges without owner approval.

#### 8. Launch decisions

Owner must approve final $9.99/$29.99 pricing, 14-day trial, included caps, retention and support SLA after load/cost testing; assess hosting, database/event storage, sync and support cost per plan. Pro Max Phase 2 capabilities are not launch commitments. Validate paid plan feature parity and current Shopify plan configuration before listing. No app implementation, merchant billing or plan creation has been performed by this document.

Official references (checked 2026-11-27):
- https://shopify.dev/docs/apps/launch/billing
- https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing
- https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing/plans
- https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing/subscription-billing/setup-subscription-charges

---

## Part G — Step 9 release and operations

### Step 9 — Implementation environment, QA, deployment and public App Store release

Status: proposed implementation/release plan. No app, credentials, hosting or Shopify approval yet.

#### 9.1 Developer setup (T01–T03)

1. Clone repository; create a feature branch; read AGENTS.md, PROJECT_SPEC.md and docs/TASKS.md. Preserve existing docs; do not scaffold into a separate nested project without deciding root layout.
2. Install Git, supported Node LTS, package manager chosen by official template, Shopify CLI, PostgreSQL and optionally Docker for local database. Check current CLI prerequisites and commands. Confirm developer account, development store and app access; user completes OAuth/browser login and secret entry. Never ask them to paste credentials into chat.
3. Inspect current CLI help, scaffold official React Router TypeScript template in a temporary sibling directory if existing docs prevent initialization, then merge generated files into repo without overwriting docs or initializing competing Git history. Example command (verify flags/version): npm init @shopify/app@latest; select React Router and TypeScript when offered. Record CLI/template version and commit lockfile. Use generated package scripts; no fabricated scripts.
4. Configure local .env and .env.example with placeholders only. DATABASE_URL, Shopify API key/secret/app URL, environment and scoped ingest signing configuration; adapt to actual scaffold. .gitignore excludes .env and local secrets, logs, node_modules, build artifacts; allow .env.example. Store production secrets in host secret manager.
5. Configure PostgreSQL and Prisma provider, preserve Shopify official session model; create tenant/shop/settings migrations in T02. Run generate/migrate dev against disposable/local DB, migrate deploy for reviewed production migrations. Never reset production or push destructive schema. Verify migration SQL, constraints, rollback strategy. Add durable job worker in T03; choose queue via ADR, avoid Redis initially.
6. Start Shopify app dev using generated script or shopify app dev; install in dev store, verify embedded auth and fresh install. If login unavailable, run local checks and leave manual step pending.

#### 9.2 Engineering quality and CI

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

#### 9.3 Production architecture and deployment

Select hosting and monthly budget with owner (not decided). Portable target: HTTPS app process + worker process from same image, managed PostgreSQL private network, connection pool limits, optional Redis later, secret manager, structured logs/metrics, backups. No vendor lock-in necessary. Separate development/staging/production Shopify app configs, DBs and credentials. Use immutable versioned deploys, health/readiness routes that reveal no sensitive information, resource limits and autoscaling where measured. Avoid serverless worker if job lifetime/connection limits incompatible.

Deployment checklist:
1. Review app scopes, data use, privacy policy, security threat model and ADRs; verify approvals and selected stable API version.
2. Create staging DB, backup/restore test, apply migrations, start app+worker, install staging app in two test stores, run E2E.
3. Provision production DB and secrets, HTTPS domain and Shopify app URLs/redirects, verified webhook destinations and network declarations. Configure allowed external endpoints and proxy. No hardcoded dev URLs.
4. Build release with locked deps, migrate deploy using reviewed backward-compatible expand/contract migrations, deploy app+worker; run smoke checks. Use Shopify CLI app deploy for configuration/extensions per current docs; this does not host the backend. Verify release/version and activation in dev/staging; never deploy extensions assuming code hosting is done.
5. Enable production capability only after security/privacy/billing/live tests pass and approvals obtained. Roll back app/extension to compatible prior versions if needed; migration rollback via reviewed forward fix or restore under approved incident plan. Never restore deleted data without reapplying erasure.
6. Use feature flags and limited eligible merchant pilot, monitor errors/latency and support; gradual rollout. Pause ingestion or recommendations safely on incidents while privacy deletion continues. Use contextual fallback or empty UI.
7. Document runbook: on-call/support owner, alerts, severity, restore RPO/RTO targets (proposed daily backup + PITR if available, RPO <=24h, RTO <=4h subject to measured hosting), secrets rotation, queue dead-letter reprocess, uninstall cleanup, dependency/API-version upgrade cadence.

#### 9.4 Shopify App Store readiness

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

#### 9.5 Definition of MVP release

A merchant can install, see sync progress, configure and activate at least one widget, see eligible recommendations with correct products/variants/prices, optionally enable permitted tracking, see deduplicated metrics, manage rules and plan, and uninstall safely. FBT depends on approved order access and sufficient evidence. Personalization depends on consent and verified transport/identity design. Missing optional capability is disclosed and falls back honestly. No unsupported placement or AI claim. All launch blockers resolved; test results recorded. Deferred features explicitly listed in README/roadmap. Owner authorizes release.

#### 9.6 Decision register / owner handoff

Before T01: developer account/dev store access, choose local tooling; before T03: job queue; before T05/T07: pixel scope and security/transport review; before T10: order access approval; before T12: market/visitor binding and theme compatibility; before T13: attribution correlation and Shopify plan configuration; before T14: hosting, budget, name, prices, privacy policy/support, production credentials and release approval. Document ADRs with context, options, decision, consequences and verification. Do not block unrelated local work on later decisions. Do not invent credentials, approval or commercial prices.

---

## Part H — Task roadmap

### Development task tracker — complete MVP roadmap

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

#### Progress checklist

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

#### Optional after MVP

- [ ] P2-01 — Managed product embeddings + pgvector per AI_PROVIDER_AND_COSTS.md; provider/model/privacy/budget ADR and offline evaluation
- [ ] P2-02 — Collaborative filtering and stronger preference profiles; consent, density and deletion tests
- [ ] P2-03A — Smart Product Bundles & Mix-and-Match Builder per PHASE_2_SMART_BUNDLES.md; native Shopify primitives, selection/discount rules, merchant UI, plan gates, analytics, search/help and actual cart/checkout tests (owner-approved Phase 2 scope)
- [ ] P2-03B — A/B testing and attribution improvements (separate experiment design; original P2-03 remainder)
- [ ] P2-04 — Smart Merchandising & Profit Optimization per PHASE_2_SMART_MERCHANDISING.md; inventory, business goals, bounded ranking, confidential cost, plan gating, reports and merchant guide (owner-approved Phase 2 scope; no MVP implementation)
- [ ] P2-05 — Smart Recommendation Campaign Manager per PHASE_2_CAMPAIGN_MANAGER.md; schedules, overlap resolution, widget overrides, entitlements, attribution, search/help and testing (owner-approved Phase 2 scope; no MVP implementation)
- [ ] P3-01 — Visual/semantic search and predictive models (new design/review)
- [ ] P3-02 — Eligible checkout/thank-you extensions and approved discounts (new design/review)
- [ ] P3-03 — Smart Customer Segmentation & Audience Builder per PHASE_3_CUSTOMER_SEGMENTATION.md; rule engine, verified identity/consent, audience assignment, aggregate reports, entitlements, search/help and privacy tests (owner-approved Phase 3 only)

#### Work breakdown and required documents

T01–T04: ARCHITECTURE.md, Step 4 baseline, STEP_09_RELEASE_AND_OPERATIONS.md. T05–T09: STEP_05_CUSTOMER_TRACKING.md. T10–T11: STEP_06_RECOMMENDATION_ENGINE.md. T12: STEP_07_STOREFRONT_AND_ADMIN.md, ADMIN_UI_AND_SETTINGS.md, AI_PROVIDER_AND_COSTS.md (local status only). T13: STEP_08_ANALYTICS_AND_BILLING.md, SUBSCRIPTION_PLANS.md and ADMIN_UI_AND_SETTINGS.md reports/upgrade gates. Enforce plan gates during T05–T12; implement authoritative Shopify reconciliation and quota ledger in T13 (earlier tasks may use typed dev fixtures, not live access). T14: STEP_09_RELEASE_AND_OPERATIONS.md. PROJECT_SPEC.md is a consolidated snapshot for reading offline; modular documents are authoritative for editing. Regenerate master snapshot after meaningful doc updates; do not manually maintain two conflicting specs.

#### Additional acceptance gates

T12: all primary and secondary pages, complete setting inventory and setup/builder flows; disabled premium fields, hidden ineligible features, no external API key required, cross-tenant and accessible UI tests. T13: report filters, chart/tabular fallback, currency and freshness, mandatory data access on all plans, verified attribution or unavailable, quota and upgrade/downgrade tests. T14: current Shopify review for attribution, promotions and optional Explore Our Apps; keep directory disabled unless approved and owner supplies actual listings. P2-01: explicit budget, secret manager, catalog-only data policy, local fallback, no live calls before authorization. BYOK remains deferred.

#### Merchant documentation acceptance (every task)

Follow DOCUMENTATION_STANDARD.md. Every merchant-facing change updates the relevant docs/merchant guide, settings defaults/ranges and help mapping in the same PR; verify actual instructions and record guide paths/status. No task complete with missing/inaccurate required help. No user-facing change -> record reason N/A. T01 add docs link/coverage check foundation as compatible; T12 searchable Help Center, contextual help, widget health checker and app health summary; T13 verify billing/report articles and plan/limit defaults; T14 publication review, troubleshooting/support reference and release notes. No feature availability claims before verified release.

#### Admin search and usability acceptance

T12 includes ADMIN_SEARCH_AND_DISCOVERY.md: app-specific Find settings page and local Settings filter, typed settings/help registry, synonym/typo matching, safe field navigation, tenant widget-name search, quick actions, bounded favorites/recent destinations where supported. T13 adds report/billing search targets and verifies plan locks. T14 verifies accessibility, all links and platform review. Every merchant-facing task updates search mapping or records justified exclusion; no new external AI dependency. Phase 2 preset templates, bulk edits, rollback, campaigns and merchant AI assistant remain optional.

#### Widget template builder acceptance

T12 implements WIDGET_TEMPLATE_BUILDER.md: visual builder, Pro+ advanced structured template editor, token/component registry, responsive preview, validation, authenticated versioned persistence and app-owned extension renderer. No raw HTML/CSS/JS/Liquid. Test XSS, invalid schema, entitlement downgrade, variant/market price, explicit cart interaction, preview parity and accessibility; update merchant guide/search mappings. T13 verifies entitlement enforcement. T14 verifies Shopify storefront security/review; reusable template library deferred Phase 2.

#### Task evidence template

Task ID, status (pending/in progress/blocked/done), date, commit, changed files, decisions, migration impact, merchant guide paths/verification or justified N/A, commands run, test results, live/manual evidence, unresolved risks, next task. Mark done only when acceptance verified; no credentials/dev-store access -> document exactly what remains pending. Do not skip blocked prerequisites without explicit reviewed alternative.

#### First prompt

Read AGENTS.md, PROJECT_SPEC.md and docs/TASKS.md. Implement T01 only. Use current official Shopify template and preserve docs. Verify actual available checks and identify missing user setup. Stop before T02. Do not mark untested work complete.

---

## Part I — Agent instructions

### Instructions for coding agents

#### Mission and current state

Build a public, multi-tenant Shopify product recommendation app in small, verified increments. This repository currently contains design documents only. Do not assume any feature is implemented.

#### Required reading order

- README.md and docs/TASKS.md.
- PROJECT_SPEC.md (consolidated full specification); read relevant sections, not necessarily the entire snapshot for every task.
- docs/ARCHITECTURE.md and the relevant Step 5–9 modular document before implementation; shopify-ai-recommendation-app.md is the original Steps 1–4 baseline.
- Modular docs are editable source of truth; later step-specific requirements supersede historical baseline. Regenerate PROJECT_SPEC.md after meaningful specification edits.

If requirements conflict, identify the conflict. Prefer the latest approved implementation document over the historical baseline for implementation details. Never silently change the product scope. Record material decisions in docs/decisions/NNNN-short-name.md.

#### Workflow

1. Inspect repository status, existing files, package scripts, lockfile, and current task.
2. Select only the requested task, or first unchecked task whose dependencies are complete. Summarize plan and intended file changes.
3. Verify Shopify API names, permissions and template conventions against official documentation and installed SDK types. Do not invent APIs. Pin a supported stable API version.
4. Implement the smallest complete vertical slice. Preserve existing scaffold and user changes. Do not generate unrelated features, rewrite the stack, or restructure working code.
5. Add unit and integration tests for the change. Run actual available checks; report commands, pass/fail/blocked status, and remaining risks. Do not fabricate results.
6. Update docs/TASKS.md only after acceptance criteria pass; mark blocked items explicitly. Document migrations and setup changes.
7. Present a short change summary, test results, and next task. Commit only when asked or explicitly authorized; never force-push or deploy without approval.

#### Coding conventions

- TypeScript strict mode; use the generated React Router template and its supported Shopify admin UI components.
- Keep routes thin; validate input at the boundary; place domain logic in services and queries in repositories.
- Mark server-only modules with .server.ts or the scaffold's equivalent. Never import Prisma, secrets or Admin API clients into browser or extension bundles.
- Use runtime schemas (e.g. Zod, after dependency approval) and inferred types. Avoid unchecked casts and any.
- Prisma migrations are versioned and reviewed. Never reset a shared database or use destructive migrations without explicit approval.
- Use Decimal for money, UTC timestamps, Shopify GIDs as strings. Do not guess IDs from variant/product relationships.
- Use structured error codes, sanitized logs, bounded retries, and idempotent jobs.
- Use test fixtures containing fictional IDs and products only. Never commit .env, merchant tokens, customer records or raw telemetry.

#### Non-negotiable tenant isolation and privacy

- All store-owned records have shop_id; tenant context comes from authenticated Shopify admin/webhook/app proxy requests, never arbitrary body or query input.
- A browser event is an untrusted observation. A public pixel installation identifier or signed capability is not proof of shopper identity or genuine activity. Limit it to write-only telemetry for one tenant and protect against abuse; never let it authorize reads or purchases.
- Scope every database operation to the verified tenant; enforce composite uniqueness and foreign keys. Test cross-tenant attacks.
- Verify Shopify webhook signatures using official authentication helpers before parsing or processing; use duplicate-safe inbox processing.
- Gate tracking by merchant settings and actual Shopify privacy permissions. No tracking before permission, no fingerprinting, no raw personal data in analytics. Do not use a client-provided customer ID as identity proof.
- Implement uninstall and mandatory data request/redaction workflows before production. Ensure cache invalidation and retention cleanup.
- Use app proxy authentication for storefront reads; Shopify session tokens for admin requests. Check Shopify network declarations and security review requirements.
- Order data and revenue are authoritative only after verified Shopify server-side reconciliation.

#### Architecture rules

- Preserve modular monolith; no microservices, Redis, vector DB or external model calls until task requires them.
- PostgreSQL is source of truth. Background jobs are durable, bounded, idempotent, tenant-scoped.
- Recommendations degrade to contextual or catalog-only results when history or consent is unavailable.
- Do not expose personalized responses through shared public caches.
- Never send customer activity or personal data to an AI provider without an explicitly approved design and appropriate permissions.

#### Additional implementation guardrails

- T01–T14 are sequential; do not implement deferred Phase 2/3 features during MVP. No production billing, hosting, app submission or deployment without owner approval. Use current Shopify App Pricing when supported; do not invent commercial prices.
- Product ranking scores are heuristic relevance, not purchase probabilities. Never claim FBT, compatibility, personalization, discounts or attributed revenue without qualifying evidence. No automatic optional cart additions.
- Storefront market availability, variant and live price must be checked using supported Shopify context. No checkout theme blocks; separate eligible extensions are future scope.
- Record actual implementation evidence and blockers in docs/TASKS.md. Keep master snapshot synchronized after documentation changes. If a later decision is not yet approved, use an explicitly labeled dev-only placeholder or defer that capability.

- Read docs/SUBSCRIPTION_PLANS.md for any gated feature or billing work. Use typed FREE/PRO/PRO_MAX feature and quota catalog; fail closed on unknown paid entitlement. Never trust plan/price from client, bypass quotas, sell unfinished AI features or activate live pricing without owner approval. Privacy/security/deletion remain available on every plan.

- Read docs/ADMIN_UI_AND_SETTINGS.md before merchant UI work; use shared four-state feature gate, disabled premium controls, hidden unreleased/ineligible features, resumable setup and widget builder, accessible reports and validated settings. Required data access/privacy never paywalled. Keep optional Explore Our Apps hidden until policy review and verified owner-provided listings.
- Read docs/AI_PROVIDER_AND_COSTS.md before AI work. MVP local algorithms must run without OpenAI API key/network. Managed API is Phase 2 only with server-side developer key, approved budget and catalog-only data; no merchant BYOK in MVP, no personal data to provider, no unapproved API calls.

#### Mandatory merchant documentation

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

#### Definition of done

Working implementation, relevant tests and documented commands, safe tenant/privacy behavior, no secrets, task acceptance verified. If local Shopify credentials or dev-store access are unavailable, say exactly what cannot be tested and leave the live acceptance item open.

---

## Part J — Merchant documentation and Help Center standard

### Documentation standard and in-app Help Center contract

Mandatory for all coding agents and every merchant-facing module, setting, plan, integration, report, widget or behavior change. Applies from T01 onward. This is an implementation requirement, not merely optional writing.

#### 1. Documentation as definition of done

For each task:
1. Before code: identify affected merchant guide(s), settings/plan fields, help anchors, prerequisites, actual behavior and expected acceptance. Start from docs/merchant and module template.
2. During code: keep technical source docs, schema/defaults, merchant guide, contextual help links, support/error guidance and feature flags aligned in same change. If adding a new setting, add its label, default, range/options, plan, dependencies, effect, save/validation, disable/undo and failure mode to the guide. Include explicit setup steps and expected outcome.
3. After code: run checks and follow the guide on a dev store or test fixture where possible; compare actual UI label, navigation, default and allowed values against runtime configuration. Record real verification and screenshots where useful (redacted, alt text, no secrets/PII). Do not fabricate verification, dates, screenshots or example metrics.
4. Update merchant help index/registry and release notes if user-visible. Update docs/TASKS.md evidence including changed guide paths and checks. Update technical modular sources and regenerate PROJECT_SPEC.md when requirements change; merchant manuals remain separately linked to avoid duplicate drift.
5. Task cannot be marked done if its required merchant instructions are missing or incorrect. If no user-facing change, write "merchant docs: not applicable" with reason. If live verification unavailable, label guide implemented-unverified and leave appropriate acceptance open. Publish only verified released features; implementation and publication are separate statuses.

Use stable guide ID and headings/anchors, English initially; localizable short help text and actual translated values when translations are added. Write for nontechnical store owners, no code unless necessary. Technical architecture/API details go in developer docs; never publish secrets or private implementation diagnostics. Use Markdown template at templates/MODULE_GUIDE_TEMPLATE.md.

#### 2. Help center in Shopify admin

Logical route /app/support/help and per-guide route /app/support/help/:slug, using existing authenticated admin framework and supported UI. Under Help & Support navigation. All plans; no upsell needed to read help or privacy instructions. Include:
- Search by title, keywords, setting label and error code; browse setup, widgets, recommendations, rules, privacy, reports, billing and troubleshooting.
- Contextual "Learn more" beside form section/setting and error/help link that opens relevant article/anchor while preserving unsaved changes when supported.
- Guide shows required plan/prerequisites and actual verified version; locked released features may have explanatory help and intentional plan comparison, never automatic purchase.
- Published guides only for installed eligible release; hide unreleased/unsupported guides from live search, do not expose draft content as working. General privacy/support help always available when needed. Local dev preview can explicitly show drafts.
- Search/index build from repository-owned Markdown + typed metadata, static/bundled or server-rendered safe subset. No arbitrary runtime merchant HTML/JS, no unsafe markdown links, no untrusted remote content. Sanitize rendered markup, allow approved external URLs, prevent path traversal; guide access via allowlisted IDs. No admin credentials or cross-shop state in help. Public help site optional later; no external account required.
- Use semantic headings, accessible search and keyboard navigation, mobile layout, useful no-results state, feedback ("Was this helpful?") optional future with minimal aggregate data, no raw customer tracking.
- Help is distinct from optional Explore Our Apps directory; cross-promotion remains disabled until reviewed.

#### 3. Guide coverage registry

Maintain this table or a machine-readable equivalent once application code is scaffolded. Actual page route/setting registry must be derived or checked against runtime schemas. Each setting has stable field ID + guide ID/anchor; actual UI label/default/plan/range should match typed configuration. All below planned.

| Module / setting group | Guide path | Task | Help anchor / status |
|---|---|---|---|
| Install, onboarding, theme activation | merchant/GETTING_STARTED.md | T01,T12 | Install / first widget; planned |
| Catalog and sync controls | merchant/GETTING_STARTED.md; merchant/SETTINGS_AND_REPORTS.md | T04 | Catalog and order sync; planned |
| Tracking, consent, privacy, retention | merchant/SETTINGS_AND_REPORTS.md | T05–T09 | Tracking and privacy; planned |
| Orders and access readiness | merchant/SETTINGS_AND_REPORTS.md | T10 | Catalog and order synchronization; planned |
| Algorithms, combinations, rules | merchant/WIDGETS_AND_RECOMMENDATIONS.md | T11–T12 | Choose recommendation strategy; planned |
| Widget builder, appearance, placement | merchant/WIDGETS_AND_RECOMMENDATIONS.md | T12 | Widget design settings; planned |
| AI settings, personalization | merchant/SETTINGS_AND_REPORTS.md | T11–T12 | AI, personalization and combinations; planned |
| General, defaults, notifications, integrations | merchant/SETTINGS_AND_REPORTS.md | T12 | General settings / relevant sections; planned |
| Widget health, support and troubleshooting | merchant/TROUBLESHOOTING.md | T12–T14 | Run Widget Health Check; planned |
| Analytics, report filters and exports | merchant/SETTINGS_AND_REPORTS.md | T13 | Reports and analytics; planned |
| Billing, entitlements, quotas | merchant/SETTINGS_AND_REPORTS.md | T13 | Subscription and usage; planned |
| Release, known issues, changelog | merchant/CHANGELOG.md | Every release | Release notes; planned |

New module requires a new guide or explicit section and mapping; do not rely on a generic FAQ. Keep actual anchors stable or migrate links. T01 adds basic documentation checks if compatible with scaffold. T12 builds help UI and typed manifest; T13 verifies report and billing help; T14 checks publication completeness before release.

#### 3.1 Search coverage requirement

Follow ADMIN_SEARCH_AND_DISCOVERY.md. Every new or renamed merchant setting/module/page/report must update its typed searchable registry entry (stable ID, exact label, synonyms, allowlisted route/section/field anchor, feature key, help ID) or justify why it is intentionally excluded. Test direct navigation, focus, entitlement and help mapping; CI validates registry coverage as code emerges. Update merchant/FIND_SETTINGS.md for new search journeys.

Every widget element/tag, style or design mode change updates docs/merchant/WIDGET_TEMPLATE_BUILDER.md with exact tag meaning, plan, default/options, missing-data behavior, save/preview and reset; keep typed token/search registries aligned. No merchant code injection instructions.

Phase 2 P2-04 adds merchant/SMART_MERCHANDISING.md; verify business goal labels, threshold defaults, cost permission, missing-data fallback, plan and reset instructions in the same change. Hide draft guide from live Help Center.

P2-05 requires merchant/CAMPAIGNS.md with verified schedule/timezone, overlap, targeting, template override, plan limits, pause/cancel, expiry restoration and attribution instructions; update registry and release notes when actually shipped.

P2-03A requires merchant/SMART_BUNDLES.md: exact group/quantity settings, Shopify eligibility, discount conditions, publication state, actual cart/checkout verification, pause/reconciliation, plan caps and troubleshooting. Update search registry and release notes when shipped.

P3-03 requires merchant/CUSTOMER_AUDIENCES.md with verified audience definitions, unknown/consent fallback, rules, plan caps, assignment, aggregate reporting and pause/deletion instructions. Update search and release notes after verified release.

#### 4. Automated and manual checks

- CI: Markdown links and known guide/anchor IDs resolve; no duplicate guide IDs; manifest publication state valid; published guides require verification evidence; check setting registry IDs covered by guide mappings as application schemas emerge.
- Unit/integration: Help route rejects path traversal/unknown IDs and unsafe links; draft/hidden feature docs excluded from production index; locked features show correct plans; no secrets or raw merchant/shopper data in help; context links resolve.
- Manual: follow merchant setup/configure/save/undo flow on supported dev store, verify labels, actual defaults, validation and plan behavior. Real screenshots only if safe. Ensure guidance for missing data/consent, unsupported placements and quota; no instructions to bypass rules.
- Release: compare change diff to settings schema/plan catalog, update help/release notes in same PR, owner/reviewer verifies sensitive policies, support coverage and known limitations. No complete documentation claim when app is still planning-only.

#### 5. New improvements added to MVP scope (bounded)

A. Contextual settings help and searchable Help Center: T12/T14.
B. Read-only widget health check and setup diagnostics: T12. Checks eligible context, configuration, catalog/plan/fallback and placement when verifiable. Never fabricates detection, sends shopper events or mutates cart/theme. Provide safe actionable reason codes and link to relevant guide.
C. App health summary and sanitized support reference: T12–T14. Tenant-safe status from existing jobs/entitlements; no new shopper tracking; no raw logs exposed. Support reference access restricted to approved operators with retention.
D. Merchant release notes and settings coverage checks: each task / T14. No new external AI dependency.
E. Optional future feedback, multilingual help and guided tours after MVP if justified; no forced tours, no unapproved tracking.

No change to core product algorithms, pricing, Shopify approval requirements or external provider defaults. Guides and improvements are design only; implementation tasks remain unchecked.

Merchant guide index: [docs/merchant/README.md](docs/merchant/README.md). Template: [docs/templates/MODULE_GUIDE_TEMPLATE.md](docs/templates/MODULE_GUIDE_TEMPLATE.md).

---

## Part K — App-wide settings search and feature discovery

### App-wide settings search and feature discovery

Status: proposed MVP design, no application code or verification yet. Owner requested direct navigation to settings because of the large configuration inventory. This is a merchant-admin feature, not storefront product search. No OpenAI API, external search service or vector database required.

#### 1. Merchant experience

Provide an app-specific Find settings & features destination at logical /app/search, linked prominently from Home, Settings, Help & Support and an appropriate in-app page action where supported. On Settings, include a local filter for sections. Use supported Shopify App Home/Polaris components and App Bridge navigation. Do not recreate Shopify's global admin search, sidebar or top bar inside our iframe; do not intercept Shopify's global keyboard shortcuts or claim to search the entire Shopify admin. Verify placement against current App Design Guidelines. All plans receive search, navigation and help without quota or upsell requirement.

On open with empty query, show a concise group of frequent destinations (widget builder, tracking, analytics, billing, catalog sync), merchant-specific favorites if implemented, and optional recent destinations. Search as merchant types; group matching results by Settings, Pages & features, Widgets, Reports, Help. Include actual title, short description, breadcrumb, plan/availability state and direct navigation. Support ordinary terminology and synonyms, typo tolerance and keyboard navigation. Enter opens selected result; Escape closes only app-owned transient search UI; arrow keys move within suggestions; accessible list or ordinary links fallback. Announce result count without excessive screen-reader updates; mobile full page, focus-visible and labels. No search-triggered mutations, no automatic navigation on typing, no automatic upgrade. Preserve unsaved edits using scaffold's supported save bar/navigation guard; cancel leaves form intact.

Illustrative query-to-destination map (actual paths/labels must be verified during T12):

| Search terms | Result | Destination (logical) |
|---|---|---|
| tracking, pixel, customer activity | Enable customer activity tracking | /app/settings?section=privacy#setting-tracking-enabled |
| consent, GDPR, data deletion | Tracking & privacy | /app/settings?section=privacy#setting-data-requests |
| product count, number, limit | Default products per widget | /app/settings?section=widgets#setting-default-item-count |
| colors, colour, card style | Widget appearance defaults | /app/settings?section=widgets#setting-card-colors |
| hide out of stock, unavailable | Availability safeguard | /app/settings?section=filters#setting-hide-unavailable |
| frequently bought, FBT, bundle | Frequently bought together | /app/recommendations/combinations#strategy-fbt |
| customer history, personalization | Personalization | /app/settings?section=personalization#setting-personalization-enabled |
| chatgpt, openai, API key | AI engine and provider status | /app/settings/ai#setting-ai-mode |
| ranking weights, scores | Custom ranking weights | /app/settings/ai#setting-ranking-weights |
| pricing, subscription, upgrade | Plans & Billing | /app/billing#plan-comparison |
| revenue, orders, sales | Attributed revenue report | /app/analytics?report=revenue |
| resync, import, sync | Catalog synchronization | /app/settings?section=sync#setting-catalog-sync |
| widget missing, not showing | Widget health check help | /app/support/help/troubleshooting#1-run-widget-health-check-planned |
| uninstall, delete data | Privacy/uninstall instructions | /app/support/help/troubleshooting#5-pause-or-uninstall |

Search for specific widget names within authenticated shop; selecting a widget opens its detail page. No global customer profiles or raw shopper activities in search. Product catalog search remains on Products & Catalog; optional tenant-scoped product results later if measured need. Query-specific widget settings link to actual selected widget only if context known; otherwise open widget selection and relevant settings section. Do not invent a widget ID.

Add searchable registry entries for widget visual builder, advanced template, dynamic tags/placeholders (aliases title/price/image/images/HTML/template), element styling, card layout and reset. Navigate to widget selection or actual widget Design tab when known. Search for custom HTML should explain structured builder and read-only markup preview, never link to a raw code editor. Advanced template marked Pro when eligible; unreleased hidden.

#### 2. Single navigation/settings registry

Use one typed registry consumed by actual admin setting components, search, contextual help and coverage checks. Proposed static files app/modules/admin-search/registry.ts, normalize.ts, rank.ts, search.service.server.ts; app/components/admin/FindSettings, SearchResults, SettingAnchor, FavoriteLink. Generated router conventions take precedence. Registry stores stable id, title/i18n key, description/i18n key, category, synonyms[], keywords[], route key, validated section/tab/anchor, optional FeatureKey/min plan, required permissions, release flag, help guide ID/anchor, scope (static or tenant widget). No executable action or arbitrary URL. Keep exact labels and default descriptions from typed setting config and translations; no duplicated plan matrix. Merchant help guide ID/anchor links must resolve and match published feature availability.

Example static entry (illustrative TypeScript):
```ts
{
  id: "settings.tracking.enabled",
  kind: "setting",
  titleKey: "settings.tracking.enabled.label",
  synonyms: ["pixel", "customer activity", "tracking"],
  destination: { route: "settings", section: "privacy", anchor: "setting-tracking-enabled" },
  help: { guideId: "settings-and-reports", anchor: "5-tracking-and-privacy" },
  feature: "privacy_security_controls"
}
```

Every new or changed merchant-facing setting/page/report/feature requires a registry entry/update and help mapping in same PR. Mark deliberately non-searchable controls with reason (e.g., credential input, unsafe admin action, repeated field). CI checks route, field ID, allowed section/anchor, duplicate IDs, published help and feature key validity against actual registry/schema. Test that result opens correct tab, expands section if collapsed, waits for asynchronous render, scrolls/focuses field or heading, highlights briefly without relying on color, and respects reduced motion. Preserve embedded auth/navigation context via supported router APIs; use allowlisted route builders, never concatenate query into arbitrary paths. Back/forward navigation works. Missing target falls back to relevant page with clear notice; no unsafe redirect or stale saved link.

#### 3. Search engine (MVP)

Use local deterministic matching over small authorized static registry; no paid API, LLM or external index. Normalize Unicode/case, punctuation, whitespace and diacritics, tokenize; maintain curated synonyms/aliases (color/colour, FBT/bundle, pixel/tracking, AI/OpenAI, billing/plan, cart/upsell). Distinguish "bundle" suggestions from real Shopify bundle SKU. Proposed ranking: exact title 100, exact alias 90, title prefix 80, all-token title/alias matches 60, all-token keyword/description match 40, bounded typo match 20. Add small deterministic section relevance adjustment and stable title/id tie break; tune via test fixtures. For fuzzy match use bounded edit distance 1–2 on sufficiently long tokens, cap input length (100 chars proposed) and result count (20 total, max 5 per category initial). Never return arbitrary unrelated matches just to fill count. One-character query may show prefix-only suggestions. Support short domain acronyms. For no results show alternative search examples and Help Center link. No fabricated AI answer.

Dynamic widgets: authenticated GET /app/search/resources?q=... (logical) after min 2 chars/debounce ~250ms; server resolves tenant from admin auth, bounded indexed name search (max 10 initially), verify widget ownership and feature states. Abort stale requests, ignore out-of-order response, graceful static results if dynamic search fails. Use no-store for tenant-specific results. Do not fetch full catalog, customer records or logs for search. Limit request rate, sanitize/escape display text, reject malformed query. Static entries may be client-filtered only from authorized registry returned by server, not a public dump of hidden routes. Search terms are ephemeral; do not log raw merchant queries, secrets, customer identifiers or full URLs. No shopper tracking and no search analytics beyond explicitly reviewed aggregate non-identifying metrics.

#### 4. Entitlements and visibility

Use existing resolveFeatureState policy consistently. AVAILABLE -> direct setting/page. LOCKED_PLAN -> released supported feature with required Pro/Pro Max badge; direct link to disabled settings or explanatory preview plus intentional View plans. NEEDS_SETUP -> direct configuration/help with exact missing prerequisite; never claim upgrade fixes missing order permission/consent. HIDDEN -> exclude completely from results and search index (unreleased, incompatible, platform-ineligible, optional app directory disabled). Security/required data access/privacy help available all plans. Unknown paid status -> no paid functionality, explain verification pending. Never link to secret management, operator-only routes or another shop. Search navigation does not grant authorization: actual route loader/action checks tenant, plan, permissions, feature flags and quota independently.

#### 5. Additional usability enhancements

MVP additions (bounded, implement with T12 after core settings are working):
- **Quick actions**: Home links to Create widget, Sync status, Preview recommendations, Widget health, Reports and Find settings. Links open existing forms/pages, never execute sync, publish, charge or delete on click without normal explicit confirmation.
- **Favorites/pinned settings**: Allow merchant to bookmark frequently used authorized registry destinations; optional per-admin-user when supported, otherwise store-level explicitly labeled. Persist stable IDs only, no query text/credentials. Clear/remove action; cap 12 (proposed). Revalidate on each render, hide revoked/unreleased destinations. No direct data access from favorite alone.
- **Recently opened destinations**: Optional last 5 registry IDs, not customer/shopper activity, no query strings or object details. Prefer session-only by default, clear/reset; avoid cross-user leakage and do not send telemetry. If stable admin-user context unavailable, session-only; no fingerprinting.
- **Settings organization**: Basic/advanced sections, clear labels, inline explanation, relevant defaults, collapsible advanced options and reset per section with preview/confirmation for material changes. Avoid hidden mandatory controls. Preserve existing plan/consent/availability protections.

Phase 2 candidates, not MVP commitments: reusable industry widget presets (fashion/electronics/home/beauty, synthetic presets, merchant review before applying); merchant configuration change history and reviewed rollback; safe bulk edit/config export/import with validation; scheduled campaigns with timezone and overlap checks; recommendation quality diagnostics and alerts; A/B experiments with real attribution; multilingual search/help; optional guided merchant AI assistant after data/budget/provider approval. Prioritize based on merchant feedback. Do not add these during T01–T14 without approval. No new billing tier or external AI dependency.

Phase 2 P2-04: add Smart Merchandising search entries and direct field links for profit/margin/COGS, inventory, overstock, clearance, new arrivals, slow sellers, AOV, goals and weights. Hide until released, apply plan/staff gates and link merchant/SMART_MERCHANDISING.md. Never index costs or private reports as raw text.

P2-05: add campaign, schedule, seasonal, holiday, flash sale, weekend, clearance and priority aliases and field anchors. Filter by release/plan, link merchant/CAMPAIGNS.md, do not execute scheduling through search.

P2-03A: register bundle, mix-and-match, kit, gift box, quantity discount, accessories, bundle pricing and selection rule aliases; map actual fields to merchant/SMART_BUNDLES.md. Hidden until released; search never publishes bundle or mutates discount.

P3-03: register audience, segment, VIP, repeat buyers, returning visitor, interests, affinity and targeting aliases; link actual configuration fields and merchant/CUSTOMER_AUDIENCES.md. Hide until released. Never index customer identities, membership or spend as raw text.

#### 6. Testing and acceptance

Unit: exact/alias/prefix/fuzzy/case/diacritic, acronyms, relevance tie, empty/unknown/long/malicious query, hidden entry filter, correct plan labels, stable mapping. Integration: tenant A/B widget names, unauthorized dynamic request, protected route direct access, plan downgrade and pending billing, disabled Explore Apps/AI, app proxy not used for admin search, rate limits, stale responses. UI/E2E: open Find settings from Home/Settings/Help, keyboard and screen reader, mobile, result focus/scroll/tab expansion, embedded auth, back/forward, unsaved changes prompt, favorites removal and hidden-item cleanup, no automatic action/charge. Verify every search registry destination matches actual setting field and published guide; unknown results safe. Performance proposed: static search under 50ms on representative device and dynamic p95 under 300ms for bounded widget search; measure not promise.

T12: static registry, direct field links, search page, local Settings filter, quick navigation, favorites/recent destinations if safe identity available, help links. T13: report/billing entries and plan state verification. T14: final link/accessibility and Shopify review checks. Update merchant guide in same PR and do not publish before actual verification.

Official references checked 2026-11-27: https://shopify.dev/docs/apps/design/app-structure ; https://shopify.dev/docs/apps/build/app-home ; https://shopify.dev/docs/apps/build/accessibility ; https://shopify.dev/docs/apps/build/app-home/migrate-from-polaris-react/top-bar . Shopify owns the admin global search; our app-specific destination must not imitate it.

Merchant guide: [docs/merchant/FIND_SETTINGS.md](docs/merchant/FIND_SETTINGS.md).

---

## Part L — Visual and advanced widget template builder

### Recommendation widget visual and advanced template builder

Status: proposed MVP specification for T12; no code or live theme tests. Owner requested custom HTML and dynamic product tags. Shopify's current storefront security guidance explicitly advises against accepting and serving user-written HTML/JavaScript. Implement the requested layout flexibility as structured data rendered by trusted extension components, not a runtime HTML editor. This document refines Step 7 and the admin design. Raw custom HTML, Liquid, JavaScript and arbitrary CSS are not accepted, stored, compiled or delivered by the app. Even a sanitized raw HTML editor is not the proposed solution. Generated HTML is read-only illustrative output, not merchant-authored input.

#### 1. Modes and access

| Capability | Free | Pro | Pro Max |
|---|---|---|---|
| Visual builder, ready-made layouts, responsive preview | Yes | Yes | Yes |
| Basic image/title/price/cart elements and appearance | Yes | Yes | Yes |
| Advanced template builder with reorderable dynamic elements | No | Yes | Yes |
| Advanced element styles, grouping and responsive overrides | No | Yes | Yes |
| Advanced gallery and multiple safe layout presets | No | Yes | Yes |
| Reusable named template library across widgets | No | No | Proposed Phase 2 |
| Arbitrary HTML, CSS, JS, Liquid editing | No | No | No |

Pro/Pro Max access for advanced templates is a proposed plan allocation, subject to owner approval. No additional fees, no external AI API. Respect plan item/widget limits and feature readiness. Do not advertise template library until shipped. Mandatory availability, accessible UI, correct prices and consent protections are all-plan.

#### 2. Design workflow and UI

In Widgets > Create/Edit > Design, provide two tabs: Visual Builder and Advanced Template (locked Pro label if Free). Use supported Shopify admin components, not an imitation theme editor. Desktop layout: left Element Library, center responsive Preview, right selected element's Settings; stack on smaller screens. Top controls: layout preset, desktop/tablet/mobile preview (approximate widths), sample eligible product, theme/inherit styles, reset, undo/redo for unsaved local edits. Footer uses supported save bar, draft save, activate/publish configuration and open theme editor. Existing six-step wizard remains; this is step 4 Design, step 5 Preview/validation and step 6 Publish.

1. Select grid/carousel and a preset (classic card, minimal, image-first, compact horizontal; gallery/list layout only where implemented).
2. Set section header, fallback heading, optional subheading as plain text, alignment, section width, grid columns desktop/tablet/mobile, gap, card padding, radius, border, background, image ratio/fit, typography presets, carousel navigation and visible items. No raw CSS or remote font URL. Use bounded values and approved colors. Responsive defaults: grid 4/3/2 columns, gap 12px, radius 8px; actual available item count and theme widths clamp columns.
3. Add a dynamic element by selecting tag from library; drag to reorder or use accessible move up/down buttons; choose allowed element styles. Remove optional elements, duplicate permitted text/group elements only within bounds. Keep a product title/link or equivalent accessible product identity, enforce accessible actionable controls.
4. For Pro+ advanced template, allow nested groups using fixed row/column/container types, per-element visibility on desktop/tablet/mobile (never hide required accessible product identity/action), text alignment, spacing, fixed style tokens. Template token-order editor may accept a list of known placeholders only (e.g. {image} {title} {price} {add_to_cart}), optionally with safe structured group UI. It is not HTML, Liquid, JS, expressions or conditional code. Reject any unknown token, angle-bracket markup, arbitrary attributes or script.
5. Read-only HTML/structure preview shows sample generated markup escaped as text for developers, not a code input, not a downloadable runtime code injection mechanism. No copy/paste into theme necessary. Preview rendered by same trusted component definitions as storefront (or shared pure schema plus parity tests); mock products clearly labeled. No test impression/click or cart mutation in admin preview. Test add-to-cart separately on eligible development storefront.
6. Save valid template draft/version; validate before activation. Publish only configuration, not executable markup. Merchant adds app block in supported theme editor and saves theme, then checks live widget. Display placement verification or unknown status honestly. Pause or reset to default if needed.

Basic visual mode supports selecting basic elements, toggling/reordering and style presets; Pro+ unlocks advanced nesting/gallery/element-level settings. Switching modes preserves draft when possible, warns before dropping incompatible structure, never silently loses saved config. Downgrade: preserve advanced draft but serve validated basic visual fallback when compatible and eligible, otherwise pause and explain. Do not delete saved merchant layout. Do not bypass plan/usage via existing widget.

#### 3. Dynamic element/tag registry

Tokens are labels for typed component IDs, never string interpolation into HTML. Only the following approved mappings; exact data fields validated from Shopify's current supported storefront APIs/Liquid. No arbitrary metafield paths, evaluation, expressions, loops, filters, raw HTML or remote URL from merchant template.

| Tag | Component ID | Value and behavior | Missing data |
|---|---|---|---|
| {title} | TITLE | escaped product title, link optional default true | hide invalid product |
| {image} | IMAGE | trusted featured product image, alt, dimensions, lazy load | safe placeholder |
| {images} | GALLERY | bounded product gallery, accessible navigation; Pro+ | single image or placeholder |
| {price} | PRICE | actual current market/selected variant price, localized currency | hide card if purchase price cannot be verified; product link only if safe |
| {compare_at_price} | COMPARE_AT_PRICE | actual applicable original price, same currency, greater than price | hide |
| {discount_percentage} | DISCOUNT | calculated from actual eligible compare-at and current price; no invented discount | hide |
| {description} | DESCRIPTION | sanitized plain text excerpt, bounded length | hide |
| {product_url} | PRODUCT_LINK | app-owned link to verified product path, label configurable plain text | omit link or invalid card |
| {vendor} | VENDOR | escaped vendor/brand | hide |
| {product_type} | PRODUCT_TYPE | escaped type | hide |
| {variant_selector} | VARIANT_SELECTOR | supported available variant options, selected variant state | hide for single variant; link to product if uncertain |
| {add_to_cart} | ADD_TO_CART | app-owned explicit cart button using valid selected variant and supported Shopify API | disabled or view-product fallback |
| {view_product} | VIEW_PRODUCT | safe product detail link, configurable label | hide invalid card |
| {availability} | AVAILABILITY | current verified purchasability; no stale inventory count claim | suppress invalid item |
| {sale_badge} | SALE_BADGE | factual sale indicator if verified compare-at > price | hide |

Alias {images} is gallery not raw URLs/HTML. {product_url} renders a trusted link component, not an arbitrary URL substitution into attributes. {price}/{compare_at_price}/{discount_percentage}/{sale_badge} respond to selected variant and presentment currency; never use stale Admin API price as customer offer. Decimal arithmetic, clamp discount 0–100 and round display consistently; hide when currencies differ, compare-at <= price or unknown. No fake reviews, scarcity timers, badges or discounts. Description always plain text, not HTML. App-owned variant/cart components own behavior, not merchant code; no hidden forms or automatic additions. Product links remain same verified storefront and locale-aware. Image URLs must be validated trusted Shopify-supported product media from actual context; no user-defined remote assets/tracking pixels.

#### 4. Configuration contract

Versioned JSON data persisted under authenticated tenant widget. Example (fictional):

```json
{
  "schemaVersion": 1,
  "mode": "ADVANCED",
  "preset": "CLASSIC",
  "layout": {
    "type": "GRID",
    "columns": {"desktop": 4, "tablet": 3, "mobile": 2},
    "gap": 12,
    "cardRadius": 8,
    "imageRatio": "SQUARE"
  },
  "elements": [
    {"id": "e1", "type": "IMAGE", "style": {"fit": "COVER"}},
    {"id": "e2", "type": "TITLE", "style": {"size": "MEDIUM", "weight": "SEMIBOLD"}},
    {"id": "e3", "type": "PRICE", "style": {"colorToken": "TEXT"}},
    {"id": "e4", "type": "ADD_TO_CART", "label": "Add to cart", "style": {"variant": "SOLID"}}
  ]
}
```

No HTML/JS/CSS/Liquid fields, arbitrary style property names, arbitrary data bindings, DOM event attributes or expression strings. Define discriminated unions for element/style types, allowlist keys, reject unknown fields, cap text lengths (heading 120, labels 80, excerpt 200 proposed), depth <=3, <=24 elements per card including groups, <=32 KiB template config. Stable IDs unique within template, validate tree acyclic/no duplicate IDs; singleton controls for price, variant/cart and gallery where required. Validate numeric bounds (gap 0–32, radius 0–24, padding 0–32, desktop columns 1–6, tablet 1–4, mobile 1–2; clamp by item count), color hex or approved tokens, approved typography sizes/weights, contrast and focus. Use typed CSS variables or enum classes with trusted renderer, not raw CSS strings. No external fonts/imports, URLs in style, selectors, fixed overlay, checkout/login targeting. Merchant-entered text treated as text even if it contains markup.

Recommended data model: recommendation_widgets stores template schema version, current published version/config ref; widget_template_versions (shop_id, widget_id, version, mode, configuration JSONB, created_at, created_by permitted admin identity if available, status DRAFT/PUBLISHED/ARCHIVED; UNIQUE(shop_id,widget_id,version), composite FK). Draft/save with optimistic expected version; publish transaction validates tenant, entitlement, constraints and schema, increments version and invalidates tenant cache. Preserve previous valid config for safe default fallback and rollback only where explicitly implemented; do not advertise full history/rollback until available. Store no shopper identifiers or code in template. If settings synchronized to Shopify, app-owned app-data/$app metafields only, validate on read/write, no arbitrary user-writable shared namespaces. Use request-scoped authenticated admin for merchant writes; never allow support tools or unauthenticated callers to modify storefront rendering. Validate again on serve and render; unknown schema or invalid config -> trusted basic preset or empty, log sanitized reason.

#### 5. Trusted rendering architecture

Proposed modules app/modules/widgets/template.schema.ts, template-registry.ts, template-validation.ts, template.service.server.ts, template.repository.server.ts, app/components/admin/widget-builder/*; shared pure schema and renderer contract for theme extension if supported by bundler. Extension assets are app-written/versioned; data is fetched over verified app proxy or other approved mechanism. Server returns eligible product data plus validated typed layout and elements only. Fixed renderer switch by component type creates known DOM nodes with createElement/textContent, safe property assignment and approved CSS classes/variables; no innerHTML/dangerouslySetInnerHTML, eval, dynamic script/style injection, template compiler, remote code, arbitrary attributes or URL expression replacement. Theme extension Liquid escapes text/JSON/URL per context. Preview uses same registry and data contract, no execution of user code. Build static assets with extension deployment, no direct theme edits.

Separate outer section layout (heading, grid/carousel, controls) from repeatable product card template. Render card for each eligible candidate using current storefront context; no duplicated IDs, scoped wrapper styles, keyboard accessible, reduced motion, lazy images, bounded performance. Use app-owned handlers for add-to-cart, view product, gallery and variant changes; consent-gated measurement only for real shopper interactions, preview no events. Never allow template configuration to alter eligibility, ranking, billing, identity or consent. Include widget config version in cache and attribution context. Use theme editor for actual placement and supported app block settings; app design settings provide defaults and per-widget overrides without modifying merchant theme files.

Read-only example generated structure (illustrative escaped developer view, not accepted as template input):

```html
<article class="ar-product-card">
  <!-- IMAGE component -->
  <h3><!-- escaped TITLE --></h3>
  <p><!-- localized PRICE --></p>
  <button type="button"><!-- app-owned ADD_TO_CART --></button>
</article>
```

Storefront component markup ships with the extension; the merchant selects/reorders components. Any future custom CSS request needs separate Shopify guidance/security review and explicit approved validation design; raw HTML/JS remains excluded. Do not promise Shopify approval solely because this architecture is documented.

#### 6. Test and documentation acceptance

T12 tests: all token mappings and missing values, invalid/unrecognized token, markup/script/event-handler/URL payload rejected or rendered as text, no dynamic code paths, config size/depth and version, tenant ownership, Pro/Free direct endpoint bypass, downgrade safe fallback, duplicate ID, variant price/currency/discount accuracy, availability, explicit cart click, image/gallery alt and keyboard, mobile/tablet/desktop, theme editor/actual storefront parity on two themes/stores, preview no telemetry, cache invalidation, safe reset, no external requests outside approved hosts. T14 Shopify security and App Store review, actual storefront Lighthouse check. No custom code served.

Every new dynamic tag/style must update typed registry/schema, visual editor, search/settings registry and merchant guide in same change. Merchant help: docs/merchant/WIDGET_TEMPLATE_BUILDER.md. Actual screenshots and labels verified before publication. No module complete until docs/tests match.

Official references checked 2026-11-27:
- https://shopify.dev/docs/apps/build/security/storefront/dont-serve-user-written-code
- https://shopify.dev/docs/apps/build/security
- https://shopify.dev/docs/apps/build/online-store/theme-app-extensions/configuration
- https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements

Merchant guide: [docs/merchant/WIDGET_TEMPLATE_BUILDER.md](docs/merchant/WIDGET_TEMPLATE_BUILDER.md).

---

## Part M — Phase 2 Smart Merchandising & Profit Optimization

### Phase 2 — Smart Merchandising & Profit Optimization (P2-04)

Status: approved by project owner for Phase 2 scope; implementation pending. Do not implement or advertise in MVP. Plan allocation and thresholds below are proposed, subject to final commercial approval and testing. No OpenAI API required. Depends on T04 catalog, T10 verified orders, T11 ranking, T12 widget/settings UX, T13 analytics and billing, T14 MVP release readiness. Does not require P2-01 external embeddings or P2-02 collaborative filtering.

#### 1. Business goals

| Goal | Minimum proposed plan | Signal |
|---|---|---|
| Balanced | Free (existing MVP behaviour) | Existing relevance ranker, no business boost |
| Maximize conversions | Pro | Smoothed historical eligible conversion proxy; not a predicted probability |
| Increase order value | Pro | Relevant complementary items or premium alternatives, comparable price and evidence |
| Clear excess inventory | Pro | Fresh tracked sellable inventory above merchant threshold |
| Promote new arrivals | Pro | Verified product age within selected days |
| Promote slow-selling products | Pro | Sufficient observation window, eligible inventory and low verified sales velocity |
| Maximize estimated gross margin | Pro Max | Valid comparable variant price and unit cost |
| Custom weighted business goals per widget | Pro Max | Bounded normalized combination of available approved signals |

All modes preserve existing tenant, market, publication, availability, consent, compatibility, merchant exclusion and plan constraints. Business objectives never justify irrelevant recommendations, invented scarcity/discounts, automatic cart additions or price changes. No guaranteed increase in conversions, revenue or profit.

#### 2. Merchant UI and settings

Recommendations > Smart Merchandising; settings searchable by profit, margin, COGS, inventory, overstock, clearance, slow selling, new arrival, AOV, conversion and business goals. Hide until feature released; show eligible plan locks only after implementation. Settings include:

| Setting | Proposed default / bounds |
|---|---|
| Enable optimization | Off; explicit opt-in |
| Goal | Balanced |
| Minimum relevance | 0.40 (tunable after validation; merchant cannot lower approved safety floor) |
| Maximum business boost | 0.15, bounded 0–0.15 |
| Minimum tracked stock | 5 units; applies only when enabled and fresh stock known |
| Overstock threshold | 100 units; merchant configurable positive count |
| Slow-selling observation period | 30 days, presets 14/30/60/90 within available order history |
| Slow-selling threshold | <=2 eligible net units in observation period, with sufficient coverage |
| New arrival period | 30 days, presets 7/14/30/60/90 |
| Minimum estimated gross margin | Disabled; optional 0–100% for validated cost/price only |
| Priority collections | None; bounded eligible IDs |
| Custom weights | 40 relevance / 25 conversion signal / 15 margin / 10 stock / 10 recency (illustrative defaults; normalize, reject all-zero) |
| Per-widget override | Off; Pro Max, inherit shop goal by default |

Thresholds are proposals, not Shopify defaults. Permit one primary goal for Pro; Pro Max supports per-widget objectives and advanced weights. Merchant chooses goal, checks data readiness, configures thresholds/eligible scope, previews before/after candidate order with reason codes, saves version, and monitors verified reports. Preview is admin-only, no telemetry. Disable returns to existing balanced ranking. Reset only merchandising settings; preserve widget layout and rules. Config changes invalidate cache and do not edit catalog prices or inventory.

#### 3. Data and permissions

Use official Shopify GraphQL Admin API InventoryItem, InventoryLevel and available quantity fields; verify exact selected version and scope requirements (inventory levels require read_inventory; unitCost may require granular View product costs permission). Request incremental scopes only as needed and with merchant approval; do not silently expand MVP scopes. Sync inventory by variant/location, dedupe events, reconcile periodically, track freshness and location/market eligibility. Do not assume summed physical stock is fulfillable in a particular market. Untracked, incoming, committed, stale, missing or unknown stock must not be treated as available units. Respect continue-selling and live storefront eligibility.

Cost is confidential, variant-specific MoneyV2. Only use validated matching-currency price/cost; zero cost requires explicit valid source, null cost means unknown, not zero. Estimated unit gross margin = net comparable unit merchandise price minus unit cost; percent = margin / price when price > 0. Estimated margin excludes payment fees, shipping, overhead, tax and other costs; not net profit. For ranking use comparable verified price (or appropriate shop-currency catalog price only for matching context); missing currency or variant -> omit margin signal. Historical reports use verified net line revenue and cost snapshot at sale if reliably available; do not substitute current cost silently. Refund/cancel reconcile. Show unknown coverage.

Do not expose unit costs, margin, confidential business weights or optimization reason internals to shoppers, public proxies, theme config or external AI. Restrict merchant views by authenticated shop and authorized staff capability; if permission cannot be verified, do not expose cost-sensitive data. Encrypt as appropriate, sanitize logs, restrict operator access, apply deletion/uninstall policy. Never send costs to OpenAI. No additional shopper data required.

#### 4. Ranking implementation

Compute business signal only after candidate eligibility and relevance floor. Let r be existing normalized relevance score; b be normalized eligible business signal [0,1]. Proposed rank = min(1, r + maxBoost * b); maxBoost <=0.15. Do not allow business score to promote below-floor items; preserve mandatory exclusion and pin rules. For custom weights, compute weighted mean of available business signals, normalize missing weights; keep relevance floor and hard boost cap independent of selected weights (relevance slider controls relative importance within allowed goal policy, not eligibility). Define exact mapping in ADR and unit fixtures before implementation. All-zero weights rejected. Missing data or insufficient evidence -> no boost; if goal unavailable, use balanced and show reason to merchant. Never impute zero margin/stock/conversion from missing values.

Signals: conversion proxy uses matured linked click cohorts, minimum sample and smoothing (e.g. >=30 eligible clicks, (conversions+1)/(clicks+2), tune); AOV uses relevant complementary candidate/price context and bounded uplift proxy, not predicted order value; excess stock = clamp((available-threshold)/max(threshold,1),0,1); new arrival = clamp(1-ageDays/window,0,1); slow seller requires complete observation coverage and eligible stock, bounded inverse velocity; margin normalize within fixed approved comparable bounds, not arbitrary per-request maxima. Negative margin receives no positive margin boost; min-margin filter optional, fail closed for unknown if merchant explicitly enables filter, show impact. Stable deterministic ties; no auto model/API calls.

Illustrative: relevance 0.72 + 0.15 * 0.8 = 0.84. Ineligible product remains excluded even with high margin. Example values only.

#### 5. Architecture and reporting

Add app/modules/recommendations/merchandising/ with pure signals, eligibility policy, server service, settings and jobs; use existing ranking boundary. Proposed tables or typed extensions: merchandising_settings (shop_id, config_version, goal, thresholds, weights, enabled), widget_goal_overrides (shop_id,widget_id,config_version), variant_inventory_snapshots (shop_id, variant_id, location_id, available, observed_at, source), restricted variant_cost_snapshots (shop_id, variant_id, amount Decimal, currency, effective_at, observed_at), merchandising_daily aggregate with goal/version, eligible exposure/clicks, linked order units/revenue and estimated gross margin only where valid. Tenant composite FKs, idempotent sync, retention, no raw customer profile duplication. Cache keys include goal/config and data generation; invalidate on price, cost, inventory, rule, plan changes. Review cost storage minimization and actual schema before migration.

Report goal adoption, coverage, recommendation exposure/clicks, verified revenue, estimated gross margin and inventory sell-through context where available. Currency separation, sample counts, freshness, missing cost coverage. Compare comparable periods; do not imply causal improvement. Pro Max profitability reports only with authorized cost access; basic required data access remains all plans. Experiments require separate approved P2-03 design.

#### 6. Acceptance

- Goal off/unsupported/plan downgrade -> balanced, config preserved; no hidden premium execution.
- Tenant isolation, missing scope, staff permission revoked, cost confidential in API/log/cache/preview and no external provider.
- Multi-location inventory, untracked/negative/stale stock, market availability, currency mismatch, missing/zero/negative cost, refund/cancel, incomplete order history, low sample conversion, age/time boundaries.
- Relevance floor and boost cap cannot be bypassed; deterministic results, exclusions, no irrelevant overstock promotion, no price/cart mutation.
- Admin before/after preview, per-widget inheritance, search direct links, disable/reset, accessibility and tests on dev stores; reports label estimates and unavailable values.
- Merchant guide updated against actual settings; release only after verification, approvals and pricing confirmation. P2-04 stays unchecked until complete.

References verified 2026-11-27: https://shopify.dev/docs/api/admin-graphql/latest/objects/InventoryItem ; https://shopify.dev/docs/api/admin-graphql/latest/objects/InventoryLevel . Recheck selected API version and permissions at implementation.

Merchant guide: [docs/merchant/SMART_MERCHANDISING.md](docs/merchant/SMART_MERCHANDISING.md).

---

## Part N — Phase 2 Smart Recommendation Campaign Manager

### Phase 2 — Smart Recommendation Campaign Manager (P2-05)

Status: owner-approved Phase 2 scope; implementation pending. Do not implement in MVP or advertise as available. No OpenAI API required. Plan allocation, caps and configuration defaults are proposed, subject to commercial approval and tests.

#### 1. Objective and dependencies

Let merchants schedule temporary recommendation strategies, product targeting and safe widget design overrides for existing app blocks, without modifying their permanent widget configuration, storefront theme files, product prices or discounts.

Depends on T11 ranking, T12 widget/template builder, T13 verified entitlements and analytics, T14 MVP release readiness. P2-04 is required only for campaigns using Smart Merchandising goals; ordinary campaigns can work independently. P2-03 is needed only for experimental causal uplift claims. No external AI or embeddings dependency.

#### 2. Campaign types and entitlements

| Type | Proposed minimum plan | Behavior |
|---|---|---|
| Seasonal / holiday | Pro | Date-bounded collection, related or gift product recommendations |
| Flash sale | Pro | Promote products with currently verified applicable discount; no price mutation |
| Collection promotion | Pro | Restrict or boost relevant products from selected collections |
| New arrivals | Pro | Recent products using validated creation date; P2-04 when using its optimization goal |
| Clearance | Pro | Relevant eligible stock using approved thresholds and fresh inventory; P2-04 |
| Gift combinations / cart upsell | Pro | Compatible or complementary recommendations; actual cart context |
| Recurring weekend or weekly | Pro Max | Timezone-aware weekly schedule |
| Returning visitor | Pro Max | Only when existing consented visitor context supports classification |
| First-time visitor | Pro Max | Only when valid context supports classification; otherwise unknown, contextual fallback |

Proposed concurrent active/scheduled campaign configurations: Free 0, Pro 5, Pro Max 25. Count enabled configurations in SCHEDULED or ACTIVE state together; draft/paused/completed records do not consume an active slot. Enforce transactionally at activation and resume. Existing widget, rule, product count and monthly request/event quotas still apply. Campaigns do not create extra widget slots or bypass strategy/template permissions. Pro includes one-time scheduling, basic priority, safe campaign-specific design and basic reports; Pro Max adds recurring schedules, audience targeting, advanced priorities and report comparison. Advanced audience targeting never implies permission to identify shoppers without consent. No automatic upgrades or new fees.

#### 3. Merchant configuration UX

Path: Recommendations > Campaigns. Hide until shipped and enabled. Show list with name, type, status, local start/end, target widgets, effective plan, conflicts and performance. Actions: create, edit draft, duplicate to draft, preview, schedule, pause, resume, cancel and archive completed records. Confirm destructive operations. Do not allow delete of reporting evidence outside retention/privacy policy. Show upcoming campaigns and current effective configuration on widget detail.

Wizard:
1. Basics: name (1–100 chars), goal/type, optional internal notes (plain text), eligible existing widget(s).
2. Products & strategy: select eligible strategy, collections/products, exclusions, merchandising goal if installed, fallback.
3. Audience & placement: all visitors default; Pro Max may select supported visitor segment. Select existing widget placement and eligible market context if available; no unsupported checkout targets.
4. Design: inherit permanent design by default; optionally override heading and validated template configuration using the existing visual/advanced structured component builder. No raw HTML/JS/CSS/Liquid. Preview desktop/mobile with synthetic or real eligible sample products; no shopper analytics or cart mutations.
5. Schedule: start/end local date and time, explicit IANA timezone (default shop timezone), one-time or allowed weekly recurrence; priority (1–10, default 5), conflict preview.
6. Review and schedule: show exact local and UTC boundaries, effective plan/usage, potential overlap, fallback, and what happens at expiry. Explicit confirmation required; save draft if prerequisites absent.

Defaults: draft, all visitors, inherit design/strategy unless changed, priority 5, no recurrence, no automatic price change, restore normal recommendations always. A merchant may choose hide-on-empty instead of normal fallback where meaningful; campaign end always restores baseline, not another saved snapshot. Settings are versioned, validated and searchable.

#### 4. Scheduling and conflict resolution

Use half-open intervals [start_at, end_at), UTC instants plus original local timezone and schedule definition. End must be after start, future end required for activation; default no indefinite campaign. Proposed max single interval 90 days; recurring weekly window bounded by explicit end date and max 90-day horizon initially. Validate local times with IANA timezone library, reject nonexistent DST times; require explicit choice for ambiguous repeated local times. Shop timezone changes do not silently shift saved campaign. Show resulting UTC schedule before save. Revalidate after edits; changes to active campaign create new immutable version effective on save with clear confirmation.

Eligibility at each recommendation request: installed active tenant, verified plan, campaign enabled/current interval, target widget eligible, current request placement/market/audience match, strategy permitted, quota and data/consent gates. Never rely on browser clock or scheduled worker alone. Worker materializes upcoming intervals and updates status/invalidates caches idempotently; request-time authoritative server checks prevent late activation or stale campaigns after end. On worker outage, evaluate bounded current schedule or safely fall back to permanent widget. No unsafe late catch-up. Use UTC boundary and test exact equality.

Overlapping candidates: one winning eligible campaign per widget/context, no unbounded stacking. Sort priority descending, then most recent explicit published version effective time, then stable campaign ID ascending. Show overlap warnings and winner preview before scheduling. Pro basic priority 1–10; Pro Max advanced targeting/priority rules may include specificity only if documented as a deterministic extension, never surprise precedence. Permanent widget rules and hard exclusions/eligibility always win; campaign restrictions further narrow where applicable. If winning campaign yields no eligible candidates or fails prerequisite, use configured normal fallback/hide; do not silently run a lower-priority campaign unless a separately approved explicit policy exists. Campaign end, pause, downgrade or cancellation re-evaluates remaining eligible campaigns; if none, use current permanent widget settings. Do not rewrite base widget configuration.

#### 5. Data, jobs and rendering

Proposed modules app/modules/campaigns/ with schema, schedule, resolver, entitlement service, repository, admin routes and worker. Add tenant-scoped tables:
- campaigns (shop_id, id, name, status, current_version_id, enabled, created_at, updated_at);
- campaign_versions (shop_id, campaign_id, version, type, strategy_override, targeting_json, template_override_json, priority, timezone, local_schedule_json, start_at, end_at, effective_at, created_by permitted admin ID if available);
- campaign_widgets (shop_id, campaign_id, widget_id), unique relationship and composite tenant FKs;
- campaign_intervals (shop_id, campaign_version_id, start_at, end_at, generation), bounded recurrence materialization, idempotent keys;
- campaign_daily (shop_id, campaign_id, campaign_version_id, date, widget_id, currency, aggregate metrics and completeness).

Add indexes on tenant, widget, active interval boundaries, version and aggregate date. Reuse existing event/item attribution references with optional campaign/version dimensions; do not duplicate shopper records. Separate status DRAFT/SCHEDULED/ACTIVE/PAUSED/COMPLETED/CANCELLED/ARCHIVED from time-derived effective eligibility. Optimistic config version and transactionally enforced cap. Scheduled jobs carry tenant+campaign+version+boundary idempotency keys, recheck current eligibility before work. Uninstall revokes jobs and data access; retention/redaction applies to linked analytics. Cache includes campaign version and eligibility context, TTL capped at next relevant schedule boundary; purge on pause/cancel/plan/rule/consent/catalog changes. No shared personalized cache.

Campaign resolution precedes candidate generation; reuse existing ranking and trusted renderer. Only validated configuration overrides allowed, no arbitrary executable code or direct theme edits. No campaign can change prices, create discounts, auto-add items, send unsolicited shopper messages or bypass product compatibility. Discount claims require actual localized current variant price and compare-at data. Existing placement rules apply; campaign does not install a theme block. Audience unknown => all-visitors eligible campaign or normal contextual result, never infer identity, fingerprint or treat missing history as first-time proof.

#### 6. Analytics

Show per-campaign/version/widget impressions, accepted clicks, CTR, eligible cart signals, attributed orders/units and verified net line revenue by currency where reliable. Use existing consent gates, deduplication and quota. Signed item references include campaign/version when applicable, with no customer data exposed. Capture campaign at recommendation exposure/click, not infer from order time. Existing attribution window and winning-click policy apply across campaigns; do not count the same line in several campaigns. Orders after campaign ends may be attributed to valid earlier click within defined window; mark recent cohorts incomplete. Reconcile refunds/cancellations. Do not credit baseline fallback to campaign as actual campaign performance; report fallback count separately. No invented revenue or causal uplift. Pro basic campaign overview; Pro Max period/campaign comparison and advanced aggregate filters, subject to reporting caps. Required data access/privacy remains free.

#### 7. Acceptance and documentation

Test timezones, DST ambiguity/nonexistence, UTC boundary, weekly recurrence and end horizon, worker restart/lag, duplicate jobs, overlapping priorities and tie-break, pause/resume, active edit, downgrade, concurrent activation caps, cross-tenant widgets/collections, stale cache, plan and quota checks, no consent/unknown audience, missing data, empty fallback, real price/discount and compatibility, template XSS rejection, no price/theme/cart mutation, analytics dedup and attribution after expiry, refund reconciliation, UI accessibility and direct search/help links. Run two-store dev tests and record actual results. No deployment or release until approved.

Search aliases: campaigns, schedule, holiday, seasonal, flash sale, weekend, clearance, priority, promotion. Register exact setting anchors, plan gates, merchant help and hidden-until-release state. Merchant guide: docs/merchant/CAMPAIGNS.md. Update actual labels/defaults/screenshots and release notes in same change. Task remains unchecked until implementation and verification.

Merchant guide: [docs/merchant/CAMPAIGNS.md](docs/merchant/CAMPAIGNS.md).

---

## Part O — Phase 2 Smart Product Bundles & Mix-and-Match

### Phase 2 — Smart Product Bundles & Mix-and-Match Builder (P2-03A)

Status: owner-approved Phase 2 scope, implementation pending. This expands P2-03 without duplicating MVP FBT. P2-03B retains A/B testing and attribution improvement work; it requires a separate design. Do not implement advanced bundles during MVP. All commercial limits below proposed, subject to validation and approval. No OpenAI API required.

#### 1. Scope and integration strategy

MVP FBT continues to recommend independently purchasable items and let customers explicitly add selected variants using Shopify Ajax Cart API. It is not a bundle SKU and does not promise discounts. Phase 2 introduces genuine Shopify bundle products and configurable combinations. Follow Shopify bundle primitives requirements: fixed bundles use supported GraphQL Admin API; customized bundles use Cart Transform Functions. A multi-item cart add is not a substitute for a genuine bundle. Use native discount APIs or Discount Functions for applicable discounts; do not simulate checkout pricing in JavaScript.

| Type | Implementation | Proposed plan |
|---|---|---|
| Fixed bundle / predefined kit | Shopify fixed bundle product and component variants via GraphQL Admin API | Pro+ |
| Compatible accessory / complete look | Eligible recommendation group, or native fixed bundle when sold as bundle | Pro+ |
| Smart bundle suggestions | Local evidence-based candidate sets; merchant review before publishing | Pro+ |
| Quantity bundle | Supported native bundle/discount mechanism depending on actual composition | Pro+ if supported |
| Build your own / mix-and-match | Customized bundle using supported Cart Transform Function | Pro Max |
| Gift box with choices | Customized bundle with validated required/optional groups | Pro Max |
| Profit-optimized suggestions | P2-04 verified cost/inventory signals; no customer-facing cost | Pro Max |

Depends on T04 catalog, T10 orders when evidence/attribution used, T11 recommendation engine, T12 widgets, T13 billing/analytics, T14 MVP release readiness. P2-04 required only for profitability goals; P2-05 only for campaign integration. No embedding or LLM dependency.

Before code, run dev-store capability spike and ADR covering selected stable API version, fixed bundle mutation/async operation, required scopes, publication, component restrictions, plan eligibility, Function operation limits and other bundle app coexistence. Shopify currently limits cart transform installation to one per app per store; lineUpdate operations require development stores or Shopify Plus. Do not assume merge/expand availability for every channel or that Pro Max app subscription confers Shopify Plus. Detect supported capability, refuse unsafe conflicts, do not overwrite or delete another app's transform, discounts or products. Review current bundle/discount requirements and selling plan, POS, accelerated checkout, subscriptions, order edits and sales-channel restrictions; unsupported contexts hidden or disabled. No workaround using draft orders or fake discounts.

#### 2. Subscription entitlements

Free: no advanced bundle configurations; existing Free recommendations unaffected. Pro: up to 10 enabled/published or scheduled bundle configurations; fixed bundles, eligible smart suggestions, supported bundle discounts, basic analytics. Pro Max: up to 50, plus customized mix-and-match, advanced compatibility, profit optimization when P2-04 ready and advanced reports. MVP FBT remains Pro+. Draft/archived/paused not counted as enabled slots, but bound total stored records for abuse prevention. Enforce transactional activation/resume caps and plan checks on admin, storefront, background jobs and Shopify-side publication/config lifecycle. Existing widget, rule and request/event quotas continue, without automatically charging overages. On downgrade preserve config, stop premium publication/serving safely using supported platform mechanisms; warn if existing Shopify bundle products/discounts remain available while reconciliation pending. Do not promise immediate Function shutdown from an app DB flag. Reconcile effective state and define safe existing-cart/checkout behavior in ADR before launch. Never silently delete purchased products/orders.

#### 3. Merchant dashboard and wizard

Path Recommendations > Smart Bundles; hide until released. List type, name, status, product/component count, current Shopify publication/discount state, inventory readiness, eligible plan, campaign schedule and actual performance. Filter/search, create, duplicate to draft, preview, activate, pause, archive. Clear difference between app suggestion group and actual Shopify bundle product.

Wizard:
1. Basics: name, type, purpose, eligible placement, existing widget or native bundle product context.
2. Products: manual selection or local smart suggestions, required products, optional groups, allowed collections/categories, actual variant IDs; merchant confirms proposed combination.
3. Selection rules: per-group and total min/max quantities, distinct-item vs unit count explicitly separate, mandatory/optional groups, compatibility matrix, duplicate variant rules, stock policy.
4. Pricing: no discount default; eligible percentage/fixed amount/fixed bundle price as supported. Currency, qualifying quantity/minimum spend, combinability, schedule, maximum discount, preview actual conditions and authoritative Shopify discount status. No free-form pricing scripts. Explicit merchant approval of catalog and discount mutations.
5. Design: existing structured widget builder, allowed elements, bundle title, selection progress, total/estimated savings, variant choices, accessible controls, responsive preview. No raw HTML/CSS/JS/Liquid. No real cart or telemetry in admin preview.
6. Review & publish: eligibility/scopes/conflict check, actual Shopify resource IDs, test order and cart preview instructions; confirm publish. Async operations show pending, not falsely active. Add app block through supported theme editor where necessary; publishing a configuration does not install placement.

Proposed defaults: draft, manual selection or reviewed suggestion, no discount, 2–4 products, max 10 distinct components as app safety default (stricter Shopify limits win), no preselected optional paid additions, all customers, no schedule unless configured, inherit widget design. Validate group ranges, required counts, mutually incompatible variants and configuration size. Actual API limits validated during spike. Reuse P2-05 schedule eligibility for campaign-driven suggestions, but native Shopify product/discount availability is separately reconciled; never claim a campaign disables a live bundle automatically.

#### 4. Recommendation and compatibility logic

Generate bounded candidate sets using distinct eligible order co-occurrence, related category/attribute rules, merchant-approved compatible pairs, available variants and optional consented behaviour signals. Use P2-04 capped business boost only if enabled and authorized. No raw customer profile or costs sent to external AI. Hard filter publication, market, purchasability, exclusions, compatibility, plan and quantity. Require positive evidence for model/fit/voltage/size-sensitive pairings; unknown incompatible evidence suppresses candidate. Prevent repeated identical component unless quantity explicitly allowed; no suggestion of unavailable mandatory components. Rank by normalized existing relevance and pair evidence, add diversity; deterministic stable tie-break. Bound candidate search (e.g. top 20 candidates per group, beam width 20, max 10 components; benchmark before release), avoid exponential enumeration. Merchant approves bundle publication; suggestions never automatically create products/discounts. Reason codes distinguish historical FBT, manual match and catalog compatibility. No claim of guaranteed sales improvement.

#### 5. Shopper selection and price integrity

Storefront app-owned components render validated group choices, actual presentment currency, current variant availability, quantity, estimated subtotal and selection progress. Shopper chooses every paid optional component. Required components disclosed before add; no hidden extras. Validate min/max and compatibility on selection and at authoritative Shopify cart/Function evaluation. Prevent duplicate clicks; explicit add action only. For recommendation group, use supported Ajax Cart API with validated variants/quantities and report actual partial/failure outcome; do not claim group discount without supported Shopify discount. For genuine bundle use native parent/components and platform processing appropriate to fixed or customized model. Cart line properties/attributes are untrusted buyer input: Functions must validate actual variant IDs, quantities, group composition and eligibility against app-controlled configuration. Never authorize price solely from client bundle ID, claimed discount, signed recommendation item or UI total.

Money Decimal or integer minor-unit arithmetic as appropriate, currency-aware rounding; fixed discounts compare in supported currency, percentage bounded 0–100 with merchant-approved limits, no negative price. Only display savings if supported actual configured offer and qualifying selection; label estimates until Shopify confirms, refresh actual cart result and clearly explain discount not applied or conflicts. Do not promise final tax/shipping totals. Shopify checkout authoritative. Test discount combination, component quantity/stock, currency, refund, cancellation and actual order representation. No automatic paid additions or checkout manipulation.

#### 6. Native Shopify resources and lifecycle

Use minimal verified scopes for bundle products, inventory and discounts as needed; do not request them during MVP solely for future functionality. Fixed bundle creation through current supported native mutation; handle async operation, userErrors and publication. Customized cart transform uses versioned app-owned Function extension and app-controlled config (supported metafields or other approved mechanism). Require parent variant requiresComponents where parent cannot sell alone, per platform docs. Do not rely on live network calls from Functions; use supported deterministic input configuration, validate size and execution limits. Discount Function/native discount lifecycle uses actual provider resource state and combination rules; no independent charge or unapproved modification of merchant discounts. Explicit consent for create/update/publish/delete of app-owned resources.

Track app-owned external resource IDs and ownership; idempotent jobs reconcile after timeout, partial failure, plan change, pause, schedule expiry and uninstall where permitted. No destructive cleanup of merchant-owned items, existing orders or other apps. If platform state uncertain, mark reconciliation needed, disable new UI offer and provide merchant action/support; do not show false paused/discount guarantee. Release requires tested safe Function configuration and entitlement deactivation strategy, including inability to call backend at checkout and uninstall platform cleanup. Existing purchased bundles and fulfillment remain valid. Use verified scopes and actual API versions, not assumed names.

#### 7. Architecture and schema

Proposed app/modules/bundles/ with schema, eligibility, compatibility, suggestions, pricing-preview, publication service, Shopify adapter, reconciliation jobs and repository. Extensions/bundle-cart-transform and discount-function only when spike supports them. Tables:
- bundles (shop_id,id,name,type,status,current_version_id,enabled,created_at,updated_at)
- bundle_versions (shop_id,bundle_id,version,configuration JSONB,template_ref,pricing_policy,created_by permitted admin identity, effective_at)
- bundle_groups (shop_id,bundle_version_id,group_id,min_units,max_units,min_distinct,max_distinct,required)
- bundle_group_variants (shop_id,group_id,variant_id,allowed_quantity)
- bundle_shopify_resources (shop_id,bundle_id,resource_type,external_gid,ownership,observed_state,last_verified_at,operation_id)
- bundle_daily (shop_id,bundle_id,version_id,date,currency,aggregate_metrics,completeness)
All composite tenant keys/FKs, unique version/external resource relationships and idempotent job keys, bounded config, optimistic concurrency. Use existing catalog, rules, widget, campaign, event and order tables; avoid duplication. Do not store actual shopper selections unless consent/necessary measurement permits. Version/cache invalidation on catalog, inventory, price, plan, rules, publication and schedule changes. No shared personalized caching. Reconcile resource state independently of internal status.

#### 8. Analytics

Report distinct eligible impressions, selection interactions, explicit cart-add attempts/successes where verified, conversion cohort, actual attributed purchases, net line revenue, units, actual discount allocation and popular combinations. Separate actual native parent bundle purchase from ordinary multi-product recommendation group. Reconcile parent/component representation without double counting revenue or quantities; use authoritative Shopify order/refund data and documented allocation. Campaign/bundle IDs and immutable versions recorded at eligible exposure/click, not inferred from order time. No attribution without verified linkage; report unavailable. Estimated gross margin only if P2-04 valid historical cost snapshot and authorized staff permission. Do not subtract discount twice or imply net profit. Pro basic metrics; Pro Max combination report, advanced breakdown/comparison. Required data access/privacy free. P2-03B A/B design remains separate; no causal claims from observational performance.

#### 9. Testing and merchant help

Capability spike and actual two-store tests: fixed and custom bundle availability, scopes, conflicting apps, supported plan/channel, Function limits, partial create/async operation, duplicate publication, tenant isolation, variant stock/market/compatibility, required groups, min/max and malicious line attributes, currency/rounding, discount combinations, cart failure, parent/component order and refund, plan downgrade and pause/reconciliation, uninstall, stale cache, no consent, preview no telemetry, mobile/keyboard/accessible selection and price presentation. Test no automatic additions, unsupported mode hidden, safe fallback, no cross-tenant resource mutation. No release until actual cart/checkout behavior verified using authorized test stores and no real charges.

Search registry aliases: bundle, mix and match, build your own, kit, gift box, quantity discount, accessories, product combination, bundle pricing. Direct links to settings or eligible widget, no search-triggered mutation. Merchant guide docs/merchant/SMART_BUNDLES.md updated with exact labels, defaults, screenshots, permissions, publication, discount, pause and troubleshooting. Hidden until release. Phase 2 tasks unchecked.

Official references (reviewed 2026-11-27):
- https://shopify.dev/docs/apps/build/product-merchandising/bundles
- https://shopify.dev/docs/apps/build/product-merchandising/bundles/start-building
- https://shopify.dev/docs/apps/build/product-merchandising/bundles/add-fixed-bundle
- https://shopify.dev/docs/apps/build/product-merchandising/bundles/add-customized-bundle-function
- https://shopify.dev/docs/api/functions/latest/cart-transform
- https://shopify.dev/docs/apps/build/discounts
- https://shopify.dev/docs/apps/launch/built-for-shopify/requirements
Verify selected version and current rules at implementation.

Merchant guide: [docs/merchant/SMART_BUNDLES.md](docs/merchant/SMART_BUNDLES.md).

---

## Part P — Phase 3 Smart Customer Segmentation & Audience Builder

### Phase 3 — Smart Customer Segmentation & Audience Builder (P3-03)

Status: owner-approved Phase 3 scope; not implemented. Keep hidden during MVP and Phase 2. Proposed commercial allocation and thresholds require owner approval and verification. No OpenAI API required for rule-based audiences.

#### 1. Purpose and boundaries

Let merchants group eligible customers or consented visitors using first-party commerce and product-interest signals, then choose relevant recommendation strategies and existing widgets/campaigns for those audiences. This is in-store recommendation personalization, not an ad network, customer data broker, email marketing system or automated differential pricing engine. No cross-shop identity, third-party data enrichment, fingerprinting, sensitive traits, inferred protected characteristics, inferred financial hardship or targeting based on vulnerabilities. No customer records sent to external AI.

Dependencies: T05–T09 verified privacy and tracking, T10 approved orders if purchase signals used, T11 recommendations, T12 widgets/admin, T13 billing and verified attribution, T14 release readiness. P2-02 required only for advanced preference signals; P2-05 for campaign integration; P2-04 for business-goal boosts. P3-03 does not require semantic models, checkout or ads. Begin with capability/privacy ADR and dev-store spike before selecting supported audience sources.

#### 2. Audience library and proposed plan access

| Segment | Definition (proposed defaults; merchant adjustable within safe bounds) | Minimum plan |
|---|---|---|
| First-time observed visitor | Valid permitted visitor context, first recorded eligible session within known coverage; not proof of first-ever visit | Pro |
| Returning observed visitor | At least two eligible sessions within 30 days, verified permitted visitor context | Pro |
| First-time buyer | Exactly one eligible completed order in complete applicable purchase history; otherwise unknown | Pro |
| Repeat buyer | At least two eligible completed orders in selected 90-day window | Pro |
| High-value / VIP buyer | Merchant-defined eligible net spend or order-count threshold, same currency, bounded window | Pro Max |
| Category interest | At least 3 meaningful eligible category interactions in 30 days; validated taxonomy | Pro |
| Brand/product affinity | Consented recent meaningful interactions or verified purchase history, minimum evidence | Pro Max |
| Discount-engaged buyer | Observed qualifying discounted orders (e.g. >=2 within 90 days), not inferred income or financial vulnerability | Pro Max |
| Recently inactive buyer | Last eligible order 60–90 days ago within adequate known history; not an abandoned-cart message trigger | Pro Max |
| Custom rule audience | Bounded AND/OR conditions over approved fields and windows | Pro Max |
| Unknown / contextual | Insufficient data, consent or identity; never assume visitor category | All (existing fallback) |

Free: existing contextual and eligible basic recommendations remain, no custom audience configuration. Pro: up to 5 enabled preset audiences; basic audience performance and widget assignment. Pro Max: up to 25 enabled audiences, custom rules, advanced purchase/interest presets, campaign integration where entitled, comparisons and per-widget audience strategy. These are proposed Phase 3 limits, not launch commitments. Count active configurations transactionally; draft/paused excluded but cap total records. Existing request/event, retention and widget quotas remain. No additional automatic charges. All privacy/data-access controls remain free.

#### 3. Merchant admin and settings

Recommendations > Audiences (hidden until released). List name, type, status, eligible aggregate size or unavailable, data coverage/freshness, linked widgets/campaigns, priority and plan. Filter, create, duplicate draft, preview, activate, pause and archive. No individual customer list or raw profile browsing in initial release. Search aliases: audience, segmentation, VIP, repeat buyer, returning visitor, first-time visitor, interests, affinity, discount buyer, targeting.

Wizard:
1. Basics: audience name, preset or custom, purpose and description; draft default.
2. Data readiness: approved sources, merchant enablement, applicable consent, coverage, history window and identity prerequisites. No expansion of MVP scopes automatically.
3. Conditions: allowlisted field/operator/value/window; AND/OR groups; visual rules, no raw SQL/ShopifyQL or executable input. Preview explanation and aggregate matching count when safe.
4. Recommendation strategy: choose existing eligible strategy, optional collection/product restrictions, widget assignment and priority. Campaign association only when P2-05 enabled. No custom price, undisclosed offer or automatic marketing message.
5. Review: compare sample contextual and audience recommendation sets with synthetic fixtures or authorized aggregate preview, show overlap and fallback, plan limit and privacy notice. Preview never generates shopper telemetry.
6. Activate: explicit confirmation, save immutable config version, revalidate permissions and invalidate caches.

| Setting | Proposed default / limit |
|---|---|
| Audience status | Draft |
| Rule source | Preset; Pro Max custom |
| Condition grouping | AND; OR groups Pro Max |
| Lookback | 30 days; 7/14/30/60/90 bounded by actual authorized source history and retention |
| Minimum interaction evidence | 3 distinct meaningful events, deduped |
| Order count threshold | 2 for repeat, configurable positive bounded integer |
| VIP spend | Merchant-entered amount and currency; no arbitrary cross-currency sum |
| Priority | 5 of 10 |
| Widget assignment | None until explicit selection |
| Fallback | Existing contextual strategy |
| Refresh | Background daily plus eligible event/order changes; show actual freshness |
| Minimum published report cell | 10 distinct eligible subjects proposed; privacy review may increase |
| Custom rule cap | 20 conditions, depth 2, 5 groups proposed |

All thresholds are illustrative. Validate actual schemas and supported data before release. Explain save/reset/pause. Removing audience assignment restores widget's baseline behavior without overwriting base config. Consent withdrawal and permission loss supersede audience configuration immediately at serving boundary.

#### 4. Data sources, identity and privacy

Use minimum necessary data from existing approved tenant catalog, verified order aggregates, and consent-aware Web Pixels. Shopify protects customer data and requires minimal approved access. Do not request read_customers or write_customers simply because audiences are planned. If later using native Shopify customer segments, run separate scope/capability spike and ADR, verify current segment APIs (including async query behavior), protected customer data approval and current Built for Shopify segment-action requirements. Prefer app-local rules first; native segment sync/action extension is optional, not required to deliver this proposal. Do not create/modify Shopify customer tags or segments without explicit authorized merchant action.

Keep visitor and customer subjects distinct. Never link anonymous visitor to a customer based solely on browser clientId, URL parameter, unverified cart property, claimed email, IP or inferred similarity. Customer-level audiences require approved order/customer data, actual authorized subject identity and verified platform-supported binding at serving time. If binding spike fails, restrict to permitted session/local contextual signals or disable customer-level targeting. No cross-device guessing. Do not classify a visitor with denied/unknown consent as new, returning or inactive. No consent/unknown => contextual result, no audience tracking or profile lookup. Verify applicable analytics/preferences/marketing purpose requirements for each actual processing use; merchant toggle cannot override shopper consent. If additional purpose required, implement proper consent gate, not reuse analytics authorization for marketing.

Use bounded windows and adequate source coverage. Unknown/missing fields remain UNKNOWN, never zero; no first-time buyer claim from truncated order history. Orders qualify only under existing T10 rules, refunds/cancellations recomputed, spend net eligible merchandise amount by currency, no tax/shipping unless explicitly defined. Interaction counts dedupe by event and session as appropriate; no raw search strings, contact info, address, demographic attributes or protected/sensitive proxies. Category interest derived only from approved product IDs/taxonomy; restrict sensitive product categories from segmentation. No data sharing to advertising platforms or other merchants. Data minimization, retention, access/redact, uninstall and deletion propagated to derived memberships and report cells as applicable. Privacy review includes purpose limitation, retention, regional obligations and incident threat model.

#### 5. Rule engine and serving

Typed allowlist fields: observed_session_count, meaningful_product_view_count, category_interaction_count, approved_brand_interaction_count, eligible_order_count, net_spend_same_currency, days_since_eligible_order, discounted_order_count, last_eligible_category_interaction. Operators limited to appropriate EQ/GTE/LTE/IN and bounded time windows; no regex, arbitrary expressions, arbitrary metafield paths, negative targeting by inferred traits or free-text query execution. Validate values, referenced catalog IDs, currency and plan. Use parameterized SQL and typed AST; three-valued TRUE/FALSE/UNKNOWN logic. Unknown is not FALSE for negative conditions: AND/OR propagate uncertainty; only TRUE grants membership. Avoid NOT operator initially. Deduplicate and recompute affected memberships with bounded jobs; time expiry evaluated at request, not only background refresh. Membership is an internal data aid, not proof of live consent.

Illustrative rule: eligible_order_count >= 2 AND net_spend_USD >= 250 within 90 days; unknown history or currency coverage => unknown. These are customer commerce signals, not income/wealth claims.

Multiple memberships allowed; resolve at most one audience override per widget/context using explicit priority descending, then deterministic stable ID (or documented version tie-break). Existing hard eligibility, exclusions, compatibility, plan and consent always win. For campaign integration, existing campaign resolver chooses campaign among eligible schedule/audience matches; explicit campaign override > eligible audience strategy > current base widget strategy, with all restrictions intersected. Never stack arbitrary boosts or bypass P2-04 cap. If no eligible audience or result, use contextual baseline or honest existing empty fallback. No automatic discounts/pricing discrimination, product replacement, checkout targeting or messages.

Resolve identity and consent server-side through approved flow; no client-supplied audience ID authorizes personalization. Never disclose audience name, customer membership, spend, order counts or private reasons to storefront. Public response only existing product data/reason codes without personal labels. Personalized responses no-store and not shared cached; tenant-scoped internal generation keys and bounded TTL, invalidate on opt-out/deletion, permission, rule/plan or source changes. On failure, contextual without accessing stale sensitive profile. Add rate limits and tenant isolation tests.

#### 6. Architecture and schema

Proposed app/modules/audiences/: rule.schema.ts, eligibility.server.ts, identity adapter (reuse validated tracking), evaluate.ts, membership.repository.server.ts, audience.service.server.ts, jobs and admin routes. Reuse existing customer_events/orders/visitor tables, no duplicated raw activity. Proposed tables:
- audiences (shop_id,id,name,status,current_version_id,enabled,created_at,updated_at)
- audience_versions (shop_id,audience_id,version,preset,validated_rule_json,priority,lookback,source_requirements,effective_at)
- audience_assignments (shop_id,audience_id,widget_id,optional_campaign_id,strategy_override,version)
- audience_memberships (shop_id,audience_version_id,subject_type,internal_subject_id,computed_at,expires_at,source_generation), only for verified permitted subjects; do not persist unknown; tenant composite FKs using distinct subject relations/typed constraints, no unvalidated polymorphic ID.
- audience_daily (shop_id,audience_version_id,date,widget_id,currency,aggregate_metrics,coverage,completeness).
Design actual migrations and retention with privacy review. Optional short-lived computation instead of persistent membership where feasible. Jobs idempotent, incremental dirty subject recompute and bounded nightly expiry/rebuild; deletion queues highest priority. Recompute on consent withdrawal, scope removal, order corrections, rule version, retention or uninstall. Version immutable, optimistic concurrency, atomic activation caps, stale generations not served. No global profile database across merchants.

#### 7. Analytics and merchant reports

Show eligible aggregate audience size, data coverage, freshness, widget impressions/clicks, CTR, verified attributed orders/revenue and strategy fallback count when reliable, by currency. Count distinct subjects/orders appropriately; segments overlap, totals cannot be summed as distinct customers. Record selected audience config/version at eligible exposure/click only when necessary and permitted; do not retrospectively assign historic events to current membership. No raw personal records or segment export in initial release; required authorized data access and privacy requests supported all plans. Pro basic aggregate report, Pro Max advanced comparison and aggregate CSV subject to privacy suppression and retention. Suppress low-count cells and complementary totals that permit reconstruction; review filters/time ranges/differencing and repeated query protection. Do not expose individual spend or membership in merchant reports. No causal claim unless P2-03B verified controlled experiment supports it. Data unavailable distinct from zero.

#### 8. Acceptance and launch

Tests: exact threshold, overlapping rules, unknown/missing data, incomplete order history, mixed currency/refund/cancel, consent denied/withdrawn, stale permission, forged identity, no cross-device inference, tenant isolation, plan cap concurrency, downgrade/pause/expiry, delete/redact propagation, no raw personal data in responses/logs/AI, no sensitive category targeting, parameterized rules, cohort suppression/differencing, stale cache, campaign precedence, fallback, accessible wizard/search/help, real two-store validation. Verify consent transport and customer binding on actual supported dev stores; if not verified disable affected targeting. Do not add marketing or checkout features without separate scope/approval. Keep hidden until release and review.

Merchant guide docs/merchant/CUSTOMER_AUDIENCES.md: actual labels, data requirements, rule defaults, plan, aggregate preview, activate, fallback, pause/delete and troubleshooting. Update search registry and release notes in same change. No screenshots or claimed results before actual verification.

Official references checked 2026-11-27:
- https://shopify.dev/docs/apps/launch/protected-customer-data
- https://shopify.dev/docs/apps/build/marketing/customer-segments
- https://shopify.dev/docs/apps/build/marketing/customer-segments/manage
- https://shopify.dev/docs/apps/build/marketing/customer-segments/migrate-to-async-queries
- https://shopify.dev/docs/api/customer-privacy
- https://shopify.dev/docs/apps/launch/privacy-requirements
- https://shopify.dev/docs/apps/launch/built-for-shopify/requirements
Recheck actual selected API version and review requirements at implementation.

Merchant guide: [docs/merchant/CUSTOMER_AUDIENCES.md](docs/merchant/CUSTOMER_AUDIENCES.md).
