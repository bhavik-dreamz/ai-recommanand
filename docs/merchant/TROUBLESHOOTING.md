# Troubleshooting, widget health and merchant support

Status: planned; confirm actual diagnostics and exact UI after implementation. Support should not request passwords, API keys, card details or raw customer activity.

## 1. Run Widget Health Check (planned)

Path: Widgets > select widget > Health check. All plans.

1. Select a product/collection/page context and intended market if supported.
2. Run read-only test. The app checks installation/enablement, plan/usage, catalog freshness, widget config, source product, eligible candidate count, filters, fallback and block placement if verifiable.
3. Review actionable result: Ready, Needs setup, Paused, Quota reached, No eligible products, Sync stale, or Placement unknown. Unknown is not failure or confirmed success.
4. Follow link to relevant setting; test again. Test never adds items to cart or generates shopper telemetry.
5. If not resolved, copy sanitized diagnostic reference to support.

Example: Widget active + catalog ready + no eligible products -> review product/collection filters and availability, then preview. Do not loosen required safety filters. Block placement unknown -> open theme editor and verify on actual storefront.

## 2. Common issues

| Problem | What to check | Safe resolution |
|---|---|---|
| App does not open | Installation and merchant access | Reopen from Shopify admin, contact support if auth fails |
| No products after install | Catalog permission and sync status | Wait for actual sync result, retry after cooldown |
| Widget not visible | Config enabled, correct theme/template, block saved, source and eligible candidates, plan/quota | Health check, theme editor, preview; do not paste code blindly |
| Wrong product price | Market/currency and variant selection | Verify actual storefront, report mismatch; hide affected widget if unsafe |
| Unavailable product suggested | Live availability, stale sync | Pause affected widget and report; required filter cannot be disabled |
| FBT empty | Order approval, sufficient eligible pair evidence | Use honest related/complementary fallback |
| Personalized results absent | Current consent, tracking status, secure context, sufficient data | Contextual fallback; never force consent or upgrade solely for missing permissions |
| Tracking not active | Merchant toggle, pixel status, privacy permissions, quota/network | Verify consented test visit, troubleshoot pixel; no bypass |
| Reports empty | Date/timezone, real eligible traffic, sync/processing freshness | Wait for processing, check data health; do not create fake records |
| Revenue unavailable | Verified order linkage/access | Review prerequisite status; no fake attribution |
| Locked feature | Current effective plan and release status | View plan comparison if feature available on higher tier |
| Upgrade not reflected | Pending plan change/provider verification | Reopen billing, refresh verified state; avoid repeated approval |
| Quota exhausted | Usage meter and reset | Wait until reset or intentionally choose eligible higher plan; no automatic charges |
| Styling looks wrong | Theme and layout settings | Reset safe design defaults, preview mobile, pause if needed |
| Data deletion question | Privacy request status | Use authenticated privacy workflow, contact support with request reference |

## 3. App health dashboard and safe diagnostics

Path: Home / Help & Support > App health. Planned all-plan operational essentials. Show catalog/order/pixel status, plan, usage, last successful processing, widget health and known incident status if available. Use simple plain-language errors, timestamp and actionable link. Do not expose internal DB identifiers, credentials, raw event payloads, customer IDs, full stack traces or other tenants. Support reference is random opaque and maps to server logs accessible only to approved operator under RBAC; expiry and minimal retention documented. Optional merchant sharing of additional sanitized diagnostics explicit.

## 4. Find help / contact support

Path: Settings > Help & Support (plus contextual Help links on forms). Search or browse by feature, setting, plan and common error; published guides only. Report issue with module, expected/actual behavior, relevant widget name, safe reference, approximate time and redacted screenshot if helpful. Do not include personal customer data or credentials. Support hours/channel and SLA are not yet approved; never promise a response time until configured. Priority support plan subject to actual staffing.

## 5. Pause or uninstall

To temporarily stop a widget, pause it; verify it no longer serves. To stop tracking, use the explicit privacy toggle. To remove placement, remove app block in Shopify theme editor and save. To uninstall, use Shopify's app uninstall flow and review data/billing handling. Do not assume a pause automatically cancels subscription or deletes data. Confirm irreversible actions, explain effects before user acts, and leave mandatory privacy workflow available.
