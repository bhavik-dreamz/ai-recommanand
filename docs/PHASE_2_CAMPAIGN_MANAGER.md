# Phase 2 — Smart Recommendation Campaign Manager (P2-05)

Status: owner-approved Phase 2 scope; implementation pending. Do not implement in MVP or advertise as available. No OpenAI API required. Plan allocation, caps and configuration defaults are proposed, subject to commercial approval and tests.

## 1. Objective and dependencies

Let merchants schedule temporary recommendation strategies, product targeting and safe widget design overrides for existing app blocks, without modifying their permanent widget configuration, storefront theme files, product prices or discounts.

Depends on T11 ranking, T12 widget/template builder, T13 verified entitlements and analytics, T14 MVP release readiness. P2-04 is required only for campaigns using Smart Merchandising goals; ordinary campaigns can work independently. P2-03 is needed only for experimental causal uplift claims. No external AI or embeddings dependency.

## 2. Campaign types and entitlements

| Type | Proposed minimum plan | Behavior |
|---|---|---|
| Seasonal / holiday | Pro | Date-bounded collection, related or gift product recommendations |
| Flash sale | Pro | Promote products with currently verified applicable discount; no price mutation |
| Collection promotion | Pro | Restrict or boost relevant products from selected collections |
| New arrivals | Pro | Recent products using validated creation date; P2-04 when using its optimization goal |
| Clearance | Pro | Relevant eligible stock using approved thresholds and fresh inventory; P2-04 |
| Gift combinations / cart upsell | Pro | Compatible or complementary recommendations; actual cart context |
| Recurring weekend or weekly | Pro Max | Timezone-aware weekly schedule |
| Returning visitor | Pro Max | Only when existing consented visitor context supports classification |
| First-time visitor | Pro Max | Only when valid context supports classification; otherwise unknown, contextual fallback |

Proposed concurrent active/scheduled campaign configurations: Free 0, Pro 5, Pro Max 25. Count enabled configurations in SCHEDULED or ACTIVE state together; draft/paused/completed records do not consume an active slot. Enforce transactionally at activation and resume. Existing widget, rule, product count and monthly request/event quotas still apply. Campaigns do not create extra widget slots or bypass strategy/template permissions. Pro includes one-time scheduling, basic priority, safe campaign-specific design and basic reports; Pro Max adds recurring schedules, audience targeting, advanced priorities and report comparison. Advanced audience targeting never implies permission to identify shoppers without consent. No automatic upgrades or new fees.

## 3. Merchant configuration UX

Path: Recommendations > Campaigns. Hide until shipped and enabled. Show list with name, type, status, local start/end, target widgets, effective plan, conflicts and performance. Actions: create, edit draft, duplicate to draft, preview, schedule, pause, resume, cancel and archive completed records. Confirm destructive operations. Do not allow delete of reporting evidence outside retention/privacy policy. Show upcoming campaigns and current effective configuration on widget detail.

Wizard:
1. Basics: name (1–100 chars), goal/type, optional internal notes (plain text), eligible existing widget(s).
2. Products & strategy: select eligible strategy, collections/products, exclusions, merchandising goal if installed, fallback.
3. Audience & placement: all visitors default; Pro Max may select supported visitor segment. Select existing widget placement and eligible market context if available; no unsupported checkout targets.
4. Design: inherit permanent design by default; optionally override heading and validated template configuration using the existing visual/advanced structured component builder. No raw HTML/JS/CSS/Liquid. Preview desktop/mobile with synthetic or real eligible sample products; no shopper analytics or cart mutations.
5. Schedule: start/end local date and time, explicit IANA timezone (default shop timezone), one-time or allowed weekly recurrence; priority (1–10, default 5), conflict preview.
6. Review and schedule: show exact local and UTC boundaries, effective plan/usage, potential overlap, fallback, and what happens at expiry. Explicit confirmation required; save draft if prerequisites absent.

Defaults: draft, all visitors, inherit design/strategy unless changed, priority 5, no recurrence, no automatic price change, restore normal recommendations always. A merchant may choose hide-on-empty instead of normal fallback where meaningful; campaign end always restores baseline, not another saved snapshot. Settings are versioned, validated and searchable.

## 4. Scheduling and conflict resolution

Use half-open intervals [start_at, end_at), UTC instants plus original local timezone and schedule definition. End must be after start, future end required for activation; default no indefinite campaign. Proposed max single interval 90 days; recurring weekly window bounded by explicit end date and max 90-day horizon initially. Validate local times with IANA timezone library, reject nonexistent DST times; require explicit choice for ambiguous repeated local times. Shop timezone changes do not silently shift saved campaign. Show resulting UTC schedule before save. Revalidate after edits; changes to active campaign create new immutable version effective on save with clear confirmation.

Eligibility at each recommendation request: installed active tenant, verified plan, campaign enabled/current interval, target widget eligible, current request placement/market/audience match, strategy permitted, quota and data/consent gates. Never rely on browser clock or scheduled worker alone. Worker materializes upcoming intervals and updates status/invalidates caches idempotently; request-time authoritative server checks prevent late activation or stale campaigns after end. On worker outage, evaluate bounded current schedule or safely fall back to permanent widget. No unsafe late catch-up. Use UTC boundary and test exact equality.

Overlapping candidates: one winning eligible campaign per widget/context, no unbounded stacking. Sort priority descending, then most recent explicit published version effective time, then stable campaign ID ascending. Show overlap warnings and winner preview before scheduling. Pro basic priority 1–10; Pro Max advanced targeting/priority rules may include specificity only if documented as a deterministic extension, never surprise precedence. Permanent widget rules and hard exclusions/eligibility always win; campaign restrictions further narrow where applicable. If winning campaign yields no eligible candidates or fails prerequisite, use configured normal fallback/hide; do not silently run a lower-priority campaign unless a separately approved explicit policy exists. Campaign end, pause, downgrade or cancellation re-evaluates remaining eligible campaigns; if none, use current permanent widget settings. Do not rewrite base widget configuration.

## 5. Data, jobs and rendering

Proposed modules app/modules/campaigns/ with schema, schedule, resolver, entitlement service, repository, admin routes and worker. Add tenant-scoped tables:
- campaigns (shop_id, id, name, status, current_version_id, enabled, created_at, updated_at);
- campaign_versions (shop_id, campaign_id, version, type, strategy_override, targeting_json, template_override_json, priority, timezone, local_schedule_json, start_at, end_at, effective_at, created_by permitted admin ID if available);
- campaign_widgets (shop_id, campaign_id, widget_id), unique relationship and composite tenant FKs;
- campaign_intervals (shop_id, campaign_version_id, start_at, end_at, generation), bounded recurrence materialization, idempotent keys;
- campaign_daily (shop_id, campaign_id, campaign_version_id, date, widget_id, currency, aggregate metrics and completeness).

Add indexes on tenant, widget, active interval boundaries, version and aggregate date. Reuse existing event/item attribution references with optional campaign/version dimensions; do not duplicate shopper records. Separate status DRAFT/SCHEDULED/ACTIVE/PAUSED/COMPLETED/CANCELLED/ARCHIVED from time-derived effective eligibility. Optimistic config version and transactionally enforced cap. Scheduled jobs carry tenant+campaign+version+boundary idempotency keys, recheck current eligibility before work. Uninstall revokes jobs and data access; retention/redaction applies to linked analytics. Cache includes campaign version and eligibility context, TTL capped at next relevant schedule boundary; purge on pause/cancel/plan/rule/consent/catalog changes. No shared personalized cache.

Campaign resolution precedes candidate generation; reuse existing ranking and trusted renderer. Only validated configuration overrides allowed, no arbitrary executable code or direct theme edits. No campaign can change prices, create discounts, auto-add items, send unsolicited shopper messages or bypass product compatibility. Discount claims require actual localized current variant price and compare-at data. Existing placement rules apply; campaign does not install a theme block. Audience unknown => all-visitors eligible campaign or normal contextual result, never infer identity, fingerprint or treat missing history as first-time proof.

## 6. Analytics

Show per-campaign/version/widget impressions, accepted clicks, CTR, eligible cart signals, attributed orders/units and verified net line revenue by currency where reliable. Use existing consent gates, deduplication and quota. Signed item references include campaign/version when applicable, with no customer data exposed. Capture campaign at recommendation exposure/click, not infer from order time. Existing attribution window and winning-click policy apply across campaigns; do not count the same line in several campaigns. Orders after campaign ends may be attributed to valid earlier click within defined window; mark recent cohorts incomplete. Reconcile refunds/cancellations. Do not credit baseline fallback to campaign as actual campaign performance; report fallback count separately. No invented revenue or causal uplift. Pro basic campaign overview; Pro Max period/campaign comparison and advanced aggregate filters, subject to reporting caps. Required data access/privacy remains free.

## 7. Acceptance and documentation

Test timezones, DST ambiguity/nonexistence, UTC boundary, weekly recurrence and end horizon, worker restart/lag, duplicate jobs, overlapping priorities and tie-break, pause/resume, active edit, downgrade, concurrent activation caps, cross-tenant widgets/collections, stale cache, plan and quota checks, no consent/unknown audience, missing data, empty fallback, real price/discount and compatibility, template XSS rejection, no price/theme/cart mutation, analytics dedup and attribution after expiry, refund reconciliation, UI accessibility and direct search/help links. Run two-store dev tests and record actual results. No deployment or release until approved.

Search aliases: campaigns, schedule, holiday, seasonal, flash sale, weekend, clearance, priority, promotion. Register exact setting anchors, plan gates, merchant help and hidden-until-release state. Merchant guide: docs/merchant/CAMPAIGNS.md. Update actual labels/defaults/screenshots and release notes in same change. Task remains unchecked until implementation and verification.
