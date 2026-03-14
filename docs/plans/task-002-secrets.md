# task-002-secrets

## Goal
Устранить утечки и слабые места в конфигурации: убрать секреты из кода, перевести конфигурацию на env-driven модель, добавить строгую boot-time валидацию и безопасное логирование.

## Current state
- В проектной документации уже обозначен критический риск утечки ключа внешнего speech-провайдера.
- Отдельно отмечены нереализованные или частично заглушенные зоны:
  - wallet auth verification
  - provider token acquisition
  - external credential handling
- Для MVP требуется использование env-переменных для БД, Redis, Telegram и voice providers.

## Constraints
- Не внедрять в этой задаче продуктовые фичи.
- Не менять UX.
- Не выполнять полноценный refactor всех сервисов, только secret/config/security baseline.
- Не хранить реальные значения в `.env.example`.
- Не печатать секреты в логах, stack traces и примерах.
- Не добавлять external secret manager runtime dependency, если это блокирует локальный dev; достаточно совместимой схемы.

## Proposed changes
### 1. Secret inventory
Просканировать репозиторий на:
- API keys
- IAM tokens
- DB passwords
- JWT secrets
- Telegram bot/app secrets
- wallet private keys
- cloud credentials
- hardcoded URLs with embedded credentials

Искать в:
- `.ts`, `.tsx`, `.js`, `.py`, `.json`, `.yaml`, `.yml`, `.env*`, `.md`, shell scripts, Docker configs

### 2. Remove hardcoded secrets
- Все найденные реальные значения удалить из кода
- Заменить на `process.env.*` / `os.getenv(...)`
- При необходимости создать централизованный config module

### 3. Add env schemas
#### Node API
- Zod schema or equivalent
- `NODE_ENV`
- `PORT`
- `MYSQL_URL` или раздельные DB vars
- `REDIS_URL`
- `JWT_SECRET`
- `TELEGRAM_BOT_TOKEN` или нужные verify vars
- `VOICE_SERVICE_URL`
- wallet-related public config only where needed

#### Web
- только безопасные public vars с префиксом `VITE_`
- запрет на доступ к private secrets

#### Voice service
- Pydantic settings
- provider credentials through env only
- timeouts, region, bucket/folder ids, service account references via env

### 4. Fail-fast startup validation
- Node API не стартует без обязательных env
- Voice service не стартует без обязательных env
- Web build clearly errors on missing required public env
- Сообщения об ошибках должны быть информативными, но без утечки значения секрета

### 5. Logging hardening
- redact values of keys/tokens/passwords
- запрет на логирование Authorization headers
- запрет на логирование raw initData, raw signatures, raw voice credentials
- исключения логировать безопасно

### 6. Example env files
Создать:
- `.env.example`
- `apps/api/.env.example`
- `apps/voice/.env.example`
- `apps/web/.env.example` if needed

Содержимое:
- только имена и безопасные placeholders
- комментарии по назначению
- без production URLs unless clearly placeholder

### 7. Git and CI hygiene
- обновить `.gitignore` для `.env`, local override files, secret dumps
- добавить pre-commit or CI secret scan placeholder if tooling already exists
- не вводить тяжёлую CI систему, если repo её ещё не имеет

### 8. Optional config module structure
#### Node
- `src/config/env.ts`
- `src/config/logger.ts`

#### Voice
- `app/config.py`
- `app/logging.py`

### 9. Documentation
Обновить:
- root README
- env reference doc
- local setup doc
- short secret-handling policy

## Risks
- Неполная инвентаризация секретов в старых файлах или документации.
- Поломка старта сервисов из-за слишком жёсткой схемы env.
- Удаление секрета без обновления local/dev instructions.
- Протечки через debug logs сторонних библиотек.
- Риск путаницы между public web vars и private backend vars.

## Validation steps
### Inventory validation
- нет hardcoded secret-like values в tracked files
- `.env.example` присутствуют и не содержат реальных ключей

### Runtime validation
- Node API падает с понятной ошибкой при отсутствии обязательных env
- FastAPI voice service падает с понятной ошибкой при отсутствии обязательных env
- Web build указывает на отсутствие required public vars

### Logging validation
- тест/ручная проверка: logger redacts known secret fields
- raw Authorization header не логируется
- raw provider tokens не логируются

### Repo validation
- lint
- typecheck
- tests/smoke where available

## Rollback notes
Если жёсткая валидация ломает dev flow:
1. сохранить secret removal
2. временно ослабить только необязательные env
3. оставить fail-fast только для truly required vars
4. не возвращать реальные секреты в код ни при каких обстоятельствах

## Done definition
Задача завершена, если:
- реальные секреты удалены из репозитория
- конфигурация идёт через env
- сервисы валидируют env на старте
- логи редактируют чувствительные поля
- документация по env и локальному запуску обновлена
