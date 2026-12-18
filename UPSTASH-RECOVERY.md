# Recovering from an inactive Upstash database

## Incident: December 18, 2026

The emotion wheel rendered, but submitting an emotion showed "Failed - try again."
Production API requests returned HTTP 500 with `fetch failed` and
`getaddrinfo ENOTFOUND` for the configured Upstash hostname. Independent DNS
lookup also returned `NXDOMAIN`.

Upstash had archived the inactive free-tier database
`upstash-kv-camel-mirror`, backing up its data and removing the database instance.
The dashboard showed it as **Deleted**. Vercel still had the old connection
variables, pointing at a hostname that no longer existed.

The UI was misleading: `useSpaceConfig` falls back to default emotions and actions
when fetching configuration fails. A working wheel does not prove Redis is healthy.
Saving to Redis happens before notification dispatch, so the failed save also
prevented notifications.

### What resolved it

1. Created a new, empty free Redis database, `emotion-wheel-recovery`, through
   **Vercel Marketplace**, without connecting it to the project yet.
2. Restored the deleted database's backup into that empty database using the
   Upstash dashboard reached through Vercel.
3. Removed the five stale Redis environment variables that blocked the new
   connection, then connected the restored resource to `emotion-wheel`.
4. Pulled the new production variables and redeployed.
5. Fixed a separate notification-lifecycle issue: the logging route now uses
   Next.js `after()` instead of an untracked fire-and-forget promise. This keeps
   notification work alive after the HTTP response without delaying the save.

Verification passed: Redis SDK PING and write/read, production submission and
read-back in a temporary diagnostic space, lint, production build, and focused
notification-lifecycle checks. Restored settings included the notification
recipients, and phone receipt of a production test notification was confirmed.
Temporary test data was removed; existing saved emotions were not overwritten.

## Recovery procedure

Run commands in PowerShell from this repository. Do not paste credentials,
private space URLs, or raw user data into issues or shared logs.

### 1. Confirm this is the same failure

```powershell
vercel whoami
# If authentication has expired:
vercel login

vercel logs --environment production --no-branch --level error --since 1h --limit 10 --expand
vercel env ls production
```

Look for `ENOTFOUND` on the Redis hostname, plus an Upstash inactivity email or a
**Deleted/Archived** database in the dashboard. Other errors, such as unauthorized
access or quota exhaustion, need a different diagnosis.

This read-only probe checks the backend without creating a space or changing an
existing emotion:

```powershell
curl.exe -i https://emotion-wheel-blond.vercel.app/api/spaces/diagnostic-connectivity-check/latest
```

A healthy result is HTTP 200 with `{"latest":null}`. The homepage alone is not a
backend health check.

### 2. Open the existing Marketplace account

```powershell
vercel integration installations
vercel integration open upstash
```

Open the SSO URL printed by the command in your signed-in browser. The Upstash
page can show an inactive database and a **Restore** button even when the Vercel
project lists no connected storage resources.

These resources belong to **Vercel Marketplace**. Create new databases through
[Vercel Marketplace](https://vercel.com/marketplace/upstash) or the Vercel CLI,
not directly through Upstash. Do not use `upstash setup` or the remote Upstash MCP
server for this account; those require a separate Upstash console account.

### 3. Create an empty restore target, then restore

If a suitable empty replacement already exists, reuse it rather than creating
another database. Otherwise, choose a unique name and provision through Marketplace:

```powershell
# Replace YYYYMMDD with today's date.
$replacement = "emotion-wheel-recovery-YYYYMMDD"
vercel integration add upstash/upstash-kv --name $replacement --plan free --metadata primaryRegion=sfo1 --metadata eviction=false --no-connect --no-env-pull
```

This example uses the free plan and disables eviction because Redis holds
persistent application state, not disposable cache entries. Check current plan
terms before selecting a paid plan.

Refresh the Upstash dashboard, click **Restore** beside the deleted database, and
select the new database as the target. Alternatively, open the new database's
**Backups -> Restore...** screen and select the old database and its backup.
Wait for restoration to complete.

**Restore replaces the target's data. Use an empty target, not a live database.**
Do not delete the archived database or its backup. If the backup or target is
unavailable, stop and contact Upstash support rather than starting with empty
production state. The backup holds space settings, recipient keys, and latest
saved emotions.

### 4. Replace the stale project connection

First try connecting the restored database:

```powershell
vercel integration resource connect $replacement emotion-wheel --environment production --environment development --yes
```

If Vercel reports that `KV_REST_API_READ_ONLY_TOKEN` or another Redis variable
already exists, inspect the variables and their source. Only remove variables
that still belong to the deleted database:

```powershell
$staleNames = @(
  "KV_REST_API_READ_ONLY_TOKEN",
  "KV_REST_API_TOKEN",
  "KV_REST_API_URL",
  "KV_URL",
  "REDIS_URL"
)
foreach ($name in $staleNames) {
  vercel env rm $name production --yes
  if ($LASTEXITCODE -ne 0) { throw "Could not remove stale variable $name" }
}

vercel integration resource connect $replacement emotion-wheel --environment production --environment development --yes
```

In this incident, the stale variables existed only in Production. If a future
conflict involves Development or Preview, inspect those environments too. If
variables are integration-managed and cannot be removed, disconnect the deleted
resource from the project in Vercel before reconnecting the restored resource.
Do not remove the replacement's working variables.

Keep the existing variable names: `src/lib/redis.ts` reads `KV_REST_API_URL` and
`KV_REST_API_TOKEN`, with fallbacks to `UPSTASH_REDIS_REST_URL` and
`UPSTASH_REDIS_REST_TOKEN`. Adding a different prefix without updating the client
will leave the application using the wrong connection.

**Preserve `PUSHOVER_APP_TOKEN`.** It is a sensitive production variable: Vercel
withholds its value from local pulls and API reads. An empty pulled value does
not prove the deployed application is missing the token. Likewise, a "Needs
Attention" badge on a variable is not proof of connection failure.

### 5. Refresh credentials and deploy

```powershell
vercel env pull --environment production --yes
vercel redeploy emotion-wheel-blond.vercel.app --target production
```

Changing project variables does not update an already-running deployment;
redeployment is required. The command above rebuilds the previously deployed
source. If deploying a local code fix too, run lint and build, then use
`vercel --prod --yes` instead.

Keep `.env.local` ignored by Git. Never commit or paste its contents. Rotate
credentials through the provider/Marketplace if they have been exposed, refresh
the project connection and local environment, and redeploy again.

### 6. Verify storage and notification delivery separately

1. Repeat the read-only backend probe from step 1; expect HTTP 200.
2. Open the existing space's settings and confirm customized configuration and
   recipients survived the restore. Do not create a replacement space.
3. Submit an agreed test through the app and confirm the viewer updates. This
   replaces that space's latest emotion; use a temporary diagnostic space if
   preserving the current entry is important.
4. Confirm receipt on the intended Pushover phone. HTTP 200 from submission only
   confirms the save, not notification delivery.
5. Check warning and error logs for any delivery failure:

```powershell
vercel logs --environment production --no-branch --level warning --since 10m --limit 10 --expand
vercel logs --environment production --no-branch --level error --since 10m --limit 10 --expand
```

Notification code is in `src/lib/pushover.ts`; scheduling is in
`src/app/api/spaces/[spaceId]/logs/route.ts`. Preserve the `after()` callback.
If saving succeeds but delivery does not, check for missing-token warnings,
Pushover rejection errors, and restored recipient configuration before replacing
credentials. Remove any temporary diagnostic keys after testing.

## Avoiding another inactivity archive

Upstash documents that inactive free databases can be removed after about 30
days, following warning emails, with a backup retained for recovery. Check
current policy and monitor those emails. Regular app use generates traffic;
a scheduled health check could also detect an outage, but none was added during
this recovery. Consider a suitable paid plan if the database must survive long
periods without use.

- [Upstash inactivity policy](https://upstash.com/docs/redis/help/faq)
- [Backup and restore documentation](https://upstash.com/docs/redis/features/backup)
