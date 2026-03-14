# task-012-communications-abstraction

## Goal
Подготовить communications layer для будущей стандартизации на LexMess, сохранив Phase 1 centralized.

## Current state
- В Phase 2 коммуникации должны перейти на LexMess protocol.
- В Phase 1 нужны только безопасные и простые support/community communication boundaries.

## Constraints
- Не строить полноценный production messenger сейчас.
- Не делать direct dependency на LexMess runtime.
- Не смешивать support threads с future general messaging contract.

## Proposed changes
### 1. Contracts
Создать:
- `MessagingService`
- `Conversation`
- `Message`
- `Participant`
- `DeliveryState`
- `MessageVisibilityPolicy`

### 2. Centralized adapters
- support thread adapter
- basic direct-contact placeholder adapter
- admin/moderation view adapter

### 3. Message model
Минимум:
- id
- conversation_id
- sender_user_id
- body
- attachments metadata optional
- created_at
- visibility status
- moderation status

### 4. E2EE-ready boundaries
- message payload abstraction
- attachment abstraction
- identity reference abstraction
- no hard dependency on current storage format

### 5. Future LexMess mapping
Документировать:
- room mapping
- participant identity mapping
- message envelope mapping
- attachment mapping
- moderation event mapping

## Risks
- Support threads accidentally become ad hoc messenger core.
- Overdesign before LexMess contracts are formalized.
- Attachment handling may leak storage assumptions.

## Validation steps
- centralized support communication works
- all product code depends on `MessagingService`
- future LexMess mapping note exists
- moderation hooks are preserved

## Rollback notes
Если abstraction чрезмерна:
1. оставить only support-focused contract
2. сохранить envelope model
3. не убирать swap points

## Done definition
Есть centralized messaging contract, usable support adapter и documented LexMess migration boundaries.
