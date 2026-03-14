# CODEX_PROMPTS.md

## Prompt 1 — bootstrap
Read AGENTS.md and TASKS.md.
Complete TASK-001 only.
Create the monorepo skeleton, workspace tooling, root scripts, and minimal runnable app/api/voice placeholders.
Keep changes minimal and coherent.
At the end, print:
1. files changed
2. commands to run
3. remaining blockers

## Prompt 2 — secrets/config
Read AGENTS.md and TASKS.md.
Complete TASK-002 only.
Search the repo for hardcoded secrets, tokens, API keys, wallet secrets, and unsafe config patterns.
Replace them with env-driven config and strict boot validation.
Do not implement product features in this task.
At the end, print:
1. secrets/config files changed
2. risks found
3. exact env vars required

## Prompt 3 — web shell
Read AGENTS.md and TASKS.md.
Complete TASK-003 only.
Build the mobile-first web shell with routing and graceful 3D fallback.
Do not spend time on visual polish beyond a clean production baseline.
At the end, print:
1. routes added
2. commands to preview locally
3. any Telegram viewport caveats

## Prompt 4 — api bootstrap
Read AGENTS.md and TASKS.md.
Complete TASK-004 only.
Create the Node API structure with health/auth/users/catalog/orders/wallets/admin modules, validation, and structured errors.
Do not wire real wallet providers yet.
At the end, print:
1. endpoints added
2. build/test commands
3. missing integrations

## Prompt 5 — voice service
Read AGENTS.md and TASKS.md.
Complete TASK-005 only.
Build the FastAPI voice service with provider interfaces and a stub provider.
It must accept current page context for navigation-oriented commands.
At the end, print:
1. request/response schema
2. run command
3. provider gaps

## Prompt 6 — db layer
Read AGENTS.md and TASKS.md.
Complete TASK-006 and TASK-007 only.
Create MySQL migrations, repositories, Redis wiring, rate limits, and idempotency protection.
Do not implement Phase 2 chain features.
At the end, print:
1. migrations added
2. redis usage
3. auth/write protections

## Prompt 7 — Telegram auth
Read AGENTS.md and TASKS.md.
Complete TASK-008 only.
Implement server-side Telegram initData verification and client Telegram context integration.
Support graceful fallback outside Telegram.
At the end, print:
1. auth flow summary
2. tests added
3. fallback behavior

## Prompt 8 — wallet auth abstraction
Read AGENTS.md and TASKS.md.
Complete TASK-009 only.
Implement wallet auth provider interfaces and safe server-side verification paths.
Wallet auth must remain optional for MVP.
At the end, print:
1. providers added
2. what is mocked vs real
3. WebView limitations handled

## Prompt 9 — core MVP product flow
Read AGENTS.md and TASKS.md.
Complete TASK-010 and TASK-015 only.
Implement core catalog/profile/order/support/moderation flows plus observability baseline.
Keep code simple and testable.
At the end, print:
1. user flows completed
2. logs/metrics added
3. remaining P1 work

## Prompt 10 — phase 2 abstractions
Read AGENTS.md and TASKS.md.
Complete TASK-011, TASK-012, and TASK-013 only.
Do not migrate to BW16/LexMess/EinCoin runtime.
Only add contracts, adapters, events, and documentation so later migration is low-risk.
At the end, print:
1. interfaces added
2. centralized adapters added
3. exact future migration points
