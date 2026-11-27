# Smart Merchandising — business goals for recommendations

Status: planned Phase 2; not available at MVP launch. Proposed Pro/Pro Max access. Verify exact labels, defaults and screenshots after implementation.

## Configure

1. Open Recommendations > Smart Merchandising, or search for inventory, profit or business goals.
2. Review catalog, order, inventory and cost readiness. Grant optional supported permissions only when appropriate.
3. Enable optimization and select a goal: Balanced, Maximize conversions, Increase order value, Clear excess inventory, Promote new arrivals, Promote slow-selling products, or Maximize estimated gross margin (Pro Max).
4. Adjust allowed thresholds and priority collections; Pro Max may customize weights and per-widget goals.
5. Preview before/after product ranking with eligible sample product. Relevance, compatibility, availability and exclusions always apply.
6. Save and verify on the actual widget. Monitor report freshness and coverage.

## Settings

| Setting | Proposed default | Effect |
|---|---|---|
| Enable | Off | Opt in to business ranking |
| Goal | Balanced | No extra business boost |
| Minimum stock | 5, when enabled | Avoid promotion of low tracked stock |
| Overstock | 100 units | Identify fresh excess available stock |
| Slow-selling period | 30 days | Review eligible sales velocity |
| Slow-selling threshold | 2 net units | Low sales only with adequate history |
| New arrivals | 30 days | Promote recently added products |
| Minimum gross margin | Off | Optional comparable cost/price filter |
| Priority collections | None | Relevant products only |
| Max boost | 0.15 | Limits business influence |
| Custom weights / widget override | Default weights / inherit | Pro Max advanced controls |

Numbers are proposed; actual defaults and bounds will be documented at release. No API key required. This feature does not edit inventory, prices, discounts or orders.

## Reports and troubleshooting

Profitability is an estimated gross merchandise margin, not net profit; costs, currency and verified sales must be available. If missing, the app shows unavailable or balanced fallback. Low conversion sample, incomplete order history or stale inventory means the goal may not apply. Upgrade does not replace missing permissions. Costs stay private to authorized merchant staff and never appear in shopper widgets. No guarantee of sales improvement.

To undo, disable optimization or reset merchandising settings, then verify balanced recommendations. Per-widget overrides inherit store goal when removed. Downgrade preserves saved config but stops ineligible goals. Contact support using a safe reference; do not share cost files or credentials in public channels.
