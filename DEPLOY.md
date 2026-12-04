# Deploying KTNG Panel

KTNG Panel runs on a single Cloudflare Worker on the free plan. It serves the admin panel, subscription links and the Telegram bot from your Cloudflare account. No VPS or origin server is needed.

## What the Worker needs

- a Cloudflare account (free plan is enough);
- a Worker named `ktng-panel`;
- a KV namespace bound as `KV` (compatibility and migration store);
- a D1 database bound as `DB` (settings, users, usage, logs, auth);
- no admin password yet: the first person to open `/install` sets it, so finish setup immediately after the deploy. `KTNG_CLAIM_TOKEN` is reserved for a future build and is not read by 5.0.0.

## One-click install (recommended)

Open the Cloudflare deploy page for this repository:

```
https://deploy.workers.cloudflare.com/?url=https://github.com/A2Nzr21/KTNG-Panel
```

Cloudflare creates the Worker named `ktng-panel`, a KV namespace and a D1 database in your own account, then deploys. Nothing is installed on your computer and no API token is pasted anywhere.

After it finishes, open the printed Worker URL and finish setup right away:

```
https://ktng-panel.<your-subdomain>.workers.dev/install
```

This build does not gate first-run setup with a token: whoever opens `/install` first sets the admin password. Do it immediately, before sharing the address. Then `/admin` is your panel.

## Option A: Wrangler (CLI)

You need Node.js 20 or newer.

```bash
# 1. install dependencies (includes the Wrangler CLI)
npm ci

# 2. sign in to Cloudflare
npx wrangler login

# 3. create the KV namespace and the D1 database, and note the ids
npx wrangler kv namespace create KV
npx wrangler d1 create ktng-panel

# 4. deploy
npx wrangler deploy
```

Before step 5, put the ids printed by step 3 into `wrangler.jsonc`:

```jsonc
"d1_databases": [
  { "binding": "DB", "database_name": "ktng-panel", "database_id": "<d1-id>" }
],
"kv_namespaces": [
  { "binding": "KV", "id": "<kv-id>" }
],
```

Wrangler deploys the Worker named in `wrangler.jsonc` (`ktng-panel`) and prints its `workers.dev` URL. Open:

```
https://ktng-panel.<your-subdomain>.workers.dev/install
```

The install page checks the KV and D1 bindings, then asks for the admin password. Do this immediately: this build does not gate first-run setup, so whoever reaches `/install` first sets the password. After that, `/admin` is your panel. Keep the URL private: subscription links are credentials.

## Option B: Cloudflare dashboard

1. **Storage & Databases > Workers KV**: create `ktng-panel-kv`.
2. **Storage & Databases > D1 SQL Database**: create `ktng-panel-db`.
3. **Workers & Pages > Create > Worker**: name it `ktng-panel`.
4. Open the Worker, choose **Edit code**, replace the template with the contents of `worker.js`, and **Deploy**. The file is ~1.6 MB; if the online editor refuses it, use Wrangler or Workers Builds instead.
5. **Settings > Bindings**: add a KV namespace binding named `KV` and a D1 database binding named `DB`.
6. Deploy again if Cloudflare did not, then open `/install` immediately and set the admin password. This build does not enforce a claim token; whoever opens the page first sets the password.

## Option C: GitHub + Workers Builds

Push this folder to a GitHub repository, then in Cloudflare choose **Workers & Pages > Import a repository** and select it. Cloudflare reads `wrangler.jsonc`, runs the build and deploys. Add the KV/D1 bindings in the Worker's Settings before the first install, then finish /install immediately.

Once the repository exists, Cloudflare's deploy button can target it:

```
https://deploy.workers.cloudflare.com/?url=https://github.com/<owner>/<repo>
```

## Verify the artifact

```bash
node --check worker.js          # JavaScript parses
node scripts/verify-release.mjs # SHA-256 matches version.json
sha256sum -c SHA256SUMS         # or check the published digest
```

`version.json` carries `worker_sha256`; if you edit `worker.js`, refresh that pin and `SHA256SUMS` too, or the updater will reject the artifact.

## Updates

The panel does not replace itself at runtime. To update, deploy a newer `worker.js` (and matching `version.json`) with Wrangler, Workers Builds, or the dashboard. Users, settings, and D1/KV data stay in place.

The **Worker updates** card checks `https://raw.githubusercontent.com/A2Nzr21/KTNG-Panel/main/version.json`. That repository is currently the Node panel; publish a Worker release there, or point the update constants at a repository you own, or the check will report that no update server is available.

## Rollback

**Worker > Deployments > Rollback** in Cloudflare returns to the previous version.

## Backend mode (optional, for calls)

A free Worker cannot carry UDP, so voice and video calls need a backend. Point KTNG Panel at your own Xray or sing-box VPS, then enable **Backend mode** in Network Settings. The Worker keeps serving the panel and the clean-IP edge while the backend carries full-quality routing and UDP.

## Reference

- https://developers.cloudflare.com/workers/
- https://developers.cloudflare.com/kv/
- https://developers.cloudflare.com/d1/
- https://developers.cloudflare.com/workers/wrangler/
