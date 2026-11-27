# App-wide settings search and feature discovery

Status: proposed MVP design, no application code or verification yet. Owner requested direct navigation to settings because of the large configuration inventory. This is a merchant-admin feature, not storefront product search. No OpenAI API, external search service or vector database required.

## 1. Merchant experience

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

## 2. Single navigation/settings registry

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

## 3. Search engine (MVP)

Use local deterministic matching over small authorized static registry; no paid API, LLM or external index. Normalize Unicode/case, punctuation, whitespace and diacritics, tokenize; maintain curated synonyms/aliases (color/colour, FBT/bundle, pixel/tracking, AI/OpenAI, billing/plan, cart/upsell). Distinguish "bundle" suggestions from real Shopify bundle SKU. Proposed ranking: exact title 100, exact alias 90, title prefix 80, all-token title/alias matches 60, all-token keyword/description match 40, bounded typo match 20. Add small deterministic section relevance adjustment and stable title/id tie break; tune via test fixtures. For fuzzy match use bounded edit distance 1–2 on sufficiently long tokens, cap input length (100 chars proposed) and result count (20 total, max 5 per category initial). Never return arbitrary unrelated matches just to fill count. One-character query may show prefix-only suggestions. Support short domain acronyms. For no results show alternative search examples and Help Center link. No fabricated AI answer.

Dynamic widgets: authenticated GET /app/search/resources?q=... (logical) after min 2 chars/debounce ~250ms; server resolves tenant from admin auth, bounded indexed name search (max 10 initially), verify widget ownership and feature states. Abort stale requests, ignore out-of-order response, graceful static results if dynamic search fails. Use no-store for tenant-specific results. Do not fetch full catalog, customer records or logs for search. Limit request rate, sanitize/escape display text, reject malformed query. Static entries may be client-filtered only from authorized registry returned by server, not a public dump of hidden routes. Search terms are ephemeral; do not log raw merchant queries, secrets, customer identifiers or full URLs. No shopper tracking and no search analytics beyond explicitly reviewed aggregate non-identifying metrics.

## 4. Entitlements and visibility

Use existing resolveFeatureState policy consistently. AVAILABLE -> direct setting/page. LOCKED_PLAN -> released supported feature with required Pro/Pro Max badge; direct link to disabled settings or explanatory preview plus intentional View plans. NEEDS_SETUP -> direct configuration/help with exact missing prerequisite; never claim upgrade fixes missing order permission/consent. HIDDEN -> exclude completely from results and search index (unreleased, incompatible, platform-ineligible, optional app directory disabled). Security/required data access/privacy help available all plans. Unknown paid status -> no paid functionality, explain verification pending. Never link to secret management, operator-only routes or another shop. Search navigation does not grant authorization: actual route loader/action checks tenant, plan, permissions, feature flags and quota independently.

## 5. Additional usability enhancements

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

## 6. Testing and acceptance

Unit: exact/alias/prefix/fuzzy/case/diacritic, acronyms, relevance tie, empty/unknown/long/malicious query, hidden entry filter, correct plan labels, stable mapping. Integration: tenant A/B widget names, unauthorized dynamic request, protected route direct access, plan downgrade and pending billing, disabled Explore Apps/AI, app proxy not used for admin search, rate limits, stale responses. UI/E2E: open Find settings from Home/Settings/Help, keyboard and screen reader, mobile, result focus/scroll/tab expansion, embedded auth, back/forward, unsaved changes prompt, favorites removal and hidden-item cleanup, no automatic action/charge. Verify every search registry destination matches actual setting field and published guide; unknown results safe. Performance proposed: static search under 50ms on representative device and dynamic p95 under 300ms for bounded widget search; measure not promise.

T12: static registry, direct field links, search page, local Settings filter, quick navigation, favorites/recent destinations if safe identity available, help links. T13: report/billing entries and plan state verification. T14: final link/accessibility and Shopify review checks. Update merchant guide in same PR and do not publish before actual verification.

Official references checked 2026-11-27: https://shopify.dev/docs/apps/design/app-structure ; https://shopify.dev/docs/apps/build/app-home ; https://shopify.dev/docs/apps/build/accessibility ; https://shopify.dev/docs/apps/build/app-home/migrate-from-polaris-react/top-bar . Shopify owns the admin global search; our app-specific destination must not imitate it.
