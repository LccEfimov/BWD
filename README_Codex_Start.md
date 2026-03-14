# README_Codex_Start.md

## What this repo expects from Codex
This repository is built for Codex-driven execution with strict task boundaries.

Before doing any work, Codex must read:
1. `AGENTS.md`
2. `TASKS.md`
3. `docs/IMPLEMENTATION.md`
4. the current relevant `docs/plans/<task-slug>.md` if it exists

Codex must follow the repo rules before making edits.

---

## Product direction
This repo follows a two-phase strategy.

### Phase 1
Ship a centralized MVP with:
- Vite
- React
- TypeScript
- Three.js
- Node.js API
- Python FastAPI voice service
- MySQL
- Redis
- Telegram WebApp entry
- optional wallet sign-in

### Phase 2
After MVP stability:
- migrate reputation boundaries toward BW16
- migrate communications boundaries toward LexMess
- migrate internal reward/payment boundaries toward EinCoin
- keep centralized fallbacks for every migration step

Do not pull blockchain runtime into the critical path during Phase 1.

---

## Non-negotiable constraints
- Build only lawful marketplace/community functionality.
- Do not implement illegal trade support, hidden-service infrastructure, evasion features, laundering flows, or stealth hosting.
- Never store real secrets in code, examples, docs, logs, or screenshots.
- Keep wallet auth optional for MVP.
- Keep 3D optional and non-blocking.
- Keep voice optional and failure-tolerant.
- Telegram WebApp must work, but the app must degrade gracefully outside Telegram.

---

## Recommended Codex mode
Use `gpt-5.4` for most tasks.
Prefer one repo task per run.
Do not combine unrelated tasks.

If using Codex locally:
- run from the repository root
- keep validation commands available
- prefer cached or restricted web access unless the task truly needs external docs

If using Codex Cloud:
- assume agent internet is blocked by default
- enable internet only when the task actually needs external documentation or package/network access
- keep approvals conservative for DB, infra, and filesystem actions outside the repo

---

## Mandatory execution pattern
For each task, Codex must do this in order:

1. Read repo instructions.
2. Inspect the existing code first.
3. Decide whether a plan file is required.
4. If required, create or update `docs/plans/<task-slug>.md`.
5. Make scoped edits only for the current task.
6. Run validation commands.
7. Fix introduced failures.
8. Print a structured handoff.

---

## When a plan file is required
A plan file is mandatory if:
- more than 3 files are likely to change
- DB schema changes
- auth/session/security changes
- deployment or infra changes
- new provider integration is introduced
- the task needs multiple edit/test loops

Plan format:
- Goal
- Current state
- Constraints
- Proposed changes
- Risks
- Validation steps
- Rollback notes

---

## Required task handoff format
After every Codex run, print:

1. changed files
2. what changed
3. validation commands
4. risks / unresolved items
5. next recommended task

If DB/auth/infra changed, also print:
6. rollback notes

---

## Task order
Run tasks in this order unless a human overrides it:

1. TASK-001 — monorepo skeleton
2. TASK-002 — secrets/config hardening
3. TASK-003 — web shell and routing
4. TASK-004 — API bootstrap
5. TASK-005 — voice service bootstrap
6. TASK-006 — MySQL schema and repositories
7. TASK-007 — Redis, sessions, rate limits, idempotency
8. TASK-008 — Telegram WebApp auth integration
9. TASK-009 — wallet auth abstraction
10. TASK-010 — catalog/profile/order/support flows
11. TASK-015 — observability baseline
12. TASK-011 — reputation abstraction
13. TASK-012 — communications abstraction
14. TASK-013 — internal rewards abstraction
15. TASK-014 — infra/deployment/docs

---

## Immediate project priorities
These are top priority even before broad feature work:

- remove any exposed secrets
- enforce env validation on boot
- make Telegram initData verification server-side
- make wallet verification server-side
- isolate provider-specific voice logic
- ensure no critical flow depends on 3D, wallet, or voice availability
- keep small-screen and Telegram WebView layouts fully usable

---

## Definition of done
A task is done only if:
- requested scope is implemented
- build passes
- lint passes
- typecheck passes
- relevant tests or smoke checks pass
- no secret leakage is introduced
- docs are updated if behavior changed

---

## First-run prompts

### Prompt 1
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-001` only.
Create the monorepo skeleton and base workspace tooling for:
- `apps/web`
- `apps/api`
- `apps/voice`
- `packages/ui`
- `packages/shared`
- `packages/contracts`
- `infra`
- `docs`

Keep changes minimal and production-oriented.
At the end print:
- changed files
- run commands
- blockers

### Prompt 2
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-002` only.
Audit the repository for hardcoded secrets, unsafe config patterns, and missing env validation.
Replace them with env-driven configuration and strict startup validation.
Do not expand into product features.
At the end print:
- changed files
- required env vars
- risks found
- rollback notes if relevant

### Prompt 3
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-003` only.
Build the mobile-first web shell with routing and graceful 3D fallback.
The UI must remain usable in Telegram WebView and on small screens.
Do not overinvest in visual polish yet.
At the end print:
- routes added
- local preview commands
- layout caveats

### Prompt 4
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-004` only.
Create the Node API with:
- health
- auth
- users
- catalog
- orders
- wallets
- admin

Use strict validation, structured errors, and trace IDs.
At the end print:
- endpoints added
- validation commands
- missing integrations

### Prompt 5
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-005` only.
Create the Python FastAPI voice service with provider abstractions and a stub provider.
Requests must include page context for navigation-aware behavior.
At the end print:
- request/response schema
- run commands
- provider gaps

### Prompt 6
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-006` and `TASK-007` only.
Create MySQL migrations, repositories, Redis wiring, sessions, rate limits, and idempotency protection.
Do not add any Phase 2 blockchain runtime.
At the end print:
- migrations added
- redis/session usage
- write protections
- rollback notes

### Prompt 7
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-008` only.
Implement server-side Telegram initData verification and client Telegram context handling.
Support clean fallback outside Telegram.
At the end print:
- auth flow summary
- tests added
- fallback behavior

### Prompt 8
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-009` only.
Implement wallet auth via provider interfaces and safe server-side verification.
Wallet auth must remain optional for MVP.
At the end print:
- providers added
- mocked vs real parts
- Telegram WebView limitations handled

### Prompt 9
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-010` and `TASK-015` only.
Implement the core MVP flows:
- catalog
- profile
- orders
- support
- moderation
- observability baseline

Keep the implementation simple and testable.
At the end print:
- completed user flows
- logs/metrics added
- remaining P1 work

### Prompt 10
Read `AGENTS.md`, `TASKS.md`, and `docs/IMPLEMENTATION.md`.
Complete `TASK-011`, `TASK-012`, and `TASK-013` only.
Do not migrate runtime behavior to BW16, LexMess, or EinCoin.
Only add interfaces, centralized adapters, events, and migration notes.
At the end print:
- interfaces added
- centralized adapters added
- future migration points
