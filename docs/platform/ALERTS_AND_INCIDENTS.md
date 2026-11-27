# SC09 — Smart Alerts & Incident Management

Version 1.0 | Owner-approved Phase 2 scope | Not implemented

This is an independent SaaS Control Center module, not part of the Shopify recommendation app. No OpenAI API required. Depends on SC01–SC08 authenticated dashboard, approved read-only source adapters, normalized metrics, sync jobs, audit, and security tests. Source databases remain read-only. External service monitoring and outbound notifications require separate approved integrations. No production channel, incident or alert has been configured.

## 1. Monitoring sources and coverage

| Signal | Source | Proposed initial condition |
|---|---|---|
| Database reachability | Existing connector health | 3 consecutive failed checks |
| Sync freshness | Central sync_runs/checkpoints | No successful sync for 2 expected intervals plus grace |
| Job failures/backlog | Approved source job views | >=5 failures in 15 minutes or oldest pending >30 minutes |
| API error rate | Compatible source counters or telemetry | >5% over 5 minutes with >=100 requests |
| API latency | Compatible source latency histogram or source p95 | p95 >1 second for 10 minutes |
| Application availability | Approved external synthetic health check | 3 consecutive failed probes |
| Storage utilization | Approved DB/hosting metric | >=80% warning, >=90% critical |
| CPU/memory | Approved infrastructure telemetry | >85% for 10 minutes |
| TLS expiry | Approved endpoint monitor | <=30 days warning, <=7 days critical |
| AI cost | Source usage/cost view or approved provider metrics | 80% monthly budget warning, 100% critical |
| MRR decline | Verified comparable recurring contracts, by currency | >15% vs comparable previous period |
| Uninstall increase | Verified installation events | >2x prior comparable rate, with >=10 uninstalls |
| Repeated failed portal logins | Auth provider security events | Configurable bounded count/window; alert, not automatic lockout |
| Collector/worker failure | Independent health monitoring | Missing heartbeat for 2 expected intervals |

Thresholds are examples, not live settings or guarantees. Default rules initially disabled until source, metric definition, freshness, threshold and recipient reviewed. CPU, memory, TLS, uptime and API performance are unavailable if source does not instrument them. Reachable DB does not prove storefront uptime. No fabricated zero from missing metrics; no percentile averaging or currency mixing. Billing/AI usage estimates labeled as such. Low volume/comparison gaps suppress noisy business alerts. Source metrics are scoped to app/environment/connection; all-app rule expands to eligible individual subjects unless explicitly compatible aggregate rule.

## 2. Operator UI and configuration

Operations > Alerts, Incidents, Monitoring sources, Notification channels, Maintenance windows and Health summaries. Search aliases: alert, notification, incident, outage, downtime, error rate, threshold, budget, SSL, maintenance, sync, uptime. Every setting maps to help and exact route. Views use app/environment/severity/status/time filters and pagination; no raw customer payloads.

Alert rule wizard:
1. Choose app(s), environment, approved metric and source/stream. Show coverage, unit, freshness and recent sample history.
2. Select comparator (>, >=, <, <=, consecutive failures, missing heartbeat, supported relative change), threshold, unit, lookback, minimum sample count, duration/consecutive evaluations, freshness bound, recovery threshold.
3. Select severity INFO/WARNING/CRITICAL, owner/team, notification channels, cooldown and optional escalation. No arbitrary scripts or SQL.
4. Preview against stored eligible samples, show which would trigger and why, test channel with clearly labeled synthetic message, no real incident.
5. Save draft; explicit enable after validation. Rule edit creates version; explain whether existing incident will be closed or re-evaluated. No silent mass enabling.

| Setting | Proposed default / constraint |
|---|---|
| Environment | Explicit; production clearly marked |
| Enabled | false |
| Evaluation | 1 minute or source cadence, whichever slower; configurable bounded |
| Threshold and unit | Required metric-compatible value |
| Trigger duration | 5 minutes (or 3 consecutive samples for checks) |
| Recovery | Separate threshold or 2 consecutive healthy evaluations |
| Severity | WARNING |
| Notification | In-app only until external channel verified |
| Cooldown | 30 minutes between repeat notices |
| Escalation | Off; optional after 30 minutes unacknowledged |
| Maintenance | None; explicit local timezone and UTC schedule |
| Summary | Off; opt-in daily/weekly, recipient and timezone required |

Operators can pause, duplicate to draft, edit or archive a rule. Pausing stops new alerting and explicitly marks open condition as monitoring paused, not recovered. No automated source database edits, automatic restart, job retry or billing changes from alerts. Phase 2 SC10 source actions remain separately approved.

## 3. Evaluation engine and incident workflow

Separate durable worker, not Next.js request timers. Reuse existing job system. Metric registry defines source, scope, unit, aggregation, expected cadence, minimum sample, freshness and allowed comparator. Rule config typed Zod schema; no expressions, eval or user SQL. Evaluations read normalized central metrics; no extra live DB scan per rule. Bound concurrent rules and query windows, use leases, retries and idempotent evaluations (rule_version + scope + window). Event-time windows, late data watermark, distinguish missing/stale from healthy. Missing data resets or suspends continuous threshold evidence according to documented rule; explicit freshness rule can create separate incident. No accidental recovery due to telemetry outage.

Condition state: OK -> PENDING -> FIRING -> RECOVERING -> OK; UNKNOWN/STALE and PAUSED orthogonal state, do not claim healthy. Incident state OPEN -> ACKNOWLEDGED -> INVESTIGATING -> RESOLVED (manual resolution separately labeled from observed recovery). Allow assignee, severity, sanitized internal notes, timeline, linked rule/source and evidence. Operator acknowledges to stop escalation if configured, not to stop metric evaluation. Persistent threshold with one open incident per rule+app/env+subject fingerprint; repeated samples append bounded updates, do not create duplicate incidents. On recovery threshold and duration met, record observed recovery and optionally notify once. If manually resolved but condition persists, reopen/new occurrence per explicit policy, never suppress genuine continuing failure. Escalation and reminders use durable time-based jobs and dedup keys; no SMS/pager guarantees.

Maintenance windows: app/environment/rule scope, start/end IANA timezone with DST validation, half-open UTC interval, reason and approval; suppress selected notifications only, continue evaluations and store state/timeline. At end re-evaluate current condition and send one active notice if necessary, no flood of historical notices. Security monitoring may be exempt via reviewed policy. Rule disable, connector disconnect, deletion and permissions changes audited; stop inappropriate notifications.

## 4. Notification channels and delivery

- In-app notification inbox and incident dashboard first; email after verified sender/recipients and consent for internal notification use.
- Optional Slack, Microsoft Teams and Telegram through approved supported APIs/webhooks; no requirement to enable all channels. Channel integrations selected/verified during SC09. No direct messaging to Shopify merchants or shoppers.
- Owner/Integration Admin configures verified destination, credential/secret reference, scope, allowed event/severity, escalation and quiet hours; recipients must be authorized for app/environment. Secrets write-only in secret manager. Do not expose webhook URL/token in UI, logs or exports.
- Outbound egress allowlist for approved provider destinations; no unrestricted webhook URL or arbitrary private endpoint. Validate DNS/IP/TLS and redirects; reject metadata endpoints and unapproved hosts. Rate limit test messages. Verify destination ownership; revocation/rotation audited.
- Payload minimal: app safe label, environment, rule, severity, timestamp, safe metric value/threshold, incident reference and authenticated portal link. No customer information, raw stack traces, database credentials, confidential payload or unrestricted source URLs.
- Transactional outbox on incident transition, dedup by incident+transition+channel+recipient, delivery attempts with capped exponential backoff/jitter, dead-letter and sanitized error. Provider acceptance is not proof recipient read message. At-least-once delivery, provider idempotency when supported; acknowledge duplicate risk on ambiguous timeout. Notification failure separately visible in portal. Do not recursively notify on notification failure using same failing channel.
- Digest daily/weekly opt-in, per recipient IANA timezone and scope; aggregate incidents/recovery/unknown coverage and open items, only eligible app data, no duplicate repeated sends. Quiet hours/escalation behavior explicit and tested.

## 5. Central schema and application architecture

Next.js admin routes /alerts, /alerts/[ruleId], /incidents, /incidents/[incidentId], /settings/notifications, /settings/maintenance, /reports/health (logical; adapt generated router). Modules src/modules/monitoring, alerts, incidents, notifications, summaries. Worker handles evaluations, outbox delivery, recovery, escalation and summaries; central PostgreSQL only.

Proposed tables:
- monitoring_sources (organization_id, app/environment scope, source_kind, approved_config_ref, status, cadence)
- alert_rules and alert_rule_versions (scope, metric_key/version, comparator, typed threshold/window, severity, enabled, recovery, escalation, owner)
- alert_evaluations or bounded evaluation checkpoints (rule_version, scope, window, state, evidence_ref)
- alert_state (rule, scope fingerprint, condition state, pending_since, last_observed, last_evaluated, active_incident_id)
- incidents (organization_id, app_id, environment_id, rule_id/version, fingerprint, status, severity, assignee, opened_at, acknowledged_at, resolved_at, recovery_kind)
- incident_events (incident_id, actor or system, event_type, timestamp, sanitized evidence/note)
- notification_channels (scope, provider, destination reference, secret_ref, verified_at, enabled)
- alert_routes (rule/scope, channel, allowed severity, recipients policy)
- notification_outbox and delivery_attempts (dedup key, state, attempts, next_attempt_at, safe receipt/error)
- maintenance_windows (scope, start/end, timezone, reason, approved_by)
- digest_preferences and digest_runs (recipient, scope, period, timezone, dedup key)
All composite scope constraints/FKs, unique active incident guard and dedup keys, audited changes, bounded retention. Proposed incident timeline retention 12 months, evaluation detail 30 days, delivery metadata 90 days subject to approved policy; honor deletion and backups. Source connector remains SELECT-only; never store raw source payloads in incident records.

## 6. Access and operations

Owner: full authorized portfolio; Integration Admin/SRE: approved sources, rules, incident assignment and channel scope; Support: assigned app incidents/acknowledge and safe notes, no channel secrets; Finance: authorized revenue/cost alerts only; Analyst: read-only authorized reports. Actual RBAC per organization/app/env enforced server-side per route, job, notification recipient and export; no cross-app data leakage. Changes to rule enablement, thresholds, recipients, maintenance, acknowledge/resolve and exports audited. Source app authority and SC10 commands remain independent. Portal itself needs independent external watchdog for worker/portal outage, because a failed portal cannot notify itself; owner chooses provider and budget later.

## 7. Reports

Incident list/detail, time-to-acknowledge, time-to-observed-recovery, open/closed counts, recurring causes by safe code, notification delivery and source freshness. Availability = successful eligible monitored intervals / eligible known intervals, show unknown coverage and monitoring cadence; do not claim full uptime from DB connectivity or extrapolate missing intervals. Separate planned maintenance view from total observed availability. Distinguish manual resolution from recovery; report medians/percentiles only for comparable cohorts. App comparison only compatible metric definitions/units and currencies. Exports sanitized and permission scoped.

## 8. SC09 implementation and acceptance

SC09-A normalized metric readiness, rule engine, worker and in-app incidents.
SC09-B notification outbox, email and approved channel adapters, escalation/maintenance.
SC09-C summaries and reports, help/search and security/load verification.
All substeps within Phase 2, not Phase 1. Actual external provider selection, pricing, destinations, source instrumentation and schedules require owner approval. Do not send live messages without authorization.

Test synthetic two-app/three-source fixtures, exact threshold and sample minima, stale/unknown and missing telemetry, late data, sustained duration, recovery hysteresis, duplicate workers and incident race, retries/ambiguous delivery, suppression and post-maintenance re-evaluation, DST, escalation and acknowledgment, role and app isolation, secret/redaction/SSRF, disallowed destination, quota and flood control, independent outage monitor, currency comparisons, source disconnect, report definitions, accessibility and search/help links. No source writes; source outage doesn't impact source app business. Use mock channels and actual approved test channel only. Verify guide and settings against actual UI. All SC09 work pending.
