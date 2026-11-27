# Phase 3 — Smart Customer Segmentation & Audience Builder (P3-03)

Status: owner-approved Phase 3 scope; not implemented. Keep hidden during MVP and Phase 2. Proposed commercial allocation and thresholds require owner approval and verification. No OpenAI API required for rule-based audiences.

## 1. Purpose and boundaries

Let merchants group eligible customers or consented visitors using first-party commerce and product-interest signals, then choose relevant recommendation strategies and existing widgets/campaigns for those audiences. This is in-store recommendation personalization, not an ad network, customer data broker, email marketing system or automated differential pricing engine. No cross-shop identity, third-party data enrichment, fingerprinting, sensitive traits, inferred protected characteristics, inferred financial hardship or targeting based on vulnerabilities. No customer records sent to external AI.

Dependencies: T05–T09 verified privacy and tracking, T10 approved orders if purchase signals used, T11 recommendations, T12 widgets/admin, T13 billing and verified attribution, T14 release readiness. P2-02 required only for advanced preference signals; P2-05 for campaign integration; P2-04 for business-goal boosts. P3-03 does not require semantic models, checkout or ads. Begin with capability/privacy ADR and dev-store spike before selecting supported audience sources.

## 2. Audience library and proposed plan access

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

## 3. Merchant admin and settings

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

## 4. Data sources, identity and privacy

Use minimum necessary data from existing approved tenant catalog, verified order aggregates, and consent-aware Web Pixels. Shopify protects customer data and requires minimal approved access. Do not request read_customers or write_customers simply because audiences are planned. If later using native Shopify customer segments, run separate scope/capability spike and ADR, verify current segment APIs (including async query behavior), protected customer data approval and current Built for Shopify segment-action requirements. Prefer app-local rules first; native segment sync/action extension is optional, not required to deliver this proposal. Do not create/modify Shopify customer tags or segments without explicit authorized merchant action.

Keep visitor and customer subjects distinct. Never link anonymous visitor to a customer based solely on browser clientId, URL parameter, unverified cart property, claimed email, IP or inferred similarity. Customer-level audiences require approved order/customer data, actual authorized subject identity and verified platform-supported binding at serving time. If binding spike fails, restrict to permitted session/local contextual signals or disable customer-level targeting. No cross-device guessing. Do not classify a visitor with denied/unknown consent as new, returning or inactive. No consent/unknown => contextual result, no audience tracking or profile lookup. Verify applicable analytics/preferences/marketing purpose requirements for each actual processing use; merchant toggle cannot override shopper consent. If additional purpose required, implement proper consent gate, not reuse analytics authorization for marketing.

Use bounded windows and adequate source coverage. Unknown/missing fields remain UNKNOWN, never zero; no first-time buyer claim from truncated order history. Orders qualify only under existing T10 rules, refunds/cancellations recomputed, spend net eligible merchandise amount by currency, no tax/shipping unless explicitly defined. Interaction counts dedupe by event and session as appropriate; no raw search strings, contact info, address, demographic attributes or protected/sensitive proxies. Category interest derived only from approved product IDs/taxonomy; restrict sensitive product categories from segmentation. No data sharing to advertising platforms or other merchants. Data minimization, retention, access/redact, uninstall and deletion propagated to derived memberships and report cells as applicable. Privacy review includes purpose limitation, retention, regional obligations and incident threat model.

## 5. Rule engine and serving

Typed allowlist fields: observed_session_count, meaningful_product_view_count, category_interaction_count, approved_brand_interaction_count, eligible_order_count, net_spend_same_currency, days_since_eligible_order, discounted_order_count, last_eligible_category_interaction. Operators limited to appropriate EQ/GTE/LTE/IN and bounded time windows; no regex, arbitrary expressions, arbitrary metafield paths, negative targeting by inferred traits or free-text query execution. Validate values, referenced catalog IDs, currency and plan. Use parameterized SQL and typed AST; three-valued TRUE/FALSE/UNKNOWN logic. Unknown is not FALSE for negative conditions: AND/OR propagate uncertainty; only TRUE grants membership. Avoid NOT operator initially. Deduplicate and recompute affected memberships with bounded jobs; time expiry evaluated at request, not only background refresh. Membership is an internal data aid, not proof of live consent.

Illustrative rule: eligible_order_count >= 2 AND net_spend_USD >= 250 within 90 days; unknown history or currency coverage => unknown. These are customer commerce signals, not income/wealth claims.

Multiple memberships allowed; resolve at most one audience override per widget/context using explicit priority descending, then deterministic stable ID (or documented version tie-break). Existing hard eligibility, exclusions, compatibility, plan and consent always win. For campaign integration, existing campaign resolver chooses campaign among eligible schedule/audience matches; explicit campaign override > eligible audience strategy > current base widget strategy, with all restrictions intersected. Never stack arbitrary boosts or bypass P2-04 cap. If no eligible audience or result, use contextual baseline or honest existing empty fallback. No automatic discounts/pricing discrimination, product replacement, checkout targeting or messages.

Resolve identity and consent server-side through approved flow; no client-supplied audience ID authorizes personalization. Never disclose audience name, customer membership, spend, order counts or private reasons to storefront. Public response only existing product data/reason codes without personal labels. Personalized responses no-store and not shared cached; tenant-scoped internal generation keys and bounded TTL, invalidate on opt-out/deletion, permission, rule/plan or source changes. On failure, contextual without accessing stale sensitive profile. Add rate limits and tenant isolation tests.

## 6. Architecture and schema

Proposed app/modules/audiences/: rule.schema.ts, eligibility.server.ts, identity adapter (reuse validated tracking), evaluate.ts, membership.repository.server.ts, audience.service.server.ts, jobs and admin routes. Reuse existing customer_events/orders/visitor tables, no duplicated raw activity. Proposed tables:
- audiences (shop_id,id,name,status,current_version_id,enabled,created_at,updated_at)
- audience_versions (shop_id,audience_id,version,preset,validated_rule_json,priority,lookback,source_requirements,effective_at)
- audience_assignments (shop_id,audience_id,widget_id,optional_campaign_id,strategy_override,version)
- audience_memberships (shop_id,audience_version_id,subject_type,internal_subject_id,computed_at,expires_at,source_generation), only for verified permitted subjects; do not persist unknown; tenant composite FKs using distinct subject relations/typed constraints, no unvalidated polymorphic ID.
- audience_daily (shop_id,audience_version_id,date,widget_id,currency,aggregate_metrics,coverage,completeness).
Design actual migrations and retention with privacy review. Optional short-lived computation instead of persistent membership where feasible. Jobs idempotent, incremental dirty subject recompute and bounded nightly expiry/rebuild; deletion queues highest priority. Recompute on consent withdrawal, scope removal, order corrections, rule version, retention or uninstall. Version immutable, optimistic concurrency, atomic activation caps, stale generations not served. No global profile database across merchants.

## 7. Analytics and merchant reports

Show eligible aggregate audience size, data coverage, freshness, widget impressions/clicks, CTR, verified attributed orders/revenue and strategy fallback count when reliable, by currency. Count distinct subjects/orders appropriately; segments overlap, totals cannot be summed as distinct customers. Record selected audience config/version at eligible exposure/click only when necessary and permitted; do not retrospectively assign historic events to current membership. No raw personal records or segment export in initial release; required authorized data access and privacy requests supported all plans. Pro basic aggregate report, Pro Max advanced comparison and aggregate CSV subject to privacy suppression and retention. Suppress low-count cells and complementary totals that permit reconstruction; review filters/time ranges/differencing and repeated query protection. Do not expose individual spend or membership in merchant reports. No causal claim unless P2-03B verified controlled experiment supports it. Data unavailable distinct from zero.

## 8. Acceptance and launch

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
