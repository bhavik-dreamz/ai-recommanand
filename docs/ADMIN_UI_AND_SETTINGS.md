# Merchant admin UX, configuration and reporting specification

Status: design only; implements T12/T13 refinements. No screens or functional code exist. This document supersedes the earlier illustrative navigation and settings inventory. Use the generated Shopify App Home framework, current supported Polaris components and App Bridge, not a separate login or imitation Shopify shell.

## 1. Navigation and page map

Use compact primary navigation within Shopify, with secondary tabs and breadcrumbs/back actions for related routes. Proposed logical route paths; adapt to actual generated routing. Home is default. All pages verify admin auth and shop; server returns effective plan, permissions and feature readiness. No arbitrary tenant identifiers.

| Primary | Secondary page / logical route | Main content | Plan |
|---|---|---|---|
| Home | /app | Setup progress, KPI cards, widget status, catalog freshness, one contextual suggestion | All |
| Home | /app/setup | Guided resumable onboarding | All |
| Recommendations | /app/recommendations | Strategy library, reason labels, product preview | All; strategy gates |
| Recommendations | /app/recommendations/catalog | Products & catalog; search, status, sync, exclusions | All |
| Recommendations | /app/recommendations/insights | Aggregate customer interests and behaviour; no individual identity feed | Pro; advanced Pro Max |
| Recommendations | /app/recommendations/combinations | FBT, complementary, compatibility and manually matched pairs | Pro; advanced rules Pro Max |
| Recommendations | /app/recommendations/rules | Exclusions, pins, boost, price/category restrictions, automation | Free exclusions; Pro rules; Pro Max advanced |
| Widgets | /app/widgets | List, create, edit, duplicate, activate, pause, archive, theme instructions | All; limits |
| Widgets | /app/widgets/new | Step-by-step widget builder | All |
| Widgets | /app/widgets/:id | Settings, preview, theme placement, performance | All; ownership and limits |
| Analytics | /app/analytics | Overview, date/currency filter, metrics | All |
| Analytics | /app/analytics/widgets | Per-widget reports | Basic summary all; advanced Pro Max |
| Analytics | /app/analytics/products | Recommended product performance | Pro Max |
| Analytics | /app/analytics/funnel | Impression/click/cart/verified attribution funnel | Pro; advanced segmentation Pro Max |
| Analytics | /app/analytics/insights | Rule-based actionable suggestions | Pro; advanced Pro Max |
| Analytics | /app/analytics/export | Aggregate CSV export, export history | Pro Max |
| Settings | /app/settings | General, recommendation defaults, display, privacy, sync, integrations | All, contextual gates |
| Settings | /app/settings/ai | Algorithm controls and external AI readiness | All status; custom weights Pro Max |
| Settings | /app/billing | Current plan, usage, comparison, hosted plan selection | All |
| Settings | /app/support | Help, setup docs, contact, diagnostics and deletion information | All |
| Settings | /app/explore-apps | Other developer apps, optional directory | Hidden until policy and owner review |

Use actual installed UI components (page/section/card, tables, fields, badges, banners, tabs, pagination, confirmation, save bar, modal only on action). Responsive one-column stacking on small widths, readable typography, contrast, labeled controls, keyboard focus, descriptive errors, accessible charts with tabular fallback. Brand app independently; do not imitate Shopify or Sidekick. No fake performance data in live views. Mock previews explicitly labeled. Reuse custom components inside supported Shopify design language; do not override Shopify admin global CSS, inject arbitrary HTML/CSS/JS or build a competing shell.

## 2. Reusable UI architecture

Proposed app/components/admin/: PageHeader, SettingsSection, FormField, EmptyState, InlineError, LoadingState, ConfirmDialog, SaveBarAdapter, PlanBadge, FeatureGate, UpgradeLink, SetupChecklist, MetricCard, UsageMeter, FilterBar, ReportTable, ChartWithTable, WidgetPreview, StatusIndicator, SyncStatus. Reuse generated routing/auth. Design tokens use supported Shopify components; custom storefront design isolated from merchant admin. Localize UI via translation keys; English initially. Number, date, time and currency formatting uses shop context, never mixes currency totals.

Every page must support loading, success, no data, error, permission missing, disabled, stale data and plan-lock states as applicable. Preserve unsaved edits when validation fails. Save with optimistic version and conflict resolution. Destructive operations require confirmation. Prefer inline errors; retry only safe actions. Use real accessibility testing, not just component labels.

## 3. Premium visibility and upgrade suggestions

Use one shared server policy resolveFeatureState(feature, verifiedShop, plan, prerequisites): AVAILABLE, LOCKED_PLAN, NEEDS_SETUP, HIDDEN. If unimplemented, platform-ineligible (including Shopify Plus-only feature for non-Plus), disabled by owner/review or incompatible surface, HIDDEN takes precedence. If implemented and platform-eligible but current plan lacks feature, show clear disabled form/option with required Pro or Pro Max label and a separate intentional "View Pro plans"/"Upgrade to Pro Max" link. No functional interaction with locked control, no save-then-surprise gate. If plan is sufficient but missing consent/order permission/theme setup, show NEEDS_SETUP with relevant action or fallback, never mislabel as an upgrade requirement. On unknown subscription state, deny paid functionality and show verification pending.

Examples: Free merchant opens FBT -> read-only sample preview and Pro CTA; Pro merchant opens custom weighting -> disabled sliders with Pro Max explanation; no external AI provider -> advanced AI switch hidden until released; quota reached -> reset date plus optional plan comparison, not claim that upgrade guarantees sales. Upgrade flows use Shopify App Pricing only; never automatically charge. Do not advertise unbuilt features. No forced upgrade popup, repeated dismissed marketing, artificial countdown, guilt copy or guaranteed revenue. Persistent plan comparison and contextual locked labels are not transient promotions; separate optional promotional banner dismissals persisted per merchant/admin user where supported, not shared shopper identifiers. Never re-show same or substantially similar dismissed promotion; no auto-open modal. All mandatory privacy/security/access-to-own-data functions free.

Shared server entitlements enforce actual features on loaders, actions, storefront APIs, background jobs and exports; client rendering never grants access. Test direct endpoint bypass, plan downgrade, expired verification, conflicting feature flags and quota reset. See SUBSCRIPTION_PLANS.md.

## 4. Getting Started wizard

Persist completed steps from verified state; resumable, skip optional steps, no false completion. Do not require extra login or API key. On install show an honest setup checklist.

1. Welcome and goals: choose product discovery, cross-sell, AOV or personalization as preferences (not guaranteed outcomes); confirm current plan.
2. Catalog connection: check scopes, sync progress (products/variants, last run, errors, retry), no manual catalog upload required.
3. Optional data access: show order permission and its purpose; if unavailable, offer catalog-only setup. Explain privacy and tracking separately.
4. Optional customer tracking: explicit merchant enable, pixel provision/check, actual development-store privacy test status, no forced shopper consent; disable option remains.
5. Create first widget: choose allowed strategy; show premium options clearly locked; default Free related products.
6. Configure design/placement: choose widget name, heading, layout and product count; show responsive preview.
7. Activate theme: use supported theme-editor deep link; choose theme, add app block, save in Shopify; return and verify where supported; otherwise ask merchant to confirm actual placement. No direct theme code changes.
8. Test and finish: sample product, eligibility, visible widget, mobile check, privacy and data status, first real event only if permitted. Show analytics pending until real data. Optional plan comparison, not forced.
9. Return to dashboard: show remaining optional tasks and help. Reinstall/plan change must not restart completed setup needlessly.

## 5. Complete widget builder wizard

Step 1 Basics: internal name, widget type, placement (home/product/collection/cart based on plan and theme), enabled state (draft by default), eligible widget key. Step 2 Algorithm: strategy, fallback strategy and honest fallback heading, source product/context, ranking mode (default, Pro Max custom weights with normalized total), select matching/compatibility rules. Step 3 Targeting: included/excluded collections and products, minimum/maximum same-currency price filter, eligible markets/locale if implemented, skip current product/cart, compatibility, pin/boost as plan permits. Step 4 Layout: grid/carousel, desktop/mobile columns, 2–plan cap items (Free max 4), gap, card radius, image ratio, image/title visibility, localized price, optional add-to-cart, variant handling, arrows, alignment, heading text, approved color inputs. Use constrained CSS variables and trusted component rendering. Design step includes visual element library, Pro+ advanced structured templates and dynamic product tags per WIDGET_TEMPLATE_BUILDER.md; no arbitrary CSS/JS/HTML/Liquid input. Hide unavailable products is always enforced. Step 5 Preview: desktop/mobile/tablet, sample real eligible product selection or labeled fake fixture, preview mode emits no shopper telemetry, empty/error/loading views, plan limit warnings. Step 6 Publish: validate all constraints, save version, activate configuration if within cap, open theme editor, confirm merchant placement and allow pause. Publishing config does not imply block installed. Version rollback via saved previous safe config optional later; preserve settings on downgrade. Separate widget appearance from algorithm config and merchant theme overrides; explicit precedence defaults < widget < allowed block override. Keep server-enforced limits.

## 6. Settings inventory (all sections)

| Section | Controls / fields |
|---|---|
| General | Shop display name read-only from Shopify, timezone default shop, locale, supported report currency presentation, application enable/pause, setup checklist status |
| Recommendation defaults | Default eligible strategy, fallback strategy/heading, default item count, current-product/cart exclusion, duplicate/category diversity, popularity window (bounded presets), contextual fallback |
| AI and ranking | Mode status (local heuristic / external available later), default weight summary, custom weights Pro Max, candidate/recompute status, explanation of reason codes, semantic enhancement toggle only when implemented/eligible |
| Product filters | Excluded products/collections, include constraints, tags/categories, same-currency price bounds, availability/published enforced, gift-card treatment, eligibility test |
| Combinations | Minimum FBT evidence threshold (bounded safe preset; never allow no evidence), manual pairs, compatible model/size rules, max combination items, no automatic paid additions |
| Personalization | Merchant allow/disable, actual privacy permission status, history window limited by retention/plan, recently viewed controls, consent fallback, no fingerprinting |
| Widget defaults | Heading, fallback heading, layout, desktop/mobile columns, image aspect ratio, spacing, rounded corners, title/price/cart display, safe theme colors, typography inherit, accessibility defaults |
| Storefront activation | App block placement, theme editor links, status verified/unknown, storefront preview, per-widget pause, troubleshooting |
| Tracking and privacy | Tracking enable, pixel status, last event, allowed purposes, retention days (max plan and legal/platform limits), revoke/disable, data access/export and deletion workflows, link to privacy policy; these controls never paywalled |
| Catalog and order sync | Catalog totals and status, last successful sync, job progress/error code, supported resync action with cooldown, approved scopes/order availability, no protected data in diagnostics |
| Analytics | Report date range defaults, currency, attribution definition/window (7 days default; changes versioned, not retroactively invented), timezone, comparison mode, freshness; advanced filters plan-gated |
| Plans and usage | Effective/pending plan, verified status, widget and rule caps, monthly request/event meters, reset time, upgrade/downgrade, provider-hosted billing |
| Notifications | Optional merchant admin notices for sync errors, usage thresholds, setup status; no shopper marketing email. Email channel deferred until sender, opt-in and support policy approved |
| Integrations | Shopify native status, provider mode availability, external AI data disclosure and opt-in if released; merchant BYOK hidden MVP; no API secret displayed |
| Help and data | Documentation, contact, sanitized support diagnostic reference, merchant data access, mandatory privacy request status, uninstall instructions |
| Explore Our Apps | Hidden by default; optional policy-approved directory only, see section 8 |

All forms have explicit defaults, validation and reset-to-default for safe non-destructive settings. Persist shop_settings typed columns for safety-critical toggles, schema-versioned validated JSON for presentation/defaults; never trust arbitrary JSON. Add shop_settings.version and updated_at, onboarding_progress, merchant_notice_dismissals (tenant and admin user where supported), widget configuration versions, optional consented external AI settings later. Do not use merchant-facing settings to control platform-wide secrets or developer feature flags. Privacy withdrawal, uninstall and redaction override enablement and plan.

## 7. Analytics and reporting center

Build on STEP_08_ANALYTICS_AND_BILLING.md metric definitions and authoritative attribution. No mock values in real dashboard. Default last 7 days Free, last 30 Pro/Pro Max; allowed lookback 7/30/90. Use current shop timezone and currency grouping, comparison to previous equal period only when available, fresh-through timestamp, data completeness/permission/consent note. Date filters and exports enforce limits server-side, avoid silently truncating ranges. No causal claims. Zero vs unavailable distinct.

| Report | Columns/cards and visualizations | Access |
|---|---|---|
| Overview | Impressions, clicks, CTR, attributed cart signals if supported; trend lines, enabled widgets | All basic |
| Revenue | Verified attributed orders, units, net line revenue, click-to-order rate, refunds; line chart, currency selector | Pro+ when linkage verified |
| Widget report | Name, placement, strategy, exposures, clicks, CTR; advanced conversion/revenue by widget, comparison and sorting | Basic all; advanced Pro Max |
| Product report | Product/variant (as eligible), recommendation exposures, clicks, net attributed units/revenue, top recommended items | Pro Max |
| Funnel | Impressions, clicks, cart signals, orders; distinct linked cohort only when verifiable; otherwise separate stage counts without false funnel conversion | Pro+ |
| Customer insights | Aggregated category/price-band interests, recent popular products, session-level aggregate signals, no raw visitor timeline; suppress low sample cells (proposed <10 distinct sessions) | Pro+ |
| Algorithm report | Strategy, algorithm version, fallback rate, sample coverage, CTR, attribution where valid, no fabricated quality or uplift | Pro Max |
| Data health | Catalog/pixel/order sync status, permission, accepted/rejected aggregate counts, freshness and quota | All |
| Actionable insights | Deterministic suggestions e.g. enable a product-page widget if none, insufficient evidence for FBT, fix unavailable products, quota 80%, review weak widget after minimum sample; show underlying metric | Pro+; operational essentials all |
| Export | Download aggregate CSV with filters, date, currency, metric definition and freshness, formula injection prevention, bounded rows/rate | Pro Max (convenience export only) |

Data access obligation is separate from premium convenience exports: provide merchant access to their collected data via secure authenticated data access workflow or approved mechanism on every plan as applicable under Shopify requirements; customer data requests/redaction remain free. Design and verify access mechanism before submission, minimize direct identifiers, never expose another tenant. No premium gating on required access or privacy rights.

Report API: authenticated GET /app/analytics?report=...&from=...&to=...&currency=...&widget=...&sort=...&cursor=... (logical). Validate date, report, sort and filters; tenant-scoped queries; return {range, currency, updatedThrough, completeness, metrics, series, rows, nextCursor}. CSV generated server-side, escape formula prefixes, no untrusted formulas/HTML, no customer IDs in aggregate export. For large export use durable job and short-lived authenticated download, auto-delete; no public URLs. Incomplete attribution displays unavailable, not zero. Distinct order totals not sum of widget counts. See billing/analytics document for dedup and financial rules.

## 8. Explore Our Apps — conditional directory

Owner wants a page to list their other products/projects. No app names or listing URLs supplied; do not invent them. Candidate location is a user-initiated page inside our own embedded App Home, not an admin UI extension. Shopify explicitly restricts cross-promotion in theme extensions/storefront blocks, admin UI blocks/actions/links, checkout and Sidekick extensions, and references to other apps in App Store listing content. General Built for Shopify promotion guidance requires dismissibility and avoids pressure; this does NOT establish blanket approval for our directory. Obtain current policy/reviewer confirmation before enabling; default developer flag exploreAppsEnabled=false in all environments except local synthetic preview. Hide navigation and route (404) when disabled. Do not submit a hidden unreviewed live feature as a way around review; disclose and review before activation.

If permitted, show opt-in directory under Settings/Help (or link to developer's approved external portfolio if allowed). Each verified listing entry has name, icon (owned rights), short factual description, category, actual approved Shopify App Store listing URL, published status and display order. Use deployment-owned allowlist (not merchant-editable HTML/URL); validate https apps.shopify.com host and approved paths, no referral identifiers/customer data, no automatic install, no deceptive ranking or fake reviews. Cards have explicit "View app listing" link only; merchant chooses to leave/open listing. No embedded cross-app login, store data sharing, automatic install, external purchase or unrelated service promotion. If directory disallowed, omit entirely and use approved separate developer marketing surfaces outside app. Optional promotion banners dismissible permanently for same/similar content. No promotions shown to shoppers.

## 8.1 Merchant help and health diagnostics

Implement Help & Support > searchable Help Center, contextual Learn more links beside settings, and read-only Widget Health Check plus App Health summary per DOCUMENTATION_STANDARD.md. Guides in docs/merchant remain planned until verified. Check widget configuration, catalog, eligibility, plan/quota, fallback and placement only where verifiable; return unknown when not detectable. No test telemetry or storefront mutation. Keep required privacy/support help available on all plans. Support references are opaque and sanitized; no raw customer data or secrets. Every new module or setting requires updated merchant guide and help mapping in the same change.

## 8.2 Find settings & features

Implement app-specific search per [ADMIN_SEARCH_AND_DISCOVERY.md](ADMIN_SEARCH_AND_DISCOVERY.md): accessible app destination from Home/Settings/Help, grouped settings/pages/widgets/reports/help, synonyms and typo tolerance, direct field/tab deep links, server-filtered feature states and tenant widget search. Do not recreate Shopify global admin search or intercept its shortcuts. Add local settings filter, quick navigation and bounded favorites/recent destinations as specified. Search is read-only and free; no API provider. Every exposed setting must map to typed registry and merchant help, verified against actual UI.

## 8.3 Advanced recommendation widget design

See [WIDGET_TEMPLATE_BUILDER.md](WIDGET_TEMPLATE_BUILDER.md) for the visual/advanced design workspace, dynamic product tags, element-level settings, responsive preview, draft/publish and safe downgrade fallback. Generated HTML preview is read-only; runtime layout is typed JSON and trusted extension code. All new fields map to search and help.

## Phase 2: Smart Merchandising

Recommendations > Smart Merchandising (hidden until released), goal picker, data readiness, thresholds, preview before/after, per-widget overrides and eligible profitability report. See PHASE_2_SMART_MERCHANDISING.md. All cost-sensitive views require verified staff access; no shopper disclosure. No MVP work.

## Phase 2: Recommendation Campaigns

Recommendations > Campaigns (hidden until released): list/calendar status, six-step scheduling wizard, existing widget targeting, eligible strategy/template overrides, conflict preview, pause/resume/cancel, campaign reports. See PHASE_2_CAMPAIGN_MANAGER.md. No MVP work or direct theme/price changes.

## Phase 2: Smart Bundles

Recommendations > Smart Bundles (hidden until released): configuration list, fixed/customized eligibility, six-step builder, group rules, compatible product suggestions, actual Shopify publication/discount state, preview and reports. See PHASE_2_SMART_BUNDLES.md. No arbitrary code, automatic paid extras or false discount claims.

## Phase 3: Smart Customer Audiences

Recommendations > Audiences (hidden until released): preset/custom rule wizard, data readiness, aggregate preview, priority/assignment, contextual fallback, privacy and plan gates, aggregate performance. See PHASE_3_CUSTOMER_SEGMENTATION.md. No individual customer dashboard, unapproved identity linking, external AI or price changes.

## 9. Admin acceptance checklist

- Every logical page has real loading/empty/error states, mobile and keyboard navigation, tenant verification.
- Setup and builder resume, validation, preview without telemetry, safe theme activation and downgrade.
- Locked feature labelled and visually/functionally disabled; required tier explicit, upgrade intentional, unsupported hidden; direct API tests.
- All settings have defaults and schema validation, protected toggles cannot be overwritten by presentation JSON; changes invalidate caches.
- Report arithmetic, range caps, missing data, currency/timezone, low sample suppression, safe CSV, mandatory data access for all.
- Dismissed promo stays dismissed; Explore Apps absent until verified approval and populated actual links.
- No API credentials in merchant-facing UI, no unsupported external AI mode advertised; fallback works without API.
- Verify current Shopify App Home/Polaris components, current review and Built for Shopify guidance before release.

References (checked 2026-11-27): https://shopify.dev/docs/apps/design/app-structure ; https://shopify.dev/docs/apps/launch/built-for-shopify/requirements ; https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements ; https://shopify.dev/changelog/posts/updated-online-store-promotion-app-store-requirement ; https://shopify.dev/docs/apps/launch/billing/shopify-app-pricing/redirect-plan-selection-page .
