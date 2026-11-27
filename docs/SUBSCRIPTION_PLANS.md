# Subscription plans — Free, Pro and Pro Max

Status: proposed commercial launch configuration and implementation specification. Owner requested three tiers. Prices, quotas, trial length and support capacity below are proposed defaults; approve before configuring paid plans or accepting merchants. This supersedes the earlier illustrative Free/Growth/Pro tiers. No billing has been activated.

## 1. Plans and pricing

| Plan key | Display name | Proposed monthly USD | Trial | Audience |
|---|---|---:|---|---|
| FREE | Free | 0.00 | None; ongoing free plan | New and small stores |
| PRO | Pro | 9.99 | Proposed 14 days | Growing stores |
| PRO_MAX | Pro Max | 29.99 | Proposed 14 days | Larger and established stores |

Monthly recurring subscription only for MVP; no yearly pricing, overage charges, usage-based billing or automatic paid upgrades. Prices are configured in Shopify, not charged by the app. Trial eligibility and effective dates come from Shopify, not a locally invented trial. Do not advertise a trial until configured and verified. Each installed store has its own subscription and entitlements. A public Shopify app plan is unrelated to the merchant's own Shopify platform plan.

Shopify App Pricing is the preferred/default billing method for new public apps where supported; configure the three public plans and trial options through the Shopify app distribution/listing pricing interface. Use Shopify-hosted plan selection and platform-managed charges. Verify exact plan handles, effective contract status, subscription lifecycle events and Partner API Active Subscription/Historical Events for the selected integration. Do not assume legacy Admin GraphQL Billing API subscriptions or APP_SUBSCRIPTIONS_UPDATE cover Shopify App Pricing. Keep test and live plan mappings separate. No card collection or external payment link.

## 2. Feature entitlement matrix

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

## 3. Included limits and quota semantics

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

## 4. Implementation architecture and logical schema (T02 foundations, T13 billing)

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

## 5. Subscription lifecycle

1. Install -> authenticate shop -> reconcile authoritative Shopify contract. If no paid contract and free use is permitted, grant FREE. If Shopify requires plan selection, direct merchant to hosted selector first. Unknown provider state must not grant paid features.
2. Merchant clicks Upgrade/Change plan -> authenticated server route provides supported Shopify-hosted plan selection link. Merchant explicitly approves; app does not create charges itself.
3. Return/welcome link -> authenticate and refetch subscription/entitlement from Shopify, never trust plan from query. Display pending if contract not yet effective. Cache verified state briefly (target <=5 min) and reconcile periodically/on supported verified lifecycle events. Clear cache immediately when verified plan change occurs.
4. Upgrade/trial -> activate only actual effective provider entitlement. Shopify determines proration/trial and pending effective times. Keep usage counters. Do not assume all upgrades immediate.
5. Downgrade -> apply only at authoritative effective time, suspend ineligible widgets/rules, preserve configs, adjust retention/quotas, warn merchant. Pending downgrade does not prematurely remove paid access.
6. Cancellation/frozen/expired/unverified -> fail closed for paid features when no current verified effective contract; safe Free fallback when permitted and installed, otherwise hide widgets. Never assume status based only on last local cache. Do not override effective contract during billing outage; report status unknown and retry boundedly.
7. Uninstall -> revoke access, disable jobs and storefront, follow platform billing lifecycle and mandatory deletion. Reinstall -> refetch provider state, do not automatically restore paid access or charge again.

Define normalized internal state FREE, ACTIVE, TRIAL (when provider confirms), PENDING, UNVERIFIED, INACTIVE, UNINSTALLED. Map provider responses explicitly; unsupported states -> UNVERIFIED. Trial and active paid entitlements identical for respective plan only while verified. Do not invent a local grace period or independent trial clock. Respect pending changes and provider-defined effective dates.

## 6. Merchant UI

Follow ADMIN_UI_AND_SETTINGS.md for four feature states, disabled premium fields, tier-specific upgrade links, dismissible optional promotions and hidden ineligible/unreleased features. AI_PROVIDER_AND_COSTS.md specifies no API key or model dependency for MVP; managed external AI is proposed for Pro Max later, merchant BYOK disabled. Required data access/privacy functions stay available all plans.

Add Plans & Billing page with three cards, price/trial from provider, feature comparison, current/effective plan, upcoming plan change, monthly usage progress and reset time, and Shopify-hosted change-plan CTA. Locked widgets/rules show why they are unavailable and a clear optional upgrade action. No dark patterns, automatic upgrades, hidden charges, misleading savings or "unlimited". Notify at usage thresholds within admin; priority support wording is provisional. Report fallback conditions distinctly (no order data, no consent, no verified attribution, not in plan, quota reached). Do not expose shopper browsing data as a billing feature.

## 7. Tasks and tests

T02: schema foundation and typed tenant/plan context; no live charges.
T05–T09: enforce consent and plan tracking allowances; development fixtures for all three plans.
T11–T12: enforce strategy, rule, widget and item limits; feature flags; server-side checks on every route. T13: configure Shopify test plans and authoritative reconciliation, usage ledgers, upgrade/downgrade lifecycle, merchant UI and tests. T14: owner approves final commercial terms and listing only after features/caps and support are verified.

Tests: table-driven all plan/feature combinations; unsupported provider status, incorrect plan handle, forged callback/query, cross-tenant request, trial/cancel/pending downgrade, upgrade without quota reset, exact UTC reset, concurrent quota reservation, dedupe and expiry, failed/empty requests, cache hits, cap UI and graceful storefront fallback, disabled tracking/consent, plan change while job running, analytics window bounds, export lock, downgrade config preservation, retention deletion, reinstall/mandatory redaction, test billing with $0 effective charges in eligible development stores. No production billing tests or charges without owner approval.

## 8. Launch decisions

Owner must approve final $9.99/$29.99 pricing, 14-day trial, included caps, retention and support SLA after load/cost testing; assess hosting, database/event storage, sync and support cost per plan. Pro Max Phase 2 capabilities are not launch commitments. Validate paid plan feature parity and current Shopify plan configuration before listing. No app implementation, merchant billing or plan creation has been performed by this document.

Official references (checked 2026-11-27):
- https://shopify.dev/docs/apps/launch/billing
- https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing
- https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing/plans
- https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing/subscription-billing/setup-subscription-charges
