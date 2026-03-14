# AGENTS.md

## Purpose
Build BigWig.Online as a lawful privacy-first marketplace/community platform with a staged architecture:
- Phase 1: centralized MVP
- Phase 2: gradual migration to BW16, LexMess, and EinCoin through stable interfaces

The repo must remain production-oriented, testable, and migration-ready.

---

## Hard boundaries
Do not implement, optimize, or document:
- illegal trade flows
- hidden-service deployment
- anti-forensics
- law-enforcement evasion
- laundering mechanics
- stealth infrastructure
- unsafe anonymity tooling
- wallet draining, seed phrase collection, or secret exfiltration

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

## Product strategy
### Phase 1 — Centralized MVP
Primary goal:
Ship a fast, attractive, measurable MVP.

Required stack:
- frontend: Vite + React + TypeScript + Three.js
- gateway/api: Node.js + TypeScript
- voice service: Python + FastAPI
- infra: Nginx + Docker Compose
- data: MySQL 8 + Redis
- entry point: Telegram WebApp

Rules:
- all critical business state stays centralized in MVP
- blockchain is not a runtime dependency in Phase 1
- voice and wallet features must remain optional and failure-tolerant
- UX must remain usable if 3D, voice, or wallet integration is unavailable

### Phase 2 — Gradual decentralization
Only starts after MVP is stable and measured.

Migration order:
1. reputation abstraction
2. communications abstraction
3. internal reward/payment abstraction
4. optional chain-backed persistence
5. optional DID/VC/ZKP-oriented identity enhancements

Rules:
- do not break MVP flows
- every decentralized component must have a centralized fallback
- use interfaces and adapters before writing alternative implementations

---

## Repo shape
Expected top-level layout:
- /apps/web
- /apps/api
- /apps/voice
- /packages/ui
- /packages/shared
- /packages/contracts
- /infra
- /docs

Keep domain logic out of UI components.
Put cross-service contracts in shared packages.
Keep provider-specific logic isolated.

---

## Always-start checklist
Before editing code:
1. Read this file.
2. Inspect existing code and configs first.
3. Identify whether task affects:
   - DB schema
   - auth/session/security
   - deployment/infra
   - external providers
4. If yes, create or update a plan file in `docs/plans/<task-slug>.md`.
5. Keep changes scoped to the task.
6. Validate after each milestone.

---

## Plan-file rule
Create `docs/plans/<task-slug>.md` before broad edits if any is true:
- more than 3 files will change
- database schema changes
- auth/session behavior changes
- deployment or infra changes
- external integration added or changed
- task likely needs more than one edit/test loop

Plan file format:
- Goal
- Current state
- Constraints
- Proposed changes
- Risks
- Validation steps
- Rollback notes

The current plan file is the source of truth for that task.

---

## Security-first policy
These tasks outrank feature work:
1. remove hardcoded secrets
2. move all secrets to env or secret manager compatible config
3. add strict runtime env validation
4. add structured error handling
5. add rate limits on auth and write-heavy endpoints
6. redact sensitive data from logs
7. ensure Telegram initData verification is server-side
8. ensure wallet signature verification is server-side
9. ensure voice provider credentials are never exposed client-side

Never commit:
- API keys
- IAM tokens
- DB passwords
- private keys
- wallet secrets
- recovery phrases
- real production endpoints in examples unless explicitly intended

---

## Architecture rules
- Prefer boring, explicit, testable code.
- Use interfaces/adapters for storage, wallet auth, communications, and rewards.
- Avoid direct vendor coupling in business logic.
- Do not call ORM directly from route handlers.
- Use service + repository layers.
- Add migrations instead of manual DB edits.
- Fail fast on invalid configuration at startup.
- Keep 3D effects isolated from critical product flows.
- Build mobile-first, especially for Telegram WebApp contexts.

---

## Core domains
Required MVP domains:
- auth
- users
- profiles
- catalog
- orders
- wallets
- support
- moderation
- audit
- reputation abstraction
- communications abstraction
- internal rewards abstraction

---

## Backend rules
- Use strict request validation.
- Use deterministic error shapes.
- Generate request IDs / trace IDs.
- Isolate admin routes and protect them with role checks.
- Make sensitive writes idempotent where appropriate.
- Add audit events for auth, moderation, order state changes, and wallet linking.
- Keep controllers thin.
- Put business rules in services.

---

## Frontend rules
- Mobile-first layouts are mandatory.
- Telegram WebApp compatibility takes precedence over desktop polish.
- Provide graceful fallback outside Telegram.
- 3D must never block navigation, auth, catalog, order, or support flows.
- Avoid oversized persistent overlays.
- Every screen must remain scrollable on small heights.
- Handle viewport resizing and WebView constraints explicitly.

---

## Voice service rules
- Python FastAPI service only.
- STT/TTS providers must be behind interfaces.
- Requests must include current page context.
- Add timeouts, retries, quotas, and sanitized logs.
- Do not persist raw voice payloads by default.
- Return structured intents/actions, not fragile free-form strings only.

---

## Telegram rules
- Verify Telegram initData server-side.
- Never trust client-decoded identity without server verification.
- Support local/dev fallback outside Telegram.
- Keep auth bootstrap simple and testable.

---

## Wallet rules
- Wallet auth is optional in MVP.
- Verification must happen server-side.
- Do not request or store seed phrases.
- Support adapters, not hardcoded single-provider logic.
- Prefer TON integration patterns that work reliably in Telegram WebView.
- Keep wallet linking reversible and auditable.

---

## Data rules
Centralized Phase 1 persistence:
- MySQL: users, profiles, catalog, orders, reviews, moderation flags, audit events
- Redis: sessions, cache, rate limiting, ephemeral state

All future decentralized targets must be represented first by interfaces:
- ReputationService
- MessagingService
- RewardLedgerService
- UserRepository
- CatalogRepository
- OrderRepository

---

## Migration rules for Phase 2
Do not migrate runtime behavior yet.
Only prepare interfaces, events, and adapter boundaries.

Migration sequence:
1. reputation -> BW16-backed adapter
2. messaging -> LexMess-backed adapter
3. internal rewards -> EinCoin-backed adapter
4. optional identity proofs -> DID/VC/ZKP-oriented extension

Every migration-ready interface must have:
- centralized implementation
- documented event model
- swap points
- tests proving interface stability

---

## Coding standards
- TypeScript strict mode
- Python type hints for public service code
- Zod or equivalent runtime validation
- no `any` without inline justification
- no giant files
- split by domain and responsibility
- comments only for design intent or non-obvious constraints
- prefer explicit names over abbreviations

---

## Testing standards
A task is not done unless the relevant checks pass:
- build
- lint
- typecheck
- tests or smoke tests where meaningful

Minimum test priorities:
- env validation
- Telegram initData verification
- wallet verification flow
- auth/session flow
- order lifecycle
- moderation/report flow
- repository behavior
- voice intent parsing contract
- health checks

---

## Documentation standards
If behavior changes, update docs in the same task.
Required docs over time:
- architecture overview
- local setup
- env reference
- deployment guide
- smoke test checklist
- migration notes for BW16/LexMess/EinCoin

---

## Output contract for every Codex task
At the end of each task, print:
1. changed files
2. summary of what changed
3. validation commands
4. risks / unresolved items
5. next recommended task

If DB/auth/infra changed, also print:
6. rollback notes

---

## Execution discipline
- Do not combine unrelated tasks.
- Prefer one TASK-xxx per run unless explicitly grouped.
- Keep diffs scoped.
- Inspect before editing.
- Validate after each milestone.
- Fix newly introduced failures before expanding scope.
- Do not rewrite unrelated files.
- Surface blockers early and concretely.

---

## Suggested task order
1. monorepo skeleton
2. secrets/config hardening
3. web shell and routing
4. api bootstrap
5. voice service bootstrap
6. mysql schema + repositories
7. redis + rate limits + idempotency
8. Telegram WebApp auth integration
9. wallet auth abstraction
10. catalog/profile/order/support flows
11. observability baseline
12. reputation abstraction
13. communications abstraction
14. internal rewards abstraction
15. deployment and docs

---

## Done definition
A task is done only if:
- requested scope is implemented
- validations pass
- no secret leakage is introduced
- documentation is updated if needed
- changes remain compatible with the staged MVP -> decentralization strategy
