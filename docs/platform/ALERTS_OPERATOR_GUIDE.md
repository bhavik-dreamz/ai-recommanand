# Operator guide — alerts and incidents

Status: planned Phase 2; not live. Verify exact labels, defaults, screenshots and provider setup before publication. No OpenAI API needed.

## Create monitoring rule
1. Open Operations > Alerts > Create rule (or search alert/threshold).
2. Choose authorized application, environment and available metric. Check source coverage, units and freshness.
3. Set comparator, threshold, duration, severity and recovery settings. Example: API errors >5% for 5 minutes, at least 100 requests, when the source supports this metric.
4. Choose assignee and in-app channel. To add email/Slack/Teams/Telegram, authorized admin configures approved provider destination in Settings > Notifications, verifies ownership and sends an explicitly labeled test.
5. Preview against historical data; save draft or confirm Enable. Missing data is not zero or healthy.
6. Review rule status and incidents. Check real alerts in authorized test environment.

| Setting | Proposed default |
|---|---|
| Enabled | Off |
| Severity | Warning |
| Duration | 5 minutes |
| Recovery | 2 healthy evaluations or configured recovery threshold |
| Channel | In-app |
| Cooldown | 30 minutes |
| Escalation / digest | Off |
| Maintenance | None |

## Manage incident
Open Operations > Incidents, filter app/environment/severity. Read evidence and freshness, acknowledge, assign and add safe investigation notes. Acknowledge is not recovery. Resolve manually only with reason; actual monitored recovery shown separately. Source changes require separately approved SC10 commands, not alerts. Never paste credentials or raw customer logs into notes.

## Maintenance and notifications
Set explicit timezone, start/end, scope and reason in Maintenance windows. Suppressed notifications do not stop condition monitoring. On expiry ongoing issues re-alert according to policy. Pause a rule to stop its new alerts, not to declare app healthy. Configure opt-in daily/weekly health summary, authorized recipients and timezone; disable to stop future summaries.

## Troubleshooting
No metric: configure approved source reporting view/telemetry; DB access alone cannot measure CPU/uptime/TLS. No alert: check enabled state, sample count, duration, source freshness, maintenance, channel verification and permissions. Repeated alerts: review recovery threshold and cooldown; never ignore real continuing outage. Delivery failure: review safe error, rotate approved secret and test; provider acceptance is not delivery guarantee. Portal unavailable: use independent watchdog/source monitoring. Reports show monitored coverage and unknown periods, not guaranteed uptime. No source database writes or automatic remediation.
