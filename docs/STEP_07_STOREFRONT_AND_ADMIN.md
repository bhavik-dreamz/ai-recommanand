# Step 7 — Storefront widgets, merchant dashboard and API contract

Status: implementation design. Depends on Step 6 ranking and Step 5 privacy/identity. MVP targets Online Store 2.0; checkout extensions, arbitrary cart drawers and legacy themes are not promised.

## 7.1 Merchant onboarding and screens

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

## 7.2 Widget types and placements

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

## 7.3 Configuration and rules

Proposed schema extensions to recommendation_widgets: public_key unique per shop, version int, name, strategy, placements, heading/fallbackHeading, layout GRID/CAROUSEL, maxItems 2–12 (default 4), columns desktop/mobile, showPrice, showAddToCart, showImage, hideUnavailable (required true for MVP), enabled, style JSON (validated enums/ranges only), fallbackStrategy, timestamps. Use WIDGET_TEMPLATE_BUILDER.md for visual and advanced structured templates, dynamic tag registry, responsive preview and trusted component rendering. Never accept or deliver merchant-written HTML/CSS/JS/Liquid. Theme block settings choose widget key and safe presentation overrides; backend configuration owns strategy/rules. Block uses unique section/block IDs, CSS scoped to app wrapper, no global styles.

Rules: type EXCLUDE/PIN/BOOST/CATEGORY_ALLOW/COLLECTION_ALLOW/PRICE_RANGE/COMPATIBILITY; scope shop or widget; validate product GIDs against tenant; priority, enabled, version. Condition/action schema discriminated union, reject unknown fields. Exclusions and safety/availability win; allowed filters intersect; pins by priority and stable ID; cap boosts; preview conflicting rules. Optimistic concurrency (expected version) on edits; invalidate cache; audit sanitized change metadata. Default widgets generated idempotently; do not create duplicates on reinstall.

## 7.4 API design (logical routes, adapt generated routing)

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

## 7.5 Storefront rendering and cart behavior

1. Generate theme app extension via verified CLI, preserve generated config/UID. Add Liquid block(s) with heading/container, widget key, current product and safe contextual data. Load app JS/CSS only where active; respect theme editor design mode (no analytics or real customer tracking).
2. Request candidates asynchronously; never block main page rendering. Use AbortController/timeouts and progressive enhancement; no synchronous third-party script.
3. Fetch/present product details in current storefront market via supported locale-aware storefront mechanism (verify availability and API limits); validate handle/URL origin, publication, prices and selected available variants. Use textContent or safe escaping; no innerHTML from untrusted catalog. Do not expose Admin credentials.
4. Render accessible cards: localized price, alt text, focus-visible buttons, proper headings, keyboard carousel, previous/next controls, no auto-scroll by default, reduced motion, responsive grid. Lazy images, reserved aspect ratio to avoid CLS. No product if unavailable. Empty hides block or configured benign message, errors do not break theme.
5. Add to cart only on explicit customer click with valid variant. Use supported locale-aware Shopify Ajax Cart API for Online Store; variant selection for multi-variant products (default link to product if no selection). Handle 422/sold-out, loading and duplicate click protection. Never preselect paid extras or auto-add bundles. Cart drawer refresh is theme-dependent; use documented supported integration or provide cart link rather than brittle global events.
6. FBT group selection (optional MVP): all items unselected except current product if shopper explicitly selected it, clear prices and variants; explicit "Add selected products" action, handle partial or failed add per actual API response; no discount claim unless Shopify applies it. A recommendation group is not a Shopify bundle SKU.
7. When allowed, publish namespaced impression and click events via documented customer event API, or verified proxy transport. Impression only once per item/request after proposed >=50% visible for >=1s (IntersectionObserver, fallback only if meaningful), not merely returned by server; click only on intentional action. Dedup with event ID. Don't transmit events without required permissions. Use signed item reference and bounded expiry, no raw customer identifiers. Order attribution Step 8.

## 7.6 Tests

Include all WIDGET_TEMPLATE_BUILDER.md template, tag, injection, plan-gate, preview parity and theme tests.

Two dev stores with different themes, mobile/desktop, supported app block and editor preview, uninstall/removal, inactive/expired plan, no consent, no products, market differences, translated currency, multiple variants, sold-out, cart failures, timeout/offline, keyboard/screen reader, XSS payloads in titles/rules, invalid proxy signature, cross-tenant widget key, anonymous cache isolation. Measure storefront performance before/after; no forced layout or blocking script. Record theme support matrix and screenshots from actual tests, not mocks.

References: https://shopify.dev/docs/apps/build/online-store/theme-app-extensions ; https://shopify.dev/docs/apps/build/online-store/app-proxies ; https://shopify.dev/docs/api/ajax/reference/cart ; https://shopify.dev/docs/api/checkout-ui-extensions/latest ; https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements .
