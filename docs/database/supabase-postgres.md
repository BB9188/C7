# Database — Supabase / PostgreSQL

---

## Money: BIGINT Micro-Units

**All money columns are BIGINT micro-units.** 1 USDT = 1,000,000. Never store floats for money.

```typescript
// Convert for DB storage
const microAmount = Math.round(displayAmount * 1_000_000)
// Convert for display
const displayAmount = microAmount / 1_000_000
```

Shared utilities live in `supabase/functions/_shared/micro.ts`:
- `toMicro(display: number): bigint`
- `fromMicro(micro: bigint): number`

**Always verify after mutating balance/money data:**
1. Compute `expected = inputs × rate`
2. Compare against actual DB value with a query
3. A discrepancy is a bug — never rationalize it

---

## Row Level Security (RLS)

RLS is **always enabled** on every table.

- **Edge Functions** use the service role key → bypasses RLS
- **Frontend** uses anon/auth key → subject to RLS policies
- Never expose the service role key to the frontend

---

## Supabase Client Patterns

```typescript
// Server Component / Server Action / Edge Function
import { createClient } from 'jsr:@supabase/supabase-js@2'
const supabase = createClient(
  Deno.env.get('SUPABASE_URL')!,
  Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
)

// Next.js Server Component (via @supabase/ssr)
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

// Next.js Client Component
import { createBrowserClient } from '@supabase/ssr'
```

**Service role key note:** Must be a legacy JWT token (`eyJ...`), **not** `sb_secret_*` format.

---

## Safe RPC Call Pattern

```typescript
// ALWAYS check { error } — never assume success
const { data, error } = await supabase.rpc('function_name', { arg1: val1 })
if (error) throw new Error(`RPC failed: ${error.message}`)
```

Unhandled errors are **silent failures** that cause money bugs. No exceptions.

---

## Migrations

```bash
supabase migration new migration_name    # create new migration file
supabase db push                         # push to remote
supabase db reset                        # reset local (dev only)
```

**Timestamps:** Always store in UTC. Display in user's local timezone. Never store local time.

---

## Nonce-Based Idempotency (Claim Protection)

Prevents double-claims on any claimable operation:

```typescript
// Schema: add claim_nonce INTEGER DEFAULT 0 to any claimable row
// Flow:
// 1. Frontend reads current nonce from DB
// 2. Sends expectedNonce with claim request
// 3. Edge function: WHERE id = $1 AND claim_nonce = expectedNonce
//    If mismatch → reject (stale/duplicate request)
// 4. On success: increment nonce (UPDATE ... SET claim_nonce = claim_nonce + 1)
```

---

## FIFO Bonus / Payout Distribution

```typescript
// Distribute to oldest active stakes first
// 1. Query stakes ORDER BY created_at ASC WHERE is_capped = false
// 2. For each stake: fill up to remaining_cap
// 3. If stake fills up (is_capped = true), overflow to next stake
// 4. If no eligible stakes remain, mark bonus as 'lost'
// 5. Log every distribution in transactions table
```

---

## Supabase Edge Functions

Business logic lives in Edge Functions (Deno/TypeScript). They run server-side with the service role key.

```typescript
import { createClient } from 'jsr:@supabase/supabase-js@2'

Deno.serve(async (req) => {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  )

  const { data, error } = await supabase.rpc('my_function', { param: value })
  if (error) return new Response(JSON.stringify({ error: error.message }), { status: 500 })

  return new Response(JSON.stringify(data), {
    headers: { 'Content-Type': 'application/json' },
  })
})
```

Shared utilities go in `supabase/functions/_shared/`:
- `micro.ts` — `toMicro()` / `fromMicro()`
- `cors.ts` — CORS headers
- `auth.ts` — verify JWT / get user

```bash
supabase functions deploy function-name
supabase functions deploy --all
```
