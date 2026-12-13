# Auth

---

## SIWE — Sign-In With Ethereum

Wallet-based authentication using EIP-4361. Used in BSC-connected apps.

### Flow

```
1. Frontend calls auth-generate-nonce edge function
   → returns { nonce, message } (EIP-4361 formatted)

2. User signs the message in their wallet (MetaMask / WalletConnect)
   → returns signature hex string

3. Frontend calls auth-verify-signature with { message, signature }
   → edge function verifies SIWE
   → creates or retrieves user record (by wallet_address)
   → returns Supabase JWT session

4. All subsequent requests include JWT as Authorization: Bearer <jwt>
```

### Edge Functions

```typescript
// auth-generate-nonce
// - generates a random nonce, stores in DB with expiry
// - returns SIWE-formatted message string

// auth-verify-signature
// - verifies EIP-4361 signature
// - confirms nonce matches and hasn't expired
// - upserts user (wallet_address stored lowercase)
// - returns Supabase session JWT
```

### Security Rules

- Always store `wallet_address` as **lowercase**
- Nonces are single-use and expire (typically 5–10 minutes)
- Reject reused nonces (replay attack prevention)
- Never expose service role key to the frontend

---

## Supabase Auth (Email / Social)

For non-web3 apps, standard Supabase Auth applies.

```typescript
// Server-side: get session from cookies
import { createServerClient } from '@supabase/ssr'
// Client-side: browser session
import { createBrowserClient } from '@supabase/ssr'
```

---

## JWT in Edge Functions

Edge functions receive the JWT from the Authorization header. To get the calling user:

```typescript
const authHeader = req.headers.get('Authorization')
const token = authHeader?.replace('Bearer ', '')

const { data: { user }, error } = await supabase.auth.getUser(token)
if (error || !user) return new Response('Unauthorized', { status: 401 })
```

---

## RLS Auth Helpers

```sql
-- Current user's id
auth.uid()

-- Check role
auth.role() = 'authenticated'

-- User's wallet (custom claim example)
(auth.jwt() ->> 'wallet_address')::text
```

**Service role key bypasses all RLS policies.** Only use it in Edge Functions, never in frontend code.
