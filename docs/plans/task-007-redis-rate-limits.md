# task-007-redis-rate-limits

## Goal
Добавить Redis как слой сессий, кеша и защитных механизмов: rate limiting, idempotency и ephemeral state для Phase 1 MVP.

## Current state
- Redis в архитектуре MVP используется для хранения сессий и других временных данных.
- Telegram auth и будущий wallet auth требуют защиты от abuse и повторных submit.
- Основной API уже должен иметь traceable и security-oriented foundation.

## Constraints
- Не превращать Redis-задачу в общий event bus platform.
- Не выносить в Redis критичные долговременные бизнес-данные.
- Не строить сложную distributed queue system без необходимости.
- Не нарушать centralized MVP simplicity.

## Proposed changes
### 1. Redis integration boundary
Создать инфраструктурные компоненты:
- `RedisClient`
- `SessionStore`
- `RateLimitStore`
- `IdempotencyStore`
- optional `CacheStore`

### 2. Session usage
Использовать Redis для:
- app sessions
- auth bootstrap session state
- temporary login metadata
- logout/revocation support if token model used

### 3. Rate limiting
Ввести лимиты минимум на:
- `POST /auth/telegram`
- future `POST /auth/wallet`
- write-heavy order endpoints
- support/report endpoints
- voice interpret endpoint if proxied through API

Политика:
- deterministic status
- retry guidance where appropriate
- logs with request id only, no sensitive payloads

### 4. Idempotency
Добавить idempotency keys для:
- order creation
- wallet linking attempt
- support ticket creation
- other sensitive write operations

Правило:
- duplicate request with same key returns stable result
- TTL policy documented

### 5. Cache strategy
Допустимый cache scope:
- catalog list fragments
- static settings/config fragments
- lightweight user session-adjacent reads

Не кешировать:
- security-sensitive verification results beyond justified short-lived usage
- raw wallet signatures
- raw Telegram initData
- long-lived authoritative order state without invalidation policy

### 6. TTL policy
Определить TTL категории:
- sessions
- auth nonces
- rate limit buckets
- idempotency keys
- small response caches

### 7. Failure strategy
При недоступности Redis:
- auth may degrade safely
- protected write endpoints may reject rather than operate unsafely
- no silent security bypass
- health/readiness should expose Redis dependency state

### 8. Observability
- metrics for rate limit hits
- metrics for session store availability
- cache hit/miss where useful
- structured logs for idempotency collisions and abuse patterns

### 9. Integration boundaries
Service layer should depend on abstractions:
- `SessionStore`
- `RateLimiter`
- `IdempotencyService`

Не вшивать Redis calls прямо в controllers.

### 10. Documentation
Обновить:
- Redis env vars
- local startup instructions
- rate limit policy summary
- idempotency semantics
- failure mode note

## Risks
- Слишком агрессивные лимиты могут ломать Telegram/WebView UX.
- Слишком слабые лимиты оставят auth endpoints уязвимыми.
- Отсутствие idempotency приведёт к дублям заказов и привязок.
- Redis outage может внезапно ломать авторизацию, если не продумать degradation.
- Cache invalidation легко расширяет scope и порождает трудноуловимые ошибки.

## Validation steps
### Redis validation
- connection succeeds in local stack
- health/readiness reflects Redis dependency status
- Redis env validation works

### Session validation
- login creates session
- logout/revoke invalidates session
- expired session is rejected

### Rate-limit validation
- repeated auth attempts hit deterministic limit
- normal usage remains unaffected
- logs/metrics reflect rate-limit events

### Idempotency validation
- repeated request with same key returns same result
- duplicate order creation does not create multiple records
- TTL expiry behavior is documented and test-covered where possible

### Quality validation
- build passes
- lint passes
- typecheck passes
- tests pass

## Rollback notes
Если Redis integration destabilizes the API:
1. сохранить interfaces and security policy docs
2. оставить only session storage or only rate limiting, whichever is more stable
3. временно отключить nonessential caching
4. не убирать idempotency requirement from critical writes

## Done definition
Задача завершена, если:
- Redis подключён через abstractions
- сессии, rate limits и idempotency работают
- failure mode безопасен
- caching не подменяет источник истины
- docs и env instructions обновлены
