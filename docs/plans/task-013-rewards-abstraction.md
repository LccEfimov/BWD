# task-013-rewards-abstraction

## Goal
Подготовить internal rewards layer для будущей интеграции EinCoin, не включая token runtime в Phase 1.

## Current state
- В документе EinCoin описан как механизм вознаграждения за полезный вклад.
- Полноценная финансовая система на EIN должна запускаться позже.
- На MVP этапе нужна только centralized reward abstraction.

## Constraints
- Не запускать real token economy.
- Не смешивать rewards с payment processing.
- Не делать rewards обязательными для core flows.
- Не привязывать eligibility rules к blockchain runtime.

## Proposed changes
### 1. Contracts
Создать:
- `RewardLedgerService`
- `RewardEvent`
- `RewardBalanceSnapshot`
- `RewardRuleSet`

### 2. Centralized ledger
- internal points balance
- append-only reward events
- audit-friendly adjustments
- no speculative mint logic

### 3. Rewardable actions
Подготовить hooks для:
- helpful review
- dispute participation
- testing participation
- useful content contribution
- long-term good standing

### 4. Reputation linkage
- reward rules may reference reputation signals
- but payment and reputation remain separate bounded contexts

### 5. Future EIN migration
Документировать:
- reward event -> EIN issuance mapping
- centralized balance -> on-chain balance migration note
- anti-abuse checks before tokenization

## Risks
- Premature gamification may distort MVP behavior.
- Rewards can be exploited without anti-abuse rules.
- Mixing rewards with order payment creates architecture debt.

## Validation steps
- reward event append works
- balance snapshot derives from ledger events
- anti-duplication checks exist
- all consumers use service interface

## Rollback notes
Если reward rules спорные:
1. сохранить ledger contract
2. оставить only event capture
3. временно скрыть balance UI
4. не убирать audit trail

## Done definition
Есть centralized reward ledger abstraction и документированная future path toward EIN-backed implementation.
