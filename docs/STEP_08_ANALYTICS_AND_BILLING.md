# Step 8 — Analytics, attribution, subscriptions and merchant controls

Status: design, not implemented. Depends on working widgets and verified orders.

## 8.1 Metrics definitions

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

## 8.2 Attribution design and limitations

Proposed MVP: last eligible recommendation click for the same product/variant and same consented visitor or securely correlated cart/order context within 7 days; count a line once across all widgets. A view alone does not earn revenue attribution. No cross-device guessing. Use Shopify-supported cart/order correlation only after dev-store spike and privacy review. A signed itemRef proves issued candidate metadata, not purchase or genuine click.

Candidate linkage options (verify actual surface support): explicit opaque attribution marker scoped to tenant/widget/product on customer-initiated cart action, maintained using permitted platform metadata; reconcile against authoritative order lines and signature, do not overwrite merchant properties or leak private IDs into storefront/customer-facing metadata. Alternatively consented first-party visitor correlation only if verifiably bound. Never rely on untrusted checkout_completed alone, undocumented checkout identifiers, or arbitrary customer ID. If reliable linkage is unavailable, show impressions/clicks/cart signals and "revenue attribution unavailable"; do not fabricate revenue or correlate by IP.

Store recommendation request/item/event refs with bounded retention and version. Proposed attribution table: order_line_attributions (shop_id, order_item_id unique per tenant, recommendation_item_id, click_event_id, rule_version, attributed_quantity, net_revenue Decimal, currency, attributed_at, status). Add migrations and tenant FKs. Choose immutable winning click from eligible evidence using time then stable ID tie break, update financial values as order evolves, reverse cancellations and refunds. Reconciliation job processes order changes idempotently. Do not attribute whole order total to one recommended item. Partial refund allocation must use Shopify line-level data when available; if only total known, mark unknown rather than invent allocation. Retain audit provenance per policy; redaction removes or irreversibly aggregates eligible derivatives.

## 8.3 Aggregation and dashboard

See [ADMIN_UI_AND_SETTINGS.md](ADMIN_UI_AND_SETTINGS.md) section 7 for full report inventory, filters, access and presentation. Required merchant access to collected data and privacy requests must not be gated by premium convenience CSV exports.

Use analytics_daily as materialized aggregate, not financial authority. Worker recomputes affected shop/time bucket from deduped events and attribution rows; transactionally upsert unique shop/widget/date/currency. Rebuild after corrections, timezone changes or deletion. Use distinct order counts across widgets at total level (not summing widget orders). Store strategy/version as dimension where needed. All chart filters tenant-scoped and bounded. Show sync freshness, attribution window, missing consent/permissions, sample counts, no-data and incomplete-period states. CSV export optional, aggregate only, authenticated, safe spreadsheet escaping. No customer-level exports MVP.

A/B testing Phase 2: stable consented randomized assignments, eligible population, control and variant, exposure logging, predeclared outcome, sample-size/stopping plan, confidence intervals, guardrails, no cross-store pooling. Observational metrics not equivalent to causal uplift.

## 8.4 Billing and entitlement design

The canonical commercial and technical plan specification is [SUBSCRIPTION_PLANS.md](SUBSCRIPTION_PLANS.md). Owner requested Free, Pro and Pro Max. Proposed prices are FREE $0, PRO $9.99/month, PRO_MAX $29.99/month, with proposed 14-day paid trial. Included widgets 2/10/30, monthly recommendation requests 2,000/50,000/250,000, monthly accepted tracking events 10,000/250,000/1,250,000. Pro unlocks hybrid, FBT, personalization, cart and rules; Pro Max adds custom weights, advanced compatibility rules, analytics/export, priority jobs and higher limits. Advanced external AI and checkout are deferred. Privacy/security controls apply to all.

Use Shopify App Pricing when supported, authoritative provider reconciliation, typed server-side entitlements, atomic tenant-scoped quotas, and safe fallback on downgrade, quota or unverified status. No usage charges, automatic upgrades or live billing configuration. Exact feature matrix, schema additions, UTC quota semantics and lifecycle are in the canonical plan document. Proposed commercial terms require owner approval before listing.

Phase 2 P2-05: add campaign/version dimensions to existing deduplicated attribution and reports; record actual exposure context, not order-time inference; handle post-expiry conversions, refunds and fallback separately. No double-counting or causal uplift claims. See PHASE_2_CAMPAIGN_MANAGER.md.

Phase 2 P2-03A: bundle/version dimensions and authoritative order parent/component reconciliation, actual discount allocation, no double counting, verified attribution or unavailable, estimated gross margin only with authorized valid data. See PHASE_2_SMART_BUNDLES.md. P2-03B separate experiment design.

Phase 3 P3-03: aggregate audience/version reports with coverage, overlap and small-cell/differencing protection; verified attribution or unavailable, no individual profiles or raw member exports. See PHASE_3_CUSTOMER_SEGMENTATION.md. Required authorized data access/privacy remain all plans.

## 8.5 Tests and acceptance

Duplicate exposure/click/order, invalid references, expired window, multiple widgets, multiple currencies, refund/cancel/partial refund, order without pixel, consent withdrawal/deletion, no linkage, timezone boundary, DST, zero denominator, replayed aggregates, two-shop access, billing sandbox/free/upgrade/downgrade/cancel/frozen/unverified, direct endpoint entitlement bypass, reinstall. Verify merchant plan flow in dev store with supported test methods; no actual charges. Document financial metric definitions in UI and README.

References: https://shopify.dev/docs/apps/launch/billing ; https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing ; https://shopify.dev/docs/apps/launch/protected-customer-data ; https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements .
