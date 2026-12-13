# MutualComm — Project Context

Immutable smart contract implementing a **Provider Assistant (PA) / Receive Assistant (RA)** mutual aid scheme on BSC. 210% return over 75–90 days. UUPS proxy pattern.

**Repo:** `mutualcomm/` (Hardhat + minimal frontend)
**Stack:** Solidity (Hardhat) + Foundry + Next.js frontend + Supabase + Vercel
**Chain:** BNB Smart Chain (BSC), Chain ID 56
**Token:** USDT BEP-20 (18 decimals) — `0x55d398326f99059fF775485246999027B3197955`

---

## Deployed Contracts (BSC Mainnet)

| Contract            | Address                                      |
|---------------------|----------------------------------------------|
| Proxy (UUPS)        | `0x4F64b8bb57Fa649B9942Af06092Fc6fac74cf958` |
| Implementation V1   | `0xC620c57fc49dCb40168a4DC8Df2DaD782AFD1016` |
| HybridProxyAdmin    | `0x08A9d036FBc87Bc0029B9393C8fcB7aCb65F5D4d` |

**Always interact with the proxy address.** Never call the implementation directly.

---

## System Parameters

| Parameter            | Value                                        |
|----------------------|----------------------------------------------|
| Total return         | 210% over 75–90 days                         |
| PIN cost             | 10% of PA value                              |
| Lumbung pool         | 75% of every PA → RA liquidity reserve       |
| Dev allocation       | 15% of every PA                              |
| Unilevel bonus       | 10% across 8 upline generations              |
| Participants         | 47 registered (startup tree seeded)          |

---

## PA / RA Scheme

**Provider Assistant (PA):**
- User provides USDT to the pool
- Gets 210% return paid over time

**Receive Assistant (RA):**
- User requests aid from the pool (Lumbung reserve)
- Funds distributed FIFO from lumbung

**Fund flow per PA entry:**
- 75% → Lumbung pool (RA liquidity)
- 15% → Dev allocation
- 10% → PIN cost / upline bonuses (8 levels, 10% total)

---

## Repository Structure

```
mutualcomm/
├── contracts/          # Solidity (UUPS proxy)
├── scripts/            # Hardhat deploy + admin scripts
├── test/               # Hardhat tests
├── lib/                # Foundry dependencies (git submodules)
├── frontend/           # Next.js minimal frontend
├── supabase/           # Edge Functions (optional backend)
├── docs/               # Architecture docs
├── simulation/         # Fund flow simulations
└── deployments/        # Deployment records
```

---

## Commands

```bash
# Compile
bun hardhat compile

# Test
bun hardhat test
bun hardhat test test/MutualComm.test.ts

# Local node
bun hardhat node

# Deploy (testnet)
bun hardhat run scripts/deploy.ts --network bscTestnet

# Deploy (mainnet)
bun hardhat run scripts/deploy.ts --network bsc --verify

# Verify on BSCScan
bun hardhat verify --network bsc <proxy-address>

# Foundry (alternative)
forge build
forge test
```

---

## Key Contract Patterns

```solidity
// UUPS upgrade pattern
import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";

// Always use initializer, not constructor
function initialize(...) public initializer {
    __UUPSUpgradeable_init();
    // setup
}

// Upgrade guard
function _authorizeUpgrade(address) internal override onlyOwner {}
```

---

## Environment

```env
PRIVATE_KEY=
BSC_RPC_URL=https://bsc-dataseed.binance.org/
BSCSCAN_API_KEY=
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

---

## Security Notes

1. `publicAccess = true` on mainnet — anyone can participate
2. Contract is **immutable logic** — business rules enforced on-chain, no admin override of fund flows
3. All USDT interactions use SafeERC20
4. Reentrancy guard on all state-mutating functions
