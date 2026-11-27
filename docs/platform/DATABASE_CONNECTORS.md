# Multi-database connector design

Planning only. Primary connection path for SaaS Control Center. Source databases are independently read-only; central Prisma client must never run migrations on them.

## Adapter contract

TypeScript interface (logical):
```ts
interface SourceAdapter {
  testConnection(ref: ConnectionRef): Promise<ConnectionHealth>;
  inspectApprovedViews(ref: ConnectionRef): Promise<ViewMetadata[]>;
  preview(ref: ConnectionRef, mapping: ApprovedMapping): Promise<RedactedRow[]>;
  readPage(ref: ConnectionRef, mapping: ApprovedMapping, cursor: Cursor): Promise<SourcePage>;
  close(ref: ConnectionRef): Promise<void>;
}
```
Separate adapter implementation for PostgreSQL and MySQL/MariaDB. No query(sql) exposed to operator, no write method. ConnectionRef points to server-side approved endpoint/secret only. Runtime validation of types and values, separate connection pool keyed by source ID and credential version. Approved view and column registry generated/reviewed by DBA. Quote identifiers with driver dialect after allowlisting; bind all data values. Disable multi-statements; no arbitrary SQL expression mapping. Read-only privileges, bounded page and timeouts.

## Standard reporting views (examples, not existing tables)

| Stream | Example approved view | Expected safe fields |
|---|---|---|
| Installations | portal_installations_v1 | source_install_id, safe_shop_domain, status, installed_at, updated_at, uninstalled_at |
| Subscriptions | portal_subscriptions_v1 | contract_id, source_install_id, plan_key, status, recurring_amount, currency, interval, verified_at, updated_at |
| Billing events | portal_billing_events_v1 | event_id, contract_id, event_type, amount, currency, occurred_at, updated_at |
| Daily metrics | portal_metrics_daily_v1 | bucket_id, source_install_id nullable, metric_key, definition_version, date, value, unit, currency nullable, updated_at |
| Logs | portal_logs_v1 | event_id, timestamp, severity, safe_error_code, sanitized_message, correlation_ref, source_install_id nullable |
| Jobs | portal_jobs_v1 | job_id, safe_type, status, attempts, timestamps, safe_error_code |
| Health | portal_health_v1 | service, status, observed_at, safe numeric metrics |

Legacy app with different names uses approved mapping to equivalent fields. Views owned/reviewed by source DBA; no raw shopper tables or tokens. Source deletes/uninstall/consent redaction require explicit tombstone or authorized reconciliation contract. Each stream maps stable key, cursor columns, timezone, enum translations, amount scale, currency, metric definition, source priority and data classification. Do not infer missing data. Sample preview masked; show column types and missing required fields. Save mapping version and acceptance evidence.

## Example topology

App A: PostgreSQL, shops/subscriptions/aggregate views; App B: MySQL, installations/plans/log views; App C: MariaDB billing and separate PostgreSQL metrics. Fictional schemas; no actual connection. Connect each via approved network, separate restricted login and secret reference. All IDs namespaced by app/env/source; don't combine active installations from duplicate sources. Single canonical owner per stream.

## DBA setup principles

PostgreSQL: dedicated LOGIN role, CONNECT on chosen DB, USAGE on reporting schema, SELECT on specifically approved views, review inherited and PUBLIC privileges/routines, no CREATE or base-table access; read-only transaction and statement timeout are defense in depth. MySQL/MariaDB: dedicated host-restricted account with TLS, SELECT only approved views, review definer/invoker grants and roles. Exact scripts depend on source engine/version, schemas and managed host, so no production GRANT scripts executed or assumed here. Validate allowed/denied operations in staging with DBA. Never use superuser, root or application write credentials.

## Sync policy

Proposed 500-row page cap, 10s statement timeout, 3 simultaneous queries per source maximum initially, adjustable after measurement; separate connect timeout, jitter/backoff, circuit breaker and job leases. Use keyset cursor, source updated_at + stable ID, overlapping window for late updates, dedup upserts and complete-generation reconciliation. If cursor unavailable use bounded scheduled snapshot, no unbounded scans. Source schema fingerprint and version guard; stop affected stream on drift. No delete inference from failed run. Preview <=20 sanitized rows. Encrypt connection secrets, never persist raw password or return DSN. Disconnected source shows stale reports and explicit last successful timestamp.

## Safe commands (later)

No direct mutation through source adapter. Separate source API or explicitly reviewed EXECUTE-only command adapter after Phase 2 approval. Idempotency, scope, expected version, confirmation, source validation and audit. Source-specific changes must respect existing app logic and Shopify authorization. No direct production database edit UI.
