# Universal Stack Reference

Shared patterns and conventions across all projects. Every project in this repo uses a subset of this stack.

---

## Package Manager — Bun

All projects use **Bun** as the package manager and runtime. Never use `npm` or `yarn` unless a lockfile already exists.

```bash
bun install              # install dependencies
bun run dev              # run dev server
bun run build            # build
bun run test             # run tests
bun add <pkg>            # add dependency (always pin exact version)
bunx <cli-tool>          # run local binary (like npx)
```

**Monorepo pattern** — services are independent; `cd` into the service directory before install/run. Root `bun install` only installs root devDeps.

---

## Secrets Management — Doppler

All secrets are injected via **Doppler** at runtime. Never hardcode secrets or commit `.env` with real values.

```bash
doppler run --project {project_name} --config dev -- bun run dev
doppler run --project {project_name} --config dev -- bun script.mjs
doppler secrets get MY_KEY --plain --project {project_name} --config dev
```

`.doppler.yaml` or `doppler.yaml` at repo root pins the project + config:
```yaml
setup:
  project: my-project
  config: dev
```

---

## Frontend — Next.js App Router

All UIs use **Next.js 15/16 with App Router** (not Pages Router). React 18/19.

**Conventions:**
- Route groups `(auth)`, `(dashboard)` for layout separation
- Server Components by default; `"use client"` only when needed
- `app/api/` for API routes (when not using Supabase Edge Functions)
- `src/` or `app/` layout depending on project (check the project's CLAUDE.md)
- **shadcn/ui** for component library (Radix primitives + Tailwind)
- **Biome** for linting/formatting (not ESLint + Prettier)

**Supabase client pattern:**
```typescript
// Server component / server action
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

// Client component
import { createBrowserClient } from '@supabase/ssr'
```

**Type safety:** `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` enabled in most projects. Access env vars as `process.env["VAR"]`, not `process.env.VAR`.

---

## Backend — Supabase Edge Functions (Deno)

Business logic lives in **Supabase Edge Functions** (Deno/TypeScript). They run server-side with the service role key.

**Anatomy of an edge function:**
```typescript
import { createClient } from 'jsr:@supabase/supabase-js@2'

Deno.serve(async (req) => {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  )

  // Always check { error } on every RPC/query
  const { data, error } = await supabase.rpc('my_function', { param: value })
  if (error) return new Response(JSON.stringify({ error: error.message }), { status: 500 })

  return new Response(JSON.stringify(data), {
    headers: { 'Content-Type': 'application/json' },
  })
})
```

**Shared utilities** live in `supabase/functions/_shared/`:
- `micro.ts` — `toMicro()` / `fromMicro()` for BIGINT money conversion
- `cors.ts` — CORS headers
- `auth.ts` — verify JWT / get user

**Deploy:**
```bash
supabase functions deploy function-name
supabase functions deploy --all
```

---

## Database — Supabase / PostgreSQL

**Money columns are BIGINT micro-units.** 1 USDT = 1,000,000. Never store floats for money.

```typescript
// Convert for DB storage
const microAmount = Math.round(displayAmount * 1_000_000)
// Convert for display
const displayAmount = microAmount / 1_000_000
```

**Row Level Security (RLS)** is always enabled. Edge Functions use the service role (bypasses RLS). Frontend uses anon/auth keys (subject to RLS).

**Migration pattern:**
```bash
supabase migration new migration_name    # create new migration
supabase db push                         # push to remote
supabase db reset                        # reset local (dev only)
```

**Always verify after mutating balance/money data:**
- Compute `expected = inputs × rate`
- Compare against actual DB value with a query
- A discrepancy is a bug — never rationalize it

---

## Smart Contracts — BSC (Solidity + Foundry/Hardhat)

All contracts target **BNB Smart Chain (BSC), Chain ID 56**. USDT is BEP-20 at `0x55d398326f99059fF775485246999027B3197955`.

**Precision:** 18 decimals for on-chain (uint256). Off-chain arithmetic uses BigInt — never floats.

**Foundry (royalcoin):**
```bash
forge build
forge test
forge test -vvv                         # verbose
forge script script/Deploy.s.sol --rpc-url bsc_testnet --broadcast --verify
forge coverage
```

**Hardhat (mutualcomm):**
```bash
bun hardhat compile
bun hardhat test
bun hardhat node                        # local devnet
bun hardhat run scripts/deploy.ts --network bscTestnet
```

**UUPS Proxy pattern** — always interact with the **proxy address**, never the implementation directly.

**Key BSC addresses:**
- USDT BEP-20: `0x55d398326f99059fF775485246999027B3197955`
- PancakeSwap Router: `0x10ED43C718714eb63d5aA57B78B54704E256024E`

---

## Web3 Frontend — Wagmi + WalletConnect AppKit

```typescript
// wagmi config (apps/web/lib/web3/config.ts)
import { createConfig, http } from 'wagmi'
import { bsc } from 'wagmi/chains'

export const config = createConfig({
  chains: [bsc],
  transports: { [bsc.id]: http(process.env.NEXT_PUBLIC_BSC_RPC_URL) },
})
```

**SIWE (Sign-In with Ethereum) auth flow:**
1. Frontend calls `auth-generate-nonce` edge function → gets nonce
2. User signs message in wallet
3. Frontend calls `auth-verify-signature` → gets Supabase session JWT
4. All subsequent requests include the JWT as `Authorization: Bearer <jwt>`

---

## Deployment — Vercel

```bash
vercel --prod          # deploy to production
vercel env pull        # sync env vars locally
vercel logs --follow   # tail production logs
```

**vercel.json** pattern:
```json
{
  "buildCommand": "bun run build",
  "installCommand": "bun install",
  "framework": "nextjs"
}
```

Railway is used for always-on Node/Bun services (WhatsApp bots, background workers).

---

## WhatsApp Bot — whatsapp-web.js + Bun

Bots run on **Railway** via Docker. Session persistence via `wwebjs_cache/` or `.wwebjs_auth/`.

```typescript
// Core architecture
WhatsAppBot.ts        // whatsapp-web.js wrapper, event handlers
MessageProcessor.ts   // dedup (30s cache) → LID→phone resolution → rate limit → command dispatch
CommandRegistry.ts    // maps command strings to handlers
```

**Deployment:**
```bash
# Dockerfile uses Bun base image
# doppler.yaml injects secrets at Railway deploy time
# Session stored in Railway persistent volume or wwebjs_cache/
```

---

## Testing

| Tool     | Projects          | Config file           |
|----------|-------------------|-----------------------|
| Vitest   | bots, API         | `vitest.config.mts`   |
| Forge    | Solidity (royal)  | `foundry.toml`        |
| Hardhat  | Solidity (mutual) | `hardhat.config.ts`   |

```bash
# Vitest
bun run test:unit
bunx vitest test/file.test.ts           # single file
bunx vitest -t "test name"              # single test

# Forge
forge test --match-contract MyTest -vvv
```

---

## Common Patterns

### Supabase RPC call (safe pattern)
```typescript
const { data, error } = await supabase.rpc('function_name', { arg1: val1 })
if (error) throw new Error(`RPC failed: ${error.message}`)
// NEVER assume success without checking error
```

### Nonce-based idempotency (claim protection)
```typescript
// Always increment nonce after a successful claim
// Frontend sends expectedNonce; Edge Function verifies it matches
// If mismatch: stale request, reject
```

### FIFO bonus distribution
```typescript
// Bonuses queue in bonus_queue table
// Distribute to oldest stakes first
// Overflow to next stake if cap reached
// Log every distribution in transactions table
```

### Environment variable access (TypeScript strict)
```typescript
// CORRECT — bracket notation required when noPropertyAccessFromIndexSignature is on
const url = process.env["SUPABASE_URL"]
// WRONG
const url = process.env.SUPABASE_URL
```
