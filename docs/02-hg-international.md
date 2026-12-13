# HG International (hgold.io) — Project Context

Unified Hibiscus Gold savings platform. Multi-currency (MYR, IDR, USD, THB, PHP, USDT), dual-purity (916 + 999.9), **grams as the unit of account**. Physical gold savings contracts with passive earnings and network bonuses.

**Repo:** `hg-international/` (single Next.js app)
**Stack:** Next.js 16 App Router + Supabase + BSC USDT rail + Capacitor (Android/iOS PWA)
**Live:** `https://hgold.io` (production since 2026-09-02)
**Chain:** BSC for USDT deposits/withdrawals

---

## Architecture Overview

```
hg-international/
├── src/
│   ├── app/            # Next.js App Router
│   ├── components/
│   └── lib/
├── supabase/
│   ├── functions/      # Edge Functions (Deno)
│   └── migrations/
├── contracts/          # BSC contract (USDT rail)
├── emails/             # React Email templates
├── docs/               # Architecture, runbooks, feature specs
└── .claude/rules/      # Per-domain rule files (load before touching that domain)
```

**Rule files** (always load the relevant one before modifying that domain):

| Domain                               | Rule file                              |
|--------------------------------------|----------------------------------------|
| money, currency, purity, programs    | `.claude/rules/money.md`               |
| passive engine, cycles, payouts      | `.claude/rules/passive-engine.md`      |
| USDT engine / watcher / sweeper      | `.claude/rules/usdt-rail.md`           |
| schema, migrations, RLS, timezone    | `.claude/rules/database.md`            |
| components, theming, emails, PWA     | `.claude/rules/frontend.md`            |
| identity — namespaces, NIK           | `.claude/rules/identity-schema.md`     |
| KYC document review                  | `.claude/rules/kyc.md`                 |
| WhatsApp bot integration             | `.claude/rules/whatsapp-bot.md`        |

---

## Core Concepts

### Gold Units
- Everything is measured in **grams** (the unit of account)
- Two purities: **916** (22-carat) and **999.9** (24-carat)
- Prices: live 999.9 spot → × purity fraction → ± spread
- Price cron refreshes `gold_prices` every 5 min; operations refuse price older than 60 min

### Programs
Three savings programs:

| Program | Funding method  | Passive type      | Min stake |
|---------|-----------------|-------------------|-----------|
| Saver   | Physical gold   | Daily rate / gram | 1 g       |
| Trade   | Physical gold   | Daily rate / gram | 0.1 g     |
| Plus    | Bank transfer   | Daily rate / gram | 0.1 g     |

### Contract Lifecycle
```
pending_payment / pending_physical_receipt
  → pending_admin (admin reviews deposit proof)
    → active (passive earnings start)
      → maturing → matured
        → settling → awaiting_acknowledgment → closed
        → renew (restart with same terms)
```
Term is 180 days (stamped into `contract_end_at` at activation).

### Passive Engine
- Rate stored in `daily_rates` table (grams per gram per day, per program, per purity)
- Payouts run on 10/20/30 cycles per month (3 per month)
- Split: `programs.payout_split_cash_pct` (default 80% cash, 20% gold credit)
- Cash portion paid to member's bank; gold portion credited as redeemable grams
- Fees: 3% platform fee split evenly: 1.5% dev + 1.5% entertainment/management

---

## Database (Supabase — `xfofbbsicxfoujrlbayv`)

**CRITICAL:** This project references multiple Supabase projects. ONLY write to `xfofbbsicxfoujrlbayv` (production `hg-international`). The others (`dzowklnbrdvronchxbna`, `gienswgdqjxfbpybghvp`, `btcujdofapytkilufzcw`, `cibryqlrolfpkbohobms`) are read-only import sources.

**Key tables:**
- `programs` — program config (term_days, payout_split_cash_pct, min_stake_grams)
- `contracts` — member savings contracts (all lifecycle states)
- `gold_prices` — live price feed (refreshed every 5 min)
- `daily_rates` — passive payout rates per program+purity
- `passive_payments` — payout records (every cycle, every contract)
- `identities` — KYC identity documents (linked to `profiles`)
- `profiles` — member profiles (name, NIK, bank accounts)
- `usdt_deposits` / `usdt_withdrawals` — BSC USDT rail
- `member_notifications` — WhatsApp bot polling queue
- `system_config` — all commercial parameters (editable without code change)

**Timezone:** All timestamps in UTC, displayed in user's local timezone. Never store local time.

---

## USDT Rail (BSC)

Members can deposit/withdraw USDT via BSC:
- Watcher monitors BSC for incoming USDT transfers to the platform wallet
- Sweeper consolidates dust
- Payout queue handles outgoing USDT withdrawals
- Contract address: `contracts/` directory (UUPS proxy pattern)
- Full flow documented in `.claude/rules/usdt-rail.md`

---

## Identity & KYC

- Members identify with IC/passport number (`profiles.nik`)
- Identity namespace: `identities` table — links profile to document
- KYC queue: admin reviews uploaded documents
- Full rules: `.claude/rules/identity-schema.md`, `.claude/rules/kyc.md`

---

## WhatsApp Integration

- Sibling repo: `hg-whatsapp-bot/` (see that project's doc)
- Bot polls `member_notifications` table for outgoing messages
- Columns: `whatsapp_*` on `profiles`, `member_notifications.status`
- Full rules: `.claude/rules/whatsapp-bot.md`

---

## Mobile (Capacitor)

- Android shell: `android/` (Capacitor WebView wrapper)
- iOS shell: `native/` or `ios/`
- Build guide: `docs/ANDROID.md`, `docs/IOS.md`
- PWA: `docs/PWA.md`

---

## Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=   # Must be legacy JWT (not sb_secret_)
NEXT_PUBLIC_BSC_RPC_URL=
BSC_PLATFORM_WALLET_ADDRESS=
BSC_PLATFORM_WALLET_PRIVATE_KEY=
RESEND_API_KEY=
DOPPLER_TOKEN=
```

---

## Commands

```bash
bun run dev              # Next.js dev server
bun run build            # production build
bun run typecheck        # tsc --noEmit
bun run lint             # biome check
supabase db reset        # local dev reset
supabase db push         # push migrations to remote
supabase functions deploy <name>
```

---

## Important Rules

1. **Never write to sibling Supabase projects** — only `xfofbbsicxfoujrlbayv`
2. **Grams are the unit** — never store amounts in RM/USD/IDR as the primary value
3. **All commercial numbers are in `system_config`** — never hardcode rates
4. **Price freshness** — operations must reject prices older than `gold_price_max_age_minutes` (60)
5. **Passive engine** — do not add daily gram accrual; the flat-RM → daily-rate system uses `daily_rates` table
6. **Migration filenames** don't always match the domain they touch — check `.claude/rules/database.md` for the by-topic table before replacing a function
