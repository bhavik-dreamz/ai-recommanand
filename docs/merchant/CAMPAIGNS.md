# Schedule recommendation campaigns

Status: planned Phase 2; not available at MVP launch. Pro/Pro Max proposed. Exact UI, defaults and screenshots to be verified before publication.

## Create and schedule

1. Open Recommendations > Campaigns or search for campaign, seasonal or schedule.
2. Select Create campaign, enter a name and choose an existing eligible widget.
3. Choose a recommendation type and any products/collections or eligible business goal.
4. Choose All visitors (default), or eligible Pro Max audience controls when permitted. Unknown visitor context is not proof of a first visit.
5. Inherit the widget design or customize heading and approved visual template elements. No custom executable HTML, CSS, Liquid or JS.
6. Enter start/end date and time, confirm timezone, select priority and recurrence if available. Review overlap warnings and exact schedule.
7. Preview; save draft or confirm Schedule. The original widget remains unchanged.
8. Check active status and Analytics when real data is available.

| Setting | Proposed default | Purpose |
|---|---|---|
| Campaign name | Required | Admin label |
| Target widget | Required | Existing placed widget |
| Strategy | Inherit | Eligible recommendation type |
| Audience | All visitors | Optional advanced consented targeting |
| Template | Inherit | Safe temporary design |
| Timezone | Shop timezone | Explicit local schedule |
| Start/end | Required | Automatic active interval |
| Recurrence | Off | Pro Max weekly schedule |
| Priority | 5 of 10 | Higher eligible campaign wins overlaps |
| Empty result | Normal recommendations | Optional hide where supported |

Proposed enabled active/scheduled caps: Pro 5; Pro Max 25. Free has no campaign feature. Existing widget and usage limits remain. Paid plan and final limits subject to launch approval. No OpenAI key required.

## Pause, edit or end

Open the campaign, select Pause or Cancel and confirm. Resume only if schedule, prerequisites and current plan permit. When a campaign ends, remaining eligible campaigns are evaluated; otherwise normal widget recommendations resume. The permanent widget is not overwritten. Editing active configuration requires explicit confirmation. Duplicate creates a draft, not a second live campaign.

## Reports and troubleshooting

Check campaign impressions, clicks, CTR and verified attributed orders/revenue where available. Results are not proof of incremental uplift. Orders can arrive after campaign expiry within the approved attribution window. If campaign is not showing, check timezone, active dates, priority, target widget placement, plan cap, product eligibility and data/consent. Missing permission or stock data is not solved by upgrade. Run widget health check; no need to edit theme files. Campaigns do not create discounts or change prices. Disable or cancel to return to normal operation.

Related: [widget design](WIDGET_TEMPLATE_BUILDER.md), [smart merchandising](SMART_MERCHANDISING.md), [settings and reports](SETTINGS_AND_REPORTS.md), [troubleshooting](TROUBLESHOOTING.md).
