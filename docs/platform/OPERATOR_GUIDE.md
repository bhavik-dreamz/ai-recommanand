# Operator guide — connect and manage multiple apps

Status: planning draft. No live UI or connected source. Verify labels/screenshots before publishing.

1. Log in to the private portal with MFA.
2. Applications > Add application: name, environment and owner.
3. Database connections > Add connection: select PostgreSQL, MySQL or MariaDB; enter approved host/port/database, reporting schema and read-only service username. Provide credential via secure secret input/reference, never in chat or public repo.
4. Verify private network and TLS; Test connection. If unauthorized or unreachable, contact DBA to configure least privilege/network, do not disable TLS or use root.
5. Data mapping: select approved view for installations, subscriptions, usage, logs/jobs and other available streams; map known columns to canonical fields. Confirm status translations, currency and timestamps. Preview redacted rows, compare totals, approve mapping.
6. Enable sync; view progress and last success. For extra database choose Add connection under same application, assign nonoverlapping streams. For different app create new application.
7. Overview: select All apps or one app, environment/date/currency. View app details, store installation, billing, usage, jobs/errors. Unknown data stays unavailable. No direct Shopify account required for database-backed data.
8. Settings: change reporting labels, mappings, sync cadence, permissions and alert rules when available. These only change portal settings. Actual source app changes deferred to approved Phase 2 commands; source DBs read-only.
9. Rotate secret or disconnect: pause connection, update authorized credential, test, resume. Disconnect stops sync; it does not delete source app records. Central copy follows retention/privacy policy.

| Setting | Default / meaning |
|---|---|
| Engine | Explicit PostgreSQL/MySQL/MariaDB |
| Port | 5432 / 3306 typical, verify source |
| TLS | Required in production, hostname/CA validated |
| Database user | Dedicated reporting read-only |
| Sync schedule | Proposed 5–15 min ops/hourly billing/daily aggregates |
| Environment | Explicit development/staging/production |
| Mapping | Reviewed source view and field version |
| Reporting currency | Separate currency totals |
| Connection state | Draft until tested and approved |

Troubleshooting: invalid credentials -> rotate through DBA; timeout -> verify network/replica/load and approved endpoint; missing fields -> review views/mapping; wrong revenue -> confirm recurring contract vs actual charges/earnings, status and currency; stale data -> last sync/checkpoint; schema changed -> pause and review mapping; logs missing -> source not storing them, optional external telemetry later. Do not share DSNs, tokens or raw customer data with support.

## Phase 2 monitoring

See [Alerts and incident management operator guide](ALERTS_OPERATOR_GUIDE.md) for proposed rule creation, channel verification, incident assignment, maintenance and digest settings. Not yet available. Source DBs stay read-only; missing telemetry is unavailable.
