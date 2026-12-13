# DEV Reference — Master Manual
> Environment: Windows / PowerShell 7 / Bun / Next.js / Supabase / Vercel / Alchemy / Doppler
> Focus: invocation mechanics, auth patterns, and known gotchas. Not project-specific.

---

## Table of Contents
1. [PowerShell Patterns](#1-powershell-patterns)
2. [Bun & Bunx](#2-bun--bunx)
3. [Doppler](#3-doppler)
4. [Running One-off Scripts](#4-running-one-off-scripts)
5. [Supabase JS Client](#5-supabase-js-client)
6. [Supabase Auth Admin](#6-supabase-auth-admin)
7. [Supabase RPC](#7-supabase-rpc)
8. [Vercel CLI](#8-vercel-cli)
9. [Vercel REST API](#9-vercel-rest-api)
10. [Alchemy Webhook API](#10-alchemy-webhook-api)
11. [Monorepo (Turborepo + Vercel)](#11-monorepo-turborepo--vercel)
12. [Cross-Repo Script Template](#12-cross-repo-script-template)

---

## 1. PowerShell Patterns

### Write + run a temp ESM script (the safe pattern)
```powershell
$script = @"
console.log('hello from bun')
"@
$script | Out-File -Encoding utf8 "$env:TEMP\run.mjs"
bun "$env:TEMP\run.mjs"
Remove-Item "$env:TEMP\run.mjs"
```

### Run with Doppler secrets injected
```powershell
$script | Out-File -Encoding utf8 "$env:TEMP\run.mjs"
doppler run --project {project_name} --config dev -- bun "$env:TEMP\run.mjs"
Remove-Item "$env:TEMP\run.mjs"
```

### Unique temp filename (avoids collisions when running concurrently)
```powershell
$tmp = "$env:TEMP\__run_$(Get-Random).mjs"
$script | Out-File -Encoding utf8 $tmp
bun $tmp
Remove-Item $tmp
```

### Read a JSON file
```powershell
$data = Get-Content "file.json" | ConvertFrom-Json
```

### Read a single value from Doppler
```powershell
$val = (doppler secrets get MY_KEY --plain --project {project_name} --config dev 2>&1).Trim()
```

### Reverse an array
```powershell
[array]::Reverse($arr)
```

### Change directory safely, restore after
```powershell
Push-Location "C:\path\to\dir"
# ... do work ...
Pop-Location
```

---

### ⚠️ Known Gotchas

| Problem | Cause | Fix |
|---------|-------|-----|
| `bun run --input-type=module` prints help and exits | Not supported on Windows | Write to temp file, run `bun file.mjs` |
| Backtick inside `@" "@ ` heredoc breaks | PowerShell escaping | Use `` \` `` or restructure string |
| Template literals (`${}`) in heredoc expand as PS variables | PowerShell interpolation | Escape: `` `${ `` or use string concat in JS |
| Script can't find `node_modules` | Wrong working directory | Run from the app dir that has `node_modules` |

---

## 2. Bun & Bunx

### Run a script
```powershell
bun script.mjs
bun path/to/script.mjs
```

### Run a package.json script
```powershell
bun run dev
bun run build
bun run lint
```

### Run a local binary (equivalent of npx)
```powershell
bunx next build
bunx tsc --noEmit
bunx vercel deploy
bunx turbo build --filter=app-name
```

### Install
```powershell
bun install              # install all deps
bun add package-name     # add to dependencies
bun add -D package-name  # add to devDependencies
```

### Module resolution in monorepos
Bun resolves imports relative to the **working directory's** `node_modules`.
A script in `scripts/` won't resolve packages from `apps/{app_name}/node_modules`.

```powershell
# ✅ copy script to app dir, run, clean up
Copy-Item "scripts/myscript.mjs" "apps/{app_name}/tmp.mjs"
Push-Location "apps/{app_name}"
bun tmp.mjs
Pop-Location
Remove-Item "apps/{app_name}/tmp.mjs"

# ❌ this may fail to resolve imports
bun scripts/myscript.mjs
```

---

## 3. Doppler

### Inject secrets into any command
```powershell
doppler run --project <project> --config <config> -- <command>

# Examples
doppler run --project {project_name} --config dev -- bun script.mjs
doppler run --project {project_name} --config dev -- bunx next build
doppler run --project {project_name} --config dev -- bun run dev
```

### Get a single secret (plain text)
```powershell
doppler secrets get KEY_NAME --plain --project <project> --config <config>
```

### Download all secrets to stdout
```powershell
doppler secrets download --no-file --format env --project <project> --config <config>
```

### List secret names
```powershell
doppler secrets --project <project> --config <config>
```

### Configs per project
Typical setup: `dev` for local/staging, `prd` for production.
Always use `dev` for local scripts unless intentionally hitting prod.

---

## 4. Running One-off Scripts

### Canonical pattern — works every time
```powershell
$PROJECT = "{project_name}"
$CONFIG  = "dev"
$APP_DIR = "C:\path\to\repo\apps\{app_name}"   # dir with node_modules

$script = @"
// JS code here — secrets available via process.env
console.log(process.env.SOME_SECRET)
"@

$tmp = "$env:TEMP\__run_$(Get-Random).mjs"
$script | Out-File -Encoding utf8 $tmp

Push-Location $APP_DIR
doppler run --project $PROJECT --config $CONFIG -- bun $tmp
Pop-Location

Remove-Item $tmp
```

### Why this works
- `Push-Location` → correct `node_modules` directory
- `Out-File -Encoding utf8` → proper encoding for ESM
- Doppler injects all secrets as `process.env.*`
- `Get-Random` → no temp file collisions
- `Pop-Location` → directory restored after

---

## 5. Supabase JS Client

### Creating the client

> ⚠️ Variable names differ across projects. Always verify against `doppler secrets`.

| Purpose | Canonical env var name | Older names still seen |
|---------|------------------------|------------------------|
| Supabase project URL | `NEXT_PUBLIC_SUPABASE_URL` | `SUPABASE_URL` |
| Anon/publishable key | `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_ANON_KEY` |
| Service role key | `SUPABASE_SERVICE_ROLE_KEY` | `SUPABASE_SECRET_KEY` |

> ⚠️ Supabase renamed the anon key env var to `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` in their
> official scaffolding (Dec 2026). Older projects still use `ANON_KEY`. Both names work in the SDK.

**For scripts / server-side (service role):**
```js
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL,       // ← check your project's exact name
  process.env.SUPABASE_SERVICE_ROLE_KEY,      // ← check your project's exact name
  { auth: { autoRefreshToken: false, persistSession: false } }  // ← REQUIRED for scripts
)
```

**For browser / client components (publishable/anon key):**
```js
import { createBrowserClient } from '@supabase/ssr'

// Preferred in Next.js (singleton pattern built-in):
const supabase = createBrowserClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!
)

// Or plain createClient for non-Next.js browser contexts:
const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL,
  process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
)
```

**For Next.js server components, Server Actions, and Route Handlers:**
```ts
// lib/supabase/server.ts
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()  // await required in Next.js 15+

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {
            // Server Components can't write cookies — the proxy/middleware handles it
          }
        },
      },
    }
  )
}
```

> ⚠️ Always pass `{ auth: { autoRefreshToken: false, persistSession: false } }` in Node/Bun scripts.
> Without it the client tries to persist session to disk and crashes.

> ⚠️ Service role key (`sb_secret_...`) must never be used in the browser. Supabase will reject
> it with "Forbidden use of secret API key in browser".

> ⚠️ Supabase key format: `sb_publishable_...` (anon) and `sb_secret_...` (service).
> These work identically in the SDK — just a naming convention change from the old JWT format.

### Basic query patterns
```js
// Select
const { data, error } = await supabase.from('table').select('col1, col2').eq('id', id).single()

// Insert
const { data, error } = await supabase.from('table').insert({ col: val }).select('id').single()

// Update
const { error } = await supabase.from('table').update({ col: val }).eq('id', id)

// Delete
const { error } = await supabase.from('table').delete().eq('id', id)

// Count
const { count } = await supabase.from('table').select('*', { count: 'exact', head: true })

// Array contains
const { data } = await supabase.from('table').select('id').contains('array_col', [value])

// Upsert
const { error } = await supabase.from('table').upsert({ id: 1, col: val })
```

### Always check for errors
```js
const { data, error } = await supabase.from('table').select('*').limit(10)
if (error) {
  console.error(error.message)
  process.exit(1)
}
```

---

## 6. Supabase Auth Admin

> All auth admin methods require the **service role** client.

### Create a user (skip email confirmation)
```js
const { data, error } = await supabase.auth.admin.createUser({
  email:         'user@example.com',
  password:      'SecurePass123!',
  email_confirm: true,          // ← skips OTP email, marks confirmed immediately
  user_metadata: { key: val },  // ← readable in DB trigger via new.raw_user_meta_data->>'key'
})
const userId = data?.user?.id
```

### Get user by ID
```js
const { data: { user }, error } = await supabase.auth.admin.getUserById(userId)
// user.email, user.email_confirmed_at, user.user_metadata
```

### Update user
```js
const { error } = await supabase.auth.admin.updateUserById(userId, {
  password:      'NewPass123!',
  email:         'new@example.com',
  user_metadata: { key: val },
})
```

### Delete user
```js
const { error } = await supabase.auth.admin.deleteUser(userId)
```
> ⚠️ If your DB has FK constraints from profiles → auth.users, delete children before parents.
> Use reverse BFS order (deepest node first) when deleting a tree.

### List users (paginated)
```js
const { data: { users }, error } = await supabase.auth.admin.listUsers({
  page:    1,
  perPage: 1000,
})
```
> ⚠️ Default perPage is 50. If you have many users, paginate or increase perPage.
> `getUserById` is more reliable than searching `listUsers` when you have the ID.

### Sign in (for testing — use anon key client)
```js
const supabaseAnon = createClient(url, anonKey, {
  auth: { autoRefreshToken: false, persistSession: false }
})
const { data, error } = await supabaseAnon.auth.signInWithPassword({
  email:    'user@example.com',
  password: 'password',
})
```
> ⚠️ Sign in via anon key, not service role. Service role bypasses auth entirely.

---

## 7. Supabase RPC

### Calling an RPC function
```js
const { data, error } = await supabase.rpc('function_name', {
  param_1: value1,
  param_2: value2,
})
```

### RPC result formats
Some RPCs return a plain value, some return `{ ok, error }`:
```js
// Plain value
const { data: count } = await supabase.rpc('get_count', { p_id: id })

// Structured result
const { data } = await supabase.rpc('debit_balance', { p_user_id: id, p_amount: 100 })
if (!data?.ok) console.error(data?.error)
```

### Security
> ⚠️ RPCs marked `SECURITY DEFINER` run as the DB owner — they bypass RLS.
> Some RPCs are intentionally revoked from `anon` and `authenticated` roles and only callable
> via service role. Always use the service role client for money/balance RPCs.

---

## 8. Vercel CLI

### Authentication
Vercel CLI auth token is stored at:
```
C:\Users\<user>\AppData\Roaming\com.vercel.cli\Data\auth.json
```

### Core deploy commands
```powershell
# Preview deploy
bunx vercel deploy --scope {team_slug} --yes

# Production deploy
bunx vercel deploy --prod --scope {team_slug} --yes

# Redeploy existing deployment
bunx vercel redeploy <deployment-url> --scope {team_slug}
```

### Project & domain management
```powershell
# List projects
bunx vercel project ls --scope {team_slug}

# List domains
bunx vercel domains ls --scope {team_slug}

# Add domain to account
bunx vercel domains add domain.com --scope {team_slug}

# Assign domain to deployment
bunx vercel alias set {deployment.vercel.app} {domain.com} --scope {team_slug}

# List teams
bunx vercel teams ls

# Check current user
bunx vercel whoami
```

### ⚠️ Known Gotchas

| Problem | Cause | Fix |
|---------|-------|-----|
| "domain already exists under a different context" | Domain owned by other team | Operate from that team's scope |
| "Failed to find ID or URL under team" | Cross-team alias attempt | Domain and project must be in SAME team |
| Next.js output not found (`apps/{app_name}/apps/{app_name}/.next`) | `rootDirectory` + `outputDirectory` double-path | See Section 11 |
| "No Next.js version detected" | `rootDirectory` set to repo root, `next` not in root `package.json` | Set `rootDirectory` to `apps/{app_name}` |

---

## 9. Vercel REST API

### Get auth token (PowerShell)
```powershell
$token = (Get-Content "$env:APPDATA\com.vercel.cli\Data\auth.json" | ConvertFrom-Json).token
$headers = @{ "Authorization" = "Bearer $token"; "Content-Type" = "application/json" }
```

### Get team ID from slug
```powershell
$teams  = Invoke-RestMethod -Uri "https://api.vercel.com/v2/teams" -Headers $headers
$teamId = ($teams.teams | Where-Object { $_.slug -eq "{team_slug}" }).id
```

### Get project by name
```powershell
$proj = Invoke-RestMethod -Uri "https://api.vercel.com/v9/projects/<project-name>?teamId=$teamId" -Headers $headers
$proj.id            # project ID
$proj.rootDirectory # current root dir setting
```

### Update project settings
```powershell
$body   = '{"rootDirectory":"apps/{app_name}"}'   # set to null to clear
$result = Invoke-RestMethod `
  -Uri     "https://api.vercel.com/v9/projects/$($proj.id)?teamId=$teamId" `
  -Headers $headers `
  -Method  PATCH `
  -Body    $body
```

### Patchable project fields
| Field | Values |
|-------|--------|
| `rootDirectory` | `"apps/{app_name}"` or `null` (repo root) |
| `buildCommand` | `"turbo build --filter={app_name}"` |
| `outputDirectory` | `".next"` |
| `installCommand` | `"bun install"` |
| `framework` | `"nextjs"` |

---

## 10. Alchemy Webhook API

Base URL: `https://dashboard.alchemy.com/api/`
Auth header: `X-Alchemy-Token: <your_auth_token>`

### Required secrets — check your Doppler config for exact names

> ⚠️ Variable names differ across projects. Always verify against `doppler secrets`.

| Purpose | Example names you might see |
|---------|----------------------------|
| API auth token (dashboard calls) | `ALCHEMY_AUTH_TOKEN`, `ALCHEMY_TOKEN`, `ALCHEMY_API_KEY` |
| Webhook signing key (signature verification) | `ALCHEMY_SIGNING_KEY`, `ALCHEMY_WEBHOOK_SIGNING_KEY`, `ALCHEMY_WEBHOOK_SECRET`, `WEBHOOK_SECRET` |
| Webhook ID | `ALCHEMY_WEBHOOK_ID`, `ALCHEMY_WH_ID` |

**Always resolve to local vars first — never use `process.env.*` inline throughout code:**
```js
// ✅ resolve once at the top
const ALCHEMY_TOKEN      = process.env.ALCHEMY_AUTH_TOKEN       // or whatever your project calls it
const ALCHEMY_WH_ID      = process.env.ALCHEMY_WEBHOOK_ID
const ALCHEMY_SIGN_KEY   = process.env.ALCHEMY_SIGNING_KEY

// then use the local vars — easy to rename without touching every line
headers: { 'X-Alchemy-Token': ALCHEMY_TOKEN }
```

### List all webhooks
```js
const res  = await fetch('https://dashboard.alchemy.com/api/team-webhooks', {
  headers: { 'X-Alchemy-Token': ALCHEMY_TOKEN }
})
const { data } = await res.json()
// data[].id, data[].is_active, data[].network, data[].webhook_url, data[].webhook_type
```

### Get watched addresses
```js
const res = await fetch(
  `https://dashboard.alchemy.com/api/webhook-addresses?webhook_id=${ALCHEMY_WH_ID}&limit=100`,
  { headers: { 'X-Alchemy-Token': ALCHEMY_TOKEN } }
)
const { data, pagination } = await res.json()
// pagination.total_count = total watched addresses
```

### Add / remove addresses
```js
await fetch('https://dashboard.alchemy.com/api/update-webhook-addresses', {
  method:  'PATCH',
  headers: { 'X-Alchemy-Token': ALCHEMY_TOKEN, 'Content-Type': 'application/json' },
  body: JSON.stringify({
    webhook_id:          ALCHEMY_WH_ID,
    addresses_to_add:    ['0xABC...'],
    addresses_to_remove: ['0xDEF...'],
  }),
})
```

### Verify incoming webhook signature
```js
import crypto from 'crypto'

// Alchemy sends raw hex — NO "sha256=" prefix (unlike GitHub webhooks)
function verifySignature(rawBody: string, signature: string, signingKey: string): boolean {
  const hmac = crypto.createHmac('sha256', signingKey)
  hmac.update(rawBody)
  return signature === hmac.digest('hex')
}

// In route handler:
const rawBody   = await req.text()
const signature = req.headers.get('x-alchemy-signature') ?? ''
if (!verifySignature(rawBody, signature, ALCHEMY_SIGN_KEY)) {
  return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
}
const payload = JSON.parse(rawBody)
```

### Process ADDRESS_ACTIVITY payload
```js
const activities = payload?.event?.activity ?? []

for (const activity of activities) {
  // Filter by token category and contract address — NOT by asset name
  if (activity.category !== 'token') continue
  if (activity.rawContract?.address?.toLowerCase() !== expectedContract) continue

  const to     = activity.toAddress      // string
  const amount = activity.value ?? 0     // NUMBER — already decimal-adjusted (e.g. 100.5, not wei)
  const txHash = activity.hash
}
```

### ⚠️ Known Gotchas

| Problem | Cause | Fix |
|---------|-------|-----|
| Signature always fails | Prepending `sha256=` prefix (GitHub style) | Use raw hex digest only |
| Signature fails after copy-paste from another project | Different env var name for signing key | Check Doppler — resolve to local var |
| Missing token transfers | Filtering on `activity.asset` | Filter on `category === 'token'` + contract address |
| Network not found | Using `BSC_MAINNET` | Use `BNB_MAINNET` for Binance Smart Chain |

---

## 11. Monorepo (Turborepo + Vercel)

### Correct `vercel.json` for Next.js app in `apps/{app_name}`
```json
{
  "buildCommand":    "turbo build --filter={app_name}",
  "installCommand":  "bun install",
  "framework":       "nextjs",
  "outputDirectory": ".next"
}
```

### Correct Vercel project settings
| Setting | Value | Why |
|---------|-------|-----|
| Root Directory | `apps/{app_name}` | Vercel detects Next.js from `package.json` here |
| Output Directory | `.next` | Relative to Root Directory |
| Install Command | auto (Vercel prepends `cd ../..`) | Runs `bun install` from repo root |
| Build Command | `turbo build --filter={app_name}` | Runs Turbo from repo root |

### Why `.next` not `apps/{app_name}/.next`
Vercel resolves `outputDirectory` relative to `rootDirectory`.
If both are set: `rootDirectory/outputDirectory` = `apps/{app_name}/apps/{app_name}/.next` ← double path.
Setting `outputDirectory: ".next"` resolves to `apps/{app_name}/.next` ← correct.

### Turbo outputs (turbo.json)
```json
{
  "tasks": {
    "build": {
      "outputs": [".next/**", "!.next/cache/**"]
    }
  }
}
```
Output paths in `turbo.json` are relative to the **package** directory, so `.next/**` maps to
`apps/{app_name}/.next/**` — correct.

---

## 12. Cross-Repo Script Template

```powershell
# template.ps1 — copy this for any one-off cross-repo script

$PROJECT = "{project_name}"      # Doppler project
$CONFIG  = "dev"                 # Doppler config
$APP_DIR = "C:\path\to\{repo}\apps\{app_name}"  # dir with node_modules

$script = @"
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL,
  process.env.SUPABASE_SERVICE_ROLE_KEY,
  { auth: { autoRefreshToken: false, persistSession: false } }
)

// --- YOUR CODE HERE ---
const { data, error } = await supabase.from('your_table').select('id').limit(5)
if (error) { console.error(error.message); process.exit(1) }
console.log(JSON.stringify(data, null, 2))
// ----------------------
"@

$tmp = "$env:TEMP\__script_$(Get-Random).mjs"
$script | Out-File -Encoding utf8 $tmp
Push-Location $APP_DIR
doppler run --project $PROJECT --config $CONFIG -- bun $tmp
Pop-Location
Remove-Item $tmp
```

---

*Last updated: December 2026*
*Verified on: Windows 11 / PowerShell 7 / Bun 1.4.x / Supabase JS 2.x / Vercel CLI 41.x / @supabase/ssr 0.6.x*
