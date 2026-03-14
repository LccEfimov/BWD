# task-010-core-mvp-flows

## Goal
Реализовать основные пользовательские сценарии Phase 1 MVP:
- каталог
- карточка профиля
- заказы
- support
- reviews
- moderation/report flow

## Current state
- Phase 1 должен оставаться централизованным MVP.
- Ключевая метрика этого этапа — usable product flow и обратная связь от первых пользователей.
- Telegram WebApp и mobile UX имеют приоритет.

## Constraints
- Не внедрять BW16/LexMess/EinCoin runtime.
- Не строить сложную payment system.
- Не делать wallet auth обязательным.
- Не смешивать moderation, support и order domain в один слой.
- Не ломать работу без 3D/voice/wallet.

## Proposed changes
### 1. Catalog flow
- list/search/filter/sort
- item details
- seller summary card
- item state placeholder: active/draft/archived/moderated

### 2. Profile flow
- public profile card
- editable own profile basics
- seller stats placeholders
- review summary

### 3. Order flow
- order intent creation
- order states:
  - draft
  - submitted
  - accepted
  - fulfilled
  - cancelled
  - disputed
- order timeline/events

### 4. Support flow
- support entry point
- support thread list for current user
- message/reply skeleton
- escalation/dispute hook

### 5. Reviews
- create review after eligible order state
- edit policy explicit or disallowed by rule
- review moderation/reporting path

### 6. Moderation/report flow
- report item/profile/review/message
- reason codes
- moderation status visibility where appropriate
- audit event on every report

### 7. UI rules
- mobile-first
- every page scrollable
- no blocking overlays
- Telegram-friendly layout
- voice page-context readiness remains intact

### 8. Backend rules
- validation on all writes
- deterministic order state transitions
- audit trail for order and moderation changes
- rate-limit support/report writes

### 9. Documentation
- user flow map
- order state machine note
- review eligibility rules
- moderation/report reason catalog

## Risks
- Слишком ранняя сложность order lifecycle.
- Support и disputes могут раздуть scope.
- Reviews без eligibility rules создадут abuse surface.
- Moderation без audit trail усложнит разбор инцидентов.

## Validation steps
- happy path: catalog -> item -> order -> review
- report flow works deterministically
- support thread creation works
- order state transitions are validated
- build/lint/typecheck/tests pass

## Rollback notes
Если scope слишком велик:
1. оставить catalog + profile + order intent
2. support и disputes сократить до skeleton
3. не убирать audit trail и moderation hooks

## Done definition
Задача завершена, если core MVP flow проходит end-to-end и все критичные write flows аудируются.
