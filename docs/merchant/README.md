# Merchant Help Center — store owner documentation

**Status: planned user journeys, not live product instructions.** The application has not been implemented. The names, menu paths and defaults in these guides are the approved-for-development proposals from the technical specifications, subject to verification. Do not publish a guide as available until the corresponding feature is shipped and its instructions are verified on a development store.

## Find help

| Topic | Guide | Related task | Status |
|---|---|---|---|
| Install, onboarding, catalog sync and first widget | [Getting started](GETTING_STARTED.md) | T01–T05, T12 | Planned |
| Configure recommendation strategies, widget appearance, placement and rules | [Widgets and recommendations](WIDGETS_AND_RECOMMENDATIONS.md) | T11–T12 | Planned |
| All settings, tracking, personalization, AI, analytics, billing and privacy | [Settings and reports](SETTINGS_AND_REPORTS.md) | T05–T13 | Planned |
| Widget health, common problems and support | [Troubleshooting](TROUBLESHOOTING.md) | T12–T14 | Planned |
| Product changes and new features | [Merchant release notes](CHANGELOG.md) | Every merchant-facing release | Planned |

- [Find settings, features and help](FIND_SETTINGS.md) — direct navigation and common search terms (planned; T12–T14).

- [Widget visual and advanced template builder](WIDGET_TEMPLATE_BUILDER.md) — dynamic tags, design controls, preview and publishing (planned; T12).

- [Smart Merchandising](SMART_MERCHANDISING.md) — business goals, inventory and estimated margin settings (Phase 2 planned; not released).

- [Recommendation Campaigns](CAMPAIGNS.md) — scheduling, targeting, design and reports (Phase 2 planned; not released).

- [Smart Bundles](SMART_BUNDLES.md) — product groups, compatible choices, pricing and publication (Phase 2 planned; not released).

- [Customer Audiences](CUSTOMER_AUDIENCES.md) — audience rules, privacy, widget assignments and aggregate reports (Phase 3 planned; not released).

## Quick start (once released)

1. Install the app from its approved listing and open it inside Shopify admin.
2. Open Getting Started and synchronize the product catalog.
3. Create a Related Products widget using the Free plan.
4. Preview it and add the app block to the product template in the Shopify theme editor.
5. Save the theme and confirm the widget works on a real eligible product.
6. Optionally configure permitted tracking and upgrade for more recommendation strategies.
7. Review reports when actual data has accumulated.

No merchant OpenAI API key or separate ChatGPT subscription is required for the initial app.

## How to read this manual

Every setting guide explains the menu path, plan, prerequisites, default, steps, expected outcome, rollback, limitations and common problems. If a setting is locked, the app should show the required plan; if it is not supported or released, it should not appear as an available feature. Missing order approval or customer consent is a setup limitation, not a reason to pay for an upgrade. Privacy and required data access controls are available regardless of plan.

Maintainers: follow [DOCUMENTATION_STANDARD.md](../DOCUMENTATION_STANDARD.md) for every change; use [MODULE_GUIDE_TEMPLATE.md](../templates/MODULE_GUIDE_TEMPLATE.md) for new modules. Technical design and merchant help are distinct: do not expose credentials, internal APIs, raw logs or implementation details in merchant help.
