# task-004-api-bootstrap

## Goal
Поднять основной Node API как централизованный backend Phase 1 MVP: чистая модульная структура, строгая валидация, предсказуемые ошибки, traceability и безопасный auth-ready foundation.

## Current state
- В архитектуре MVP основной API-шлюз и логика аутентификации должны жить в Node.js на Express или NestJS.
- Этот сервис отвечает за HTTP-запросы, маршрутизацию, аутентификацию и взаимодействие с другими сервисами.
- Особо критична безопасная обработка данных Telegram WebApp.
- MVP остаётся централизованным: пользователи, товары, заказы и сессии живут на серверной стороне.

## Constraints
- Не реализовывать в этой задаче полную бизнес-логику каталога/заказов.
- Не реализовывать полный wallet auth flow.
- Не внедрять Phase 2 runtime dependencies.
- Не смешивать transport, validation и business logic в одном слое.
- Не оставлять auth routes как заглушки без структуры для дальнейшей защиты.

## Proposed changes
### 1. Choose framework
Предпочтение:
- NestJS, если важна строгая модульность и DI
- Express, если repo уже выстроен вокруг него

Правило:
- не мигрировать между Express и Nest без веской причины

### 2. Core service structure
Создать модули/папки:
- `health`
- `auth`
- `users`
- `catalog`
- `orders`
- `wallets`
- `admin`

Плюс инфраструктурные слои:
- `config`
- `logger`
- `middleware`
- `errors`
- `repositories`
- `services`
- `contracts`

### 3. Bootstrap concerns
На старте сервиса:
- env validation
- logger init
- request id / trace id middleware
- security headers baseline
- body size limits
- CORS policy placeholder
- graceful shutdown hooks

### 4. Health endpoints
Минимум:
- `GET /health`
- optional `GET /ready`
- optional `GET /version`

`/ready` может проверять:
- config loaded
- DB reachable later
- Redis reachable later

На bootstrap этапе допустим простой readiness skeleton.

### 5. Error model
Создать единый error contract:
- deterministic status codes
- normalized error codes
- request id in responses when relevant
- no leakage of stack traces in production
- validation errors are structured and machine-readable

### 6. Request validation
- runtime validation for DTOs
- sanitize external inputs
- no raw request trust
- clear distinction between public DTO and internal domain models

### 7. Auth-ready foundation
Подготовить endpoints and services for:
- Telegram auth bootstrap
- session inspection
- logout

Но:
- детальная реализация Telegram signature verification идёт в task-008
- здесь только безопасный каркас и interfaces

### 8. Module placeholders
#### users
- get current user placeholder
- user service boundary

#### catalog
- list/search placeholder
- service boundary only

#### orders
- order intent/state placeholder
- service boundary only

#### wallets
- wallet linking boundary
- no real signature verification yet

#### admin
- isolated route namespace
- role-guard placeholder
- audit hooks placeholder

### 9. Logging and traceability
- structured logs only
- request id on inbound requests
- response timing
- safe metadata logging
- redact sensitive fields

### 10. Security baseline
- rate-limit hooks planned
- input validation enforced
- auth middleware boundaries defined
- no unsafe debug routes
- no permissive admin defaults

### 11. Contracts and docs
- API route map
- startup instructions
- env list
- error response format
- request/response examples with no secrets

## Risks
- Перегрузка bootstrap-задачи реальной бизнес-логикой.
- Слабое разделение между controllers and services.
- Нестабильный error format усложнит frontend integration.
- Слишком ранняя реализация wallet logic без криптографической проработки.
- Отсутствие request id ухудшит трассировку ошибок между сервисами.

## Validation steps
### Service validation
- API service starts locally
- `GET /health` returns 200
- config errors fail fast at startup

### Contract validation
- invalid request payload returns deterministic validation error
- unknown route returns normalized not-found response
- production mode does not leak stack traces

### Structural validation
- module boundaries exist
- no direct business logic in route handlers beyond orchestration
- logger and error layers are reusable

### Quality validation
- build passes
- lint passes
- typecheck passes
- tests or smoke checks pass

## Rollback notes
Если выбранный framework конфликтует с repo:
1. сохранить module map and contracts
2. откатить только framework-specific bootstrap
3. не терять config/error/logger conventions
4. сохранить route design and folder plan in docs

## Done definition
Задача завершена, если:
- основной API поднимается
- есть чистая модульная структура
- валидация и error model работают
- auth/catalog/orders/wallets/admin имеют безопасные skeleton boundaries
- сервис готов к task-006/007/008 без архитектурного передела
