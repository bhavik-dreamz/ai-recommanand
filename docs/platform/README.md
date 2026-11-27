# SaaS Control Center

Standalone private Next.js application for monitoring multiple owned apps through independent read-only PostgreSQL, MySQL and MariaDB database connections. Not a Shopify App Store application. No Partner or merchant OAuth required for database-first MVP.

Status: design only, 0/12 tasks complete. This folder is a portable planning handoff in the existing public recommendation repository; copy its contents to a separate **private** repo before development. Do not put credentials in this folder or develop the portal inside the recommendation app.

## Read first

- PROJECT_SPEC.md — scope, database, mapping, metrics, security and phases.
- NEXTJS_ARCHITECTURE.md — chosen Next.js App Router architecture.
- DATABASE_CONNECTORS.md — approved read-only adapter contract.
- OPERATOR_GUIDE.md — planned setup and troubleshooting.
- AGENTS.md, CLAUDE.md, .cursor/rules/project.mdc — coding agent instructions.
- TASKS.md — SC01–SC12 roadmap and acceptance.

## Approved Phase 2 expansion

- [Smart Alerts & Incident Management](ALERTS_AND_INCIDENTS.md) — SC09, not Phase 1.
- [Alerts operator guide](ALERTS_OPERATOR_GUIDE.md) — planned configuration instructions.

## Start with Cursor

Create an empty private GitHub repo (suggested name saas-control-center), clone it, then copy **the contents** of docs/platform including hidden .cursor into its root. Commit documentation only. Open new root in Cursor and give the prompt:

"Read AGENTS.md, PROJECT_SPEC.md, NEXTJS_ARCHITECTURE.md, DATABASE_CONNECTORS.md, OPERATOR_GUIDE.md and TASKS.md. Implement SC01 only using official Next.js App Router TypeScript scaffold. Preserve documentation. Set up local synthetic central PostgreSQL, secure auth/RBAC foundation and CI per spec; no real source DBs, no production deployment. Run actual lint/typecheck/build/tests, update operator docs and task evidence, report blockers, stop before SC02."

Do not run create-next-app over existing docs without preserving them. Use a temporary scaffold directory and merge safely. SC01 actual OIDC provider/hosting choices and live verification pending. Keep source credentials in approved secret manager; never commit secrets or production data.
