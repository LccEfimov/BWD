# task-006-db-layer

## Goal
Построить централизованный persistence layer для Phase 1 MVP на MySQL с чёткими repository/service boundaries, чтобы later migration to BW16/LexMess/EinCoin шла через интерфейсы, а не через переписывание бизнес-логики.

## Current state
- В Phase 1 пользователи, товары и заказы должны храниться централизованно.
- MySQL 8 используется для реляционных данных.
- В проектной стратегии прямо рекомендована интерфейсная абстракция: вместо прямых обращений к MySQL должен существовать слой вида `UserRepository`, `OrderRepository`, `CatalogRepository`.
- Репутация, каталог и спорные механики будут мигрироваться позже, не в рамках этой задачи.

## Constraints
- Не внедрять BW16 runtime.
- Не переводить репутацию/каталог в on-chain модель.
- Не смешивать ORM usage с контроллерами.
- Не строить full domain logic в рамках persistence-задачи.
- Не полагаться на неформализованные схемы из будущей Phase 2.

## Proposed changes
### 1. Persistence architecture
Создать слои:
- `repositories/interfaces`
- `repositories/mysql`
- `services`
- `models/entities`
- `migrations`

Правило:
- route/controller -> service -> repository
- никакого прямого ORM access из HTTP handlers

### 2. Initial data model
Минимальные сущности:
- `users`
- `user_profiles`
- `sessions`
- `catalog_items`
- `catalog_item_media`
- `orders`
- `order_events`
- `reviews`
- `moderation_flags`
- `audit_events`

Опционально:
- `wallet_links`
- `support_threads`
- `support_messages`

### 3. Table design guidance
#### users
- internal id
- telegram_id nullable
- username/display_name nullable
- status
- created_at / updated_at

#### user_profiles
- user_id FK
- avatar_url nullable
- bio nullable
- contact preferences
- visibility flags

#### sessions
- session id
- user_id FK
- auth_source
- issued_at
- expires_at
- revoked_at nullable
- metadata sanitized

#### catalog_items
- id
- seller_user_id
- title
- description
- status
- price_display or price_model placeholder
- created_at / updated_at

#### orders
- id
- buyer_user_id
- seller_user_id
- catalog_item_id nullable
- state
- total_amount placeholder
- currency_code placeholder
- created_at / updated_at

#### reviews
- id
- order_id
- author_user_id
- target_user_id or target_item_id
- rating
- body
- created_at

#### moderation_flags
- id
- reporter_user_id
- target_type
- target_id
- reason_code
- status
- created_at

#### audit_events
- id
- actor_user_id nullable
- event_type
- entity_type
- entity_id
- payload_json sanitized
- created_at

### 4. Repository interfaces
Создать минимум:
- `UserRepository`
- `SessionRepository`
- `CatalogRepository`
- `OrderRepository`
- `ReviewRepository`
- `ModerationRepository`
- `AuditRepository`

Требование:
- интерфейсы должны быть пригодны для будущей reimplementation without breaking service layer

### 5. Migration strategy
- использовать repeatable SQL migrations or framework migrations
- каждая миграция должна быть reversible where feasible
- no manual schema drift

### 6. Service boundaries
Создать skeleton services:
- `UserService`
- `CatalogService`
- `OrderService`
- `ReviewService`
- `ModerationService`

Но:
- не реализовывать весь продуктовый workflow
- только enough domain structure for later tasks

### 7. Data integrity
- foreign keys where justified
- indexes on:
  - telegram_id
  - seller_user_id
  - buyer_user_id
  - order state
  - created_at
- uniqueness constraints where obvious
- soft delete only if there is a clear need

### 8. Serialization and DTO boundaries
- DB entity != external API DTO
- service layer must map entities to response DTOs
- no raw DB rows leaked to API

### 9. Future-proofing for Phase 2
Подготовить swap points:
- `ReputationRepository` remains centralized placeholder for now
- `CatalogRepository` must avoid MySQL-specific assumptions in service layer
- `OrderRepository` should keep event-friendly interfaces

### 10. Documentation
Обновить:
- DB schema overview
- migration commands
- repository map
- note on future BW16 migration boundaries

## Risks
- Слишком ранняя детализация схем под будущий on-chain дизайн.
- Разрастание задачи в product feature implementation.
- Протекание ORM-specific моделей в API contracts.
- Плохой indexing baseline для order/review queries.
- Слишком жёсткая схема до уточнения order lifecycle.

## Validation steps
### Schema validation
- migrations run on clean database
- migrations are repeatable
- rollback path tested where possible

### Repository validation
- CRUD smoke tests for core repositories
- user lookup by telegram_id works
- order creation/read works
- audit event write works

### Structural validation
- no controller uses ORM directly
- repositories implement declared interfaces
- service layer depends on interfaces, not MySQL internals

### Quality validation
- build passes
- lint passes
- typecheck passes
- tests pass

## Rollback notes
Если schema design оказывается слишком жёстким:
1. сохранить repository interfaces
2. откатить спорные tables/columns
3. оставить only minimal entities: users, sessions, catalog_items, orders, audit_events
4. не ломать migration history вручную

## Done definition
Задача завершена, если:
- MySQL schema создана миграциями
- repository interfaces и MySQL implementations существуют
- service layer отделён от ORM
- persistence layer готов для auth/catalog/orders/moderation tasks
- future migration boundaries задокументированы
