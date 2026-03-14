# TASKS.md

## Общие правила
- Работать только в рамках lawful privacy-first marketplace/community platform.
- Не реализовывать illegal trade, hidden services, anti-forensics, evasive infra, laundering flows, stealth hosting.
- Секреты никогда не хранить в коде, примерах, моках, логах, README.
- Любая задача считается завершенной только если есть:
  - build
  - lint
  - typecheck
  - tests/smoke where meaningful
  - updated docs for behavior changes

## Приоритеты
P0:
- secret hygiene
- env validation
- auth correctness
- Telegram initData verification
- rate limits
- audit/security logging
- stable app shell and deployment

P1:
- catalog
- profiles
- orders
- wallet sign-in abstraction
- voice navigation
- moderation/admin basics

P2:
- reputation abstraction
- LexMess/BW16/EinCoin interfaces
- migration-ready repositories/adapters
- advanced observability and performance

---

## TASK-001 — Monorepo skeleton
### Goal
Create the repo structure and base tooling.

### Scope
- create:
  - `/apps/web`
  - `/apps/api`
  - `/apps/voice`
  - `/packages/ui`
  - `/packages/shared`
  - `/packages/contracts`
  - `/infra`
  - `/docs`
  - `/.github`
- choose workspace tooling
- add root scripts:
  - `dev`
  - `build`
  - `lint`
  - `typecheck`
  - `test`

### Deliverables
- workspace config
- root package manager config
- root README
- initial AGENTS.md
- editor/formatter configs

### Done when
- fresh install works
- all root scripts run
- empty apps boot without runtime errors

---

## TASK-002 — Secrets and configuration hardening
### Goal
Eliminate secret leakage risk and make boot-time config strict.

### Scope
- inventory all secrets and external credentials
- move secrets to env files and secret manager-compatible layout
- add runtime env schema validation
- add `.env.example` without real values
- redact sensitive values from logs
- add preflight config check on startup

### Special note
This task is mandatory before feature expansion.

### Done when
- no hardcoded keys remain
- boot fails fast on invalid env
- docs explain required env vars

---

## TASK-003 — Web shell and routing
### Goal
Ship the front-end shell for MVP.

### Scope
- Vite + React + TypeScript
- app layout
- mobile-first routing
- theme tokens
- safe 3D landing shell with graceful fallback
- pages:
  - home
  - catalog
  - profile
  - orders
  - support
  - settings

### Constraints
- 3D must never block core actions
- Telegram WebApp viewport quirks must be handled
- accessibility and small-screen layout matter

### Done when
- app opens on mobile widths cleanly
- no route crashes
- layout remains usable without 3D

---

## TASK-004 — API bootstrap
### Goal
Create the main Node API service.

### Scope
- framework bootstrap
- modules:
  - health
  - auth
  - users
  - catalog
  - orders
  - wallets
  - admin
- request validation
- structured errors
- trace IDs
- OpenAPI or equivalent contract export

### Done when
- health endpoint passes
- module boundaries are clean
- validation errors are deterministic

---

## TASK-005 — Voice service bootstrap
### Goal
Create the Python FastAPI voice service for navigation-oriented assistant flows.

### Scope
- FastAPI app
- provider abstraction for STT/TTS
- stub provider implementation
- request schema including page context
- timeout/retry policy
- sanitized logs

### Constraints
- do not persist raw voice payloads by default
- provider-specific code must stay isolated

### Done when
- service accepts context-aware command requests
- stubbed integration test passes
- provider swap is straightforward

---

## TASK-006 — Database and persistence layer
### Goal
Model the centralized MVP data layer.

### Scope
- MySQL schema + migrations for:
  - users
  - sessions
  - catalog items
  - orders
  - reviews
  - moderation flags
  - audit events
- repository interfaces
- centralized implementations

### Architectural rule
Do not call ORM directly from handlers/controllers.
Use repository/service layers.

### Done when
- migrations are repeatable
- repositories are covered by tests
- schema supports MVP flows without BW16 runtime dependency

---

## TASK-007 — Redis, sessions, caching, rate limits
### Goal
Add resilience and baseline abuse protection.

### Scope
- session/cache wiring
- auth/session storage where needed
- rate limiting
- idempotency strategy for sensitive writes
- background job queue if necessary

### Done when
- rate limits exist on auth and write-heavy endpoints
- cache invalidation rules are documented
- critical writes are protected from double-submit

---

## TASK-008 — Telegram WebApp integration
### Goal
Make Telegram WebApp a first-class MVP entry point.

### Scope
- initData parsing and verification
- user bootstrap from Telegram identity
- session issuance
- client-side Telegram context provider
- fallback behavior outside Telegram

### Priority
High. PDF explicitly treats Telegram WebApp as a core MVP differentiator.

### Done when
- verification is server-side and tested
- UI works both inside and outside Telegram
- auth flow is not stubbed

---

## TASK-009 — Wallet auth abstraction
### Goal
Add wallet-based sign-in as an abstraction layer, not as core business dependency.

### Scope
- provider interface for wallet auth
- adapters:
  - TON
  - EVM
  - Solana
- server-side signature verification
- account linking model

### Constraints
- no seed phrase handling
- no client-trusted verification
- wallet auth must be optional for MVP
- Telegram WebView limitations must be respected

### Done when
- one test flow works per adapter or a mocked equivalent
- account linking is reversible and audited
- auth remains usable without wallet

---

## TASK-010 — Catalog, orders, profile, support
### Goal
Implement the core MVP product flows.

### Scope
- catalog browse/search/filter
- item details
- seller/profile card
- cart/order intent
- order states
- support/contact flow
- basic review submission
- moderation/report flow

### Done when
- end-to-end happy path exists
- profile and order states are visible in UI
- audit trail exists for writes

---

## TASK-011 — Reputation abstraction
### Goal
Prepare for Phase 2 without migrating yet.

### Scope
- define `ReputationService` contract
- centralized implementation backed by MySQL
- event model for later BW16 migration
- API and UI consume contract only

### Done when
- no direct SQL assumptions leak into business logic
- reputation reads/writes can be swapped to chain adapter later

---

## TASK-012 — Communications abstraction
### Goal
Prepare future LexMess integration.

### Scope
- define message/room/identity contracts
- create centralized placeholder adapter
- document E2EE-ready boundaries
- do not implement full production messenger yet

### Done when
- product code depends on interface only
- direct future mapping to LexMess is documented

---

## TASK-013 — Internal rewards/payment abstraction
### Goal
Prepare future EinCoin integration.

### Scope
- define internal ledger/reward interfaces
- centralized points ledger for MVP
- event hooks for:
  - review quality
  - dispute resolution contribution
  - testing participation
  - verified helpful actions
- no speculative token runtime in MVP

### Done when
- reward actions are explicit and auditable
- swapping to EIN-backed implementation later is feasible

---

## TASK-014 — Infra and deployment
### Goal
Make local and server deployment reproducible.

### Scope
- Docker Compose for local stack
- Nginx config
- health checks
- service dependency order
- backup/restore basics
- migration entrypoints
- production env documentation for Ubuntu 24.04

### Done when
- one-command local up works
- reverse proxy routes are documented
- failure modes are visible and recoverable

---

## TASK-015 — Observability and security baseline
### Goal
Add operational visibility.

### Scope
- structured logs
- metrics
- request IDs
- security events
- error reporting hooks
- admin audit trail
- dashboard/readiness notes

### Done when
- major services expose health + metrics
- auth/order failures are traceable
- sensitive data is redacted

---

## TASK-016 — Documentation and smoke validation
### Goal
Leave the repo usable by a new engineer or agent.

### Scope
- architecture overview
- local setup
- deployment guide
- env reference
- test matrix
- smoke test checklist
- migration strategy note for BW16/LexMess/EinCoin

### Done when
- another engineer can boot the stack from docs
- docs match actual commands
- all MVP boundaries vs Phase 2 boundaries are explicit
