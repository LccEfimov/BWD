# MASTER_PLAN.md

## 1. Project mission
Build BigWig.Online as a lawful privacy-first marketplace/community platform with a staged architecture:
- Phase 1: centralized MVP
- Phase 2: gradual migration to BW16, LexMess, and EinCoin through stable interfaces

The system must remain:
- production-oriented
- mobile-first
- Telegram-first
- security-aware
- migration-ready

---

## 2. Non-negotiable boundaries
Do not implement, optimize, or document:
- illegal trade support
- hidden-service infrastructure
- anti-forensics
- law-enforcement evasion
- laundering mechanics
- stealth hosting
- unsafe anonymity tooling
- wallet draining
- seed phrase collection
- secret exfiltration

Allowed scope:
- lawful commerce UX
- privacy-preserving account design
- Telegram WebApp integration
- wallet-based sign-in
- catalog, profile, orders, moderation, support
- voice navigation assistant
- observability
- deployment
- migration abstractions for future decentralized components

---

## 3. Product phases

### Phase 1 — Centralized MVP
Goal:
Ship a fast, attractive, measurable MVP.

Stack:
- frontend: Vite + React + TypeScript + Three.js
- main API: Node.js + TypeScript
- voice service: Python + FastAPI
- infra: Nginx + Docker Compose
- data: MySQL 8 + Redis
- entry point: Telegram WebApp

Rules:
- all critical business state remains centralized
- blockchain is not a runtime dependency
- voice and wallet remain optional
- 3D must never block critical flows
- app must remain usable outside Telegram

Success metrics:
- active users
- session retention
- order/support flow completion
- auth stability
- mobile usability
- operational stability

### Phase 2 — Gradual decentralization
Start only after MVP is stable and measured.

Migration order:
1. reputation abstraction -> BW16-backed adapter
2. communications abstraction -> LexMess-backed adapter
3. internal rewards abstraction -> EinCoin-backed adapter
4. optional advanced identity proofs and cryptographic privacy layers

Rules:
- no breaking changes for existing MVP users
- every decentralized component has a centralized fallback
- all migration paths go through interfaces/adapters
- no direct service rewrites from storage-specific logic

---

## 4. Core architecture

### Frontend
- SPA on Vite + React + TypeScript
- mobile-first responsive layout
- Telegram WebView aware
- safe 3D shell with graceful fallback
- page context available for voice interpretation

### API
- Node.js service
- Express or NestJS, depending on repo reality
- auth, users, catalog, orders, wallets, admin
- strict validation
- deterministic errors
- structured logs
- request IDs

### Voice
- separate Python FastAPI service
- provider abstraction for STT/TTS
- context-aware intent interpretation
- no raw audio persistence by default
- no provider secrets on the client

### Persistence
- MySQL for durable relational data
- Redis for sessions, rate limiting, idempotency, ephemeral state

### Infra
- Docker Compose for local/dev stack
- Nginx as reverse proxy
- Ubuntu 24.04 production target
- env-based config only

---

## 5. Repo structure
Expected top-level layout:

- /apps/web
- /apps/api
- /apps/voice
- /packages/ui
- /packages/shared
- /packages/contracts
- /infra
- /docs

Rules:
- keep domain logic out of UI components
- put cross-service contracts in shared packages
- isolate provider-specific logic
- keep service boundaries explicit

---

## 6. Mandatory documents
The repository should contain:

- AGENTS.md
- TASKS.md
- docs/IMPLEMENTATION.md
- docs/plans/task-001-bootstrap.md
- docs/plans/task-002-secrets.md
- docs/plans/task-003-web-shell.md
- docs/plans/task-004-api-bootstrap.md
- docs/plans/task-005-voice-service.md
- docs/plans/task-006-db-layer.md
- docs/plans/task-007-redis-rate-limits.md
- docs/plans/task-008-telegram-auth.md
- docs/plans/task-009-wallet-auth.md
- docs/plans/task-010-core-mvp-flows.md
- docs/plans/task-011-reputation-abstraction.md
- docs/plans/task-012-communications-abstraction.md
- docs/plans/task-013-rewards-abstraction.md
- docs/plans/task-014-infra-deploy.md
- docs/plans/task-015-observability.md
- README_Codex_Start.md
- CODEX_RUN_TEMPLATE.md

---

## 7. Codex operating model

### Always-start sequence
Before editing code:
1. Read `AGENTS.md`
2. Read `TASKS.md`
3. Read `docs/IMPLEMENTATION.md`
4. Read the current task plan in `docs/plans/`
5. Inspect the existing code before changing anything
6. Keep scope limited to the current task

### Plan-file rule
A plan file is mandatory if:
- more than 3 files change
- DB schema changes
- auth/session/security changes
- infra/deployment changes
- external providers change
- the task will likely take multiple edit/test loops

Plan file format:
- Goal
- Current state
- Constraints
- Proposed changes
- Risks
- Validation steps
- Rollback notes

### Task handoff format
After each Codex run, print:
1. changed files
2. what changed
3. validation commands
4. risks / unresolved items
5. next recommended task

If DB/auth/infra changed, also print:
6. rollback notes

---

## 8. Security-first policy
These tasks outrank feature work:

1. remove hardcoded secrets
2. move secrets to env-driven config
3. add startup env validation
4. redact sensitive logs
5. add rate limits on auth and write-heavy endpoints
6. verify Telegram initData on the server
7. verify wallet signatures on the server
8. isolate provider-specific voice credentials
9. keep raw secrets, signatures, and auth payloads out of logs

Never commit:
- API keys
- DB passwords
- private keys
- seed phrases
- JWT secrets
- Telegram secrets
- real provider credentials

---

## 9. Domain plan

### Auth
- Telegram WebApp auth bootstrap
- fallback outside Telegram
- optional wallet linking/sign-in
- session inspection/logout
- session storage and revocation

### Users and profiles
- local user identity
- profile basics
- seller summary
- visibility controls placeholder

### Catalog
- list/search/filter/sort
- item details
- seller relationship
- moderation state

### Orders
- order intent
- order state machine
- order events
- dispute hook

### Support
- support entry point
- support threads/messages
- escalation path

### Reviews
- review creation after eligible order states
- moderation/report path
- review-derived signals

### Moderation
- report item/profile/review/message
- reason codes
- admin action hooks
- audit trail

### Reputation
- centralized implementation now
- event-driven contract
- future BW16 swap point

### Communications
- centralized support/community boundary now
- future LexMess swap point

### Rewards
- centralized internal ledger now
- future EinCoin swap point

---

## 10. Task order
Execute in this order unless a human overrides it:

1. TASK-001 — monorepo skeleton
2. TASK-002 — secrets/config hardening
3. TASK-003 — web shell and routing
4. TASK-004 — API bootstrap
5. TASK-005 — voice service bootstrap
6. TASK-006 — MySQL schema and repositories
7. TASK-007 — Redis, sessions, rate limits, idempotency
8. TASK-008 — Telegram WebApp auth integration
9. TASK-009 — wallet auth abstraction
10. TASK-010 — core MVP flows
11. TASK-015 — observability baseline
12. TASK-011 — reputation abstraction
13. TASK-012 — communications abstraction
14. TASK-013 — rewards abstraction
15. TASK-014 — infra/deployment/docs

---

## 11. Dependency graph

### Hard prerequisites
- TASK-001 before all implementation tasks
- TASK-002 before broad feature work
- TASK-004 before TASK-006/007/008/009/010
- TASK-006 before stable order/review/moderation persistence
- TASK-007 before production-shaped auth/write safety
- TASK-008 before Telegram-first auth is considered usable
- TASK-010 before reputation/rewards become meaningful
- TASK-015 before serious MVP rollout

### Soft prerequisites
- TASK-003 before UX-heavy flow work
- TASK-005 before real voice integration
- TASK-011/012/013 after core centralized flows exist
- TASK-014 after the services are real enough to deploy reproducibly

---

## 12. Quality gates

### Code quality
- build passes
- lint passes
- typecheck passes
- no secret leakage
- docs updated if behavior changed

### Runtime quality
- app boots locally
- API health endpoint works
- voice health endpoint works
- Telegram fallback works
- Redis/MySQL wiring works
- core write flows validated

### Security quality
- no client-trusted auth
- no raw initData trust
- no raw signature trust
- no unbounded admin access
- no sensitive log leakage

---

## 13. Definition of done
A task is done only if:
- requested scope is implemented
- relevant validations pass
- no unrelated refactors expand scope
- rollback notes exist when needed
- documentation is updated
- future migration boundaries are preserved

The project reaches Phase 1 completion only if:
- Telegram-first MVP is usable
- mobile UX is stable
- order/support/review/moderation flows work
- secrets/auth/session handling is hardened
- observability exists
- infra is reproducible

Phase 2 does not begin until these conditions are met.

---

## 14. Migration strategy for Phase 2

### Principle
Use hidden integration / interface abstraction:
- callers depend on service contracts
- adapters implement current storage/runtime
- later adapters replace centralized implementations

### Future interfaces
- UserRepository
- CatalogRepository
- OrderRepository
- ReputationService
- MessagingService
- RewardLedgerService

### Migration sequence
1. Reputation becomes event-backed and BW16-compatible
2. Communications adopt LexMess-compatible envelope and room model
3. Internal rewards map to EIN issuance logic
4. Optional advanced identity/privacy enhancements are layered in later

---

## 15. Risk register

### High risk
- leaked secrets
- fake Telegram identity trust
- weak wallet challenge/verification
- provider-specific voice code coupled to product logic
- mobile layout failures in Telegram WebView
- direct ORM leakage into API contracts

### Medium risk
- oversized 3D scope
- support/dispute scope explosion
- premature reputation formula hardening
- rewards gamification before abuse controls
- overdesign of future decentralization

### Low risk
- naming/style inconsistency
- minor tooling changes
- optional visual polish delays

---

## 16. Operating principles for humans and Codex
- keep scope small
- inspect before editing
- validate after each milestone
- do not combine unrelated tasks
- keep architecture explicit
- prefer boring, testable code
- do not add Phase 2 runtime early
- treat migration readiness as an interface problem, not a hype problem

---

## 17. Recommended first execution wave

### Wave 1
- TASK-001
- TASK-002
- TASK-003
- TASK-004

Goal:
get a clean shell, stable API foundation, and secret-safe config baseline

### Wave 2
- TASK-005
- TASK-006
- TASK-007
- TASK-008

Goal:
make the system real: persistence, sessions, Telegram auth, voice boundary

### Wave 3
- TASK-009
- TASK-010
- TASK-015

Goal:
deliver the usable centralized MVP

### Wave 4
- TASK-011
- TASK-012
- TASK-013
- TASK-014

Goal:
prepare migration points and reproducible deployment without early decentralization

---

## 18. Final rule
BigWig.Online succeeds in Phase 1 not by shipping every futuristic component immediately, but by shipping a secure, usable, Telegram-friendly MVP whose centralized internals are already shaped for later replacement.
