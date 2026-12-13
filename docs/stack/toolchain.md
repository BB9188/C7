# Toolchain

Shared toolchain across all projects.

---

## Package Manager — Bun

All projects use **Bun** as the package manager and runtime.

```bash
bun install              # install dependencies
bun run dev              # run dev server
bun run build            # build
bun run test             # run tests
bun add <pkg>            # add dependency (always pin exact version)
bunx <cli-tool>          # run local binary (like npx)
```

**Monorepo pattern:** Services are independent; `cd` into the service directory before install/run. Root `bun install` only installs root devDeps.

**Never** use `npm` or `yarn` unless a lockfile already exists. Use `bunx` instead of `npx`.

---

## Secrets Management — Doppler

All secrets are injected via **Doppler** at runtime. Never hardcode secrets or commit `.env` with real values.

```bash
doppler run --project {project} --config dev -- bun run dev
doppler run --project {project} --config dev -- bun script.mjs
doppler secrets get MY_KEY --plain --project {project} --config dev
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
- `app/api/` for API routes when not using Supabase Edge Functions
- **shadcn/ui** for component library (Radix primitives + Tailwind)
- **Biome** for linting/formatting (not ESLint + Prettier)

**Env var access (TypeScript strict):**
```typescript
// CORRECT — bracket notation required when noPropertyAccessFromIndexSignature is on
const url = process.env["SUPABASE_URL"]
// WRONG
const url = process.env.SUPABASE_URL
```

**Type safety flags:** `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` enabled in most projects.

---

## Deployment — Vercel + Railway

**Vercel** for Next.js frontends:
```bash
vercel --prod          # deploy to production
vercel env pull        # sync env vars locally
vercel logs --follow   # tail production logs
```

`vercel.json` pattern:
```json
{
  "buildCommand": "bun run build",
  "installCommand": "bun install",
  "framework": "nextjs"
}
```

**Railway** for always-on Node/Bun services (WhatsApp bots, background workers, cron jobs).

---

## Testing

| Tool     | Use case                   | Config file         |
---------------------------------------------------------
| Vitest   | Bun/Node unit + API tests  | `vitest.config.mts` |
| Forge    | Solidity (Foundry projects)| `foundry.toml`      |
| Hardhat  | Solidity (Hardhat projects)| `hardhat.config.ts` |

```bash
# Vitest
bun run test:unit
bunx vitest test/file.test.ts           # single file
bunx vitest -t "test name"              # single test
```
