# Claude Code project instructions

@AGENTS.md

## Project entry point

Read README.md, PROJECT_SPEC.md and docs/TASKS.md first. Read docs/ARCHITECTURE.md before changing project structure, and the relevant step document before writing implementation. The original project scope is shopify-ai-recommendation-app.md.

Work on one task at a time. Start with T01 (Shopify scaffold and local environment) if no implementation exists. Do not skip to AI algorithms or implement all 24 database tables immediately.

Use the existing Shopify scaffold and package manager. Inspect actual scripts before running checks; use installed SDK types and current official Shopify references. Keep this file short; common instructions belong in AGENTS.md.

Before editing, outline the intended change. After editing, run checks, update the task only if acceptance criteria are met, and report any blocker. Do not use real merchant data, expose secrets, run destructive database operations, push, or deploy without appropriate authorization.

Suggested first prompt: "Read AGENTS.md, PROJECT_SPEC.md and docs/TASKS.md. Implement T01 only. Verify the scaffold and local setup, report any missing prerequisites, and stop before T02."

## Merchant documentation rule

Follow docs/DOCUMENTATION_STANDARD.md for every merchant-facing change. Update the relevant docs/merchant guide, settings reference, help IDs and task evidence in the same change; verify actual UI and do not publish untested guides. A module is not done without its merchant setup, configuration, rollback and troubleshooting instructions.
