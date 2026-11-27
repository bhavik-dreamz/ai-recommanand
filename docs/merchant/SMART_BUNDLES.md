# Smart Bundles — create product kits and mix-and-match offers

Status: planned Phase 2; not available at MVP launch. Pro/Pro Max proposed. Exact labels, screenshots, limits and Shopify store eligibility must be verified before publication.

## Create a bundle

1. Open Recommendations > Smart Bundles or search for bundle, kit or mix and match.
2. Select Create bundle. Choose fixed bundle, smart recommendation group or eligible Pro Max customized bundle. A recommendation group is not a native bundle product.
3. Select products and variants manually or review suggested combinations. Confirm compatible models, sizes and other attributes.
4. Configure required/optional groups, min/max product and unit quantities. Optional paid extras are not selected automatically.
5. Select no discount or a supported pricing/discount configuration. Review currency, qualifying conditions and discount combinations. Shopify calculates actual checkout pricing.
6. Customize layout with the visual builder and preview responsive selection. Preview does not create a cart or shopper analytics.
7. Review permissions, resource changes and Shopify store eligibility. Explicitly confirm publishing; wait for actual Shopify verification.
8. For app-block placement open theme editor, select the correct theme/template, add block and save. Test eligible variants/cart/checkout on a test store.

## Settings

| Setting | Proposed default | Meaning |
|---|---|---|
| Name/type | Required | Admin identity and native/suggestion behavior |
| Status | Draft | No live offer until verified |
| Selection | Manual or reviewed suggestion | Merchant approves actual components |
| Required/optional groups | Merchant selects | Disclosed component rules |
| Min/max products | 2–4 initially; bounded | Distinct component limits |
| Quantity rules | Per group | Distinguish units from distinct products |
| Compatibility | Required where applicable | No unsafe fit/model assumptions |
| Discount | None | Supported Shopify offer only |
| Design | Inherit widget | Approved dynamic elements |
| Schedule | Off | Optional campaign integration where supported |

Proposed active/scheduled caps: Free 0, Pro 10, Pro Max 50. Fixed bundles and smart suggestions Pro+; customized mix-and-match and advanced reports Pro Max where Shopify supports it. Existing request/widget quotas apply. No OpenAI key needed.

## Manage, pause and troubleshoot

Use bundle detail to edit or duplicate draft, check Shopify publication/discount state, pause or archive. Pausing app configuration and disabling an actual Shopify product/discount are distinct; verify resource status and follow shown reconciliation steps. Existing orders are not changed. Downgrade preserves saved settings and stops ineligible offers through supported lifecycle. Do not delete other apps' bundle resources.

If selection is invalid, check required groups, variants, quantity, availability and compatibility. If discount is absent, check actual Shopify discount status, eligibility, combinations and cart; sample savings are not final checkout prices. If another bundle app conflicts or store lacks supported capability, do not bypass; use eligible alternative or support. Reports show verified purchases/revenue/discounts where linkage is valid, not guaranteed lift. Profit estimates require P2-04 and confidential cost access. Contact support with safe reference, no customer data or credentials.

Related: [widget design](WIDGET_TEMPLATE_BUILDER.md), [campaigns](CAMPAIGNS.md), [smart merchandising](SMART_MERCHANDISING.md), [reports](SETTINGS_AND_REPORTS.md).
