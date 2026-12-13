# Common Patterns

Reusable patterns across all projects.

---

## Nonce-Based Idempotency

Prevents double-claim / double-submit on any claimable operation.

```typescript
// DB schema: add claim_nonce INTEGER DEFAULT 0 to any claimable row

// Frontend: read nonce before submitting
const { data: stake } = await supabase.from('stakes').select('claim_nonce').eq('id', stakeId).single()
const nonce = stake.claim_nonce

// Submit with nonce
await supabase.rpc('claim_roi', { stake_id: stakeId, expected_nonce: nonce })

// Edge function:
// WHERE id = $stake_id AND claim_nonce = $expected_nonce
// UPDATE ... SET claim_nonce = claim_nonce + 1
// If 0 rows affected → nonce mismatch → stale/duplicate request → reject
```

---

## FIFO Distribution (Bonuses / Payouts)

Distribute to oldest eligible entries first; overflow to next if cap reached.

```typescript
// 1. Query eligible items ORDER BY created_at ASC WHERE cap_remaining > 0
// 2. For each item:
//    fill = Math.min(available, item.cap_remaining)
//    credit fill → decrement cap_remaining
//    if cap_remaining == 0 → mark is_capped = true
//    available -= fill
//    if available == 0 → break
// 3. If available > 0 after loop → no eligible items → mark as 'lost' or carry forward
// 4. Log every distribution in transactions table
```

---

## Money Safety Rules

- All money stored as **BIGINT micro-units** (1 USDT = 1,000,000)
- All on-chain amounts are **uint256 with 18 decimals** (1 USDT = 1e18 wei)
- **Never use floats** for money at any layer
- Always `Math.round()` before storing micro-units
- After any balance mutation, verify: `expected = inputs × rate`, compare to actual DB

---

## Safe Supabase RPC

```typescript
// Always destructure { error } and check it
const { data, error } = await supabase.rpc('function_name', { param: value })
if (error) {
  console.error('RPC error:', error)
  throw new Error(error.message)
}
// NEVER: const data = (await supabase.rpc(...)).data
```

---

## Status Labels Are Not Proof

A `status: 'completed'` in the DB means nothing until the balance actually changed.

```typescript
// WRONG — trusting status label
if (payout.status === 'completed') return // assume it worked

// RIGHT — verify the actual balance changed
const { data: balance } = await supabase
  .from('balances')
  .select('usdt_balance')
  .eq('user_id', userId)
  .single()

const expected = previousBalance + payoutAmount
if (balance.usdt_balance !== expected) {
  throw new Error(`Balance mismatch: expected ${expected}, got ${balance.usdt_balance}`)
}
```

---

## Environment Variable Access (TypeScript Strict)

```typescript
// CORRECT when noPropertyAccessFromIndexSignature is enabled
const url = process.env["SUPABASE_URL"]

// WRONG — TS error with strict config
const url = process.env.SUPABASE_URL
```

---

## CORS in Edge Functions

```typescript
// _shared/cors.ts
export const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

// In every function
Deno.serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }
  // ... handler
  return new Response(JSON.stringify(result), {
    headers: { ...corsHeaders, 'Content-Type': 'application/json' },
  })
})
```

---

## Deployment Verification Checklist

After any deploy that touches money, staking, or balance logic:

1. Pick one real user
2. Compute `expected` balance change from first principles (not from logs)
3. Query the DB directly: `SELECT balance FROM balances WHERE user_id = $1`
4. If `actual !== expected` → the deploy is broken → rollback and investigate
5. Never continue verifying other things after the first mismatch — it's the finding
