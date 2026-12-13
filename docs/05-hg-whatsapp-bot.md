# HG WhatsApp Bot — Project Context

WhatsApp bot for the **Hibiscus Gold** platform (`hgold.io`). Forked from `polking-whatsapp-bot`. Provides member notifications, balance queries, and account management via WhatsApp.

**Repo:** `hg-whatsapp-bot/`
**Stack:** Bun + whatsapp-web.js + Supabase (direct, service role) + Railway (Docker)
**Related:** `hg-international/` (the platform it serves); see `.claude/rules/whatsapp-bot.md` there for the data contract

---

## Architecture

```
WhatsAppBot.ts        # whatsapp-web.js client wrapper; handles auth, QR, reconnect
      │
MessageProcessor.ts   # message pipeline:
      │                 dedup (30s ID cache) → LID→phone resolution
      │                 → rate limit → active conversation flow?
      │                 → /command? → NLP routing
CommandRegistry.ts    # maps command strings to handler functions
      │
handlers/             # one file per command group
supabase.ts           # Supabase client (service role — bypasses RLS)
```

**Key design decision:** REST API layer removed (unlike `polking-whatsapp-bot`). Bot queries Supabase directly with the service role key. No separate API server needed.

---

## Key Features

- Member balance queries (gold grams, program status)
- Contract status notifications (maturing, settled)
- WhatsApp number verification / linking to member account
- `/profile` link generation for account management
- Outgoing message polling from `member_notifications` table
- Rate limiting per JID (per phone number)
- LID → phone resolution (WhatsApp uses internal LIDs, not phone numbers)

---

## Supabase Integration

Bot reads/writes directly to `hg-international` Supabase project (`xfofbbsicxfoujrlbayv`).

**Tables used:**
- `profiles` — `whatsapp_jid`, `whatsapp_phone`, `whatsapp_verified` columns
- `member_notifications` — polling table for outbound messages
  - Bot polls on a schedule, sends pending messages, marks them `sent`/`failed`
- `contracts` — read-only for balance/status queries
- `gold_prices` — read-only for price display

---

## Session Persistence

```
.wwebjs_cache/      # Chromium data dir (auto-managed by whatsapp-web.js)
session/            # WhatsApp session auth (do NOT delete — loses QR auth)
```

On Railway: mount a persistent volume at `/app/.wwebjs_cache` and `/app/session`.

---

## TypeScript Config

Strict mode enabled:
- `noUncheckedIndexedAccess` — array/record results are `T | undefined`
- `noPropertyAccessFromIndexSignature` — env vars must use bracket notation
- `exactOptionalPropertyTypes` — no `undefined` passed to optional props

```typescript
// CORRECT
const url = process.env["SUPABASE_URL"]
const item = arr[0]  // type is string | undefined — guard it

// WRONG
const url = process.env.SUPABASE_URL
```

---

## Commands

```bash
bun install
bun run dev              # doppler run (hg-whatsapp-bot, dev) + bun --watch
bun run dev:local        # reads .env instead of Doppler
bun run typecheck        # bunx tsc --noEmit
bun run lint             # biome check
bun run lint:fix         # biome check --write
bun run test:unit        # vitest
bun run build            # bun build → dist/

# Single test
bunx vitest test/linkFlow.test.ts
bunx vitest -t "resolves lid"

# Smoke test against real user
TEST_USER_JID=6281xxxx@c.us doppler run -- bun scripts/test-commands.ts
```

---

## CI/CD

`.github/workflows/ci.yml` on `master` and `prd`:
1. `bun run typecheck`
2. `bun run lint`
3. `bun run test:unit`
4. Smoke test (TEST_USER_JID secret)

Deployed to Railway via Docker. `doppler.yaml` at root injects secrets at deploy time.

---

## Dockerfile Pattern

```dockerfile
FROM oven/bun:1 AS base
WORKDIR /app
COPY package.json bun.lock ./
RUN bun install --frozen-lockfile
COPY . .
RUN bun run build
CMD ["bun", "dist/index.js"]
```

---

## Environment Variables

```env
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
DOPPLER_TOKEN=
# Optional
TEST_USER_JID=     # for smoke tests
```

---

## Related WhatsApp Bots

- `polking-whatsapp-bot/` — same architecture, different platform; uses REST API instead of direct Supabase
- Both share the core `WhatsAppBot.ts` + `MessageProcessor.ts` pattern
