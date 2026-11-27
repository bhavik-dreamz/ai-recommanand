# Widgets and recommendations — merchant settings manual

Status: planned; verify actual labels and add real screenshots when each module is built. Navigation: Recommendations and Widgets. All settings are tenant-specific. Availability, publication, consent and compatibility safeguards are mandatory on every plan.

## 1. Create or edit a widget

Path: Widgets > Create widget / select an existing widget > Edit. Plan: all; active widget limits Free 2, Pro 10, Pro Max 30 (proposed). Default: new widget draft, 4 items, Related Products, product page.

1. Basics: name, heading, placement and eligible strategy.
2. Algorithm: choose strategy and honest fallback heading.
3. Targeting: optional product/collection/category and price restrictions, current item/cart exclusion.
4. Design: layout, spacing, image, text and button settings.
5. Preview: select an eligible sample product, inspect desktop/mobile/tablet. Preview does not count as shopper analytics.
6. Save: resolve inline validation errors; save version and activate if allowed.
7. Open Shopify theme editor, add/configure app block and save theme. Verify placement.

Expected: saved configuration and eligible recommendations on supported placement once block installed. Editing a widget referenced by multiple blocks affects those blocks; each live delivery counts against usage. Draft/paused widget should not serve. To undo, change settings back or pause; version rollback only if implemented, do not promise automatic undo.

## 2. Choose recommendation strategy

Path: Widgets > Edit > Algorithm, or Recommendations > strategy preview.

| Strategy | Minimum plan | What it does | Prerequisite / fallback |
|---|---|---|---|
| Related products | Free | Shared product/category/collection evidence | Eligible catalog; related/popular or empty |
| Similar products | Free | Matches attributes/tags/category/price context | Eligible catalog, meaningful matching evidence |
| Recently viewed | Free | Recent distinct products in permitted visitor context | Consent and verified identity context; otherwise hide or contextual |
| Popular products | Free | Recent eligible popularity signals | Sufficient real eligible data; related/empty |
| Best sellers | Pro | Eligible order sales | Approved orders; no sales label without evidence |
| Frequently bought together | Pro | Products bought together in qualifying orders | Approved orders and sufficient pair evidence; label fallback honestly |
| Complementary products | Pro | Useful compatible additional items | Valid compatibility/category rules, manual pairs or evidence |
| Smart upsell | Pro | Relevant premium alternatives | Eligible alternatives; never auto replace item |
| Cart cross-sell | Pro | Additional items relevant to current cart | Valid cart context; no auto-add or already-in-cart duplication |
| Personalized / automatic hybrid | Pro | Combines permitted behaviour and product signals | Consent, data sufficiency and validated visitor context; otherwise contextual |
| Custom ranking weights | Pro Max | Adjusts relative importance of supported signals | Valid weights, local engine; external API not required |

Select a strategy, read its prerequisites, preview sample results, choose fallback and save. Locked choices show required tier and optional upgrade link. Missing permission, insufficient data or unsupported placement is not solved simply by upgrading. Do not label catalog fallback as FBT or personalized. Scores are relevance heuristics, not purchase probabilities.

## 3. Widget design settings

Path: Widgets > Edit > Design. Plan: all, subject to plan caps. Defaults below are proposed and should be confirmed against actual config schema before publishing help.

| Setting | Default / permitted value | Effect |
|---|---|---|
| Internal name | Product recommendations | Admin label only |
| Heading | You May Also Like | Storefront heading; use honest strategy label |
| Fallback heading | Related products | Display when fallback changes actual strategy |
| Layout | Grid; carousel optional | Responsive product cards |
| Product count | 4; range 2 to plan cap 4/8/12 | Maximum returned, may show fewer |
| Desktop/mobile columns | Proposed 4/2; bounded to responsive layout | Cards per row; verify actual theme |
| Gap | 12px; proposed 4–32px | Card spacing |
| Corner radius | 8px; proposed 0–24px | Card/image style |
| Image ratio | Theme/default square or allowed preset | Product image display; no custom CSS required |
| Product image/title/price | Show | Product card content; price localized |
| Add to Cart | Show if supported and valid variant | Shopper explicitly selects/adds; multi-variant handling |
| Heading alignment | Theme default | Left/center supported as implemented |
| Text/background/accent | Inherit theme or safe color presets | Scoped styling; ensure contrast |
| Carousel arrows | Visible when carousel needs controls | Keyboard-accessible navigation |
| Hide unavailable | Always enabled | Mandatory safety rule, cannot disable |

Choose options, compare responsive preview, save and verify in theme. Changes may appear after cache refresh. Do not paste arbitrary CSS/HTML/JS into fields. If theme styles conflict, reset appearance to defaults or pause the widget and contact support.

For visual element selection, advanced dynamic tags and responsive template customization, see [Design your widget](WIDGET_TEMPLATE_BUILDER.md). Raw HTML/JS/CSS/Liquid is not supported; generated markup is read-only.

## 4. Placement and activation

Path: Widgets > select widget > Placement / Activate theme. Free home/product; Pro+ collection/cart where supported. Default product page.

1. Select eligible page type and widget.
2. Save configuration.
3. Open theme editor deep link; choose correct theme/template and app block.
4. Position block, select widget config and save.
5. Verify on actual eligible storefront. Confirm placement manually if automatic verification is unavailable.

Pause from app or remove block in theme editor. Duplicate creates a draft copy; verify names and plan caps before activating. Archive should preserve/report historical data per policy; confirm irreversible deletion where implemented. Checkout, unsupported legacy themes and arbitrary cart drawers are not MVP commitments.

## 5. Product exclusions and rules

Path: Recommendations > Products & Catalog / Rules & Automation. Free: up to five exclusions; Pro: up to 50 active rules; Pro Max: up to 200 (proposed). Default no custom rules.

1. Select scope (all widgets or eligible specific widget).
2. Choose Exclude product/collection, Pin, Boost, category/collection restriction, price range or compatibility as available.
3. Select actual catalog product(s) and valid conditions. Price range requires comparable currency.
4. Preview effect and resolve conflicts.
5. Save and enable rule, then test a target product.

Exclusion, publication, availability, compatibility and consent override pins and boosts. Allowed filters intersect; contradictory rules can yield no recommendations. Boost changes ranking but does not force unavailable products. Disable/edit a rule to undo, then preview again. Free users see only permitted exclusion controls as active; other released controls may be clearly locked.

## 6. Product combinations and manual matching

Path: Recommendations > Product Combinations. Pro+; advanced compatibility rule authoring Pro Max. Default automatic eligible evidence, no manual pairs.

1. Search source product.
2. Review calculated relationships and evidence status.
3. Choose eligible target product for a manual pair or add a compatibility rule if plan permits.
4. Verify exact model, size, fit or other required compatibility; do not assume co-purchase proves fit.
5. Preview and save; select Complementary or FBT widget as appropriate.

Manual pairs must not be represented as historical FBT without evidence. Recommendation groups are not a real Shopify bundle SKU or discount; customers explicitly choose items. To undo, disable/remove the rule or pair and verify fallback.

## 7. Ranking and automation

Path: Settings > AI & Ranking or widget algorithm controls. Default built-in local engine with documented weights. Pro Max custom weights only.

1. Review signal descriptions and readiness (catalog, orders, tracking).
2. Select default ranking or adjust permitted weights; total must be valid and normalized. Reset to defaults available.
3. Preview eligible results; confirm no unexpected incompatibility or exclusion.
4. Save version; if available request recompute with cooldown. Monitor job status rather than repeatedly pressing button.

No API key needed. External semantic AI is later optional; do not expect a Connect ChatGPT button in MVP. Automation means safe background sync/relationship computation, not automatic price changes, charges or cart additions.

## 8. Check widget health

Path: Widgets > selected widget > Health / Test widget. All plans; planned enhancement. Run read-only health check; view catalog, enabled state, plan quota, block placement (verified or unknown), sample context, eligible product count, fallback, last update and errors. Follow specific fix and retest. No live cart actions, no tracking events and no raw customer data in test. See TROUBLESHOOTING.md.
