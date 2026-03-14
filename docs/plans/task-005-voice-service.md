# task-005-voice-service

## Goal
Создать отдельный Python FastAPI voice service для навигационно-ориентированного голосового помощника: с provider abstraction, page-context-aware parsing и безопасными operational boundaries.

## Current state
- Voice service в MVP должен быть отдельным Python/FastAPI сервисом.
- Он предназначен для STT/TTS и обработки голосовых команд.
- Для корректной навигации на backend должен передаваться контекст текущей страницы вместе с аудиозапросом.
- В проекте уже отмечены риски: утечка ключа speech provider и незавершённая логика получения IAM token.

## Constraints
- Не реализовывать в этой задаче production-grade speech provider integration до конца.
- Не хранить raw provider credentials в коде.
- Не логировать raw audio payloads или чувствительные токены.
- Не превращать сервис в general AI agent; фокус только на voice navigation and action interpretation.
- Не зависеть от Phase 2 runtime.

## Proposed changes
### 1. Service skeleton
Создать FastAPI сервис с базовой структурой:
- `app/main.py`
- `app/config.py`
- `app/routes/health.py`
- `app/routes/voice.py`
- `app/services/voice_service.py`
- `app/providers/base.py`
- `app/providers/stub.py`
- `app/models/*.py`
- `app/logging.py`

### 2. Core endpoints
Минимум:
- `GET /health`
- `POST /voice/interpret`
- optional `POST /voice/stt`
- optional `POST /voice/tts`

Рекомендация:
- на bootstrap этапе `interpret` важнее, чем полная STT/TTS реализация

### 3. Request model
`POST /voice/interpret` должен принимать структурированные данные:
- `page_context`
  - route
  - current_section
  - entity_id optional
  - visible_actions optional
- `input_mode`
  - text
  - audio
- `text` optional
- `audio_ref` or uploaded audio metadata optional
- `user_locale` optional
- `session_id` or request id
- feature flags optional

### 4. Response model
Возвращать структурированный результат:
- `intent`
- `confidence`
- `resolved_action`
- `target_route` optional
- `target_entity_id` optional
- `reply_text`
- `needs_confirmation`
- `errors` normalized if any

Не возвращать только свободный текст без структуры.

### 5. Provider abstraction
Создать интерфейсы:
- `SpeechToTextProvider`
- `TextToSpeechProvider`

На этом этапе:
- реализовать `StubSpeechProvider`
- optional mock provider returning deterministic outputs for tests
- не привязывать бизнес-логику к конкретному cloud vendor

### 6. Page-context-aware interpretation
Бизнес-правило:
- одна и та же голосовая команда может значить разное на разных страницах
- интерпретация должна учитывать route and visible context
- при недостатке контекста сервис должен просить уточнение, а не гадать

Примеры доменов интерпретации:
- navigation
- open item
- go back
- show orders
- contact support
- filter list

### 7. Security and privacy
- env-based provider credentials only
- redact secrets in logs
- do not log raw audio binary
- do not persist raw voice payloads by default
- timeout and retry policy for external providers
- deterministic handling of provider failures

### 8. Failure tolerance
При сбое provider:
- вернуть normalized degraded response
- не падать whole service
- allow text-only fallback interpretation path
- expose provider_unavailable class error safely

### 9. Integration boundaries
Подготовить integration contract для Node API / web:
- page context schema
- response schema
- correlation id / request id propagation
- no direct frontend secret exposure

### 10. Testing
#### Unit tests
- context-aware intent parsing works
- missing/weak context handled predictably
- stub provider deterministic

#### Integration tests
- `/voice/interpret` accepts valid requests
- malformed requests rejected
- service survives provider stub failure mode

#### Operational tests
- startup without required env fails fast where needed
- health endpoint remains available

### 11. Documentation
Обновить:
- voice service README
- request/response examples
- env vars list
- provider abstraction note
- page context contract
- privacy/logging note

## Risks
- Слишком ранняя завязка на одного cloud provider.
- Раздувание voice service до общего AI-оркестратора.
- Потеря контекста страницы приведёт к плохой интерпретации команд.
- Логи могут случайно включить чувствительные данные.
- TTS/STT provider failure может блокировать UX без fallback path.

## Validation steps
### Functional validation
- FastAPI service starts
- `GET /health` returns 200
- `POST /voice/interpret` accepts valid structured request
- context-aware response shape is stable

### Privacy/security validation
- raw credentials absent from code
- raw audio not logged
- provider failures sanitized
- startup validates required env

### Quality validation
- tests pass
- lint/format/type checks pass where configured
- docs updated

## Rollback notes
Если provider abstraction перегружает сервис:
1. сохранить request/response models
2. оставить only stub provider
3. отключить external provider wiring
4. не откатывать context-aware interpretation contract

## Done definition
Задача завершена, если:
- voice service поднимается отдельно
- есть структурированный `/voice/interpret`
- page context учитывается в интерпретации
- provider logic изолирована
- privacy/security baseline соблюдён
- сервис готов к дальнейшей интеграции с web/api
