# Getting Started — New Project Setup

How to bootstrap a new project in this stack from scratch.

---

## Prerequisites

```bash
# Verify tools are installed
bun --version          # 1.4.x+
doppler --version      # 3.x+
bunx vercel --version  # 59.x+
supabase --version     # 2.x+
```

---

## 1. Create the Repo

```bash
mkdir my-project && cd my-project
git init
bun init -y
```

For a **monorepo** (Next.js app + scripts):
```
my-project/
├── apps/
│   └── web/              # Next.js app
├── packages/
│   └── shared/           # shared types/utils
├── scripts/              # one-off scripts
├── supabase/             # migrations + edge functions
├── package.json          # root (devDeps only: turbo, typescript)
└── turbo.json
```

---

## 2. Bootstrap Next.js App

```bash
bunx create-next-app@latest apps/web --typescript --tailwind --app --src-dir no --import-alias "@/*"
```

Key flags:
- `--app` → App Router (not Pages Router)
- `--typescript` → strict TypeScript
- `--tailwind` → Tailwind CSS

---

## 3. Set Up Doppler

```bash
# Create project in Doppler dashboard first, then:
doppler setup --project my-project --config dev

# Verify secrets are accessible
doppler run -- bun run dev
```

Create `.doppler.yaml` at repo root:
```yaml
setup:
  project: my-project
  config: dev
```

**Never commit a real `.env` file.** Use `.env.example` with placeholder values only.

---

## 4. Initialize Supabase

```bash
supabase init
supabase start          # starts local Postgres + API
supabase db push        # push to remote project
```

Required env vars (add to Doppler):
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=   # anon key
SUPABASE_SERVICE_ROLE_KEY=
```

Create the first migration:
```bash
supabase migration new initial_schema
# edit supabase/migrations/xxx_initial_schema.sql
supabase db push
```

---

## 5. Set Up Vercel

```bash
# Link project to Vercel
bunx vercel link --scope {team_slug}

# Pull env vars to .env.local for local dev (do not commit)
bunx vercel env pull .env.local
```

For monorepo, set in Vercel dashboard:
- Root Directory: `apps/web`
- Build Command: `turbo build --filter=web`
- Install Command: `bun install`
- Output Directory: `.next`

---

## 6. TypeScript Config

Strict config used across all projects (`tsconfig.json`):
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noPropertyAccessFromIndexSignature": true
  }
}
```

**Consequence:** Always use bracket notation for env vars:
```typescript
const url = process.env["SUPABASE_URL"]   // ✅
const url = process.env.SUPABASE_URL       // ❌ TS error with strict config
```

---

## 7. For BSC/Web3 Projects — Add Foundry

```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
forge init contracts/
```

`foundry.toml` minimum config:
```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
solc_version = "0.8.24"

[rpc_endpoints]
bsc_mainnet = "${BSC_RPC_URL}"
bsc_testnet = "https://data-seed-prebsc-1-s1.binance.org:8545"
```

Add to Doppler: `BSC_RPC_URL`, `PRIVATE_KEY`, `BSCSCAN_API_KEY`

---

## 8. Checklist Before First Deploy

- [ ] All secrets in Doppler, not in repo
- [ ] RLS enabled on every Supabase table
- [ ] Service role key only in Edge Functions / server scripts
- [ ] Money columns are BIGINT micro-units (never floats)
- [ ] Error check on every Supabase query (`if (error) throw`)
- [ ] `bun run build` passes locally
- [ ] Vercel preview deploy passes
