# Settings, privacy, analytics and subscription guide

Status: planned. Proposed paths/values must be verified after implementation. All setup controls are merchant-admin-only; settings belong to the authenticated shop. Use actual Shopify-provided plan status, not a client-entered value.

## Find any setting

Use the app's Find settings & features destination to search by setting name or phrase and jump to the relevant field. See [Find settings](FIND_SETTINGS.md). Planned, not yet implemented; no extra plan or API key required.

## 1. General settings

Path: Settings > General. All plans. Default enabled installed app; shop timezone/locale from Shopify where supported. Shop name is read-only.

1. Review store identity and timezone. Select permitted locale or presentation preferences.
2. Change global application enable/pause only when intended; privacy/security jobs must continue even when paused.
3. Save, confirm current status and test affected widgets.
4. Undo by restoring previous values or re-enabling if safe.

Changing timezone may require report bucket rebuild; do not interpret temporary incomplete reports as lost data. Global pause hides app widgets but does not replace the dedicated tracking-disable or deletion controls; UI must explain actual effects.

## 2. Recommendation defaults and filters

Path: Settings > Recommendation defaults / Product filters. All for basic controls, advanced gates per plan. Default Related Products, 4 items, current product excluded, unavailable/unpublished excluded, no custom filters.

Choose default eligible strategy, honest fallback, heading, product count, diversity and bounded popularity window. Set allowed product/collection/category filters and optional price bounds where permitted. Preview sample results, save, verify widgets inheriting defaults. Explicit widget settings override defaults where allowed; safety constraints always override. Reset-to-default restores only targeted settings, not unrelated rules or tracking. See WIDGETS_AND_RECOMMENDATIONS.md.

## 3. Appearance and storefront settings

Path: Settings > Widget defaults / Storefront activation. All. Default grid, responsive cards, inherited colors, show image/title/price, optional valid add-to-cart. Set default heading/layout/columns/spacing/image ratio; inspect contrast and mobile preview, save. Widget-specific overrides take precedence and plan caps remain. Open theme editor for placement; saving settings does not edit theme code. Pause specific widget or remove block if needed. See widget guide for individual fields.

## 4. AI, personalization and combinations

Path: Settings > AI & Ranking / Personalization; Recommendations > Combinations. Built-in engine all; personalization and combos Pro+; custom weights/advanced compatibility Pro Max. Default external AI off; personalization and tracking require merchant enablement and current permitted shopper context.

Review catalog/order/tracking readiness, choose local eligible ranking, adjust weights if Pro Max, preview and save. For personalization enable only when appropriate, select a bounded history window no longer than retention, verify contextual fallback when permissions unavailable. To stop personalization, disable and confirm personalized results/cache no longer served; disable tracking separately if collection should stop. No merchant API key needed. External AI is not released; its controls stay hidden until approved. Future managed API would be operated by app developer, not billed to a merchant's own OpenAI key. Optional BYOK is deferred.

## 5. Tracking and privacy

Path: Settings > Tracking & Privacy. All plans. Default tracking disabled until explicitly enabled and configured; actual collection requires Shopify permissions and shopper consent. Proposed maximum raw retention Free 7 / Pro 30 / Pro Max 90 days, shorter if required.

1. Read tracking purposes and current status; confirm appropriate store privacy configuration.
2. Enable tracking if desired and permitted, check pixel status.
3. Test with an eligible consented session and verify event status; verify no collection without required consent.
4. Set retention within plan/legal/platform limits, save. Reducing retention removes older eligible data under documented cleanup; increasing does not restore deleted records.
5. Disable tracking when necessary; confirm server stops new ingestion and pixel deactivation status. Disable personalization independently if desired.
6. For data access or deletion, use authenticated privacy workflow; verify request scope and follow status. Required privacy/data access is never premium-only. Do not enter raw customer data in public support channels.

Tracking is separate from billing; upgrade does not override consent. Existing data deletion follows applicable retention/privacy obligations. Uninstall stops access and collection; mandatory erasure processes follow platform/legal rules. Do not promise instant backup erasure. Actual implementation must document observed deletion timelines and restore behavior before release.

## 6. Catalog and order synchronization

Path: Settings > Catalog & order sync. All for catalog status; order access permission-gated. Default initial plus background incremental sync.

Check counts, freshness and errors; use bounded Resync action if needed; watch queued/running/completed/failed status. Verify specific product after sync. Request order access only if needed and supported; catalog-only fallback remains. Removing permission stops dependent processing; reports/strategies show unavailable as appropriate. Do not repeatedly trigger full sync; no destructive reset button. Contact support with sanitized reference.

## 7. Reports and analytics

Path: Analytics > Overview / Widgets / Products / Funnel / Insights / Export. Default Free last 7 days, Pro/Pro Max last 30; proposed max lookback 7/30/90 days.

1. Select date range, report and currency; optionally widget/strategy/placement filter as allowed.
2. Review freshness, missing permission/data notes and comparison period.
3. Read charts or equivalent table; open row detail where supported.
4. For Pro Max aggregate CSV, choose filters and export; download securely. Required merchant data access uses separate all-plan workflow.
5. Reset filters to default to undo report view changes (no change to stored data).

| Metric | Meaning |
|---|---|
| Impressions | Accepted distinct item exposures, not mere API responses |
| Clicks | Accepted distinct recommendation clicks |
| CTR | Clicks divided by impressions; no denominator -> unavailable |
| Cart signals | Eligible recommendation-associated add-to-cart observations; not guaranteed completed orders |
| Attributed orders | Distinct verified eligible orders with linked recommended line |
| Attributed revenue | Net eligible discounted line merchandise revenue less applicable refunds; excludes tax/shipping |
| Click-to-order rate | Distinct eligible clicks with attributed orders divided by eligible clicks in a mature cohort |

Basic impressions/clicks/CTR and widget summary all plans; revenue, customer aggregate interests and eligible funnel Pro+; advanced product/algorithm reports, filters and aggregate convenience CSV Pro Max. Use separate currencies, don't sum unrelated currency values. Attribution uses proposed 7-day eligible click window only after reliable linkage; missing linkage is unavailable, not zero. Reports are not proof of incremental sales uplift. Compare mature comparable periods; small samples may be suppressed for privacy. No live fake numbers. If data is delayed, check freshness and data health.

## 8. Subscription and usage

Path: Settings > Plans & Billing. All. Proposed Free $0, Pro $9.99/month, Pro Max $29.99/month; proposed paid 14-day trial only if configured by Shopify. Real pricing and terms appear in official plan selection after approval.

1. Review effective plan and pending changes, status and usage reset.
2. Compare included features/limits. Use View plans or intentional upgrade action.
3. Complete Shopify-hosted selection and approval; return and verify effective subscription status. Do not assume redirect means payment completed.
4. For downgrade/cancel use supported Shopify plan flow; review effective date. Excess configs remain saved but ineligible widgets/rules suspended; lower retention may delete older data.
5. Monitor dashboard usage. Recommendation cap hides app widgets safely; event cap stops new telemetry for period. Proposed reset is UTC calendar month, not necessarily billing date. Upgrading does not reset usage. No automatic overage charge or upgrade.

| Limit | Free | Pro | Pro Max |
|---|---:|---:|---:|
| Active widget configurations | 2 | 10 | 30 |
| Monthly successful recommendation requests | 2,000 | 50,000 | 250,000 |
| Monthly accepted tracking events | 10,000 | 250,000 | 1,250,000 |
| Items per widget | 4 | 8 | 12 |
| Active rules | 5 exclusions | 50 | 200 |
| Report history and max raw retention (days) | 7 | 30 | 90 |

Final terms subject to owner approval/cost testing. Billing support: do not share card numbers, passwords or keys. Contact support with shop and safe reference. No merchant API key or separate ChatGPT purchase required.

## 9. Notifications, integrations and support

Path: Settings > Notifications / Integrations / Help & Support. All for required operational notices and help. Optional admin notices for setup, sync and usage; dismiss optional promotions, essential security/privacy notices are distinct. Email notifications deferred until explicitly approved and supported. Integrations show Shopify status, not editable secrets; external AI hidden in MVP. Use Help Center search and diagnostic references; review support guide. Explore Our Apps is hidden until platform placement is reviewed and owner supplies verified listings; never an installation requirement.

## 10. Settings dependency and rollback rules

- Change defaults -> only inheriting widgets affected; preview and verify.
- Change plan -> effective entitlements/limits; saved configs preserved, retention reduction irreversible.
- Disable tracking/personalization -> stop relevant activity/output; no unsafe fallback to old identity.
- Change rules/catalog -> recompute/invalidate eligible candidates; no guaranteed immediate result.
- Change retention -> scheduled deletion; irreversible for purged records.
- Pause widget -> no new serving, not delete; re-enable when eligible.
- Remove block -> Shopify theme change, save affected template.
- Uninstall -> access/collection revoked, privacy/billing lifecycle follows verified platform process.
