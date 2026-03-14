# task-011-reputation-abstraction

## Goal
Подготовить reputation layer для будущей миграции на BW16, не меняя runtime Phase 1.

## Current state
- В документе первым кандидатом на migration назван именно reputation layer.
- Сейчас рейтинг и отзывы живут централизованно.
- Будущая цель — immutable и portable reputation.

## Constraints
- Не переносить reputation в blockchain runtime сейчас.
- Не зашивать MySQL-specific assumptions в service layer.
- Не смешивать reviews и reputation scoring в один неразделимый модуль.

## Proposed changes
### 1. Contracts
Создать:
- `ReputationService`
- `ReputationEvent`
- `ReputationSnapshot`
- `ReputationRuleSet`

### 2. Centralized implementation
- MySQL-backed score aggregation
- review-derived inputs
- moderation-derived penalties
- dispute-resolution-derived adjustments
- manual override only via audited admin path

### 3. Event model
Подготовить event types:
- review_added
- review_moderated
- dispute_resolved
- trusted_action_awarded
- abuse_penalty_applied

### 4. Read models
- user reputation summary
- seller trust summary
- recent contributing events
- explanation fields for transparency

### 5. Future migration readiness
- service consumes interface only
- event schema documented
- no caller depends on direct SQL aggregation details

## Risks
- Слишком ранняя “финализация” score formula.
- Непрозрачный scoring вызовет UX-confusion.
- Прямые SQL зависимости сломают future swap to BW16.

## Validation steps
- centralized reputation reads work
- event-to-score mapping tested
- all consumers use interface, not direct queries
- docs describe swap points for BW16

## Rollback notes
Если scoring formula спорная:
1. сохранить interface и event model
2. упростить centralized score
3. не ломать consumer contract

## Done definition
Есть стабильный `ReputationService`, centralized adapter и документированные migration points.
