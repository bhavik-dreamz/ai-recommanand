# Documentation standard and in-app Help Center contract

Mandatory for all coding agents and every merchant-facing module, setting, plan, integration, report, widget or behavior change. Applies from T01 onward. This is an implementation requirement, not merely optional writing.

## 1. Documentation as definition of done

For each task:
1. Before code: identify affected merchant guide(s), settings/plan fields, help anchors, prerequisites, actual behavior and expected acceptance. Start from docs/merchant and module template.
2. During code: keep technical source docs, schema/defaults, merchant guide, contextual help links, support/error guidance and feature flags aligned in same change. If adding a new setting, add its label, default, range/options, plan, dependencies, effect, save/validation, disable/undo and failure mode to the guide. Include explicit setup steps and expected outcome.
3. After code: run checks and follow the guide on a dev store or test fixture where possible; compare actual UI label, navigation, default and allowed values against runtime configuration. Record real verification and screenshots where useful (redacted, alt text, no secrets/PII). Do not fabricate verification, dates, screenshots or example metrics.
4. Update merchant help index/registry and release notes if user-visible. Update docs/TASKS.md evidence including changed guide paths and checks. Update technical modular sources and regenerate PROJECT_SPEC.md when requirements change; merchant manuals remain separately linked to avoid duplicate drift.
5. Task cannot be marked done if its required merchant instructions are missing or incorrect. If no user-facing change, write "merchant docs: not applicable" with reason. If live verification unavailable, label guide implemented-unverified and leave appropriate acceptance open. Publish only verified released features; implementation and publication are separate statuses.

Use stable guide ID and headings/anchors, English initially; localizable short help text and actual translated values when translations are added. Write for nontechnical store owners, no code unless necessary. Technical architecture/API details go in developer docs; never publish secrets or private implementation diagnostics. Use Markdown template at templates/MODULE_GUIDE_TEMPLATE.md.

## 2. Help center in Shopify admin

Logical route /app/support/help and per-guide route /app/support/help/:slug, using existing authenticated admin framework and supported UI. Under Help & Support navigation. All plans; no upsell needed to read help or privacy instructions. Include:
- Search by title, keywords, setting label and error code; browse setup, widgets, recommendations, rules, privacy, reports, billing and troubleshooting.
- Contextual "Learn more" beside form section/setting and error/help link that opens relevant article/anchor while preserving unsaved changes when supported.
- Guide shows required plan/prerequisites and actual verified version; locked released features may have explanatory help and intentional plan comparison, never automatic purchase.
- Published guides only for installed eligible release; hide unreleased/unsupported guides from live search, do not expose draft content as working. General privacy/support help always available when needed. Local dev preview can explicitly show drafts.
- Search/index build from repository-owned Markdown + typed metadata, static/bundled or server-rendered safe subset. No arbitrary runtime merchant HTML/JS, no unsafe markdown links, no untrusted remote content. Sanitize rendered markup, allow approved external URLs, prevent path traversal; guide access via allowlisted IDs. No admin credentials or cross-shop state in help. Public help site optional later; no external account required.
- Use semantic headings, accessible search and keyboard navigation, mobile layout, useful no-results state, feedback ("Was this helpful?") optional future with minimal aggregate data, no raw customer tracking.
- Help is distinct from optional Explore Our Apps directory; cross-promotion remains disabled until reviewed.

## 3. Guide coverage registry

Maintain this table or a machine-readable equivalent once application code is scaffolded. Actual page route/setting registry must be derived or checked against runtime schemas. Each setting has stable field ID + guide ID/anchor; actual UI label/default/plan/range should match typed configuration. All below planned.

| Module / setting group | Guide path | Task | Help anchor / status |
|---|---|---|---|
| Install, onboarding, theme activation | merchant/GETTING_STARTED.md | T01,T12 | Install / first widget; planned |
| Catalog and sync controls | merchant/GETTING_STARTED.md; merchant/SETTINGS_AND_REPORTS.md | T04 | Catalog and order sync; planned |
| Tracking, consent, privacy, retention | merchant/SETTINGS_AND_REPORTS.md | T05–T09 | Tracking and privacy; planned |
| Orders and access readiness | merchant/SETTINGS_AND_REPORTS.md | T10 | Catalog and order synchronization; planned |
| Algorithms, combinations, rules | merchant/WIDGETS_AND_RECOMMENDATIONS.md | T11–T12 | Choose recommendation strategy; planned |
| Widget builder, appearance, placement | merchant/WIDGETS_AND_RECOMMENDATIONS.md | T12 | Widget design settings; planned |
| AI settings, personalization | merchant/SETTINGS_AND_REPORTS.md | T11–T12 | AI, personalization and combinations; planned |
| General, defaults, notifications, integrations | merchant/SETTINGS_AND_REPORTS.md | T12 | General settings / relevant sections; planned |
| Widget health, support and troubleshooting | merchant/TROUBLESHOOTING.md | T12–T14 | Run Widget Health Check; planned |
| Analytics, report filters and exports | merchant/SETTINGS_AND_REPORTS.md | T13 | Reports and analytics; planned |
| Billing, entitlements, quotas | merchant/SETTINGS_AND_REPORTS.md | T13 | Subscription and usage; planned |
| Release, known issues, changelog | merchant/CHANGELOG.md | Every release | Release notes; planned |

New module requires a new guide or explicit section and mapping; do not rely on a generic FAQ. Keep actual anchors stable or migrate links. T01 adds basic documentation checks if compatible with scaffold. T12 builds help UI and typed manifest; T13 verifies report and billing help; T14 checks publication completeness before release.

## 3.1 Search coverage requirement

Follow ADMIN_SEARCH_AND_DISCOVERY.md. Every new or renamed merchant setting/module/page/report must update its typed searchable registry entry (stable ID, exact label, synonyms, allowlisted route/section/field anchor, feature key, help ID) or justify why it is intentionally excluded. Test direct navigation, focus, entitlement and help mapping; CI validates registry coverage as code emerges. Update merchant/FIND_SETTINGS.md for new search journeys.

Every widget element/tag, style or design mode change updates docs/merchant/WIDGET_TEMPLATE_BUILDER.md with exact tag meaning, plan, default/options, missing-data behavior, save/preview and reset; keep typed token/search registries aligned. No merchant code injection instructions.

Phase 2 P2-04 adds merchant/SMART_MERCHANDISING.md; verify business goal labels, threshold defaults, cost permission, missing-data fallback, plan and reset instructions in the same change. Hide draft guide from live Help Center.

P2-05 requires merchant/CAMPAIGNS.md with verified schedule/timezone, overlap, targeting, template override, plan limits, pause/cancel, expiry restoration and attribution instructions; update registry and release notes when actually shipped.

P2-03A requires merchant/SMART_BUNDLES.md: exact group/quantity settings, Shopify eligibility, discount conditions, publication state, actual cart/checkout verification, pause/reconciliation, plan caps and troubleshooting. Update search registry and release notes when shipped.

P3-03 requires merchant/CUSTOMER_AUDIENCES.md with verified audience definitions, unknown/consent fallback, rules, plan caps, assignment, aggregate reporting and pause/deletion instructions. Update search and release notes after verified release.

## 4. Automated and manual checks

- CI: Markdown links and known guide/anchor IDs resolve; no duplicate guide IDs; manifest publication state valid; published guides require verification evidence; check setting registry IDs covered by guide mappings as application schemas emerge.
- Unit/integration: Help route rejects path traversal/unknown IDs and unsafe links; draft/hidden feature docs excluded from production index; locked features show correct plans; no secrets or raw merchant/shopper data in help; context links resolve.
- Manual: follow merchant setup/configure/save/undo flow on supported dev store, verify labels, actual defaults, validation and plan behavior. Real screenshots only if safe. Ensure guidance for missing data/consent, unsupported placements and quota; no instructions to bypass rules.
- Release: compare change diff to settings schema/plan catalog, update help/release notes in same PR, owner/reviewer verifies sensitive policies, support coverage and known limitations. No complete documentation claim when app is still planning-only.

## 5. New improvements added to MVP scope (bounded)

A. Contextual settings help and searchable Help Center: T12/T14.
B. Read-only widget health check and setup diagnostics: T12. Checks eligible context, configuration, catalog/plan/fallback and placement when verifiable. Never fabricates detection, sends shopper events or mutates cart/theme. Provide safe actionable reason codes and link to relevant guide.
C. App health summary and sanitized support reference: T12–T14. Tenant-safe status from existing jobs/entitlements; no new shopper tracking; no raw logs exposed. Support reference access restricted to approved operators with retention.
D. Merchant release notes and settings coverage checks: each task / T14. No new external AI dependency.
E. Optional future feedback, multilingual help and guided tours after MVP if justified; no forced tours, no unapproved tracking.

No change to core product algorithms, pricing, Shopify approval requirements or external provider defaults. Guides and improvements are design only; implementation tasks remain unchecked.
