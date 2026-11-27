# AI provider strategy — local recommendation engine, managed OpenAI, optional future BYOK

Status: design. Owner asked whether store owners need to supply API keys. Default decision: **no OpenAI API required for MVP and no merchant API key required.** Developer-managed OpenAI API is recommended for optional advanced AI after implementation, cost testing, owner approval and data-use review. BYOK deferred. No provider account, key or paid API call has been configured.

## 1. Recommendation engine modes

| Mode | Plan / stage | Execution | Credential |
|---|---|---|---|
| Local catalog heuristic | All MVP | PostgreSQL + TypeScript; similarity, related, recent/popular | None |
| Local hybrid ranking | Pro/Pro Max MVP | Behaviour, co-purchase, compatibility, weighted ranking | None |
| Managed semantic product matching | Proposed Pro Max Phase 2 | Server-side product embeddings + pgvector | Developer's OpenAI project/service-account key |
| Managed catalog enrichment/merchant insights | Optional Pro Max later | Structured catalog-only model output or safe aggregate insight, separately reviewed | Developer-managed key |
| Bring your own key (BYOK) | Deferred optional feature, not required | Tenant-specific provider adapter if approved | Merchant's own API project key |

ChatGPT subscription is separate from API usage. App owner pays API provider for managed usage; include measured API budget in approved Shopify subscription economics. Do not expose shared key to store owners, pass it to frontend or require them to subscribe to ChatGPT. Do not make model calls for every shopper view, recommendation or add-to-cart. Local deterministic ranker is always the core and fallback. No external model is needed for tracking, FBT, upsell, analytics arithmetic, UI or rule-based suggestions.

## 2. Managed provider architecture

Future app/modules/ai/:
- provider.server.ts: interface embedProducts, optional structured enrichment; fake provider for tests.
- openai-provider.server.ts: official SDK, configured model, timeout and rate limits, server only.
- ai-policy.server.ts: plan + release flag + merchant opt-in + data-use approval + tenant budget gate.
- product-text.server.ts: sanitize canonical catalog-only fields, length cap, content hash.
- embedding.repository.server.ts: shop-scoped pgvector, model version, content hash, dimensions, status.
- ai-jobs.server.ts: durable batched background job, dedupe, retry/backoff, budget reservation.
- ai-usage.server.ts: tokens/requests/estimated actual costs, quota and audit.
No implementation during T01–T14 except optional disabled status UI and interface if needed; do not install SDK or require OPENAI_API_KEY for MVP build.

Server secret manager env OPENAI_API_KEY, OPENAI_EMBEDDING_MODEL, AI_PROVIDER_ENABLED=false, AI_GLOBAL_MONTHLY_BUDGET_USD, AI_PER_SHOP_BUDGET_USD (set approved values before enabling). Use restricted project/service-account key, separate dev/staging/prod projects, rotation, access logs and least privilege. Never use organization admin key for inference. Never log or include key in Shopify settings, Liquid, JS, API responses, repository, prompts or support diagnostics. Missing key/provider disabled -> local mode, not app startup failure. Only approved operator can switch global flags, models, budgets or secrets, outside merchant UI.

Flow: catalog change -> canonical safe text/title/category/approved attributes -> content hash -> tenant-scoped embedding cache check -> approved budget reservation -> batch embedding API request -> validate dimensions/model -> persist pgvector -> local similarity retrieval + hybrid ranking. Precompute async, never block page. Re-embed only content/model change. Product deletion removes vectors and jobs, uninstall/redaction appropriate derived data. No cross-tenant pooling even for identical products. Semantic similarity does not prove compatibility.

## 3. Data policy and model safety

Only send sanitized approved catalog data; do not send raw customer behaviour, visitor IDs, search queries, orders/addresses, customer profiles, secrets, protected data or free-form merchant logs. Catalog descriptions can contain PII or prompt injection; strip HTML, apply allowed fields/length and sensitive-content screening, treat text as data, reject unsafe content. Do not let an LLM call Shopify APIs, change prices, publish widgets, send notifications or execute instructions embedded in product descriptions. If enrichment later, constrain output to schema/allowed values, ground in actual catalog, validate and require merchant confirmation for material changes. No invented product compatibility.

Review Shopify API terms, protected data and vendor/subprocessor disclosures, merchant agreements, applicable privacy law and OpenAI data controls before activation; obtain required permissions and opt-in where appropriate. API data is not used for model training by default unless opted in, but retention/abuse monitoring and endpoint-specific storage still need review; do not claim zero retention. Disable provider data-sharing opt-ins unless expressly approved. Maintain data flow and deletion policy, region/retention decisions, vendor contract review. If disclosure/approval unavailable, keep external AI off. No use of personal shopper data in external AI for this design.

## 4. Cost controls and subscription economics

App provider cost is separate from merchant Shopify subscription. Model/price not pinned in planning: verify current model availability, dimensions, input/output token pricing and billing when implementing P2-01. Formula embedding cost = billable input tokens / 1,000,000 × current price per million tokens; for generation add output tokens × corresponding rate and other applicable charges. Example workload only: 1,000 products × 300 tokens = 300,000 input tokens for initial embedding, then only changed products; not a dollar quote. Budget separately for database/vector indexes, workers, provider overhead, support and retries.

Set approved hard application-side caps per tenant and global/monthly, token/request ceilings per job, concurrency, backoff for 429/transient errors, circuit breaker, no unlimited retries. Reserve estimated worst-case cost atomically before call, reconcile actual usage if provider returns it; unknown outcome treated conservatively, expire/reconcile reservations. Provider dashboard budgets may be alerts rather than hard limits; do not rely on them alone. Stop jobs at budget, local fallback still serves within Shopify plan limits. No automatic overage fee or paid upgrade. Separate provider allowance from recommendation-request quota. Show merchant only feature readiness and included usage if relevant, not shared key or internal global spend. Proposed Pro Max $29.99 price does not yet guarantee external API entitlement; launch with custom local ranking until cost/approval validated. Add explicit allowance to SUBSCRIPTION_PLANS.md before advertising managed AI.

Future logical tables ai_usage_daily (shop_id, day, provider/model, purpose, input_tokens, output_tokens, calls, estimated_cost_decimal, currency), ai_job_reservations (tenant/idempotency, estimated cost, state, expiry), ai_provider_configs (tenant mode, consent/disclosure version, status, secret reference only if BYOK added). Composite tenant keys, sanitized metadata, no raw model payload logs. Operator dashboard global health/usage/kill switch separate from merchant routes, RBAC, audit; no merchant access to other shops or provider credentials.

## 5. Merchant AI Settings UI

MVP show read-only "Built-in recommendation engine — no API key required", strategy descriptions, data readiness (catalog/orders/tracking), last recompute, optional safe rerun, and custom weights Pro Max. Free/Pro custom weights disabled and labeled Pro Max. External AI controls hidden until implemented and platform/provider ready. Do not show nonfunctional "Connect ChatGPT" or ask for keys.

Phase 2 eligible Pro Max: "Enhanced semantic matching" toggle, explain catalog data sent to named provider, included limits, current model/version (read-only), processing status, last sync, failure/fallback, disable control, consent record, on-demand recompute within allowance. Merchant need not provide key. On disable stop new jobs and use local fallback, apply vector retention/deletion policy. No misleading AI quality guarantee.

Optional future BYOK only after explicit separate approval: merchant selects provider, enters restricted key in write-only authenticated form, server tests permitted capability, stores encrypted tenant-scoped secret in secret manager with rotation/revoke, returns masked status only; never echo or log key. Separate project access and billing responsibility clear; no charge to our provider on BYOK failure unless merchant explicitly chooses approved managed mode. Shopify plan entitlements remain; BYOK does not unlock Pro Max for Free or bypass quotas. Review Shopify billing/UX and OpenAI key terms before offering. Default disabled.

## 6. Tests / milestones

T11 local ranking tests must run with no API key and network disabled. T12 AI settings no secret input or unsupported feature. T13 plan gating with mocked provider status. P2-01 provider ADR and data approval, fake SDK unit tests, content hash/dedup/model dimension, tenant scope, budget race, key missing/rotation, timeout/429, malicious product text, sensitive data rejection, deletion, fallback, cost/load test, real API test only when owner authorizes test credentials and budget. Do not claim model connected without real verification.

References (checked 2026-11-27): https://developers.openai.com/api/docs/guides/api-keys ; https://developers.openai.com/api/docs/guides/your-data ; https://developers.openai.com/api/reference/overview ; https://platform.openai.com/pricing/ ; https://shopify.dev/docs/apps/build/security/credentials-and-data/collect-only-the-data-you-need ; https://shopify.dev/docs/apps/launch/protected-customer-data .
