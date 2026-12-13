# Web3 Frontend — Wagmi + WalletConnect AppKit

---

## Wagmi Config (BSC)

```typescript
// lib/web3/config.ts
import { createConfig, http } from 'wagmi'
import { bsc } from 'wagmi/chains'
import { createAppKit } from '@reown/appkit'

export const config = createConfig({
  chains: [bsc],
  transports: {
    [bsc.id]: http(process.env['NEXT_PUBLIC_BSC_RPC_URL']),
  },
})
```

---

## Providers Setup

```typescript
// app/providers.tsx
'use client'
import { WagmiProvider } from 'wagmi'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { config } from '@/lib/web3/config'

export function Web3Provider({ children }: { children: React.ReactNode }) {
  const queryClient = new QueryClient()
  return (
    <WagmiProvider config={config}>
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    </WagmiProvider>
  )
}
```

---

## Common Hooks

```typescript
import { useAccount, useConnect, useDisconnect, useSignMessage } from 'wagmi'

const { address, isConnected } = useAccount()
const { connect, connectors } = useConnect()
const { disconnect } = useDisconnect()
const { signMessageAsync } = useSignMessage()
```

---

## Reading Contracts

```typescript
import { useReadContract, useWriteContract } from 'wagmi'
import { erc20Abi } from 'viem'

// Read
const { data: balance } = useReadContract({
  address: '0x55d398326f99059fF775485246999027B3197955', // USDT
  abi: erc20Abi,
  functionName: 'balanceOf',
  args: [address],
})

// Write
const { writeContractAsync } = useWriteContract()
await writeContractAsync({
  address: contractAddress,
  abi: contractAbi,
  functionName: 'stake',
  args: [amount],
})
```

---

## USDT Allowance Check + Approval

Always check allowance before transferring USDT from user wallet:

```typescript
const USDT = '0x55d398326f99059fF775485246999027B3197955'

// 1. Check current allowance
const { data: allowance } = useReadContract({
  address: USDT,
  abi: erc20Abi,
  functionName: 'allowance',
  args: [userAddress, spenderAddress],
})

// 2. If allowance < amount, approve first
if ((allowance ?? 0n) < amountInWei) {
  await writeContractAsync({
    address: USDT,
    abi: erc20Abi,
    functionName: 'approve',
    args: [spenderAddress, amountInWei],
  })
}
```

**Precision:** USDT on BSC is 18 decimals. Use `parseUnits(amount, 18)` from viem for conversion.

---

## Environment Variables

```env
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=    # from cloud.reown.com
NEXT_PUBLIC_BSC_RPC_URL=https://bsc-dataseed.binance.org/
NEXT_PUBLIC_USDT_ADDRESS=0x55d398326f99059fF775485246999027B3197955
NEXT_PUBLIC_CONTRACT_ADDRESS=           # your deployed proxy address
```
