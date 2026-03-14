# task-008-telegram-auth

## Goal
Реализовать безопасную серверную верификацию Telegram WebApp initData и надёжный auth bootstrap для MVP с корректным fallback вне Telegram.

## Current state
- Telegram WebApp является ключевой точкой входа MVP.
- Валидация `initData` отмечена как критически важная для подлинности пользователя.
- Интерфейс должен работать и в Telegram WebView, и вне него.
- Фаза 1 централизована, значит auth и сессии остаются на backend side.

## Constraints
- Нельзя доверять клиенту в вопросе identity verification.
- Нельзя принимать декодированный `user` из WebApp без серверной проверки подписи.
- Нельзя требовать wallet auth для базового входа.
- Нельзя блокировать приложение вне Telegram; нужен fallback mode.
- Нельзя логировать raw `initData`.
- Нельзя превращать задачу в полную user/profile систему — только auth bootstrap.

## Proposed changes
### 1. Define auth flow
#### Inside Telegram
1. Web client detects Telegram WebApp environment
2. Client receives `initData` / `initDataUnsafe`
3. Client sends raw `initData` to backend over HTTPS
4. Backend validates signature/hash according to Telegram WebApp rules
5. Backend extracts trusted user payload
6. Backend creates or updates local user/session
7. Backend returns app session / auth state

#### Outside Telegram
- Client enters fallback mode
- No fake Telegram verification
- App may allow:
  - guest read mode, or
  - local dev mock mode guarded by env flag

### 2. Backend implementation
Добавить в API:
- `POST /auth/telegram`
- optional `GET /auth/me`
- optional `POST /auth/logout`

Responsibilities:
- accept raw `initData`
- validate max age / auth_date skew
- verify Telegram signature server-side
- parse trusted user identity
- upsert user/session
- return safe auth payload

### 3. Verification module
Создать isolated verification module:
- input: raw initData string
- output: verified Telegram user payload or deterministic error
- no framework coupling
- fully unit-tested

Expected concerns:
- canonical field ordering
- hash generation
- missing required fields
- auth_date freshness
- malformed query string

### 4. Session strategy
Phase 1 options:
- secure httpOnly session cookie
or
- signed token + session backing in Redis

Recommended:
- Redis-backed session or short-lived signed session token
- central revoke path
- audit event on login

### 5. Frontend Telegram context
Создать client abstraction:
- `TelegramContextProvider`
- detect Telegram environment
- expose:
  - `isTelegram`
  - `telegramUser` (untrusted until backend confirms)
  - `theme/viewport hints`
  - `initDataAvailable`

Важно:
- frontend state не считается trust source
- trusted auth state приходит только с backend response

### 6. Fallback behavior
Вне Telegram:
- app still boots
- protected actions require authenticated app session
- display clear mode:
  - guest
  - dev mock if enabled
- no silent fake login

### 7. Security hardening
- rate limit `/auth/telegram`
- do not log raw initData
- log only safe metadata:
  - request id
  - result
  - user id after verification
  - failure class
- reject stale or malformed payloads
- normalize error responses

### 8. Data model touchpoints
Минимально нужно:
- user table or user repository
- session store
- audit event or auth log

Не нужно в этой задаче:
- full profile completion
- role system expansion
- wallet linking

### 9. Testing
#### Unit tests
- valid initData accepted
- invalid signature rejected
- malformed payload rejected
- stale auth_date rejected

#### Integration tests
- `/auth/telegram` creates or updates local user
- repeated login for same Telegram identity is stable
- fallback mode outside Telegram does not impersonate a user

#### Frontend tests
- Telegram detection branch
- non-Telegram branch
- protected route behavior with and without session

### 10. Docs
Обновить:
- local dev instructions for Telegram auth
- env vars required for verification
- fallback mode explanation
- auth flow diagram or short sequence note

## Risks
- Неправильная реализация canonical hash verification.
- Излишняя вера в client-side `initDataUnsafe`.
- Логирование чувствительных auth payloads.
- Поломка UX в обычном браузере без Telegram fallback.
- Слишком длинная сессия без revoke strategy.
- Telegram WebView особенности layout/viewport могут смешаться с auth задачей и раздуть scope.

## Validation steps
### Security validation
- only server-side verification path is trusted
- invalid signature returns deterministic 401/403 class response
- stale payload rejected
- raw initData absent from logs

### Functional validation
- Telegram login works end-to-end
- same Telegram user maps to same local identity
- browser fallback mode works and does not auto-auth

### Quality validation
- unit tests for verification module pass
- integration tests for auth endpoint pass
- lint/typecheck/build pass

## Rollback notes
Если endpoint integration ломает existing auth:
1. сохранить isolated verification module
2. feature-flag new Telegram auth route if needed
3. временно вернуть old auth bootstrap only if it does not trust unverified payload
4. не откатывать логическую защиту signature verification

## Done definition
Задача завершена, если:
- Telegram initData проверяется только на сервере
- login flow стабильно создаёт/обновляет локальную сессию
- вне Telegram приложение корректно работает в fallback mode
- auth не опирается на client-side trust
- тесты и docs обновлены
