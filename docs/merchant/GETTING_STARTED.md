# Getting started — install and first recommendation widget

**Status: planned, not tested against a working app.** All paths below are proposed in the admin UI specification. Update exact labels and screenshots after implementation. Plans: Free, Pro, Pro Max.

## 1. Install and open the app

Prerequisites: supported Shopify Online Store, authorized merchant admin, app listing and required permissions. The app is not yet published.

1. Open the approved Shopify App Store listing and select Install.
2. Review requested permissions and approve only if comfortable.
3. Open the installed app from Shopify admin > Apps.
4. Review the app's welcome screen, current plan and business goals. Choose product discovery, cross-sell, order value or personalization as desired.
5. Open Home > Getting Started. Progress resumes on return.

Expected: authenticated app dashboard, setup checklist and no separate login or API key. If approval or installation fails, use Shopify's official install flow and contact support. Do not send passwords or access tokens.

## 2. Connect product catalog

Path: Home > Getting Started > Catalog connection; alternatively Recommendations > Products & Catalog or Settings > Catalog and order sync. Plan: all. Default: initial sync runs after installation when permissions are granted.

1. Check catalog permission and sync status.
2. Wait for the displayed job to complete; refresh status or return later.
3. Open Products & Catalog; search an example active product and confirm title/variants.
4. If catalog is stale, use Resync when available. Respect the displayed cooldown; do not repeatedly start the job.
5. Review any warnings for missing publication, availability or permission.

Expected: eligible Shopify products available for recommendations. Product changes are synchronized asynchronously; not guaranteed instantaneous. Draft, unpublished or unavailable items must not appear as eligible recommendations. A failed partial sync must not remove previously valid catalog records indiscriminately.

Undo: pause the app/widget if results should not appear; resync is not a destructive delete operation. If sync failed, open Troubleshooting and share the sanitized support reference.

## 3. Optional orders and shopper tracking

Path: Getting Started > Optional data access > Customer tracking. Plan: all for eligible tracking/recently viewed; order-based recommendation features Pro+.

1. Review why order access is needed (purchase patterns and attribution).
2. Grant supported access only if available and desired. If unavailable, continue using catalog-only recommendations.
3. Review tracking purpose, privacy and retention settings.
4. Enable tracking explicitly if appropriate. Check pixel provisioning status.
5. Verify a consented test visit on a development/test store. Do not force or simulate shopper consent on a live store.

Expected: tracking active only when required permissions are present and actual shopper consent allows collection. No permission means contextual recommendations still work; missing order data means FBT and best sellers cannot claim sales evidence.

Undo: Settings > Tracking & privacy > Disable tracking or personalization. Verify new events stop as applicable. Existing data follows retention/deletion policy; use the separate privacy workflow for deletion. See SETTINGS_AND_REPORTS.md.

## 4. Create your first free widget

Path: Widgets > Create widget. Default: draft Related Products, product page, up to four items on Free.

1. Enter a name (e.g. Product recommendations) and visible heading (e.g. You May Also Like).
2. Choose Related Products and Product page.
3. Set optional exclusion rules; unavailable products are always excluded.
4. Choose grid or carousel; configure appearance and item count.
5. Preview with an eligible product and check desktop/mobile layouts.
6. Save and activate the configuration if within plan limits.
7. Select Open theme editor and choose the intended theme/product template.
8. Add the app block, choose your widget if prompted, position it and save in Shopify.
9. Return to the app and run the widget health check or manually confirm the saved storefront placement.

Expected: recommendations appear on eligible product pages, or the widget hides safely if no eligible result exists. Saving a widget in the app alone does not install the block. Actual theme editor labels depend on supported theme and Shopify version.

Undo: Widgets > select widget > Pause, or remove the app block and save the theme. Pausing does not delete configuration. Remove a block on each relevant template if needed.

## 5. Verify and review results

Open an eligible storefront product. Test desktop/mobile, links, correct localized prices and variant selection. Add to cart only as an explicit test action, avoid unintended live purchase. For a permission-eligible test session, check whether a real impression/click appears after the processing delay. In theme-editor preview, analytics should not count as real shopper events.

Path: Analytics > Overview. Data begins when eligible activity is accepted; no instant revenue guarantee. Empty and unavailable are different: if order linkage is not verified, revenue is unavailable. See Settings and Reports.

## 6. Setup checklist reference

| Step | Completion condition | Can skip? |
|---|---|---|
| Welcome | Merchant completes welcome | Yes if returning |
| Catalog | Verified sync ready | No for catalog recommendations |
| Order access | Verified approved access or explicitly skipped | Yes |
| Tracking | Configured/verified or explicitly disabled | Yes |
| Widget | Configuration saved | No for first widget |
| Theme | Placement verified or clearly marked merchant-confirmed | No for live widget |
| Test | Eligible storefront placement verified | Required before claiming ready |
| Finish | Remaining optional items shown | Yes |

Store owners need not configure all premium options to use the Free plan.
