# Recommendation widget visual and advanced template builder

Status: proposed MVP specification for T12; no code or live theme tests. Owner requested custom HTML and dynamic product tags. Shopify's current storefront security guidance explicitly advises against accepting and serving user-written HTML/JavaScript. Implement the requested layout flexibility as structured data rendered by trusted extension components, not a runtime HTML editor. This document refines Step 7 and the admin design. Raw custom HTML, Liquid, JavaScript and arbitrary CSS are not accepted, stored, compiled or delivered by the app. Even a sanitized raw HTML editor is not the proposed solution. Generated HTML is read-only illustrative output, not merchant-authored input.

## 1. Modes and access

| Capability | Free | Pro | Pro Max |
|---|---|---|---|
| Visual builder, ready-made layouts, responsive preview | Yes | Yes | Yes |
| Basic image/title/price/cart elements and appearance | Yes | Yes | Yes |
| Advanced template builder with reorderable dynamic elements | No | Yes | Yes |
| Advanced element styles, grouping and responsive overrides | No | Yes | Yes |
| Advanced gallery and multiple safe layout presets | No | Yes | Yes |
| Reusable named template library across widgets | No | No | Proposed Phase 2 |
| Arbitrary HTML, CSS, JS, Liquid editing | No | No | No |

Pro/Pro Max access for advanced templates is a proposed plan allocation, subject to owner approval. No additional fees, no external AI API. Respect plan item/widget limits and feature readiness. Do not advertise template library until shipped. Mandatory availability, accessible UI, correct prices and consent protections are all-plan.

## 2. Design workflow and UI

In Widgets > Create/Edit > Design, provide two tabs: Visual Builder and Advanced Template (locked Pro label if Free). Use supported Shopify admin components, not an imitation theme editor. Desktop layout: left Element Library, center responsive Preview, right selected element's Settings; stack on smaller screens. Top controls: layout preset, desktop/tablet/mobile preview (approximate widths), sample eligible product, theme/inherit styles, reset, undo/redo for unsaved local edits. Footer uses supported save bar, draft save, activate/publish configuration and open theme editor. Existing six-step wizard remains; this is step 4 Design, step 5 Preview/validation and step 6 Publish.

1. Select grid/carousel and a preset (classic card, minimal, image-first, compact horizontal; gallery/list layout only where implemented).
2. Set section header, fallback heading, optional subheading as plain text, alignment, section width, grid columns desktop/tablet/mobile, gap, card padding, radius, border, background, image ratio/fit, typography presets, carousel navigation and visible items. No raw CSS or remote font URL. Use bounded values and approved colors. Responsive defaults: grid 4/3/2 columns, gap 12px, radius 8px; actual available item count and theme widths clamp columns.
3. Add a dynamic element by selecting tag from library; drag to reorder or use accessible move up/down buttons; choose allowed element styles. Remove optional elements, duplicate permitted text/group elements only within bounds. Keep a product title/link or equivalent accessible product identity, enforce accessible actionable controls.
4. For Pro+ advanced template, allow nested groups using fixed row/column/container types, per-element visibility on desktop/tablet/mobile (never hide required accessible product identity/action), text alignment, spacing, fixed style tokens. Template token-order editor may accept a list of known placeholders only (e.g. {image} {title} {price} {add_to_cart}), optionally with safe structured group UI. It is not HTML, Liquid, JS, expressions or conditional code. Reject any unknown token, angle-bracket markup, arbitrary attributes or script.
5. Read-only HTML/structure preview shows sample generated markup escaped as text for developers, not a code input, not a downloadable runtime code injection mechanism. No copy/paste into theme necessary. Preview rendered by same trusted component definitions as storefront (or shared pure schema plus parity tests); mock products clearly labeled. No test impression/click or cart mutation in admin preview. Test add-to-cart separately on eligible development storefront.
6. Save valid template draft/version; validate before activation. Publish only configuration, not executable markup. Merchant adds app block in supported theme editor and saves theme, then checks live widget. Display placement verification or unknown status honestly. Pause or reset to default if needed.

Basic visual mode supports selecting basic elements, toggling/reordering and style presets; Pro+ unlocks advanced nesting/gallery/element-level settings. Switching modes preserves draft when possible, warns before dropping incompatible structure, never silently loses saved config. Downgrade: preserve advanced draft but serve validated basic visual fallback when compatible and eligible, otherwise pause and explain. Do not delete saved merchant layout. Do not bypass plan/usage via existing widget.

## 3. Dynamic element/tag registry

Tokens are labels for typed component IDs, never string interpolation into HTML. Only the following approved mappings; exact data fields validated from Shopify's current supported storefront APIs/Liquid. No arbitrary metafield paths, evaluation, expressions, loops, filters, raw HTML or remote URL from merchant template.

| Tag | Component ID | Value and behavior | Missing data |
|---|---|---|---|
| {title} | TITLE | escaped product title, link optional default true | hide invalid product |
| {image} | IMAGE | trusted featured product image, alt, dimensions, lazy load | safe placeholder |
| {images} | GALLERY | bounded product gallery, accessible navigation; Pro+ | single image or placeholder |
| {price} | PRICE | actual current market/selected variant price, localized currency | hide card if purchase price cannot be verified; product link only if safe |
| {compare_at_price} | COMPARE_AT_PRICE | actual applicable original price, same currency, greater than price | hide |
| {discount_percentage} | DISCOUNT | calculated from actual eligible compare-at and current price; no invented discount | hide |
| {description} | DESCRIPTION | sanitized plain text excerpt, bounded length | hide |
| {product_url} | PRODUCT_LINK | app-owned link to verified product path, label configurable plain text | omit link or invalid card |
| {vendor} | VENDOR | escaped vendor/brand | hide |
| {product_type} | PRODUCT_TYPE | escaped type | hide |
| {variant_selector} | VARIANT_SELECTOR | supported available variant options, selected variant state | hide for single variant; link to product if uncertain |
| {add_to_cart} | ADD_TO_CART | app-owned explicit cart button using valid selected variant and supported Shopify API | disabled or view-product fallback |
| {view_product} | VIEW_PRODUCT | safe product detail link, configurable label | hide invalid card |
| {availability} | AVAILABILITY | current verified purchasability; no stale inventory count claim | suppress invalid item |
| {sale_badge} | SALE_BADGE | factual sale indicator if verified compare-at > price | hide |

Alias {images} is gallery not raw URLs/HTML. {product_url} renders a trusted link component, not an arbitrary URL substitution into attributes. {price}/{compare_at_price}/{discount_percentage}/{sale_badge} respond to selected variant and presentment currency; never use stale Admin API price as customer offer. Decimal arithmetic, clamp discount 0–100 and round display consistently; hide when currencies differ, compare-at <= price or unknown. No fake reviews, scarcity timers, badges or discounts. Description always plain text, not HTML. App-owned variant/cart components own behavior, not merchant code; no hidden forms or automatic additions. Product links remain same verified storefront and locale-aware. Image URLs must be validated trusted Shopify-supported product media from actual context; no user-defined remote assets/tracking pixels.

## 4. Configuration contract

Versioned JSON data persisted under authenticated tenant widget. Example (fictional):

```json
{
  "schemaVersion": 1,
  "mode": "ADVANCED",
  "preset": "CLASSIC",
  "layout": {
    "type": "GRID",
    "columns": {"desktop": 4, "tablet": 3, "mobile": 2},
    "gap": 12,
    "cardRadius": 8,
    "imageRatio": "SQUARE"
  },
  "elements": [
    {"id": "e1", "type": "IMAGE", "style": {"fit": "COVER"}},
    {"id": "e2", "type": "TITLE", "style": {"size": "MEDIUM", "weight": "SEMIBOLD"}},
    {"id": "e3", "type": "PRICE", "style": {"colorToken": "TEXT"}},
    {"id": "e4", "type": "ADD_TO_CART", "label": "Add to cart", "style": {"variant": "SOLID"}}
  ]
}
```

No HTML/JS/CSS/Liquid fields, arbitrary style property names, arbitrary data bindings, DOM event attributes or expression strings. Define discriminated unions for element/style types, allowlist keys, reject unknown fields, cap text lengths (heading 120, labels 80, excerpt 200 proposed), depth <=3, <=24 elements per card including groups, <=32 KiB template config. Stable IDs unique within template, validate tree acyclic/no duplicate IDs; singleton controls for price, variant/cart and gallery where required. Validate numeric bounds (gap 0–32, radius 0–24, padding 0–32, desktop columns 1–6, tablet 1–4, mobile 1–2; clamp by item count), color hex or approved tokens, approved typography sizes/weights, contrast and focus. Use typed CSS variables or enum classes with trusted renderer, not raw CSS strings. No external fonts/imports, URLs in style, selectors, fixed overlay, checkout/login targeting. Merchant-entered text treated as text even if it contains markup.

Recommended data model: recommendation_widgets stores template schema version, current published version/config ref; widget_template_versions (shop_id, widget_id, version, mode, configuration JSONB, created_at, created_by permitted admin identity if available, status DRAFT/PUBLISHED/ARCHIVED; UNIQUE(shop_id,widget_id,version), composite FK). Draft/save with optimistic expected version; publish transaction validates tenant, entitlement, constraints and schema, increments version and invalidates tenant cache. Preserve previous valid config for safe default fallback and rollback only where explicitly implemented; do not advertise full history/rollback until available. Store no shopper identifiers or code in template. If settings synchronized to Shopify, app-owned app-data/$app metafields only, validate on read/write, no arbitrary user-writable shared namespaces. Use request-scoped authenticated admin for merchant writes; never allow support tools or unauthenticated callers to modify storefront rendering. Validate again on serve and render; unknown schema or invalid config -> trusted basic preset or empty, log sanitized reason.

## 5. Trusted rendering architecture

Proposed modules app/modules/widgets/template.schema.ts, template-registry.ts, template-validation.ts, template.service.server.ts, template.repository.server.ts, app/components/admin/widget-builder/*; shared pure schema and renderer contract for theme extension if supported by bundler. Extension assets are app-written/versioned; data is fetched over verified app proxy or other approved mechanism. Server returns eligible product data plus validated typed layout and elements only. Fixed renderer switch by component type creates known DOM nodes with createElement/textContent, safe property assignment and approved CSS classes/variables; no innerHTML/dangerouslySetInnerHTML, eval, dynamic script/style injection, template compiler, remote code, arbitrary attributes or URL expression replacement. Theme extension Liquid escapes text/JSON/URL per context. Preview uses same registry and data contract, no execution of user code. Build static assets with extension deployment, no direct theme edits.

Separate outer section layout (heading, grid/carousel, controls) from repeatable product card template. Render card for each eligible candidate using current storefront context; no duplicated IDs, scoped wrapper styles, keyboard accessible, reduced motion, lazy images, bounded performance. Use app-owned handlers for add-to-cart, view product, gallery and variant changes; consent-gated measurement only for real shopper interactions, preview no events. Never allow template configuration to alter eligibility, ranking, billing, identity or consent. Include widget config version in cache and attribution context. Use theme editor for actual placement and supported app block settings; app design settings provide defaults and per-widget overrides without modifying merchant theme files.

Read-only example generated structure (illustrative escaped developer view, not accepted as template input):

```html
<article class="ar-product-card">
  <!-- IMAGE component -->
  <h3><!-- escaped TITLE --></h3>
  <p><!-- localized PRICE --></p>
  <button type="button"><!-- app-owned ADD_TO_CART --></button>
</article>
```

Storefront component markup ships with the extension; the merchant selects/reorders components. Any future custom CSS request needs separate Shopify guidance/security review and explicit approved validation design; raw HTML/JS remains excluded. Do not promise Shopify approval solely because this architecture is documented.

## 6. Test and documentation acceptance

T12 tests: all token mappings and missing values, invalid/unrecognized token, markup/script/event-handler/URL payload rejected or rendered as text, no dynamic code paths, config size/depth and version, tenant ownership, Pro/Free direct endpoint bypass, downgrade safe fallback, duplicate ID, variant price/currency/discount accuracy, availability, explicit cart click, image/gallery alt and keyboard, mobile/tablet/desktop, theme editor/actual storefront parity on two themes/stores, preview no telemetry, cache invalidation, safe reset, no external requests outside approved hosts. T14 Shopify security and App Store review, actual storefront Lighthouse check. No custom code served.

Every new dynamic tag/style must update typed registry/schema, visual editor, search/settings registry and merchant guide in same change. Merchant help: docs/merchant/WIDGET_TEMPLATE_BUILDER.md. Actual screenshots and labels verified before publication. No module complete until docs/tests match.

Official references checked 2026-11-27:
- https://shopify.dev/docs/apps/build/security/storefront/dont-serve-user-written-code
- https://shopify.dev/docs/apps/build/security
- https://shopify.dev/docs/apps/build/online-store/theme-app-extensions/configuration
- https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements
