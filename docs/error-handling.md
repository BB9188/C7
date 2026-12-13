# Error Handling

Consistent error handling patterns across all layers of the stack.

---

## Supabase — Always Destructure `{ error }`

```typescript
// ✅ CORRECT — always check error
const { data, error } = await supabase.from('stakes').select('*').eq('id', id).single()
if (error) throw new Error(`DB error: ${error.message}`)

// ❌ WRONG — silent failure
const { data } = await supabase.from('stakes').select('*').eq('id', id).single()
```

**RPC calls are the same rule:**
```typescript
const { data, error } = await supabase.rpc('credit_balance', { p_user_id: userId, p_amount: amount })
if (error) throw new Error(`RPC failed: ${error.message}`)
if (!data?.ok) throw new Error(`Business error: ${data?.error}`)
```

Never trust `status: 'completed'` — verify the actual balance changed. See `patterns/common-patterns.md`.

---

## Edge Functions — Structured Error Responses

```typescript
// _shared/errors.ts
export function errorResponse(message: string, status = 500) {
  return new Response(
    JSON.stringify({ ok: false, error: message }),
    { status, headers: { 'Content-Type': 'application/json' } }
  )
}

export function okResponse(data: unknown) {
  return new Response(
    JSON.stringify({ ok: true, data }),
    { status: 200, headers: { 'Content-Type': 'application/json' } }
  )
}
```

**Edge function structure:**
```typescript
Deno.serve(async (req) => {
  try {
    // OPTIONS preflight
    if (req.method === 'OPTIONS') return new Response('ok', { headers: corsHeaders })

    const body = await req.json()

    // validate input
    if (!body.user_id) return errorResponse('user_id required', 400)

    const { data, error } = await supabase.rpc('do_something', { p_user_id: body.user_id })
    if (error) return errorResponse(error.message)

    return okResponse(data)
  } catch (err) {
    console.error('Unhandled error:', err)
    return errorResponse('Internal server error', 500)
  }
})
```

---

## Next.js App Router — Error Boundaries

```typescript
// app/error.tsx — catches errors in the route subtree
'use client'
export default function Error({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <div>
      <h2>Something went wrong</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  )
}

// app/global-error.tsx — catches errors in the root layout
'use client'
export default function GlobalError({ error, reset }: { error: Error & { digest?: string }; reset: () => void }) {
  return (
    <html>
      <body>
        <h2>Critical error</h2>
        <button onClick={reset}>Try again</button>
      </body>
    </html>
  )
}
```

---

## Next.js API Routes — Consistent Shape

```typescript
// app/api/example/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function POST(req: NextRequest) {
  try {
    const body = await req.json()

    if (!body.amount) {
      return NextResponse.json({ ok: false, error: 'amount required' }, { status: 400 })
    }

    // ... do work ...

    return NextResponse.json({ ok: true, data: result })
  } catch (err) {
    console.error('/api/example error:', err)
    return NextResponse.json({ ok: false, error: 'Internal server error' }, { status: 500 })
  }
}
```

**Always return `{ ok: boolean, data?, error? }` — consistent shape allows clients to check `if (!result.ok)` uniformly.**

---

## Smart Contracts — Revert Messages

```solidity
// Use require() with descriptive messages
require(claimNonce[vestId] == expectedNonce, "Stale nonce: duplicate or outdated claim");
require(amount > 0, "Amount must be positive");
require(usdt.balanceOf(address(this)) >= amount, "Insufficient contract balance");

// Custom errors (gas-efficient, Solidity 0.8+)
error InsufficientBalance(uint256 available, uint256 required);
error StaleNonce(uint256 expected, uint256 got);

if (balance < amount) revert InsufficientBalance(balance, amount);
```

---

## Wagmi / Frontend Contract Errors

```typescript
import { useWriteContract } from 'wagmi'
import { BaseError, ContractFunctionRevertedError } from 'viem'

const { writeContractAsync } = useWriteContract()

try {
  const tx = await writeContractAsync({ ... })
  // wait for confirmation
} catch (err) {
  if (err instanceof BaseError) {
    const revertError = err.walk(e => e instanceof ContractFunctionRevertedError)
    if (revertError instanceof ContractFunctionRevertedError) {
      // e.g. "Stale nonce: duplicate or outdated claim"
      console.error('Contract reverted:', revertError.reason)
    }
  }
  throw err
}
```

---

## TypeScript Strict Null Checks

With `noUncheckedIndexedAccess` enabled, array/object access returns `T | undefined`:

```typescript
// ✅ safe
const first = items[0]
if (!first) return

// ✅ safe — with assertion when you've already validated
const first = items[0]!   // only use ! when you are certain

// ❌ TS error with strict config
const name = items[0].name
```

---

## Logging Convention

```typescript
// Server / Edge Function — structured JSON logging
console.log(JSON.stringify({ event: 'claim_processed', userId, amount, txHash }))
console.error(JSON.stringify({ event: 'claim_failed', userId, error: err.message }))

// Never log secrets, private keys, or full JWT tokens
```
