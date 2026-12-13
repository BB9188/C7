# Polking Infinity — Project Context

Web3 node program + staking platform on BSC. Users buy nodes ($100–$100K USDT), earn 0.5% daily + up to 1.5% from daily tasks, 10-level referral tree (28% total). Wallet address is the primary identifier (no email/username).

**Repo:** `polking-infinity/` (Bun monorepo — services are independent)
**Stack:** Next.js 16 (ui-server) + Hono API + Solidity Hardhat + React Native + Supabase + BSC
**Chain:** BNB Smart Chain (BSC), Chain ID 56

---

## Monorepo Services

| Service             | Stack                                    | Port  |
|---------------------|------------------------------------------|-------|
| `api/`              | Hono, Viem, Supabase (service role)      | 8080  |
| `ui-server/`        | Next.js 16, React 19, Wagmi, AppKit      | 3000  |
| `presale-solidity/` | Hardhat 2, Solidity 0.8.28               | —     |
| `mobile-rn/`        | React Native 0.85, NativeWind, RN Nav 7  | 8081  |

Each service has its own `package.json` and `node_modules`. `cd` into the service before install/run. Root `bun install` only installs devDeps (husky, semantic-release, commitlint).

---

## Smart Contract Architecture

### PKNode.sol
- Users buy nodes with USDT (min `minPurchase`, max `maxPurchase` — admin-settable)
- **Fund flow:** `usdtPortion` splits among referral commissions, split wallets, LP remainder
- **Referral:** Admin-configurable levels via `setReferralConfig()` — 10 levels, 28% total (10% L1 + 2% L2-L10)
- **Node lifecycle:** `buyNode` → maturation (`markNodesMatured`) → `convertNodeToStake`
- **Claim:** Accumulated USDT via `claim()`; configurable `claimFeeBps`
- **Node credit:** Dual-bucket: `nodeCreditBacked` (LP-backed) vs free `nodeCredit` (admin-issued)

### UserRegistry.sol
- `MAX_LEVELS = 20` on-chain
- `userRank`, `strongLeg`, `communityPerf` stored per user
- `batchUpdateUserData()` — called by backend rank engine
- `rankDefs[]` — PK-0 to PK-10 thresholds and override rates

### PKStaking.sol
- Min stake: 10 USDT (70% USDT + 30% old PK token burned on entry)
- Daily base: 0.5% + 3 tasks × 0.5% = max 2%
- Max cap: 200% over 120 days
- All earnings reduce cap; `isActive` flag per stake
- Claim-based: commissions accumulate in `availableBalance`, user pulls to wallet

### POLKING Token (PolkingEcosystem.sol)
- 10M fixed supply, all minted at deploy
- 18 decimals, non-burnable, non-mintable

---

## Rank System (PK-0 to PK-10)

| Rank  | Strong Leg ($) | Community Perf ($) | Override Bonus |
|-------|---------------|---------------------|----------------|
| PK-0  | 0             | 0                   | 0%             |
| PK-1  | 3,000         | 3,000               | 5%             |
| PK-2  | 10,000        | 10,000              | 10%            |
| PK-3  | 25,000        | 25,000              | 15%            |
| PK-4  | 100,000       | 100,000             | 20%            |
| PK-5  | 250,000       | 250,000             | 30%            |
| PK-6  | 500,000       | 500,000             | 40%            |
| PK-7  | 1,000,000     | 1,000,000           | 50%            |
| PK-8  | 5,000,000     | 5,000,000           | 60%            |
| PK-9  | 10,000,000    | 10,000,000          | 70%            |
| PK-10 | 30,000,000    | 30,000,000          | 80%            |

- **Strong Leg** = highest single-leg subtree volume (infinite depth)
- **Community Perf** = sum of all legs minus strong leg
- Rank is **lazily evaluated**: cached on-chain, fresh-calculated on page load
- If cached ≠ calculated: backend pushes new rank to `UserRegistry` via `batchUpdateUserData()`

---

## Off-Chain Backend (Hono API — `api/`)

### Supabase Tables (Core)
| Table             | Key columns                                              |
|-------------------|----------------------------------------------------------|
| `users`           | wallet_address (PK), whatsapp_number, rank, is_active    |
| `referrals`       | user_wallet, referrer_wallet, depth                      |
| `network_tree`    | parent/child wallet relationships                         |
| `rank_definitions`| PK-0–PK-10 thresholds and override rates                 |
| `daily_tasks`     | task_id, platform, verification_type (AI/admin)          |
| `task_submissions`| user_wallet, task_id, proof_url, status, ai_result       |
| `task_cycles`     | user_wallet, cycle_start, tasks_completed (0–3)          |

### API Endpoints

**Auth:**
- `POST /auth/nonce` — generate nonce for wallet signing
- `POST /auth/verify-wallet` — verify signed nonce, issue JWT

**Tasks:**
- `POST /tasks/upload-proof` — submit proof (image URL)
- `POST /tasks/submit-share-proof` — share proof
- `POST /tasks/complete` — submit + trigger on-chain reward
- `GET /tasks/cycle` — current task cycle (0–3 completed, time until reset)

**Network/Rank:**
- `GET /network/tree` — wallet-based network tree
- `GET /network/rank-progress` — rank progress, strong leg, community perf
- `GET /rank/override` — calculate override commissions

**Admin:**
- `GET /admin/share-submissions` — review queue (AI + admin fallback)
- `PATCH /admin/task-definitions` — manage task config
- `PATCH /admin/task-engine-settings` — platform config

**NOT in backend (on-chain):** balances, deposits, withdrawals, staking records, referral commission payouts, LP operations.

---

## Daily Task System

- 3 tasks per day per user; 24h cycle resets from individual stake/node timestamp
- Proof upload → AI auto-verify (OpenAI) → admin fallback if AI rejects
- On approval: signals on-chain task reward (0.5% per task, up to 1.5% extra daily)
- Task cycle stored in `task_cycles.anchor_timestamp`

---

## Override Commission Flow

1. User claims on-chain → emits `Claimed` event
2. Backend listener catches event
3. Force-checks claimer's upline ranks (fresh, no cache)
4. Calculates override differential (upline rank % − downline rank %)
5. Calls `updateBalances()` for eligible uplines
6. Uplines claim → cascades upward

---

## Precision Rules

| Context             | Rule                              |
|---------------------|-----------------------------------|
| On-chain (contracts)| 18 decimals (uint256)             |
| Off-chain (backend) | BigInt / Decimal.js — never float |
| UI display          | 2 decimal places                  |

---

## WhatsApp Bot

- Separate repo: `polking-whatsapp-bot/` — wallet-based identity (no username)
- Adapted from `hg-whatsapp-bot` / `hg-international` bot pattern

---

## Commands

```bash
# API (Hono)
cd api && bun run dev
cd api && bun run typecheck
cd api && bun run test

# UI (Next.js)
cd ui-server && bun run dev
cd ui-server && bun run build
cd ui-server && bun run test    # Jest

# Contracts (Hardhat)
cd presale-solidity && bun hardhat compile
cd presale-solidity && bun hardhat test
cd presale-solidity && bun hardhat run scripts/deploy.ts --network bscTestnet

# Root
bun install          # root devDeps only
bun run test         # ui-server + api (not contracts/mobile)
```

---

## Deployment

| Service     | Platform         |
|-------------|------------------|
| `api/`      | Railway          |
| `ui-server/`| Vercel           |
| Contracts   | BSC via Hardhat  |
| Bot         | Railway (Docker) |
