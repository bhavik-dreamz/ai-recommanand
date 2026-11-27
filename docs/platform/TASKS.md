# Independent SaaS Control Center development tasks

All unchecked; separate from Recommendation app T01–T14.

- [ ] SC01 — Next.js App Router TypeScript scaffold, OIDC/MFA, RBAC, central PostgreSQL, CI
- [ ] SC02 — App registry, environments, secure DB connection wizard
- [ ] SC03 — PostgreSQL + MySQL/MariaDB read-only adapters and synthetic fixtures
- [ ] SC04 — View/column mapping, preview, schema/metric validation
- [ ] SC05 — Incremental sync, dedup, cursor, reconciliation and health
- [ ] SC06 — Portfolio/app/store/billing/usage reporting, search
- [ ] SC07 — Logs/jobs/health, audit, safe exports, operator docs
- [ ] SC08 — Security/load/backup verification and authorized first real read-only connection
- [ ] SC09 — Phase 2 Smart Alerts & Incident Management per ALERTS_AND_INCIDENTS.md (owner-approved future scope):
  - [ ] SC09-A — Metric readiness, rule evaluation, in-app incidents and audit
  - [ ] SC09-B — Approved notification channels, outbox, maintenance and escalation
  - [ ] SC09-C — Health summaries, reports, search/help, telemetry/AI cost sources and tests
- [ ] SC10 — Phase 2 controlled source API commands
- [ ] SC11 — Phase 2 optional extra adapters/Shopify Partner integration
- [ ] SC12 — Phase 3 optional aggregate AI operational insights

One task per agent session. Acceptance in PROJECT_SPEC.md and NEXTJS_ARCHITECTURE.md; update relevant operator guide and search mapping every task. Evidence: task ID, changed files, commands, tests, doc paths, decisions, known blockers, live validation state. All data source credentials, hosting, private repo, and authorization pending. No real database changes.
