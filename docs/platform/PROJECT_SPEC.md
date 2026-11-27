# SaaS Control Center — multi-database management portal

Version 1.2 | Planning only | 2026-11-27

## 1. Owner decision and scope

Independent private web application for monitoring multiple owned applications, using **direct database connectors as the primary integration**. No Shopify Partner account, merchant OAuth or additional Shopify App Store listing required for database-based reporting. Optional Partner API or source management APIs can be added later if necessary. This is a separate project, not a dependency or new task of the Recommendation app MVP. Its planning files are temporarily stored in the existing repo for handoff; proposed separate private repo: saas-control-center. No repo, database connection or running app has been created. Actual app names, schemas, hosting and credentials have not been supplied.

Each source app owns its transactional database, source code and business rules. Central portal has its own PostgreSQL reporting DB. Support PostgreSQL and MySQL/MariaDB initially; optional other adapters later. Multiple apps may have multiple databases (e.g. separate billing and analytics DBs). Each connector belongs to exactly one registered app/environment unless reviewed explicit mapping permits shared reporting source. Keep test and production separate. Do not consolidate or migrate source databases.

Phase 1 is database-based read-only monitoring. Phase 2 controlled changes through source application APIs; an optional narrowly scoped source-owned stored procedure integration can be assessed separately if a legacy app cannot expose API. Never offer unrestricted production SQL or editable table grid. Actual source app data/business state remains authoritative. Do not claim access to data not stored or exposed by source.

## 2. Architecture

Operator browser -> private portal UI/API -> central PostgreSQL reporting DB; connector worker -> separate authorized read-only PostgreSQL/MySQL connections -> allowlisted reporting views -> validated canonical records -> central DB. Use worker-based incremental sync, not cross-database joins from live page requests. Telemetry backend optional for logs not present in source DB. Central portal outage cannot block source storefront, billing or app installation.

Chosen stack: Next.js App Router + TypeScript strict, React, Tailwind CSS/shadcn UI (proposed), Node.js runtime, Prisma for central DB only, pg/mysql2 drivers for source connections, separate long-lived Node worker and PostgreSQL durable jobs, OIDC MFA, managed secret store and structured redacted logging. See NEXTJS_ARCHITECTURE.md for canonical framework layout and server/client boundaries. Use Docker/local synthetic sources, CI and separate prod/staging. Verify supported versions at scaffold. Own host/domain e.g. admin.yourcompany.com. No external AI required.

Canonical standalone folder architecture: see [NEXTJS_ARCHITECTURE.md](NEXTJS_ARCHITECTURE.md). Use Next.js src/app App Router and src/modules, separate workers/, prisma/, tests/ and root agent documentation.

## 3. Dashboard and modules

| Page | Purpose |
|---|---|
| Overview | App count, active installs, paid subscriptions, source-reported MRR, usage, errors, data freshness |
| Applications | Register app, select environment, show connections and source capability |
| Database connections | Add/edit/test/disable independent sources, rotate secret references, sync status |
| Data mapping | Map approved view/column names, statuses, plans, dates, currencies and metric definitions |
| Stores/installations | App-specific store domain/ID where authorized, plan/status/usage and diagnostics |
| Billing & reports | App-wise monthly recurring revenue, plan mix, upgrades, downgrades, churn, gross charges and earnings only if stored |
| Usage | Requests, tracking events, widgets or product-specific metrics, quotas and storage where instrumented |
| Logs & errors | Redacted DB-backed log views or later approved external telemetry; search app/env/severity/time/reference |
| Jobs & webhooks | Status, counts, retries, duration, failures and backlog where source exposes |
| Health | DB reachability, connector latency, last successful sync, source service health only where instrumented |
| AI usage/cost | Per-app available token usage, estimated costs or invoices separately; unavailable otherwise |
| Global settings | Reporting timezone, retention, sync policy, app/team permissions and alerts |
| Audit | Access, mapping changes, connection events, commands and exports |
| Help & search | App-wide settings search, direct links, operator setup instructions |
| Actions (Phase 2) | Approved source API commands, confirmations, receipts, verification and audit |

App selector All apps / individual app, environment selector (production clearly marked), date/currency filters. Per-app and per-installation drilldown, accessible charts and tabular data. Search settings and authorized store identifiers only; no buyer profile data. No fake live numbers. Missing source field = unavailable, not zero. Never present connector reachability as full storefront uptime.

## 4. Add app / connect database wizard

1. Sign in as authorized operator with MFA. Applications > Add app: name, stable app key, environment, owner/contact, optional safe app URL.
2. Add connection: unique label, engine, host, port (defaults PostgreSQL 5432, MySQL/MariaDB 3306, confirm actual), database, reporting schema, read-only username, password/secret reference and TLS CA settings. Production network destination pre-approved; only authorized owner/integration admin can configure. Password write-only, stored in secret manager; return masked status only.
3. Network setup: private network, VPN, managed replica or approved tunnel; do not open database to Internet. Allowlist worker source address and permitted database destination. Validate TLS certificates/hostname, no insecure skip verification option in production.
4. Test connection with bounded health/metadata query; identify engine/schema and granted reporting views. Test never writes. Display sanitized errors, latency and permission status. Production write-denial tests performed using reviewed grants or isolated staging fixture, not arbitrary write probes to production.
5. Map approved source views: installations, subscriptions, billing events, daily metrics, logs, jobs, health. Different source schemas supported. Show compatible columns, define source identity, status/plan translations, currency and timezone, cursor/watermark and metric semantics. Preview up to 20 redacted sample rows; exclude raw shoppers, secrets and payloads at source.
6. Validate mapping (required fields, uniqueness, nullability, data type, currency, timestamps, tenant scope), compare source totals, approve mapping version. Save no arbitrary SQL from UI.
7. Run bounded first import, then enable incremental sync. Proposed operational sync 5–15 minutes; billing hourly; aggregates daily as appropriate. Schedule per stream, manual sync cooldown, last successful import and checkpoint.
8. Add as many authorized independent sources as tested capacity allows; no unlimited claim. Disconnect stops future reads and clears/revokes credentials per policy; source data untouched. Central retained copy handled by retention/deletion policy.

A single app can link multiple source DBs with clearly assigned stream ownership (e.g. billing source A, metrics source B); avoid double-counting overlapping streams. Missing or ambiguous mapping blocks stream, not entire app. Source schema drift quarantines affected stream and keeps last valid snapshot labeled stale. UI mapping changes affect central reporting only; not production tables.

## 5. Security and access

- OIDC MFA/passkeys, secure sessions, RBAC default deny, scoped org/app/environment and source. Roles: Owner, Integration Admin, Finance, Developer/SRE, Support, Read-only Analyst. Separate source service identity; no Shopify merchant session grants portal access.
- Per-source dedicated database login with SELECT on approved reporting views only, no base-table wildcard grants, writes, DDL, administrative or arbitrary routine privileges. PostgreSQL read-only transaction and statement timeout defense in depth; privileges remain primary. MySQL/MariaDB use least-privilege account, TLS and approved views with reviewed definer/invoker security. Use DBA-reviewed grants for actual versions. No root/superuser.
- Secret manager stores source credentials, TLS material, future command credentials; portal DB only references. No secrets in URL, browser, logs, repo or exports. Separate source/read and command credentials. Rotate/revoke independently.
- SSRF/network protections: only approved hosts/IPs and ports, DNS/connection validation, no cloud metadata, loopback or other unapproved private destinations; explicitly approved private DB addresses allowed. Egress policy restricts worker. No arbitrary user-hosted URL, SSH command or SQL console.
- Source views exclude raw customer names/emails, addresses, order payloads, access tokens, credentials, payment data, confidential product costs unless specifically authorized and needed. Portal never copies Shopify session/customer/order/event raw tables. Aggregate only where possible. No cross-app customer identity joins.
- Parameterize all values; identifiers selected from reviewed allowlist, safely quoted by adapter; no interpolated untrusted SQL, functions or expressions. No free-form SQL query builder. Per-source pool/timeout/row/page/rate limits and circuit breaker; avoid overloading primary DB, prefer reporting replica.
- Audit access to sensitive operational logs, export, configuration, permission changes and later commands. Redact metadata. Retention/deletion and backup restore policy applies to source-derived copies, including source privacy/uninstall signals when applicable. Source apps retain Shopify obligations; ownership of multiple apps does not authorize sharing buyer data.
- No live connector until owner approves database access, source data classification, legal/contractual purpose and permissions.

## 6. Reporting data model

Central tables: organizations, operator_users, role_grants, applications, app_environments, database_connections (engine, allowed destination, secret_ref, status), mapping_versions (source stream, approved view/columns, metric definitions, version), sync_checkpoints, sync_runs, installations, subscription_snapshots, billing_events, metric_definitions, metric_buckets, health_snapshots, sanitized_log_entries (bounded only if DB-backed), job_summaries, command_requests, audit_events, operator_preferences. Optional telemetry_sources and alerts later.

Every imported entity includes organization/app/environment/source ID and source stable key, source timestamp, observed_at, mapping version and completeness. Composite unique keys and FKs prevent overlap between apps with same numeric IDs. Central DB migration never targets source connections. Currency Decimal + ISO code; timestamps UTC with explicit source timezone. Append event history and upsert snapshots idempotently. Deletion records/tombstones and reconciliation; absence from failed/partial sync never implies delete/uninstall. Distinguish source events from snapshots. Keep cursor + stable tie-break (updated_at,id) when source supports; overlap window and dedupe; bounded full reconciliation when no reliable cursor. Publish validated import generation transactionally. Record counts/rejected rows and freshness; do not silently drop errors.

Metric definitions:
- Active installation = verified source active app-install pair; not unique customer/store across apps.
- Paid contracts = source-reported effective active paid subscriptions; trial/pending/unknown separate.
- MRR = normalized recurring monthly contractual amount (annual / 12), excluding one-time/usage/tax, separate currencies. ARR run rate = 12×MRR. Actual gross charges/credits/earnings separate, only if stored and validated. No estimated Shopify payout invented.
- App requests/events = source-specific versioned definition; only aggregate compatible units/semantics. Errors = failures / comparable total; no average of source p95 values as combined p95.
- Merchant sales from recommendation attribution separate from app subscription revenue; do not sum overlapping app attribution across stores.
- Logs and resource usage only available when source stores/exposes them. External logging platform optional later. No Shopify API claim from DB access.

Retention proposed: logs 30 days, aggregate metrics 12 months, audit 12 months; owner/contract/privacy review required. Store minimal identifiers; support deletion/redaction. Partition if measured. No raw payload retention except approved sanitized quarantine.

## 7. Controlled changes — Phase 2 only

Read-only database connections never become writable. Portal-only edits (labels, reporting mappings, filters, alerts, team roles) write central DB. To change actual app settings, retry source jobs, request resync, pause a widget or feature, use source-owned authenticated command API with separate scoped credential, allowlisted command schema, expected config version, validation, actor/reason, idempotency, explicit confirmation and result verification. Source app enforces permissions, plan, tenant, consent and invariants, performs normal transaction and cache invalidation, returns command receipt. Central status pending/verified/failed; never claim success from HTTP alone.

If legacy source has no API, Phase 2 may assess an explicitly approved DBA-owned narrowly scoped stored procedure or command queue adapter, separate EXECUTE-only credential (no generic UPDATE/DELETE), staging tests, transaction/audit/rollback and source business invariants. Not automatic or required; reject if unsafe. No arbitrary SQL editor, direct table mutations, bulk destructive updates, subscription override, raw customer exports, theme edits or platform charges. Shopify-specific changes still require source app's approved APIs and scopes.

## 8. Release roadmap

| Task | Phase | Acceptance |
|---|---|---|
| SC01 | 1 | Standalone scaffold, OIDC/MFA, scoped RBAC, central DB and CI |
| SC02 | 1 | Application/environment registry, connection wizard, secret manager and private network validation |
| SC03 | 1 | PostgreSQL and MySQL/MariaDB read-only adapters; two independent synthetic DBs and denied write tests |
| SC04 | 1 | View/field mapping UI, validation, metric registry, versioning and safe preview |
| SC05 | 1 | Incremental sync, jobs, checkpoints, dedup, reconciliation and stale/schema-drift behavior |
| SC06 | 1 | Overview/app/store/billing/usage dashboards, report filters and search |
| SC07 | 1 | DB-backed logs/jobs/health, audit, retention, secure export and operator help |
| SC08 | 1 | Security/load/backup tests and first authorized live read-only connection, then additional apps |
| SC09 | 2 | Smart Alerts & Incident Management: rule engine, in-app incidents, approved notification channels, maintenance/escalation/digests and telemetry sources; see ALERTS_AND_INCIDENTS.md |
| SC10 | 2 | Scoped source command APIs, approval/audit, safe source changes |
| SC11 | 2 | Extra adapters; optional Partner API for independently verified Shopify billing when needed |
| SC12 | 3 | Optional aggregate AI operational insights with separate provider approval |

No task started. Do not implement all tasks at once. Separate repo/deployment and no changes to Recommendation app scope. Cursor root rules in .cursor/rules/project.mdc; open only standalone root. Before SC01 owner approves repo setup and OIDC choice; hosting and budget required before production; before SC03/SC08 provide actual DB types and schemas through authorized secure channels, never credentials in chat. Confirm network, retention, source view owners, metrics, permitted roles and commands. Phase 1 first.

## 8.1 Smart Alerts & Incident Management (Phase 2)

Owner-approved SC09 expansion. See [ALERTS_AND_INCIDENTS.md](ALERTS_AND_INCIDENTS.md) for canonical monitoring rules, incident lifecycle, notifications, maintenance windows, health summaries, central schema and acceptance. [Operator guide](ALERTS_OPERATOR_GUIDE.md). Database-first source access stays read-only; unavailable server metrics require approved telemetry. No automatic source remediation, OpenAI dependency or Phase 1 expansion.

## 9. Acceptance
Two heterogeneous databases with identical IDs and differing schemas; app/environment isolation, unauthorized access denied, SELECT-only grants, no arbitrary SQL, TLS verification, egress/SSRF tests, credential rotation, timeout/load tests, pagination/dedup/replay/schema drift, stale/unknown UI, conflicting stream mappings, currency and billing reconciliation, no PII or secrets, deletion and backup restore, portal outage independence. Compare actual reports against source dashboards. Every module requires operator guide with actual settings, default, role, setup, verify, disable/undo, troubleshooting and search mapping. No fabricated screenshots or live claims.

References: https://www.postgresql.org/docs/current/ddl-priv.html ; https://www.postgresql.org/docs/current/sql-set-transaction.html ; https://dev.mysql.com/doc/refman/8.4/en/grant.html ; https://dev.mysql.com/doc/refman/8.4/en/create-view.html . Verify supported DB versions and grants with DBA.
