# SaaS Control Center coding-agent instructions

Separate project; no application code yet. Read PROJECT_SPEC.md, NEXTJS_ARCHITECTURE.md, DATABASE_CONNECTORS.md, OPERATOR_GUIDE.md and TASKS.md. Implement SC01 only first, verify checks, stop before next task. Do not modify recommendation app or assume its schema. Move these documents into a separate private repo when owner authorizes.

Mandatory: central DB distinct from sources; no source migrations, direct writes, arbitrary SQL, root credentials, exposed DB endpoints, insecure TLS, raw customer data, secrets or fake metrics. Use approved reporting views, per-source credentials in secret manager, scoped RBAC/MFA, bounded queries, safe mapping, versioned metric definitions, idempotent ingestion and stale/unknown handling. Phase 2 source changes via separate reviewed command integration only, never generic table editing. No partner account required for database-first MVP.

For each task update operator documentation, settings field/default/role/validation, search mapping, tests and actual evidence; no task done if required docs missing. Use synthetic databases first. Never claim live verification without access. No deploy, paid resources, source DB changes, credentials collection in chat or production command without explicit approval.

Framework choice: Next.js App Router, TypeScript strict, Node runtime, server-only DAL, central Prisma, separate durable worker; do not use React Router or Shopify scaffold. Use .cursor/rules/project.mdc at standalone repo root. No public caching of private data, no NEXT_PUBLIC secrets, authorize every action/route. Preserve docs when scaffolding. Refer to NEXTJS_ARCHITECTURE.md for folder conventions and test requirements.

SC09 Phase 2 only: read ALERTS_AND_INCIDENTS.md and ALERTS_OPERATOR_GUIDE.md. Durable rule evaluation, incident dedup/recovery, approved notification destinations and secret manager, scoped roles, no raw source payload, no automatic source remediation. Missing metrics unknown, not healthy. Do not send live notifications or configure paid telemetry without approval. Update help/search and verification evidence.
