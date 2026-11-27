# Shopify AI Product Recommendation App

**Development reference — Steps 1–4**  
**Status:** Architecture and requirements draft; implementation not started.  
**Scope:** Public Shopify app, built from scratch, supporting multiple merchants.

## 1. Project overview

Build a Shopify app that recommends products based on storefront activity, product attributes, purchase history, complementary product relationships and merchant rules. The app should improve product discovery, cross-selling, upselling and average order value, with measurable recommendation performance.

### 1.1 Objectives

- Track permitted guest and logged-in customer activity.
- Synchronize Shopify products, variants, collections and eligible order data.
- Generate personalized, related, similar and complementary product recommendations.
- Identify frequently bought together products and useful product combinations.
- Provide configurable storefront widgets without editing merchant theme source files.
- Give merchants control over recommendation rules, performance reports and billing.
- Keep each merchant's data isolated and respect customer privacy and consent.

## 2. Application architecture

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

### 2.1 Proposed technology stack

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

### 2.2 Hybrid recommendation engine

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

### 2.3 Recommendation pipeline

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

## 3. Features and merchant dashboard

### 3.1 Modules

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

### 3.2 Widget configuration

- Heading, recommendation algorithm, layout (carousel/grid/list), number of products.
- Display product image, title, price and optional add-to-cart control.
- Responsive appearance and theme compatibility.
- Hide unavailable products; prevent duplicate recommendations where practical.
- Enable/disable per widget and placement; preview settings.
- Manual product mappings, exclusions, boosts, collection and price restrictions.
- Fallback strategy if the algorithm has insufficient data.

### 3.3 Storefront placements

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

### 3.4 Events to collect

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

### 3.5 Analytics definitions

- CTR = recommendation clicks / impressions.
- Click-to-order rate = attributed orders / recommendation clicks (define eligible population and window).
- Attributed revenue = eligible line-item revenue assigned under an explicit attribution model; account for refunds and currency.
- Show date ranges, widget breakdowns, clicks, conversions and data quality/sync status.
- Attributed revenue is not necessarily incremental revenue. Use A/B testing in a later phase to measure causal lift.

### 3.6 Development priorities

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

## 4. Database architecture

Use a shared PostgreSQL database with logical multi-tenant isolation. All store-owned records must carry `shop_id`. Every query, foreign key, cache key, job and recommendation request must be tenant-scoped. Use composite foreign keys such as `(shop_id, product_id)` referencing `(shop_id, id)` to prevent cross-tenant references. Consider PostgreSQL row-level security as defense in depth.

### 4.1 Conventions

- `id`: UUID primary key unless specified; add `UNIQUE(shop_id, id)` on referenced tenant tables.
- `shop_id`: non-null foreign key to `shops.id` on all store-owned tables.
- Shopify GraphQL resource IDs: strings, not numeric IDs.
- Timestamps: timezone-aware (`timestamptz`); use UTC for storage.
- Money: fixed-precision decimal and currency code, never floating point.
- Flexible configurations: JSONB with validated schemas.
- Add `created_at` and `updated_at` to mutable entities as appropriate.
- Fields marked `?` are nullable. Exact lengths, enum values, deletion policies and Prisma mappings will be finalized during implementation.

### 4.2 Logical schema (24 tables)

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

### 4.3 Main entity relationships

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

### 4.4 Relationship types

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

### 4.5 Example customer activity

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

### 4.6 Indexes and constraints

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

### 4.7 Capacity planning

Illustrative workload: 100 stores × 500 daily visitors × 10 events per visitor = 500,000 events/day. With 90 days of retention, this is 45 million activity records. At an assumed 500 bytes per record, the raw payload estimate is 22.5 GB, excluding indexes, row overhead, backups and other tables.

- Retention must be justified and configurable within legal/platform requirements.
- Aggregate older events when permitted; delete raw data on schedule.
- Precompute product relationships with background jobs.
- Cache recommendation candidates or results using tenant-scoped keys and short TTLs; invalidate when relevant inventory, rules or catalog data change.
- Monitor ingestion throughput, queue lag, recommendation latency, storage and error rates.

### 4.8 Privacy, security and compliance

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

## 5. Implementation handoff (next step, not yet designed)

The project has completed requirements planning through **Step 4** only. The next planning step is **Step 5: Customer Activity Tracking System**, including pixel installation, guest identification, consent, event payloads, ingestion endpoints, deduplication and session handling.

### Decisions still to finalize

- Exact app name, pricing tiers, hosting provider and monthly infrastructure budget.
- Shopify distribution, API version, access scopes and review requirements.
- Final Prisma schema and migrations, job queue implementation and retention policy.
- Widget attribution window, compatibility rules and recommendation scoring weights.
- Load testing targets, monitoring and operational support.

### Official references for implementation verification

- Shopify app development: https://shopify.dev/docs/apps
- GraphQL Admin API: https://shopify.dev/docs/api/admin-graphql
- Web Pixels API: https://shopify.dev/docs/api/web-pixels-api
- Theme App Extensions: https://shopify.dev/docs/apps/build/online-store/theme-app-extensions
- Webhooks: https://shopify.dev/docs/apps/build/webhooks
- Prisma documentation: https://www.prisma.io/docs
- pgvector: https://github.com/pgvector/pgvector

These references are starting points; current API capabilities and policies should be checked before coding. No implementation, live testing, Shopify approval or production deployment has been performed as part of this document.
