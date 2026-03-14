# task-003-web-shell

## Goal
Создать фронтенд-оболочку Phase 1 MVP: мобильный, стабильный, Telegram-first web shell с безопасным 3D fallback и базовой маршрутизацией.

## Current state
- Целевой frontend стек для MVP: Vite + React + Three.js.
- Приложение должно быть SPA.
- Интерфейс должен быть адаптивным, особенно для мобильных устройств и Telegram WebApp.
- 3D является частью UX-дифференциации, но не должен ломать критические пользовательские сценарии.

## Constraints
- Не реализовывать полные продуктовые фичи каталога/заказов в этой задаче.
- Не привязывать UI напрямую к BW16/LexMess/EinCoin runtime.
- Не делать 3D обязательным для работы приложения.
- Не допускать фиксированных оверлеев, которые перекрывают полезную площадь на малых экранах.
- Все экраны должны быть прокручиваемыми по высоте.
- Поведение в Telegram WebView должно быть приоритетнее desktop-полировки.

## Proposed changes
### 1. Frontend bootstrap review
- Проверить существующий `apps/web`.
- Определить:
  - router already present or not
  - state management already present or not
  - styling system already present or not
  - existing 3D dependencies
- Не делать миграцию инструментов без необходимости.

### 2. Base app shell
Создать:
- `AppLayout`
- `PageContainer`
- `TopBar`
- `BottomNav` or compact navigation shell
- global error boundary
- global loading boundary
- viewport-safe wrappers for Telegram WebView

### 3. Routing
Минимальные маршруты:
- `/`
- `/catalog`
- `/profile`
- `/orders`
- `/support`
- `/settings`

Требования:
- lazy loading where reasonable
- no route crash on missing data
- clear 404 or fallback route

### 4. Layout and responsiveness
Обязательные правила:
- mobile-first CSS
- usable from narrow widths
- usable on short viewport heights
- scroll must work on every page
- avoid full-screen blocking sections unless explicitly intentional
- respect Telegram viewport changes where possible

### 5. Visual system
Добавить:
- design tokens
- spacing scale
- typography scale
- color tokens
- cards/buttons/input primitives or placeholders

Не делать:
- глубокий бренд-полиш
- избыточную анимацию
- нестабильные визуальные эффекты ради красоты

### 6. 3D shell strategy
- Вынести 3D landing / hero в отдельный lazy-loaded boundary
- Добавить graceful fallback:
  - static hero
  - lightweight canvas-disabled mode
- Ошибки 3D не должны ломать маршрутизацию или auth flow
- Добавить feature flag for 3D if helpful

### 7. Telegram WebApp client integration surface
На стороне UI подготовить:
- `TelegramContextProvider`
- viewport/theme hints
- env-aware fallback outside Telegram
- no trust assumptions about identity

### 8. State boundaries
Подготовить безопасные client-side slices/interfaces для:
- auth state placeholder
- app mode
- navigation context
- page context for future voice service
- UI preferences

### 9. Voice navigation readiness
Каждая страница должна уметь формировать page context object:
- current route
- visible section
- selected entity id if present
- action hints

Но:
- реальную отправку аудио не реализовывать в этой задаче

### 10. Accessibility and resilience
- keyboard reachable basics
- visible focus states
- readable contrast
- no text clipped on small screens
- no permanently hidden content behind fixed layers

### 11. Documentation
Обновить:
- web README
- run instructions
- route list
- note on Telegram WebView constraints
- note on 3D fallback strategy

## Risks
- 3D код может разрастись и съесть scope shell-задачи.
- Telegram WebView viewport quirks могут ломать fixed layouts.
- Слишком ранняя связка UI с backend/auth.
- Избыточные анимации ухудшат UX на слабых устройствах.
- Непродуманная навигация усложнит дальнейшую интеграцию voice context.

## Validation steps
### Functional validation
- приложение стартует локально
- все маршруты открываются
- нет white screen при navigation
- без 3D приложение остаётся полностью usable

### Layout validation
- narrow mobile width works
- short-height viewport works
- every page scrolls
- no core content is clipped or unreachable

### Telegram-oriented validation
- app boots outside Telegram
- Telegram context provider does not crash without Telegram runtime
- viewport hooks degrade gracefully

### Quality validation
- build passes
- lint passes
- typecheck passes
- smoke tests or component tests pass where present

## Rollback notes
Если 3D integration ломает shell:
1. сохранить routing/layout changes
2. временно отключить 3D through feature flag
3. оставить только static hero fallback
4. не откатывать mobile/scrollability fixes

## Done definition
Задача завершена, если:
- web shell стабильно запускается
- маршруты существуют и не падают
- интерфейс usable на мобильном и в Telegram-like WebView
- 3D не является критической зависимостью
- page context foundations подготовлены для voice integration
