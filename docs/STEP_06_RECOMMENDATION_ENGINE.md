# Step 6 — Product intelligence and hybrid recommendation engine

Status: implementation specification; all algorithms and thresholds are proposed and require testing. Prerequisites: T04 catalog, T09 tracking acceptance, T10 orders for co-purchase. Implement catalog-only fallback even if customer/order permissions are unavailable.

## 6.1 Product requirements and release scope

MVP must support contextual related/similar products, frequently bought together (FBT), complementary/manual matching, recent views (with consent), trending/best sellers, cart cross-sell, and behaviour-based personalization. Implement deterministic scoring, explicit reason codes, merchant rules and fallbacks. Phase 2 adds semantic embeddings, collaborative filtering, richer bundles and experiments; Phase 3 may include visual matching, natural-language discovery, predictive models, personalized discounts and eligible checkout extensions. No paid model API is necessary for MVP. Do not represent rule-based scoring as a trained model.

## 6.2 Catalog and order prerequisites (T04, T10)

- Import products, variants, taxonomy category, tags, vendor, descriptions (sanitize HTML), options, collections and explicitly configured product metafields using GraphQL Admin API. Use cursor pagination or supported bulk operations for larger catalogs. Stream bulk JSONL; validate completion and counts before applying deletion reconciliation. Track sync generation, source updatedAt, checkpoints and errors. Retry throttling with jitter; use actual GraphQL cost/throttle status; inspect GraphQL errors/userErrors even on HTTP 200.
- Import publication and availability information where allowed; Admin ACTIVE does not imply storefront visibility. Inventory quantity alone is not purchasable status. Resolve current Online Store and market context using supported storefront APIs/Liquid; never display an unlisted or unavailable product as an eligible item. Prefer live storefront presentation for price, currency and selected variant. Avoid assuming single-currency values apply in all markets.
- Request read_products and only additional scopes required by chosen inventory/publication fields. Use official template session adapter and offline authorized access for background tasks. Initial full import plus idempotent product/collection/inventory webhook handling (verify exact topics/scopes); reconcile periodically and invalidate changed candidate caches. Do not delete catalog based on a failed partial sync.
- Orders: read_orders with required protected customer data approval; default historical access is limited, request read_all_orders only if necessary and approved. Import minimal order GID, processed/updated timestamps, eligibility status, currency and line items with product/variant GIDs, quantities, discounted amounts and refunds. Avoid contacts, addresses and payment details. Use authenticated create/update/cancel/refund notifications and refetch authoritative current order where appropriate. Normalize paid/partially refunded eligibility; exclude test, cancelled, fully refunded and non-qualifying orders. Define treatment of partially paid orders (MVP exclude until paid), gift cards and product deletions. Recalculate affected pair contributions on change, never increment blindly on webhook retries.
- Order data unavailable -> disable FBT evidence from orders, use explicitly labeled catalog/co-view suggestions; no invented purchase counts. Use aggregate orders without customer-level linking unless separately reviewed and approved. Catalog-only mode is supported.

## 6.3 Data and jobs

Use Step 4 tables products, product_variants, collections, product_collections, orders, order_items, product_relationships. Add explicit source_updated_at, catalog_sync_generation and order item net quantity/revenue fields as needed. Add migrations for product_daily_stats (shop_id, product_id, date, distinct_view_sessions, eligible_orders, net_units), product_pair_daily (shop_id, source, target, date, pair_order_count, co_view_sessions), job_runs and/or contribution ledger if needed for replay-safe incrementality. Every table has tenant-scoped unique keys and composite FKs; never introduce a global product lookup by naked Shopify GID.

Keep relationship rows directional, unique (shop_id, source_product_id, target_product_id, relationship_type). Fields: similarity_score [0,1], evidence_count, confidence_score [0,1], evidence_metadata JSONB (aggregate only), algorithm_version, computed_at, valid_until. Add indexes for tenant + source + type + score; enforce source != target. Persist only top K (proposed 50 per source/type), use streaming/chunked computation. For order pairs deduplicate distinct product IDs per order, cap abnormal orders (proposed 50 unique products; skip or review oversized orders rather than arbitrarily bias counts). For co-views use distinct sessions, bounded session windows and distinct product IDs; do not treat repeat refresh as multiple independent votes.

Jobs (proposed cadence, configurable with cost controls):
- catalog delta: events + periodic reconciliation daily;
- pair/popularity aggregates: hourly on dirty shops; rebuild eligible rolling window nightly;
- catalog similarities: on changed products, batched nightly reconciliation;
- retention: daily; invalidate affected derivatives;
- full recompute: merchant-triggered with rate limit; queue job, not HTTP blocking.
Use tenant + job type + window/version idempotency keys, leases, retries, dead-letter, cancellation on uninstall and transactional generation swap. Serve last valid generation during recalculation; never publish partial mixed generations. No scheduled work is running yet.

## 6.4 Candidate generation algorithms

All candidate queries must filter tenant and use bounded results. Generate independent lists, normalize scores within defined formulas (not relative min-max per tiny candidate set), then deduplicate by product.

A. Similar products (substitutes): category match (0.35), weighted tag Jaccard (0.25), normalized attribute overlap (0.20), title token Jaccard (0.10), price proximity (0.10). Jaccard = size(intersection)/size(union), empty union -> missing signal. Price proximity = exp(-abs(ln(candidatePrice/sourcePrice))) for positive same-currency prices. Missing features are omitted and remaining weights renormalized; require at least category or meaningful attributes and minimum two usable signals, else no similarity score. Use category/collection/tag index to retrieve candidates before calculating. Exclude source itself. Brand is optional signal, not hard match. A score is relevance, not purchase probability.

B. Related products: shared collection/category + tag match, merchant-defined relationships, optional co-view evidence. Shared generic collections ("All", "Sale") are weak and configurable. Do not confuse similarity with compatibility.

C. FBT: N = eligible distinct orders in window; nA, nB = orders containing A or B; nAB = distinct orders containing both. Support = nAB/N, directional confidence = nAB/nA, lift = nAB*N/(nA*nB). If any denominator zero, no score. Proposed minimum nAB >= 3, nA >= 5; smooth confidence = (nAB+1)/(nA+2). FBT score = clamp(0.55*smoothedConfidence + 0.25*clamp(log2(max(lift,1))/3,0,1) + 0.20*min(nAB/20,1),0,1). Prefer lift > 1 for positive association, allow merchant confirmed exceptions. Example N=1000,nA=100,nB=200,nAB=40 -> support .04, confidence .40, lift 2, score ~.50. A->B and B->A differ. Do not infer causation or compatibility. If no eligible pair, fallback must have a different heading/reason; do not claim "frequently bought together" without evidence.

D. Complementary matching: structured merchant/category compatibility rules (e.g. phone model and case model exact match), explicit approved product pairs, co-purchases as candidate evidence only. Require positive compatibility for categories where physical fit/voltage/model/size matters; unknown compatibility suppresses specific compatibility claims. No speculative bundle discounts or automatic cart additions. For apparel "complete the look", use complementary categories, color/style attributes and merchant rules.

E. Popularity: count distinct eligible orders or distinct permitted view sessions per rolling 7/30 days, not raw clicks. Proposed normalized popularity = min(log1p(count)/log1p(referenceCount),1), referenceCount = max(1, shop's eligible product 95th percentile count); store signal provenance. Trending compares recent 7-day daily rate vs prior 23-day rate with smoothing and minimum recent volume. Best sellers use eligible sales, not views; if no orders, label popular products rather than best sellers. Avoid stale/unavailable products.

F. Recently viewed: latest eligible distinct product views for visitor, exclude current product, expire according to retention and active consent; order by latest view; no need for ML. Never expose another visitor's history.

G. Behaviour profile: take at most recent 100 eligible events from last 30 days; time decay exp(-ln(2)*ageDays/7). Proposed weights: view 1 (max 3/product/day), collection view .5, safe search match 2, add cart 4, remove cart -2 (cart affinity only), verified purchase 5 (category affinity; suppress immediate identical recommendation except replenishable products). Aggregate category/tag/attribute preferences with caps and nonnegative normalization. Use at least two distinct meaningful signals before labeling personalized; otherwise contextual fallback. Search matches catalog via safe tokens, never export raw search text. No customer-profile embeddings in MVP.

H. Cart recommendation: for each current cart product retrieve complementary/FBT candidates, exclude products already in cart, require compatibility where relevant. Combine max pair score with mean coverage across cart items, prioritize useful extras, cap duplicate categories. Upsell alternatives apply on product page; do not replace cart item automatically. Customer chooses.

## 6.5 Hybrid ranker and constraints

Input: authenticated tenant context, widget configuration/version, placement, current product/cart (bounded), market/locale/currency and optional current consent-bound visitor context. Candidate sources: similar, FBT, complementary, popularity, behaviour, manual.

1. Generate per-source candidates (max 50 each; total bounded 200 proposed).
2. Apply hard filters: active, published, purchasable in context, merchant excludes, no duplicate/current product, cart exclusions, compatible where needed, price/category constraints, eligible widget/plan. Unknown live market availability -> fail closed or omit pending storefront validation. Exclusion wins over pin/boost. Manual pin never bypasses hard constraints.
3. Calculate hybrid relevance from scores in [0,1]. Example default product-page automatic widget weights: semantic/catalog similarity .30, complement .20, co-purchase .20, behaviour .20, popularity .10. Redistribute unavailable source weights only across present evidence; missing signal != zero observed relevance. Require a meaningful contextual or behaviour signal to call a result personalized. For FBT-only/similar-only/recently-viewed widgets use their dedicated ranking. Merchant configurable weights bounded and normalized; reject all-zero.
4. Apply bounded manual boost (0 to .15); clamp to [0,1], sort by score descending then stable product GID ascending. Pins occupy configured eligible slots; no duplicate pins. Apply simple diversity cap (max 2 per non-source category where meaningful; relax only for eligible similar-only widget, configurable).
5. Return top N (default 4, max 12). If insufficient, use allowed fallback sequence contextual related -> eligible popularity -> empty. Never add irrelevant products solely to fill count. Include fallback type and honest heading.
6. Generate signed opaque recommendation item reference only for permitted measurement, with tenant/widget/product/generation/expiry and no raw customer identifiers; persist request/items only as justified and consented. Use reason codes, not LLM explanations.

Illustrative example: eligible product with similarity .8, complementary .6, FBT .5, behaviour .7, popularity .4 -> .64 before boost. If behaviour unavailable, weighted remaining sum .50 / .80 = .625. Scores are relative ranking heuristics. Unit tests must verify exact arithmetic; avoid comparing across algorithms as probabilities.

## 6.6 Serving contract and cache

Internal function recommend(context, widget): returns {requestId?, strategy, algorithmVersion, items:[{productGid, handle, variantGid?, reasonCode, rank, score?, itemRef?}]}. Score is internal/admin diagnostic; not needed on storefront. External API contract is Step 7. No access token, visitor key or private customer data returned. Product rendering uses fresh contextual storefront data; never treat stale DB price as binding.

Cache only contextual candidates initially with key shopId + widgetVersion + algorithmVersion + source/cart digest + market + catalog/rules generation. Proposed TTL 5 minutes; invalidate on catalog, rule, publication, availability and billing changes; recheck eligibility at read. Use in-process cache only for local dev; PostgreSQL precomputed relationships in production; add Redis after measured need. Personalized responses no-store; do not cache by product alone. On timeout, return safe contextual fallback or empty. Use bounded query timeouts; avoid N+1. Use explain analyze and load test before scaling.

## 6.7 Phase 2/3 optional intelligence

- Product embeddings: build canonical text from title, taxonomy, sanitized description, explicit attributes; never send customer activity or PII. Select embedding provider/model/dimension, cost and data terms via ADR. Use content hash, model version, vector dimension, tenant filter, pgvector cosine similarity, explicit score calibration and re-embedding on changes. Keep current model until backfill validated. Evaluate approximate nearest neighbor recall vs exact scoped search; prevent cross-tenant leakage. No external provider required in MVP.
- Collaborative filtering: per-shop implicit interaction matrix with consented events, eligible order aggregates, time decay; only if sufficient density. Start item-item co-occurrence, later matrix factorization; no pooling merchant/customer data. Evaluate offline time split and cold-start; handle deletion/retraining. No fabricated predictions.
- Bundles: first recommend valid sets of 2–4 complementary items; true bundle SKU/discount creation is distinct, requires Shopify-supported mechanisms and explicit merchant/customer action. No automatic optional charges.
- Visual matching/NL search: separate approved design with image rights, product grounding, output schema, prompt-injection defense and provider privacy. Do not expose customer events to an LLM. Personalized discounts, buy-again, checkout and predictive purchase scoring require separate validation and product approval.
- Experiments: consent-eligible stable assignment, tenant-specific deterministic hash, explicit control, exposure event, predeclared primary metric and stopping rule; avoid misleading uplift from observational data.

- Phase 2 P2-04 Smart Merchandising & Profit Optimization: apply bounded business-goal boost after mandatory relevance and eligibility; inventory, newness, sales velocity, conversion and confidential margin signals. See PHASE_2_SMART_MERCHANDISING.md. No MVP changes or external API dependency.

- P2-05 Campaign Manager: resolve one eligible schedule/version per widget/context before ranking, preserve permanent widget configuration and hard constraints, restore normal results after end. See PHASE_2_CAMPAIGN_MANAGER.md. Phase 2 only.

- P2-03A Smart Bundles: bounded compatible candidate sets, merchant-reviewed publication, native fixed/customized bundle primitives, authoritative Shopify pricing and cart validation. See PHASE_2_SMART_BUNDLES.md. Existing MVP FBT groups unchanged. P2-03B retains separate A/B and attribution work.

- P3-03 audience builder: typed first-party commerce/interest rules, verified permitted subject binding, deterministic audience override, contextual unknown fallback and no audience labels in shopper response. See PHASE_3_CUSTOMER_SEGMENTATION.md; Phase 3 only.

## 6.8 Verification

Unit fixtures: empty catalog, one product, duplicate tags, missing price, wrong currency, known FBT counts and asymmetry, cancelled/refunded order, incompatible accessories, manual exclusion vs pin, all-zero weights, cold start, no consent, cart duplicates, out of stock, deterministic ordering and fallback labels. Integration: two shops with same GIDs, job retries/rebuild, deletion/invalidation, concurrent catalog updates, market eligibility, API latency. Offline evaluate precision@K/recall@K/NDCG using time-split historical interactions (no future leakage), coverage, diversity and popularity bias; metrics only when sample permits. Launch with safe fallback; improve from measured results, not guaranteed revenue.

References: https://shopify.dev/docs/api/admin-graphql ; https://shopify.dev/docs/api/usage/access-scopes ; https://shopify.dev/docs/apps/launch/protected-customer-data ; https://github.com/pgvector/pgvector . Verify selected API version.
