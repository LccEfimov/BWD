# task-014-infra-deploy

## Goal
Сделать локальный и серверный deployment воспроизводимым для Ubuntu 24.04:
- Nginx
- Docker Compose
- web
- api
- voice
- MySQL
- Redis

## Current state
- В документе Nginx указан как reverse proxy.
- Docker обязателен для изоляции и повторяемости.
- MySQL и Redis — базовые сервисы Phase 1.

## Constraints
- Не добавлять лишнюю orchestration complexity.
- Не хранить secrets в compose/nginx configs.
- Не завязывать production deploy на manual undocumented steps.
- Не вводить blockchain nodes в базовый MVP stack.

## Proposed changes
### 1. Docker Compose
Сервисы:
- web
- api
- voice
- mysql
- redis
- optional migration/init container

### 2. Nginx
- serve frontend static assets
- proxy `/api/*` to Node API
- proxy `/voice/*` to FastAPI
- health-friendly config
- gzip/basic hardening
- SPA fallback for frontend routes

### 3. Environment model
- `.env.example`
- per-service env docs
- no production secrets in repo
- startup validation for all services

### 4. Health and readiness
- compose healthchecks
- service dependency order
- `/health` and optional `/ready`
- visible failure states

### 5. Data lifecycle
- persistent volumes for mysql and redis as justified
- migration entrypoint
- backup/restore basics documented

### 6. Deployment docs
- local up/down/reset
- production bootstrap on Ubuntu 24.04
- reverse proxy routes
- TLS insertion point
- rollback procedure

## Risks
- Service start order issues.
- Nginx misrouting breaks WebApp/API split.
- Missing migration step causes runtime mismatch.
- Local/prod drift if env docs are incomplete.

## Validation steps
- one-command local stack up works
- web/api/voice reachable through intended routes
- healthchecks pass
- migrations run on startup or via explicit command
- docs match real commands

## Rollback notes
Если full compose unstable:
1. сохранить service definitions
2. separate migrations from startup
3. keep nginx + core services only
4. document manual fallback clearly

## Done definition
Локальный стек поднимается воспроизводимо, reverse proxy настроен, а deployment docs позволяют повторить setup без догадок.
