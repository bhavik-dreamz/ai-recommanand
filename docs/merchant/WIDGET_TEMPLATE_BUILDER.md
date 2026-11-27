# Design your recommendation widget with dynamic product elements

Status: planned guide, not live. Exact UI labels and screenshots must be verified after implementation. Visual Builder all plans; Advanced Template proposed Pro/Pro Max. No coding or API key required.

## 1. Open builder

Widgets > Create widget or select existing widget > Edit > Design. Choose Visual Builder or Advanced Template if included. Select a design preset, layout and sample product. Draft changes do not publish until saved/activated; theme placement must be saved in Shopify.

## 2. Customize layout

| Setting | Proposed default | Options / effect |
|---|---|---|
| Layout | Grid | Grid or carousel |
| Desktop/tablet/mobile columns | 4/3/2 | Bounded by viewport and eligible item count |
| Product count | 4 | 2 to plan cap (4/8/12) |
| Gap | 12px | 0–32px |
| Card radius | 8px | 0–24px |
| Padding | Theme/default | 0–32px |
| Image ratio / fit | Square / cover | Approved presets; choose contain if cropping undesirable |
| Colors | Theme inherited | Safe color choices, contrast validation |
| Typography | Theme inherited | Supported size/weight presets |
| Header/subheading | Widget heading / none | Plain text, honest fallback heading |
| Carousel controls | On when needed | Accessible controls, no automatic scrolling by default |

Preview desktop/tablet/mobile, adjust settings, save and verify on storefront. Restore defaults only for intended design section; don't reset strategy or privacy settings. Unavailable products remain excluded.

## 3. Add dynamic product tags

In element library select a tag; reorder with drag/drop or move up/down buttons. Click the selected element to configure its styles, label, visibility or alignment. Advanced Template supports more elements and group layout. A token sequence such as {image} {title} {price} {add_to_cart} selects those trusted components; it is not HTML code.

| Tag | Displays |
|---|---|
| {title} | Product name |
| {image} | Featured image |
| {images} | Gallery (Pro+) |
| {price} | Localized actual price |
| {compare_at_price} | Applicable original price |
| {discount_percentage} | Verified discount |
| {description} | Plain product excerpt |
| {product_url} | Product link |
| {vendor} | Brand/vendor |
| {product_type} | Product type |
| {variant_selector} | Variant options where supported |
| {add_to_cart} | Add selected valid variant on explicit click |
| {view_product} | Product detail button |
| {availability} | Verified product availability |
| {sale_badge} | Actual sale badge |

Some tags require advanced mode. Missing optional data hides that element; invalid/unavailable products do not show. Multi-variant products need a valid selection or product page fallback. No invented savings or automatic cart additions. Read-only generated HTML/structure view is for inspection only. Shopify security guidance advises against user-written storefront code; the app does not accept raw HTML, CSS, Liquid or JS. Use element controls instead.

## 4. Preview, save and publish

1. Choose a real eligible sample product or clearly labeled example.
2. Test desktop, tablet and mobile widths; check headings, links, prices and appearance.
3. Save draft; resolve any validation or plan error.
4. Activate configuration when ready, open theme editor, add/select app block and save theme.
5. Verify actual storefront and use Widget Health Check.

Admin preview does not add items to cart or count shopper analytics. Template changes affect all blocks referencing this widget. Pause widget to stop serving; reset selected appearance to defaults if needed. On downgrade, advanced config remains saved and safe basic fallback or paused state is shown. Full template history/reusable library is not promised at launch.

## 5. Troubleshooting

Unknown tag: select from library instead of typing custom code. Missing price/discount: check actual variant and market; sale badge hidden if no valid discount. Image missing: confirm product media and sync. Advanced mode locked: review Pro/Pro Max plan; missing permission or data is separate. Preview differs from storefront: verify theme/template, live product and layout, then run health check. If layout breaks, use safe default preset or pause. Do not paste generated HTML into theme files or share credentials.

Related: [Widgets and recommendations](WIDGETS_AND_RECOMMENDATIONS.md), [Find settings](FIND_SETTINGS.md), [Troubleshooting](TROUBLESHOOTING.md).
