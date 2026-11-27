# Development task tracker

All implementation tasks are unchecked. Planning through Step 5 is documented. Complete tasks in sequence, one task per agent session unless user requests otherwise. Do not mark complete without evidence.

| ID | Task | Depends on | Acceptance |
|---|---|---|---|
| T01 | Scaffold Shopify React Router app with TypeScript; record versions, lockfile, .env.example and gitignore; preserve docs | — | Generated app builds; local dev setup documented; no secrets; dev-store install either verified or explicitly pending |
| T02 | PostgreSQL + Prisma; adapt official session storage; shops and settings | T01 | Migrations apply to disposable DB; authenticated tenant resolution and isolation test pass |
| T03 | Durable job/inbox foundation; authenticated lifecycle/privacy webhook skeleton and worker | T02 | Duplicate-safe job processing, retries and uninstall/disable gates tested; compliance handlers tracked through T08 |
| T04 | Product/variant/collection sync and incremental updates | T02–T03 | Dev catalog imported, update/delete reconciled, tenant tests pass |
| T05 | Generate and provision Web Pixel extension | T04 | Scope/privacy settings verified, idempotent activation, dev-store connected status |
| T06 | Event schemas, pixel mappers and consent gate | T05 | Allowlisted minimal event payloads; no collection without required consent; unit tests |
| T07 | Secure bounded ingestion, guest identity, sessions, event storage and dedup | T06 | Transport spike verified, tenant/race/replay tests pass; no untrusted customer linking |
| T08 | Tracking settings, retention, privacy deletion and operational monitoring | T07 | Disable/uninstall/revocation and deletion flows verified; no raw personal data in logs |
| T09 | End-to-end tracking acceptance | T08 | Two dev stores and consent/withdrawal/network tests pass; record evidence |
| T10 | Order synchronization and reconciliation | T04, T09 | Verified server-side orders and line items; protected scopes checked |
| T11 | Recommendation algorithms and ranking | T10 | **Design required (next planning step)**; no coding until approved |
| T12 | Theme widgets and merchant configuration | T11 | **Design required** |
| T13 | Analytics and billing | T12 | **Design required** |
| T14 | App Store readiness, QA and deployment | T13 | **Design required** |

## Step 5 implementation checklist

- [ ] T01 prerequisites and dev environment
- [ ] T02 tenant/session database
- [ ] T03 durable jobs and authenticated lifecycle routes
- [ ] T04 catalog data available
- [ ] T05 pixel scaffold, scope and activation
- [ ] T06 consent and event normalization
- [ ] T07 transport, storage, dedupe and guest sessions
- [ ] T08 privacy controls and retention
- [ ] T09 live dev-store acceptance

Detailed acceptance and contracts: [Step 5 tracking](STEP_05_CUSTOMER_TRACKING.md).

## Open decisions

- Final commercial name, hosting and infrastructure budget.
- Selected stable Shopify API version, exact scopes, protected customer data approvals and security review.
- PostgreSQL-backed job queue selection and migration/retention policy.
- Pixel transport feasibility and capability rotation; no production collection until validated.
- Customer account identity linking (deferred); recommendation weights, attribution windows and advanced algorithms (future design).

## Task evidence template

For each completed task record date, commit, changed files, commands, test results, dev-store/manual checks, decisions and remaining blockers. Use actual check results; partial tasks remain unchecked. Do not treat documentation as executable code.

## First agent instruction

Read AGENTS.md, ARCHITECTURE.md and this tracker. Implement T01 only. Preserve all docs and use the official Shopify template. If authentication or dev-store prerequisites are unavailable, document exactly what the developer must configure. Stop before T02.
