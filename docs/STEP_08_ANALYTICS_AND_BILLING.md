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

Use analytics_daily as materialized aggregate, not financial authority. Worker recomputes affected shop/time bucket from deduped events and attribution rows; transactionally upsert unique shop/widget/date/currency. Rebuild after corrections, timezone changes or deletion. Use distinct order counts across widgets at total level (not summing widget orders). Store strategy/version as dimension where needed. All chart filters tenant-scoped and bounded. Show sync freshness, attribution window, missing consent/permissions, sample counts, no-data and incomplete-period states. CSV export optional, aggregate only, authenticated, safe spreadsheet escaping. No customer-level exports MVP.

A/B testing Phase 2: stable consented randomized assignments, eligible population, control and variant, exposure logging, predeclared outcome, sample-size/stopping plan, confidence intervals, guardrails, no cross-store pooling. Observational metrics not equivalent to causal uplift.

## 8.4 Billing and entitlement design

Use Shopify-provided billing. Current Shopify guidance makes Shopify App Pricing (formerly Managed Pricing) default for new public apps when supported. Configure pricing in Shopify's dashboard, not local payment forms. Verify current plan selection, active subscription and lifecycle event APIs (including Partner API if applicable) before coding; do not assume older Billing API webhooks apply to managed pricing. Manual Billing API only if supported exception and documented decision. No off-platform card collection.

Commercial prices not approved. Proposed feature tiers for development fixtures only:
- Free: limited active widgets, catalog-related/recently-viewed where permitted, basic metrics.
- Growth: FBT, personalization, rules, more widgets, reports.
- Pro: advanced AI/experiments later, higher capacity.
No actual monthly price/trial/usage quota is set; owner must approve before configuring live plans. Use fictional plan handles until verified. Do not charge or create production subscriptions during development.

Entitlement service: resolve tenant, authoritative Shopify subscription state and mapped plan handle; cache briefly (proposed <=5 minutes) and reconcile on supported lifecycle events + periodic check. Store subscriptions table with provider, external ID, plan key, status, verified_at, period end nullable, currency/amount where available. Treat client plan and URL redirect parameters as untrusted. Fail closed for paid features when status unverified, preserve merchant configs and allowed free features; no surprise charge, no deletion on downgrade. Grace policy explicit and approved; trial transitions managed by Shopify. Rate-limit plan changes, no duplicate subscription actions, link to Shopify-hosted plan selection. On uninstall deactivate access and jobs; Shopify billing lifecycle handled through supported platform flow, verify status on reinstall. Do not silently reactivate expired premium widgets.

Enforce feature flags server-side in widget serving, admin actions, job scheduling and limits; UI hides/marks unavailable but not sole enforcement. Define exact caps after pricing decision. Use internal usage counters with atomic increments; cap ingestion independently for security. If usage billing is later adopted, use supported Shopify app pricing events with idempotency and clear merchant disclosure; no guessed charges.

## 8.5 Tests and acceptance

Duplicate exposure/click/order, invalid references, expired window, multiple widgets, multiple currencies, refund/cancel/partial refund, order without pixel, consent withdrawal/deletion, no linkage, timezone boundary, DST, zero denominator, replayed aggregates, two-shop access, billing sandbox/free/upgrade/downgrade/cancel/frozen/unverified, direct endpoint entitlement bypass, reinstall. Verify merchant plan flow in dev store with supported test methods; no actual charges. Document financial metric definitions in UI and README.

References: https://shopify.dev/docs/apps/launch/billing ; https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing ; https://shopify.dev/docs/apps/launch/protected-customer-data ; https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements .
