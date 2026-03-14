# task-015-observability

## Goal
Добавить baseline observability и auditability для MVP:
- structured logs
- metrics
- request tracing
- audit events
- security-relevant visibility

## Current state
- Документ уже выделяет audit/security-sensitive зоны:
  Telegram auth, wallet verification, voice provider integration, secrets.
- Phase 1 нужен для реальных пользователей, значит без observability рост будет слепым.

## Constraints
- Не вводить heavy enterprise stack без необходимости.
- Не логировать secrets, raw initData, raw signatures, raw audio.
- Не делать observability завязанной на один vendor.
- Не раздувать задачу до full SIEM platform.

## Proposed changes
### 1. Structured logging
Для web/api/voice:
- JSON logs where practical
- request id / correlation id
- log levels
- redaction rules

### 2. Metrics
Минимум:
- request count
- latency
- error rate
- auth success/failure
- rate limit hits
- session store availability
- provider failure counters

### 3. Traceability
- request id propagation across api -> voice calls
- link audit events to actor/session/entity where possible

### 4. Audit events
Записывать:
- login/logout
- wallet link/unlink
- order state changes
- moderation actions
- reward adjustments
- admin actions

### 5. Dashboards/readiness notes
- simple metrics exposure
- docs on what to watch first
- smoke checklist for prod incidents

### 6. Redaction policy
- Authorization headers hidden
- secrets masked
- raw Telegram initData hidden
- raw wallet signatures hidden
- raw audio payloads hidden

## Risks
- Logging too much sensitive data.
- Missing correlation ids makes incidents hard to debug.
- Metrics without naming discipline become noise.
- Audit trail gaps create moderation blind spots.

## Validation steps
- logs include request ids
- metrics endpoint or export works
- audit events created for critical flows
- redaction verified
- docs updated with “what to inspect first”

## Rollback notes
Если metrics stack слишком тяжёлая:
1. сохранить structured logs + audit events
2. оставить only minimal counters
3. не откатывать request/correlation ids

## Done definition
Есть usable logging, metrics, correlation ids и audit trail для критичных сценариев MVP.
