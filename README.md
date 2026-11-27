# Shopify AI Product Recommendation App

A multi-merchant public Shopify app for personalized product discovery, similar and complementary products, frequently bought together, and smart upsell/cross-sell.

**Status:** Documentation only. Planning through Step 5; application implementation and live tests have not started.

## Start here

1. [Project scope and database design (Steps 1–4)](shopify-ai-recommendation-app.md) — original planning baseline.
2. [Project architecture](docs/ARCHITECTURE.md) — target folder structure, boundaries, security and build order.
3. [Step 5: Customer activity tracking](docs/STEP_05_CUSTOMER_TRACKING.md) — detailed implementation contract.
4. [Development tasks](docs/TASKS.md) — ordered implementation milestones and completion checklist.
5. [Agent instructions](AGENTS.md) — shared rules for coding assistants.
6. [Claude Code instructions](CLAUDE.md) — entry point for Claude Code.

The original scope is a historical baseline: its Step 5 pending note is superseded by the new Step 5 design document. The architecture and task documents refine implementation details without claiming the app is built.

## Proposed stack

Shopify CLI + React Router template, TypeScript, Node.js, PostgreSQL, Prisma, Shopify Admin GraphQL, Web Pixels and Theme App Extensions. Redis and pgvector are deferred until required. Use the supported template and APIs at implementation time.

## Develop with an agent

Clone this repository and open its root in your coding assistant. Ask it to read AGENTS.md and docs/TASKS.md, then implement **T01 only**. Verify the result before moving to T02. Do not ask it to build the entire app in one prompt.

A Shopify developer account, development store, supported Node version, package manager, local PostgreSQL instance and Shopify app credentials will be required. Never commit credentials. Exact scaffold commands and dependency versions must be verified at setup.

This repository is currently public. Do not place merchant data, secrets, private fixtures, or confidential business material here.
