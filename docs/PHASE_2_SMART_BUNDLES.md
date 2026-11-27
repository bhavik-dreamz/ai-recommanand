# Phase 2 — Smart Product Bundles & Mix-and-Match Builder (P2-03A)

Status: owner-approved Phase 2 scope, implementation pending. This expands P2-03 without duplicating MVP FBT. P2-03B retains A/B testing and attribution improvement work; it requires a separate design. Do not implement advanced bundles during MVP. All commercial limits below proposed, subject to validation and approval. No OpenAI API required.

## 1. Scope and integration strategy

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

## 2. Subscription entitlements

Free: no advanced bundle configurations; existing Free recommendations unaffected. Pro: up to 10 enabled/published or scheduled bundle configurations; fixed bundles, eligible smart suggestions, supported bundle discounts, basic analytics. Pro Max: up to 50, plus customized mix-and-match, advanced compatibility, profit optimization when P2-04 ready and advanced reports. MVP FBT remains Pro+. Draft/archived/paused not counted as enabled slots, but bound total stored records for abuse prevention. Enforce transactional activation/resume caps and plan checks on admin, storefront, background jobs and Shopify-side publication/config lifecycle. Existing widget, rule and request/event quotas continue, without automatically charging overages. On downgrade preserve config, stop premium publication/serving safely using supported platform mechanisms; warn if existing Shopify bundle products/discounts remain available while reconciliation pending. Do not promise immediate Function shutdown from an app DB flag. Reconcile effective state and define safe existing-cart/checkout behavior in ADR before launch. Never silently delete purchased products/orders.

## 3. Merchant dashboard and wizard

Path Recommendations > Smart Bundles; hide until released. List type, name, status, product/component count, current Shopify publication/discount state, inventory readiness, eligible plan, campaign schedule and actual performance. Filter/search, create, duplicate to draft, preview, activate, pause, archive. Clear difference between app suggestion group and actual Shopify bundle product.

Wizard:
1. Basics: name, type, purpose, eligible placement, existing widget or native bundle product context.
2. Products: manual selection or local smart suggestions, required products, optional groups, allowed collections/categories, actual variant IDs; merchant confirms proposed combination.
3. Selection rules: per-group and total min/max quantities, distinct-item vs unit count explicitly separate, mandatory/optional groups, compatibility matrix, duplicate variant rules, stock policy.
4. Pricing: no discount default; eligible percentage/fixed amount/fixed bundle price as supported. Currency, qualifying quantity/minimum spend, combinability, schedule, maximum discount, preview actual conditions and authoritative Shopify discount status. No free-form pricing scripts. Explicit merchant approval of catalog and discount mutations.
5. Design: existing structured widget builder, allowed elements, bundle title, selection progress, total/estimated savings, variant choices, accessible controls, responsive preview. No raw HTML/CSS/JS/Liquid. No real cart or telemetry in admin preview.
6. Review & publish: eligibility/scopes/conflict check, actual Shopify resource IDs, test order and cart preview instructions; confirm publish. Async operations show pending, not falsely active. Add app block through supported theme editor where necessary; publishing a configuration does not install placement.

Proposed defaults: draft, manual selection or reviewed suggestion, no discount, 2–4 products, max 10 distinct components as app safety default (stricter Shopify limits win), no preselected optional paid additions, all customers, no schedule unless configured, inherit widget design. Validate group ranges, required counts, mutually incompatible variants and configuration size. Actual API limits validated during spike. Reuse P2-05 schedule eligibility for campaign-driven suggestions, but native Shopify product/discount availability is separately reconciled; never claim a campaign disables a live bundle automatically.

## 4. Recommendation and compatibility logic

Generate bounded candidate sets using distinct eligible order co-occurrence, related category/attribute rules, merchant-approved compatible pairs, available variants and optional consented behaviour signals. Use P2-04 capped business boost only if enabled and authorized. No raw customer profile or costs sent to external AI. Hard filter publication, market, purchasability, exclusions, compatibility, plan and quantity. Require positive evidence for model/fit/voltage/size-sensitive pairings; unknown incompatible evidence suppresses candidate. Prevent repeated identical component unless quantity explicitly allowed; no suggestion of unavailable mandatory components. Rank by normalized existing relevance and pair evidence, add diversity; deterministic stable tie-break. Bound candidate search (e.g. top 20 candidates per group, beam width 20, max 10 components; benchmark before release), avoid exponential enumeration. Merchant approves bundle publication; suggestions never automatically create products/discounts. Reason codes distinguish historical FBT, manual match and catalog compatibility. No claim of guaranteed sales improvement.

## 5. Shopper selection and price integrity

Storefront app-owned components render validated group choices, actual presentment currency, current variant availability, quantity, estimated subtotal and selection progress. Shopper chooses every paid optional component. Required components disclosed before add; no hidden extras. Validate min/max and compatibility on selection and at authoritative Shopify cart/Function evaluation. Prevent duplicate clicks; explicit add action only. For recommendation group, use supported Ajax Cart API with validated variants/quantities and report actual partial/failure outcome; do not claim group discount without supported Shopify discount. For genuine bundle use native parent/components and platform processing appropriate to fixed or customized model. Cart line properties/attributes are untrusted buyer input: Functions must validate actual variant IDs, quantities, group composition and eligibility against app-controlled configuration. Never authorize price solely from client bundle ID, claimed discount, signed recommendation item or UI total.

Money Decimal or integer minor-unit arithmetic as appropriate, currency-aware rounding; fixed discounts compare in supported currency, percentage bounded 0–100 with merchant-approved limits, no negative price. Only display savings if supported actual configured offer and qualifying selection; label estimates until Shopify confirms, refresh actual cart result and clearly explain discount not applied or conflicts. Do not promise final tax/shipping totals. Shopify checkout authoritative. Test discount combination, component quantity/stock, currency, refund, cancellation and actual order representation. No automatic paid additions or checkout manipulation.

## 6. Native Shopify resources and lifecycle

Use minimal verified scopes for bundle products, inventory and discounts as needed; do not request them during MVP solely for future functionality. Fixed bundle creation through current supported native mutation; handle async operation, userErrors and publication. Customized cart transform uses versioned app-owned Function extension and app-controlled config (supported metafields or other approved mechanism). Require parent variant requiresComponents where parent cannot sell alone, per platform docs. Do not rely on live network calls from Functions; use supported deterministic input configuration, validate size and execution limits. Discount Function/native discount lifecycle uses actual provider resource state and combination rules; no independent charge or unapproved modification of merchant discounts. Explicit consent for create/update/publish/delete of app-owned resources.

Track app-owned external resource IDs and ownership; idempotent jobs reconcile after timeout, partial failure, plan change, pause, schedule expiry and uninstall where permitted. No destructive cleanup of merchant-owned items, existing orders or other apps. If platform state uncertain, mark reconciliation needed, disable new UI offer and provide merchant action/support; do not show false paused/discount guarantee. Release requires tested safe Function configuration and entitlement deactivation strategy, including inability to call backend at checkout and uninstall platform cleanup. Existing purchased bundles and fulfillment remain valid. Use verified scopes and actual API versions, not assumed names.

## 7. Architecture and schema

Proposed app/modules/bundles/ with schema, eligibility, compatibility, suggestions, pricing-preview, publication service, Shopify adapter, reconciliation jobs and repository. Extensions/bundle-cart-transform and discount-function only when spike supports them. Tables:
- bundles (shop_id,id,name,type,status,current_version_id,enabled,created_at,updated_at)
- bundle_versions (shop_id,bundle_id,version,configuration JSONB,template_ref,pricing_policy,created_by permitted admin identity, effective_at)
- bundle_groups (shop_id,bundle_version_id,group_id,min_units,max_units,min_distinct,max_distinct,required)
- bundle_group_variants (shop_id,group_id,variant_id,allowed_quantity)
- bundle_shopify_resources (shop_id,bundle_id,resource_type,external_gid,ownership,observed_state,last_verified_at,operation_id)
- bundle_daily (shop_id,bundle_id,version_id,date,currency,aggregate_metrics,completeness)
All composite tenant keys/FKs, unique version/external resource relationships and idempotent job keys, bounded config, optimistic concurrency. Use existing catalog, rules, widget, campaign, event and order tables; avoid duplication. Do not store actual shopper selections unless consent/necessary measurement permits. Version/cache invalidation on catalog, inventory, price, plan, rules, publication and schedule changes. No shared personalized caching. Reconcile resource state independently of internal status.

## 8. Analytics

Report distinct eligible impressions, selection interactions, explicit cart-add attempts/successes where verified, conversion cohort, actual attributed purchases, net line revenue, units, actual discount allocation and popular combinations. Separate actual native parent bundle purchase from ordinary multi-product recommendation group. Reconcile parent/component representation without double counting revenue or quantities; use authoritative Shopify order/refund data and documented allocation. Campaign/bundle IDs and immutable versions recorded at eligible exposure/click, not inferred from order time. No attribution without verified linkage; report unavailable. Estimated gross margin only if P2-04 valid historical cost snapshot and authorized staff permission. Do not subtract discount twice or imply net profit. Pro basic metrics; Pro Max combination report, advanced breakdown/comparison. Required data access/privacy free. P2-03B A/B design remains separate; no causal claims from observational performance.

## 9. Testing and merchant help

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
