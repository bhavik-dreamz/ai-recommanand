# Smart Customer Segmentation — configure recommendation audiences

Status: planned Phase 3; not available at MVP or Phase 2 launch. Proposed Pro/Pro Max access. Verify actual labels, screenshots, permissions and defaults before publication.

## Create an audience

1. Open Recommendations > Audiences or search for segmentation, VIP, returning visitors or customer interests.
2. Select Create audience and choose an eligible preset or Pro Max custom audience.
3. Review data readiness, permissions, known history and privacy requirements.
4. Configure approved conditions and lookback. For example, repeat buyers with at least two eligible orders within 90 days.
5. Select an existing widget and eligible recommendation strategy. Set priority; optional eligible campaign association requires Campaign Manager.
6. Preview aggregate size and sample recommendations, inspect overlap and fallback. Missing information may show unavailable.
7. Save draft or confirm activation. Verify widget behavior using a permitted test context and review actual reports when available.

| Setting | Proposed default | Effect |
|---|---|---|
| Audience type | Preset | Choose eligible commerce/interest group |
| Lookback | 30 days | Bounded by actual available history |
| Repeat order threshold | 2 | Eligible completed order count |
| Interest evidence | 3 meaningful events | Avoid weak classification |
| Spend threshold | Merchant-defined currency | Pro Max VIP rule; not customer wealth |
| Custom conditions | AND | Pro Max bounded rule groups |
| Priority | 5 of 10 | Highest eligible audience wins |
| Assignment | None | Choose widget or eligible campaign |
| Status | Draft | No targeting until activated |
| Fallback | Contextual recommendations | Used when identity, consent or evidence is missing |

Proposed enabled audience caps: Free 0, Pro 5, Pro Max 25. Pro preset groups, Pro Max custom conditions and advanced reports. No OpenAI API key required. Existing quotas apply. Prices/limits subject to approval.

## Privacy and reports

A new observed visitor is not necessarily a first-ever visitor. Customer purchase audiences require verified eligible identity, permissions and enough order history; unknown history does not prove no purchases. Consent is required for applicable tracking/personalization. Non-consenting or unknown shoppers receive contextual recommendations. No customer data is sent to external AI or advertising services by this feature. Do not use audiences for sensitive characteristics, inferred financial distress or discriminatory pricing.

Reports are aggregate and may suppress small groups. Audiences can overlap; do not sum them as unique customers. Revenue appears only with verified attribution and data coverage. No guaranteed performance increase.

## Edit, pause and troubleshoot

Open audience detail, change rules and save new version, or pause/remove widget assignment to restore baseline. Consent withdrawal and permissions override targeting. Downgrade preserves configuration but stops ineligible audiences. Required data access and deletion workflows remain available regardless of plan. If an audience is unavailable, check data history, consent, identity readiness, plan, active status, priority and assigned widget. Upgrade does not solve missing consent or data approval. Contact support using sanitized references, not personal customer details.

Related: [settings and reports](SETTINGS_AND_REPORTS.md), [campaigns](CAMPAIGNS.md), [find settings](FIND_SETTINGS.md).
