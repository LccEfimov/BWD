# task-009-wallet-auth

## Goal
Добавить wallet-based sign-in как опциональный auth layer для MVP через provider abstractions и server-side verification, без превращения кошелька в обязательный вход или ядро бизнес-логики.

## Current state
- В документе предусмотрена поддержка авторизации через TonKeeper, MetaMask, Phantom и Altyn.
- Для Telegram WebView отдельно отмечено, что wallet integration может быть затруднена, а для TON более надёжным вариантом считается TonConnectUI.
- Логика `/api/auth/wallet` в текущем описании обозначена как нереализованная заглушка.
- В Phase 1 авторизация не должна зависеть от полноценной on-chain экономики.

## Constraints
- Не принимать и не хранить seed phrases, private keys, mnemonics.
- Не доверять client-side verification.
- Не делать wallet login обязательным для базового использования MVP.
- Не внедрять EinCoin runtime.
- Не смешивать wallet auth с payment processing.
- Не логировать raw signatures, challenge payloads и секретные ключи.

## Proposed changes
### 1. Wallet auth scope
Реализовать только:
- wallet sign-in / wallet linking abstraction
- challenge-response verification
- account linking to local user
- audited unlink path

Не реализовывать:
- on-chain payments
- balance-based authorization
- token economy
- custody flows

### 2. Provider abstraction
Создать интерфейсы:
- `WalletAuthProvider`
- `WalletChallengeService`
- `WalletLinkRepository`

Adapters:
- `TonWalletAuthProvider`
- `EvmWalletAuthProvider`
- `SolanaWalletAuthProvider`
- optional `AltynWalletAuthProvider` only if protocol is clearly defined

### 3. Challenge flow
Recommended generic flow:
1. client requests challenge
2. backend creates short-lived nonce/challenge
3. client signs challenge with wallet
4. backend verifies signature server-side
5. backend issues local session or links wallet to existing user
6. audit event recorded

### 4. Endpoint structure
Possible endpoints:
- `POST /auth/wallet/challenge`
- `POST /auth/wallet/verify`
- `POST /wallets/link`
- `POST /wallets/unlink`
- `GET /wallets/me`

### 5. TON path
For Telegram/WebView-friendly path:
- prefer TonConnect/TonConnectUI-compatible flow
- keep provider-specific logic isolated
- do not assume generic EVM popup behavior works reliably inside Telegram WebView

### 6. EVM and Solana paths
- EVM: server verifies signed challenge
- Solana: server verifies message signature
- use normalized internal result contract:
  - wallet_type
  - wallet_address
  - verification_status
  - linked_user_id optional

### 7. Linking model
Wallets are secondary identity factors in MVP:
- user may exist without wallet
- user may link/unlink wallet later
- wallet address uniqueness enforced
- link/unlink actions audited

### 8. Security model
- short TTL for challenges
- nonce replay protection
- rate limit on challenge/verify endpoints
- no raw signature logs
- no client-trusted address binding
- reject stale or reused challenges

### 9. UX boundaries
- if wallet provider unavailable, app remains usable
- wallet auth UI must degrade gracefully in Telegram WebView
- clear distinction between:
  - guest/local session
  - Telegram-authenticated user
  - wallet-linked account

### 10. Persistence touchpoints
Minimal DB requirements:
- `wallet_links`
- `wallet_challenges` or Redis-backed challenge store
- audit event for link/unlink/verify

### 11. Testing
#### Unit tests
- challenge creation
- replay rejection
- expired challenge rejection
- signature verification contract behavior

#### Integration tests
- successful wallet verify creates or links local identity
- duplicate link rejected deterministically
- unlink path audited
- wallet flow failure does not break base login

#### Telegram/WebView tests
- TON path degrades cleanly
- unsupported provider path handled clearly

### 12. Documentation
Обновить:
- supported wallet types
- env vars and public config split
- challenge-response sequence
- Telegram WebView limitations note
- warning that wallet auth is optional in Phase 1

## Risks
- Неправильная криптографическая верификация подписи.
- Replay attacks при слабом challenge design.
- Telegram WebView ограничения могут ломать generic provider UX.
- Смешение wallet auth с будущими payment flows.
- Попытка сразу поддержать слишком много провайдеров без общего internal contract.

## Validation steps
### Security validation
- only server-side verification is trusted
- reused challenge rejected
- expired challenge rejected
- raw signatures absent from logs

### Functional validation
- successful challenge -> verify -> session/link flow works
- wallet remains optional
- duplicate wallet link rejected
- unlink path works and is audited

### Telegram-oriented validation
- TON-compatible path documented and tested where possible
- unsupported flows fail safely inside WebView
- app remains usable without wallet

### Quality validation
- build passes
- lint passes
- typecheck passes
- tests pass

## Rollback notes
Если multi-provider support оказывается слишком нестабильной:
1. сохранить common challenge/verify architecture
2. оставить only TON path as primary WebView-friendly adapter
3. перевести EVM/Solana adapters в documented placeholders
4. не откатывать server-side verification and replay protection

## Done definition
Задача завершена, если:
- wallet auth реализован как optional abstraction
- verification идёт только на сервере
- linking/unlinking audited
- Telegram WebView constraints учтены
- Phase 1 не зависит от wallet runtime
