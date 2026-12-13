# C7 — Personal Dev Context

Universal knowledge base for my projects, organized by topic. Indexed by [Context7](https://context7.com) so any MCP-connected agent can query it.

**Library ID:** `/dev-91bb/C7`

---

## Usage

```
use context7 /dev-91bb/C7
```

Or query a specific topic:

```
use context7 /dev-91bb/C7 topic:database
use context7 /dev-91bb/C7 topic:contracts
```

---

## Structure

```
docs/
├── stack/
│   └── toolchain.md        — Bun, Doppler, Next.js, Vercel, Railway, Biome, Vitest
├── database/
│   └── supabase-postgres.md — Micro-units, RLS, safe RPC, nonces, FIFO, edge functions
├── auth/
│   └── auth.md             — SIWE wallet auth, Supabase Auth, JWT in edge functions, RLS helpers
├── contracts/
│   └── bsc-solidity.md     — BSC chain, Foundry, Hardhat, UUPS proxy, nonce claims, USDT
├── web3/
│   └── wagmi-walletconnect.md — Wagmi config, WalletConnect AppKit, hooks, USDT approval
├── bots/
│   └── whatsapp-workers.md — whatsapp-web.js, session persistence, Railway deploy, pg_cron
└── patterns/
    └── common-patterns.md  — Nonces, FIFO, money safety, RPC safety, CORS, deploy verification
```

---

## Stack at a Glance

| Layer       | Tech                                        |
------------------------------------------------------------
| Package mgr | Bun                                         |
| Secrets     | Doppler                                     |
| Frontend    | Next.js 15/16 App Router + shadcn/ui        |
| Backend     | Supabase Edge Functions (Deno)              |
| Database    | Supabase / PostgreSQL                       |
| Auth        | SIWE (web3) or Supabase Auth                |
| Contracts   | Solidity on BSC (Foundry / Hardhat)         |
| Web3 UI     | Wagmi + WalletConnect AppKit                |
| Deploy      | Vercel (frontend), Railway (bots/workers)   |
| Bots        | whatsapp-web.js + Bun on Railway            |
