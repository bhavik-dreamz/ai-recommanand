# Step 5 — Customer Activity Tracking System

Status: implementation specification; no code or live dev-store tests yet. Prerequisites: T01–T04 in TASKS.md. This document covers tracking only, not recommendation model training.

## 5.1 Goal and scope

Capture permitted storefront activity for both guests and known customers, with reliable shop isolation, privacy controls and duplicate handling. Store enough signals to support recently viewed products, preferences, co-view relationships, cart relevance and eventual recommendation attribution. Default to anonymous/pseudonymous browsing; never require login.

MVP: Shopify Online Store app pixel plus authenticated order webhooks. Theme widget custom events are defined now and implemented when widgets exist. Checkout signals are best-effort; confirmed purchases come from Shopify server-side order data. Customer account and non-online-store surfaces are deferred.

```mermaid
sequenceDiagram
  participant V as Visitor
  participant P as Shopify app pixel
  participant I as Ingestion route
  participant D as PostgreSQL
  participant W as Worker
  V->>P: Product interaction
  P->>P: Check permissions and normalize
  P->>I: Bounded event envelope
  I->>I: Resolve installation, validate, rate limit
  I->>D: Atomic dedupe and persist
  I-->>P: Accepted / duplicate
  W->>D: Aggregate eligible events
```

## 5.2 Step A — Scaffold and install the pixel (T05)

From the scaffolded app root, verify Shopify CLI help and generate a Web Pixel app extension:

```sh
shopify app generate extension --template web_pixel --name recommendation-pixel
shopify app dev
```

Preserve generated extension UID and strict runtime. Add the documented pixel scopes to existing scope configuration, do not replace existing scopes blindly: write_pixels and read_customer_events; add read_pixels if required to query existing pixel state. Check current access-scope and protected data requirements; obtain approval before collecting protected data in production.

Set explicit privacy purposes in extension TOML. Proposed conservative MVP: analytics AND preferences required; no advertising or sale/sharing. Reassess if business use changes.

```toml
[customer_privacy]
analytics = true
marketing = false
preferences = true
sale_of_data = "disabled"
```

Settings fields are generated/declared according to the selected extension schema. Use string fields for endpoint, installation identifier and scoped ingestion capability. These are browser-visible, not secrets. Do not place Shopify access tokens, signing keys or merchant credentials in pixel settings.

Implement an authenticated merchant action and idempotent provisioning service:
1. Resolve installed shop from verified admin context.
2. Verify merchant explicitly enabled tracking and the permissions/scopes are available.
3. Query existing WebPixel state; create with webPixelCreate if absent, update with webPixelUpdate if settings changed. Check GraphQL errors and userErrors.
4. Store pixel ID, provisioning status and last error (sanitized). Use shop-level lock to avoid duplicate provisioning.
5. Merchant disables tracking -> immediately block ingestion server-side, deactivate/delete pixel with supported API, invalidate capability and clear personalization cache. Retry failed deactivation without re-enabling ingestion.
6. Verify Connected state in development store Settings > Customer events. Record actual API version and test evidence.

## 5.3 Step B — Event allowlist and payload mapping (T06)

Subscribe only to needed standard events with the Web Pixels extension SDK; do not forward entire events or use all_events as the collector. Verify event shapes in installed typings and Shopify references. Map into our versioned internal names.

| Shopify standard event | Internal type | Allowed business fields |
|---|---|---|
| product_viewed | PRODUCT_VIEWED | product GID, variant GID if present |
| collection_viewed | COLLECTION_VIEWED | collection GID |
| search_submitted | SEARCH_SUBMITTED | sanitized bounded query or catalog-derived keywords; omit if unsafe |
| product_added_to_cart | CART_ADDED | product/variant GID, quantity |
| product_removed_from_cart | CART_REMOVED | product/variant GID, quantity |
| cart_viewed | CART_VIEWED | optional bounded product IDs, no cart token |
| checkout_started | CHECKOUT_STARTED | minimal product context if approved |
| checkout_completed | CHECKOUT_COMPLETED | order GID if available and approved, no contact or payment fields |
| page_viewed | PAGE_VIEWED | optional approved page category only; off by default |

Use event.id for idempotency, event.clientId as a pseudonymous source identifier, event.timestamp as observed event time. Do not assume identifiers are stable across browsers, devices, consent resets or surfaces. Shopify API field types can change; build explicit per-event adapters. Resolve product and variant IDs from documented fields or existing catalog; reject ambiguous mapping. Limit custom widget event names to app-owned namespace, e.g. ai_recommendations:impression and ai_recommendations:click; include a server-issued recommendation item reference and product ID only. Custom events are not private channels: no secrets or customer identifiers in them.

Do not collect full URL/referrer, query strings from URL, email, phone, name, address, checkout/payment tokens, IP in app telemetry, user agent fingerprint, raw DOM, or complete checkout objects. Use search sanitization (length cap, strip contact-like strings; fail closed on suspicious content). Prefer derived catalog/category keywords to storing arbitrary search terms.

## 5.4 Step C — Consent and identity (T06–T07)

Read init.customerPrivacy on pixel initialization. Subscribe to visitorConsentCollected and update the snapshot. Require analyticsProcessingAllowed and preferencesProcessingAllowed for the proposed collector; absent or false -> do not send, queue or retain new events. Shopify also enforces the pixel's declared privacy purposes. Do not bypass this via theme code or local storage.

On withdrawal, stop collection, drop pending local data, stop personalized output and initiate the approved unlink/deletion or retention handling. Implement consent withdrawal on supported storefront privacy integration as needed; do not rely exclusively on a final pixel request (it may fail). A consent snapshot sent by the client is not independently verified proof of consent. Server checks merchant enablement and stored restrictions; use short-lived personalized contexts and fail closed when the current request lacks permitted context. Contextual recommendations remain available.

Identity design:
- Use HMAC(server-side tenant-specific derivation key, canonical shop ID + clientId) for stored visitor_key. Raw clientId is processed transiently; no raw value in logs.
- Unique (shop_id, visitor_key). Same clientId in different stores yields different keys. Plan key rotation and erasure lookup before production.
- Never use old Shopify tracking cookies, fingerprinting, IP or device matching. Do not generate a tracking identifier when consent is missing.
- Guest MVP: keep customer_id null. Link to a customer only after a trusted Shopify identity signal (e.g. verified logged_in_customer_id in a signed app proxy request), with current consent and a carefully tested visitor binding. A proxy signature alone does not prove ownership of an arbitrary clientId. Defer persistent linking until a reviewed binding design and approved access exist.
- Start a server session on first accepted event. Proposed timeout: 30 minutes inactivity. Use server receipt time for session decisions and monotonic last_activity_at; retain bounded client occurred_at separately. Serialize session creation per visitor (row lock or equivalent) to avoid parallel duplicates. Late events must not reopen old sessions or move last_activity_at backwards.
- Cross-device identity merging is out of MVP scope. If browser identifiers are unavailable, do not invent a persistent identity.

## 5.5 Step D — Transport and ingestion contract (T07)

POST /api/pixel/events (logical route, map to generated framework). The Shopify pixel runs in a sandbox, not an authenticated admin session. Design a separate, write-only endpoint. Shopify does not provide an intrinsic server-verifiable signature for each browser pixel event. A proposed signed installation capability contains issuer, audience=event-ingest, tenant/installation ID, key version, expiration; verify signature and active installation, rotate/revoke it, store no signing key in extension settings. It is **publicly observable/replayable** and limits tenant routing, not genuine event authenticity or individual identity. Rate limit per capability/install and globally, monitor abuse; never let it authorize data reads, billing or order writes. If Shopify's review or actual dev-store transport cannot support the design, stop and record the blocker; prefer a verified app proxy where supported, not a trust downgrade.

For theme widget traffic use Shopify's signed app proxy (verified with authenticate.public.appProxy). Do not assume app proxy works across checkout or pixel sandbox surfaces. Dev-store spike must test HTTPS, sandbox fetch, CORS/preflight, cross-origin custom storefront domain, configured network access, browser restrictions, ad blockers, and expiry/rotation. CORS and Origin checks are not authentication. Avoid cookies for cross-origin pixel ingestion. Declare required external hosts in Shopify app configuration per current rules.

Illustrative JSON (fake values):

```json
{
  "schemaVersion": 1,
  "events": [
    {
      "sourceEventId": "example-event-001",
      "clientId": "example-pseudonymous-id",
      "type": "PRODUCT_VIEWED",
      "occurredAt": "2026-11-27T09:30:00.000Z",
      "consent": {"analytics": true, "preferences": true},
      "productGid": "gid://shopify/Product/10001",
      "variantGid": "gid://shopify/ProductVariant/20001"
    }
  ]
}
```

Send capability using an approved transport (prefer a header if sandbox/CORS allows; never URL query or logs). No shop_id or customer_id accepted in body. Server derives tenant from verified capability; scope all lookups. Use fetch with keepalive for small payloads where supported. Do not delay rendering or checkout for delivery. Prefer small immediate sends; batching is optional and in-memory only initially. Bound retries to transient errors (at most two retries with jitter and while consent remains valid). No infinite queue or local-storage backlog. If expired, stop and await newly provisioned settings, do not self-issue a new credential.

Proposed bounds: 20 events and 32 KiB body per request, source ID/client ID 128 characters initially (verify platform length), query 128 characters, quantity 1–1000, timestamps within 24 hours of server time and not over 5 minutes in future; adjust with measured real payloads. Validate known event-specific fields and schemaVersion. Reject unknown fields and wrong-tenant product references. Unknown catalog product may be stored as unresolved GID when appropriate, never linked to a different shop. Return compact per-event statuses, no sensitive payloads.

| Status | Meaning |
|---|---|
| 200 | Persisted and/or already processed; per-event accepted/duplicate/rejected status |
| 400 | Malformed or unsupported envelope |
| 401/403 | Missing/invalid capability, disabled or inactive installation |
| 413 | Body too large |
| 429 | Rate limited |
| 503 | Temporary storage/service failure; limited retry |

For a valid batch, validate individual events and return bounded statuses; only acknowledge after transaction commits. Log counts and reason codes, not raw inputs. Set no-store on responses. Enforce HTTP method and content type.

## 5.6 Step E — Persistence, deduplication and processing (T07)

Implement minimum Prisma models incrementally, consistent with Step 4: shops, shop_settings, products/variants (catalog task), visitors, visitor_sessions, customer_events. Additional proposed fields: shop_settings.pixel_id, pixel_status, capability_version; customer_events.received_at, schema_version, product_gid/variant_gid when unresolved. Add restricted consent state metadata, not a raw consent history dump. Store no raw client identifier. Keep customer_id nullable and defer customer profile until required.

Transaction for each eligible event:
1. Assert active tenant and merchant tracking allowed; validate consent gate.
2. Resolve visitor by tenant-scoped HMAC key and upsert, lock visitor for session resolution.
3. Resolve catalog IDs under same tenant; validate variant belongs to product.
4. Deduplicate by unique (shop_id, source_event_id), with namespace if multiple event producers share ID space. Create event and update session only for a newly inserted event.
5. Commit, return status. A duplicate cannot increase counts or refresh session. Handle concurrent uniqueness conflicts by retrying or returning duplicate without side effects.
6. Worker processes durable cursor/job and updates aggregates idempotently; do not execute recommendation calculations in request.

Indexes: UNIQUE(shop_id, visitor_key); UNIQUE(shop_id, source_event_id); INDEX(shop_id, visitor_id, occurred_at DESC); INDEX(shop_id, event_type, occurred_at); INDEX(shop_id, visitor_id, last_activity_at). Enforce tenant-consistent FKs for visitor/session/product/variant. Avoid over-indexing; measure queries.

Initial recommendation signal interpretation (not final scoring):
- Product view: weak interest; capped repeated views.
- Search: explicit intent if safe query matches catalog.
- Cart add: stronger intent.
- Cart remove: reduce current cart affinity, not necessarily product dislike.
- Purchase: suppress unnecessary repeat suggestions; complementary opportunities. Reconcile against verified orders first.

No purchase revenue from unverified pixel. Verified orders and line items are the authoritative input, even when checkout_completed never fires. Use explicit attribution windows later; do not double count order events and pixel events.

## 5.7 Step F — Privacy lifecycle and operations (T08)

Merchant controls: enable/disable tracking, personalization toggle, pixel status, last successful ingestion, retention setting, aggregate event count and error rate. Do not show a raw customer activity feed with unnecessary identifiers.

Proposed raw event retention: 90 days maximum initially, subject to legal, merchant and platform requirements; use shorter period if appropriate. Schedule batched deletions and aggregate only when permitted. Delete/unlink derived visitor/session data, preferences, recommendation items/events and caches as applicable. Document backup expiry and re-deletion after restore.

Implement authenticated mandatory compliance webhook handlers (customers/data_request, customers/redact, shop/redact) plus app/uninstalled; handle duplicate deliveries and durable processing. On uninstall stop ingestion, revoke capability, cancel shop jobs and prevent data access; follow applicable deletion requirements. Keep only minimal operational audit metadata as permitted. Design a way to locate customer-linked records without storing direct personal information; anonymous records without a lawful linkage cannot be arbitrarily assigned to a person. Never claim compliance solely because these docs exist.

Metrics: accepted/duplicate/rejected counts, error rates, latency, queue lag, retention job health, pixel provisioning status; use tenant-safe labels and avoid visitor IDs. Define caps/alerting and degradation during overload.

## 5.8 Step G — Testing and acceptance (T09)

| Test | Expected result |
|---|---|
| Pixel installed twice | One configured pixel, no duplicate subscriptions |
| Before consent or after withdrawal | No new tracked activity or personalized output |
| Guest views product | One correctly mapped tenant-scoped event |
| Same event twice concurrently | One event, no duplicate session/aggregate effects |
| Same clientId in shops A and B | Separate visitor keys and records |
| Shop A capability + shop B product | Reject or unresolved safely; never link cross-tenant |
| Forged/expired/revoked capability | Rejected; no write |
| Valid public capability reused | Bounded by dedupe/rate limit; never grants reads or identity |
| Forged customer identity | Not linked |
| 30-minute inactivity boundary | New session only after configured timeout |
| Unknown fields, large payload, invalid type/time | Rejected without raw payload logs |
| Checkout pixel blocked | Verified order still synchronizes |
| Network offline/ad blocker | Storefront continues; bounded retries/no hidden tracking |
| Uninstall/merchant disable | Ingestion disabled, keys revoked, jobs/cache controlled |
| Redaction request + restore | Related permitted data removed and cleanup reapplied |

Unit tests: event mappers, validation, privacy gate, ID derivation, session boundary, capability expiry, error classification. Integration tests with disposable PostgreSQL: transaction/dedup races, tenant constraints, jobs, retention. Manual/E2E on two development stores: pixel connection, actual consent banner, guest flow, cart, supported checkout, browser/network behavior and authenticated webhooks.

Done only when implementation builds, tests pass, live acceptance evidence is recorded, privacy and security review blockers are resolved. If no dev store or credentials, mark live tests pending; do not mark the task complete.

## 5.9 Official implementation references

- Build/activate pixels: https://shopify.dev/docs/apps/build/marketing/build-web-pixels
- Events: https://shopify.dev/docs/api/web-pixels-api/standard-events
- Privacy: https://shopify.dev/docs/api/web-pixels-api/pixel-privacy
- SDK API: https://shopify.dev/docs/api/web-pixels-api/standard-api
- Custom events: https://shopify.dev/docs/api/web-pixels-api/emitting-data
- GraphQL mutation: https://shopify.dev/docs/api/admin-graphql/latest/mutations/webPixelCreate
- Access scopes: https://shopify.dev/docs/api/usage/access-scopes
- Proxy auth: https://shopify.dev/docs/apps/build/online-store/app-proxies/authenticate-app-proxies
- Network access: https://shopify.dev/docs/apps/build/security/storefront/declare-network-access
- Protected customer data: https://shopify.dev/docs/apps/launch/protected-customer-data
- Mandatory privacy webhooks: https://shopify.dev/docs/apps/build/compliance/privacy-law-compliance

Reviewed public reference material on 2026-11-27; verify exact API version, app review rules, SDK fields and sandbox behavior before implementation. The proposed signed capability transport, retention and session timeout are design choices, not Shopify-mandated defaults.
