# Bots — WhatsApp + Background Workers

---

## WhatsApp Bot — whatsapp-web.js + Bun

Bots run on **Railway** via Docker with persistent sessions.

### Core Architecture

```
WhatsAppBot.ts        — whatsapp-web.js wrapper, event handlers, session init
MessageProcessor.ts   — dedup cache (30s) → LID→phone resolution → rate limit → command dispatch
CommandRegistry.ts    — maps command strings to handler functions
```

### Session Persistence

```typescript
// LocalAuth strategy (default)
const client = new Client({
  authStrategy: new LocalAuth({ dataPath: '.wwebjs_auth' }),
  puppeteer: { args: ['--no-sandbox', '--disable-setuid-sandbox'] },
})

// Or RemoteAuth (Supabase/S3 backed)
const client = new Client({
  authStrategy: new RemoteAuth({ store: supabaseStore, backupSyncIntervalMs: 60_000 }),
})
```

Mount `.wwebjs_auth/` as a Railway persistent volume so sessions survive redeploys.

### Message Deduplication

```typescript
// 30-second dedup cache prevents double-processing on reconnect
const processed = new Set<string>()
client.on('message', async (msg) => {
  if (processed.has(msg.id._serialized)) return
  processed.add(msg.id._serialized)
  setTimeout(() => processed.delete(msg.id._serialized), 30_000)
  await processMessage(msg)
})
```

### Database Polling for Outbound Messages

Outbound messages queue in a `member_notifications` table; the bot polls on an interval:

```typescript
// member_notifications schema
// id, user_id, phone_number, message_text, status (pending/sent/failed), created_at

async function flushNotifications() {
  const { data } = await supabase
    .from('member_notifications')
    .select('*')
    .eq('status', 'pending')
    .order('created_at')
    .limit(20)

  for (const notif of data ?? []) {
    await client.sendMessage(`${notif.phone_number}@c.us`, notif.message_text)
    await supabase.from('member_notifications').update({ status: 'sent' }).eq('id', notif.id)
  }
}
setInterval(flushNotifications, 10_000)
```

### Railway Deployment

```dockerfile
FROM oven/bun:latest
# Chrome/Chromium for Puppeteer
RUN apt-get update && apt-get install -y chromium ...
WORKDIR /app
COPY . .
RUN bun install
CMD ["bun", "run", "src/index.ts"]
```

`railway.json`:
```json
{
  "build": { "builder": "DOCKERFILE" },
  "deploy": { "restartPolicyType": "ON_FAILURE" }
}
```

Secrets injected via Doppler or Railway environment variables.

---

## Background Workers / Cron Jobs

For scheduled tasks (daily payouts, price refreshes, etc.) use **Supabase Edge Function + pg_cron**:

```sql
-- In a migration
select cron.schedule(
  'daily-payout',
  '0 0 * * *',   -- midnight UTC
  $$select net.http_post(
    url := current_setting('app.edge_function_base_url') || '/daily-payout-cron',
    headers := '{"Authorization": "Bearer ' || current_setting('app.service_role_key') || '"}'::jsonb
  )$$
);
```

Or deploy a standalone Bun worker on Railway with a simple sleep loop:

```typescript
while (true) {
  await runJob()
  await Bun.sleep(60_000)  // every minute
}
```
