# Phase 2 — Smart Merchandising & Profit Optimization (P2-04)

Status: approved by project owner for Phase 2 scope; implementation pending. Do not implement or advertise in MVP. Plan allocation and thresholds below are proposed, subject to final commercial approval and testing. No OpenAI API required. Depends on T04 catalog, T10 verified orders, T11 ranking, T12 widget/settings UX, T13 analytics and billing, T14 MVP release readiness. Does not require P2-01 external embeddings or P2-02 collaborative filtering.

## 1. Business goals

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

## 2. Merchant UI and settings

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

## 3. Data and permissions

Use official Shopify GraphQL Admin API InventoryItem, InventoryLevel and available quantity fields; verify exact selected version and scope requirements (inventory levels require read_inventory; unitCost may require granular View product costs permission). Request incremental scopes only as needed and with merchant approval; do not silently expand MVP scopes. Sync inventory by variant/location, dedupe events, reconcile periodically, track freshness and location/market eligibility. Do not assume summed physical stock is fulfillable in a particular market. Untracked, incoming, committed, stale, missing or unknown stock must not be treated as available units. Respect continue-selling and live storefront eligibility.

Cost is confidential, variant-specific MoneyV2. Only use validated matching-currency price/cost; zero cost requires explicit valid source, null cost means unknown, not zero. Estimated unit gross margin = net comparable unit merchandise price minus unit cost; percent = margin / price when price > 0. Estimated margin excludes payment fees, shipping, overhead, tax and other costs; not net profit. For ranking use comparable verified price (or appropriate shop-currency catalog price only for matching context); missing currency or variant -> omit margin signal. Historical reports use verified net line revenue and cost snapshot at sale if reliably available; do not substitute current cost silently. Refund/cancel reconcile. Show unknown coverage.

Do not expose unit costs, margin, confidential business weights or optimization reason internals to shoppers, public proxies, theme config or external AI. Restrict merchant views by authenticated shop and authorized staff capability; if permission cannot be verified, do not expose cost-sensitive data. Encrypt as appropriate, sanitize logs, restrict operator access, apply deletion/uninstall policy. Never send costs to OpenAI. No additional shopper data required.

## 4. Ranking implementation

Compute business signal only after candidate eligibility and relevance floor. Let r be existing normalized relevance score; b be normalized eligible business signal [0,1]. Proposed rank = min(1, r + maxBoost * b); maxBoost <=0.15. Do not allow business score to promote below-floor items; preserve mandatory exclusion and pin rules. For custom weights, compute weighted mean of available business signals, normalize missing weights; keep relevance floor and hard boost cap independent of selected weights (relevance slider controls relative importance within allowed goal policy, not eligibility). Define exact mapping in ADR and unit fixtures before implementation. All-zero weights rejected. Missing data or insufficient evidence -> no boost; if goal unavailable, use balanced and show reason to merchant. Never impute zero margin/stock/conversion from missing values.

Signals: conversion proxy uses matured linked click cohorts, minimum sample and smoothing (e.g. >=30 eligible clicks, (conversions+1)/(clicks+2), tune); AOV uses relevant complementary candidate/price context and bounded uplift proxy, not predicted order value; excess stock = clamp((available-threshold)/max(threshold,1),0,1); new arrival = clamp(1-ageDays/window,0,1); slow seller requires complete observation coverage and eligible stock, bounded inverse velocity; margin normalize within fixed approved comparable bounds, not arbitrary per-request maxima. Negative margin receives no positive margin boost; min-margin filter optional, fail closed for unknown if merchant explicitly enables filter, show impact. Stable deterministic ties; no auto model/API calls.

Illustrative: relevance 0.72 + 0.15 * 0.8 = 0.84. Ineligible product remains excluded even with high margin. Example values only.

## 5. Architecture and reporting

Add app/modules/recommendations/merchandising/ with pure signals, eligibility policy, server service, settings and jobs; use existing ranking boundary. Proposed tables or typed extensions: merchandising_settings (shop_id, config_version, goal, thresholds, weights, enabled), widget_goal_overrides (shop_id,widget_id,config_version), variant_inventory_snapshots (shop_id, variant_id, location_id, available, observed_at, source), restricted variant_cost_snapshots (shop_id, variant_id, amount Decimal, currency, effective_at, observed_at), merchandising_daily aggregate with goal/version, eligible exposure/clicks, linked order units/revenue and estimated gross margin only where valid. Tenant composite FKs, idempotent sync, retention, no raw customer profile duplication. Cache keys include goal/config and data generation; invalidate on price, cost, inventory, rule, plan changes. Review cost storage minimization and actual schema before migration.

Report goal adoption, coverage, recommendation exposure/clicks, verified revenue, estimated gross margin and inventory sell-through context where available. Currency separation, sample counts, freshness, missing cost coverage. Compare comparable periods; do not imply causal improvement. Pro Max profitability reports only with authorized cost access; basic required data access remains all plans. Experiments require separate approved P2-03 design.

## 6. Acceptance

- Goal off/unsupported/plan downgrade -> balanced, config preserved; no hidden premium execution.
- Tenant isolation, missing scope, staff permission revoked, cost confidential in API/log/cache/preview and no external provider.
- Multi-location inventory, untracked/negative/stale stock, market availability, currency mismatch, missing/zero/negative cost, refund/cancel, incomplete order history, low sample conversion, age/time boundaries.
- Relevance floor and boost cap cannot be bypassed; deterministic results, exclusions, no irrelevant overstock promotion, no price/cart mutation.
- Admin before/after preview, per-widget inheritance, search direct links, disable/reset, accessibility and tests on dev stores; reports label estimates and unavailable values.
- Merchant guide updated against actual settings; release only after verification, approvals and pricing confirmation. P2-04 stays unchecked until complete.

References verified 2026-11-27: https://shopify.dev/docs/api/admin-graphql/latest/objects/InventoryItem ; https://shopify.dev/docs/api/admin-graphql/latest/objects/InventoryLevel . Recheck selected API version and permissions at implementation.
