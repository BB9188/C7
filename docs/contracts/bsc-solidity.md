# Smart Contracts — BSC / Solidity

---

## Target Chain

All contracts target **BNB Smart Chain (BSC), Chain ID 56**.

| Token / Contract     | Address                                      |
-------------------------------------------------------------------
| USDT (BEP-20)        | `0x55d398326f99059fF775485246999027B3197955` |
| PancakeSwap Router   | `0x10ED43C718714eb63d5aA57B78B54704E256024E` |

**Precision:** 18 decimals for all on-chain uint256 amounts. Off-chain arithmetic uses **BigInt** — never floats.

---

## Foundry

Used for projects with native Solidity tooling (e.g. royalcoin).

```bash
forge build
forge test
forge test -vvv                                            # verbose
forge test --match-contract MyTest -vvv                   # target contract
forge script script/Deploy.s.sol --rpc-url bsc_testnet \
  --broadcast --verify
forge coverage
```

`foundry.toml` config:
```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
solc_version = "0.8.24"

[rpc_endpoints]
bsc_mainnet = "${BSC_RPC_URL}"
bsc_testnet = "https://data-seed-prebsc-1-s1.binance.org:8545"
```

---

## Hardhat

Used for projects requiring more JS/TS integration (e.g. mutualcomm).

```bash
bun hardhat compile
bun hardhat test
bun hardhat node                                           # local devnet
bun hardhat run scripts/deploy.ts --network bscTestnet
bun hardhat run scripts/deploy.ts --network bscMainnet
```

---

## UUPS Proxy Pattern

All upgradeable contracts use the **UUPS (EIP-1822) proxy pattern**.

```solidity
// Implementation
import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";

contract MyContract is Initializable, UUPSUpgradeable {
    function initialize(...) public initializer {
        __UUPSUpgradeable_init();
        // ...
    }

    function _authorizeUpgrade(address) internal override onlyOwner {}
}
```

**Critical:** Always interact with the **proxy address**, never the implementation address directly. Store the proxy address as the canonical contract address everywhere.

---

## Common Contract Patterns

### ERC-20 Token (Burnable)
```solidity
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Burnable.sol";

// burn(amount) — caller burns their own tokens
// burnFrom(account, amount) — caller burns approved tokens
```

### Nonce-Based Claim Protection
```solidity
mapping(uint256 => uint256) public claimNonce; // vestId => nonce

function claim(uint256 vestId, uint256 expectedNonce) external {
    require(claimNonce[vestId] == expectedNonce, "Stale nonce");
    claimNonce[vestId]++;
    // ... transfer tokens
}
```

### Safe USDT Transfer (BEP-20)
```solidity
IERC20 public usdt = IERC20(0x55d398326f99059fF775485246999027B3197955);

// Always check return value or use SafeERC20
usdt.safeTransferFrom(user, address(this), amount);
usdt.safeTransfer(user, amount);
```

---

## Deployment Environment Variables

```env
PRIVATE_KEY=                   # deployer wallet private key
BSC_RPC_URL=https://bsc-dataseed.binance.org/
BSCSCAN_API_KEY=               # for contract verification
BACKEND_WALLET=                # backend signer address
```
