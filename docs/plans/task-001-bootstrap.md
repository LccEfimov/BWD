# task-001-bootstrap

## Goal
Создать минимальный, чистый и воспроизводимый монорепозиторий BigWig.Online для Phase 1 MVP без преждевременного внедрения BW16/LexMess/EinCoin в runtime.

## Current state
- Требуется сначала инспекция текущего репозитория.
- Ожидаемая целевая форма репозитория уже определена:
  - `apps/web`
  - `apps/api`
  - `apps/voice`
  - `packages/ui`
  - `packages/shared`
  - `packages/contracts`
  - `infra`
  - `docs`
- Phase 1 должен остаться централизованным.
- Нельзя смешивать bootstrap с полноценной бизнес-логикой.

## Constraints
- Не трогать Phase 2 runtime.
- Не добавлять реальную блокчейн-интеграцию.
- Не реализовывать продуктовые фичи поверх скелета.
- Не допускать хранения секретов в коде или примерах.
- Сохранить мобильный и Telegram-first вектор фронтенда.
- Все изменения должны быть малыми и проверяемыми.

## Proposed changes
### 1. Inspect repository
- Просмотреть корень репозитория.
- Определить:
  - есть ли уже package manager lockfile
  - есть ли tsconfig/eslint/prettier
  - есть ли существующие app-папки
  - есть ли Docker/Nginx заготовки
- Если репозиторий уже использует конкретный package manager, не ломать его.
- Если репозиторий пустой или неструктурированный, по умолчанию использовать `pnpm` workspaces.

### 2. Choose workspace tooling
Default:
- package manager: `pnpm`
- orchestrator: `turbo`
- TypeScript base config at root
- ESLint + Prettier at root

Допустимое отклонение:
- если уже существует стабильный npm/yarn setup, не мигрировать без необходимости

### 3. Create directory skeleton
Создать:
- `apps/web`
- `apps/api`
- `apps/voice`
- `packages/ui`
- `packages/shared`
- `packages/contracts`
- `infra/nginx`
- `infra/docker`
- `docs/plans`

### 4. Bootstrap minimal runnable placeholders
#### apps/web
- Vite + React + TypeScript skeleton
- минимальный роутинг
- одна стартовая страница
- чистый layout
- без тяжёлой 3D-логики; только безопасная заглушка shell

#### apps/api
- Node.js + TypeScript service skeleton
- framework: Express или NestJS
- один `GET /health`
- env bootstrap
- structured startup logs

#### apps/voice
- Python FastAPI skeleton
- `GET /health`
- базовая схема request/response для будущих voice actions
- provider stubs без реального STT/TTS

### 5. Create shared packages
#### packages/ui
- базовые UI primitives / theme tokens placeholder

#### packages/shared
- общие util/types/env helpers placeholders

#### packages/contracts
- общие DTO/contracts placeholders
- без преждевременной детализации BW16/LexMess/EinCoin

### 6. Root-level configs
Создать/обновить:
- `package.json`
- `pnpm-workspace.yaml` if pnpm chosen
- `turbo.json`
- `tsconfig.base.json`
- `.editorconfig`
- `.gitignore`
- `.prettierrc`
- eslint config
- root README with run commands

### 7. Add standard scripts
На root уровне:
- `dev`
- `build`
- `lint`
- `typecheck`
- `test`

### 8. Add infra placeholders
- Docker Compose skeleton for web/api/voice/mysql/redis
- Nginx placeholder config
- без production secrets
- без полной orchestration-логики

## Risks
- Случайная миграция на новый package manager при наличии старого.
- Раздувание scope: bootstrap легко превращается в feature work.
- Слишком ранний выбор жёстких контрактов для future decentralization.
- Лишние зависимости в web shell.
- Несогласованность версий TypeScript/ESLint/Vite/FastAPI между сервисами.

## Validation steps
### Repository validation
- структура директорий создана
- root scripts существуют
- install проходит без конфликтов

### Web validation
- `pnpm --filter web dev` или эквивалент запускается
- стартовая страница открывается
- typecheck проходит

### API validation
- сервис стартует локально
- `GET /health` отвечает 200

### Voice validation
- FastAPI сервис стартует
- `GET /health` отвечает 200

### Root validation
- `build`
- `lint`
- `typecheck`
- `test` либо smoke equivalent

## Rollback notes
Если bootstrap ломает существующий repo:
1. откатить root config changes
2. удалить новые workspace manifests
3. восстановить прежний package manager lockfile
4. удалить только новые пустые skeleton directories, не трогая старый код
5. если конфликт в tooling, сохранить только `docs/plans/task-001-bootstrap.md` и остановиться

## Done definition
Задача завершена, если:
- создан чистый монорепо-скелет
- все 3 приложения стартуют как минимальные заглушки
- корневые команды работают
- нет внедрения Phase 2 runtime
- документация на запуск обновлена
