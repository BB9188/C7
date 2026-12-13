# RoyalCoin — Project Context

BSC staking platform with on-chain vesting. Users stake USDT (and optionally RCoin) to earn daily ROI with a 300% cap. Referral MLM with 3-level tree. SIWE wallet auth.

**Repo:** `royalcoin/` (Turborepo monorepo)
**Stack:** Next.js App Router + Supabase Edge Functions + Solidity (Foundry) + Wagmi + Vercel
**Chain:** BNB Smart Chain (BSC), Chain ID 56

---

## Monorepo Structure

```
royalcoin/
├── apps/web/           # Next.js 15 frontend (Vercel)
│   ├── app/
│   │   ├── (auth)/login    # Wallet connect + SIWE
│   │   ├── dashboard/      # User stakes + balances
│   │   └── stake/          # Create new stake
│   ├── components/
│   │   ├── ui/             # shadcn/ui
│   │   ├── wallet/         # ConnectButton (Wagmi)
│   │   └── providers/      # Web3Provider, QueryProvider
│   └── lib/
│       ├── web3/           # wagmi config, BSC chain
│       ├── auth/           # SIWE nonce/verify helpers
│       └── supabase/       # Supabase browser client
├── packages/
│   ├── contracts/          # Solidity (Foundry)
│   │   ├── src/RoyalCoinX.sol
│   │   └── src/VestingContract.sol
│   └── database/           # Shared DB migration files
└── supabase/
    └── functions/
        ├── auth-generate-nonce/
        ├── auth-verify-signature/
        ├── register-user/
        ├── create-stake/
        ├── claim-roi/
        ├── daily-payout-cron/
        ├── distribute-bonuses-fifo/
        └── webhook-usdt-deposit/
```

---

## Database Schema

### users
| Column           | Type    | Notes                              |
|------------------|---------|------------------------------------|
| id               | UUID PK |                                    |
| wallet_address   | TEXT    | unique, lowercase                  |
| referrer_id      | UUID FK | → users.id                         |
| rank             | TEXT    | royal1–royal7                      |
| is_admin         | BOOLEAN |                                    |

### stakes
| Column           | Type    | Notes                              |
|------------------|---------|------------------------------------|
| id               | UUID PK |                                    |
| user_id          | UUID FK |                                    |
| amount_usdt      | BIGINT  | micro-units (1 USDT = 1,000,000)   |
| amount_rcoin     | BIGINT  | micro-units                        |
| roi_rate         | DECIMAL | e.g. 0.01 for 1% daily             |
| cap_total        | BIGINT  | 300% of stake value in micro-units |
| remaining_cap    | BIGINT  | decrements on each payout          |
| claimable_usdt   | BIGINT  | micro-units, ready to claim        |
| claimable_rcoin  | BIGINT  | micro-units                        |
| claim_nonce      | INTEGER | increments on every claim          |
| is_capped        | BOOLEAN | true when remaining_cap == 0       |

### balances
| Column           | Type    | Notes                              |
|------------------|---------|------------------------------------|
| user_id          | UUID PK |                                    |
| usdt_balance     | BIGINT  | micro-units                        |
| rcoin_balance    | BIGINT  | micro-units                        |

### referral_tree
- `user_id`, `upline_id`, `level` (1–3)

### bonus_queue
- `user_id`, `bonus_type` (sponsor/matching/rank), `amount` (BIGINT micro), `status` (pending/distributed/lost)

**Critical rule:** `stakes_amount_usdt_check` enforces `amount_usdt >= 10_000_000` ($10 minimum). All DB money ops use `_shared/micro.ts`: `toMicro()` / `fromMicro()`.

---

## Key Workflows

### 1. SIWE Auth Flow
1. `auth-generate-nonce` → returns `{ nonce, message }` signed by user's wallet
2. `auth-verify-signature` → verifies SIWE, creates/retrieves user, returns Supabase JWT
3. `register-user` → builds 3-level referral tree in `referral_tree`

### 2. Create Stake
- UI sends display amounts (e.g. `amountUsdt = 100`)
- `create-stake` function converts to micro via `toMicro()` before all DB ops
- 100% USDT stake, or 80/20 split (burns sponsor RCoin from their balance)
- Sets `cap_total = calcMicroCapTotal()` (300% of stake)
- Deducts USDT via `decrement_usdt_balance` RPC
- Queues L1/L2/L3 sponsor bonuses in `bonus_queue`

### 3. Daily ROI Cron
- `daily-payout-cron` runs at midnight UTC
- Per active stake: `roi = stakeValue × roi_rate`, enforced against `remaining_cap`
- Payout split: 70% USDT / 30% RCoin (configurable)
- Adds to `claimable_usdt` / `claimable_rcoin`, decrements `remaining_cap`
- Marks `is_capped = true` when cap exhausted

### 4. Claim ROI
- `claim-roi` verifies `claim_nonce` (prevents double-claim)
- Credits claimable amounts to user's `balances`
- Resets claimable columns, increments nonce
- Logs to `transactions`

### 5. FIFO Bonus Distribution
- `distribute-bonuses-fifo` distributes `bonus_queue` entries oldest-stake-first
- Overflow cascades to next stake; marked `lost` if all stakes are capped

---

## Smart Contracts

### RoyalCoinX (RCX Token)
- ERC-20, pre-minted 10M supply, burnable
- `burn(amount)` / `burnFrom(account, amount)` for deflationary mechanics

### VestingContract
- 100-day linear vesting (1% per day)
- Nonce-based claim protection
- `createVest(user, amount)` — backend-only
- `claim(vestId, expectedNonce)` — user-facing
- `getClaimable(user, vestId)` / `getVestPosition(user, vestId)`

---

## Environment Variables

```env
# Frontend
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=
NEXT_PUBLIC_BSC_RPC_URL=https://bsc-dataseed.binance.org/
NEXT_PUBLIC_RCX_TOKEN_ADDRESS=
NEXT_PUBLIC_VESTING_CONTRACT_ADDRESS=
NEXT_PUBLIC_TREASURY_WALLET_ADDRESS=
NEXT_PUBLIC_PANCAKESWAP_ROUTER_ADDRESS=0x10ED43C718714eb63d5aA57B78B54704E256024E

# Contracts
PRIVATE_KEY=
BSC_RPC_URL=https://bsc-dataseed.binance.org/
BSCSCAN_API_KEY=
BACKEND_WALLET=
```

---

## Commands

```bash
# Frontend
cd apps/web && bun run dev
cd apps/web && bun run build

# Contracts (Foundry)
cd packages/contracts
forge build
forge test -vvv
forge script script/Deploy.s.sol --rpc-url bsc_testnet --broadcast --verify
forge coverage

# Edge Functions
supabase functions deploy create-stake
supabase functions deploy --all
supabase db push
```

---

## Security Patterns

1. **Nonce protection** on all claim operations — nonce stored in `stakes.claim_nonce`, incremented after each claim
2. **RLS policies** — all tables have RLS; Edge Functions use service role to bypass where needed
3. **Service role only** in Edge Functions for balance mutations — never expose service key to frontend
4. **SIWE signature verification** — prevents wallet spoofing on login
5. **Cap enforcement** — 300% cap hard-coded; `remaining_cap` check in cron prevents overpayment
