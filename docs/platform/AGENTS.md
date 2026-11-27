# SaaS Control Center coding-agent instructions

Separate project; no application code yet. Read PROJECT_SPEC.md, DATABASE_CONNECTORS.md, OPERATOR_GUIDE.md and TASKS.md. Implement SC01 only first, verify checks, stop before next task. Do not modify recommendation app or assume its schema. Move these documents into a separate private repo when owner authorizes.

Mandatory: central DB distinct from sources; no source migrations, direct writes, arbitrary SQL, root credentials, exposed DB endpoints, insecure TLS, raw customer data, secrets or fake metrics. Use approved reporting views, per-source credentials in secret manager, scoped RBAC/MFA, bounded queries, safe mapping, versioned metric definitions, idempotent ingestion and stale/unknown handling. Phase 2 source changes via separate reviewed command integration only, never generic table editing. No partner account required for database-first MVP.

For each task update operator documentation, settings field/default/role/validation, search mapping, tests and actual evidence; no task done if required docs missing. Use synthetic databases first. Never claim live verification without access. No deploy, paid resources, source DB changes, credentials collection in chat or production command without explicit approval.
