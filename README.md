# My Dev Context — Context7 Library

Personal context library for all my projects. Submit to [Context7](https://context7.com) and query as `/your-github-username/C7` (or whatever you name the repo).

## Usage

In any MCP-capable coding agent:
```
use context7 /your-github-username/C7
```

Or ask about a specific area:
```
use context7 to find the SIWE auth flow
use context7 to show the Supabase Edge Function pattern
use context7 to explain the royalcoin staking schema
```

---

## What's Here

| File                        | Contents                                                       |
|-----------------------------|----------------------------------------------------------------|
| `docs/00-universal-stack.md`| Shared patterns: Bun, Doppler, Next.js, Supabase, BSC, Wagmi  |
| `docs/01-royalcoin.md`      | BSC staking platform — schema, edge functions, contracts       |
| `docs/02-hg-international.md`| Gold savings platform — programs, passive engine, USDT rail  |
| `docs/03-polking-infinity.md`| Node program + staking — MLM, rank engine, Hardhat            |
| `docs/04-mutualcomm.md`     | Mutual aid smart contract — PA/RA scheme, UUPS proxy           |
| `docs/05-hg-whatsapp-bot.md`| WhatsApp bot — whatsapp-web.js, Railway, Supabase direct       |

---

## Tech Stack (Universal)

- **Runtime:** Bun
- **Secrets:** Doppler
- **Frontend:** Next.js App Router + shadcn/ui + Biome
- **Backend:** Supabase Edge Functions (Deno) + Hono (some projects)
- **Database:** Supabase/PostgreSQL — money as BIGINT micro-units
- **Chain:** BNB Smart Chain (BSC) — Foundry + Hardhat
- **Web3 auth:** Wagmi + SIWE
- **Deploy:** Vercel (UI) + Railway (bots/workers)
- **Bots:** whatsapp-web.js

---

## Adding to Context7

1. Push this repo to GitHub (public)
2. Go to [context7.com/add-library](https://context7.com/add-library)
3. Submit: `https://github.com/your-username/C7`
4. Library ID becomes `/your-username/C7`

The `context7.json` at the root controls what gets indexed (`docs/` folder only, no `legacy/`).
