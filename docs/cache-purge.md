# Cloudflare cache purge

freesandboxes.com has a Cloudflare Cache Rule (`Caching > Cache Rules`) with an Edge TTL
of 1 day so bot crawls are served from cache instead of invoking the Pages
Function on every request. Because of that TTL, every deploy must invalidate
the zone cache or the new build could be served stale for up to a day.

The nightly workflow (.github/workflows/nightly-probe.yml) runs
`scripts/purge_cache.py` right after the deploy. The script calls
`POST https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache` with
`{"purge_everything": true}` and never fails the run: a missing token, or an API
error such as 401/403 when the token lacks the Cache Purge permission, prints a
`::warning::` line and exits 0.

## Token

Create a Cloudflare API token with **Zone > Cache Purge** permission for freesandboxes.com
and store it as the `CLOUDFLARE_CACHE_PURGE_TOKEN` GitHub Actions secret:

```bash
gh secret set CLOUDFLARE_CACHE_PURGE_TOKEN -R surendranb/free-sandboxes
```

If `CLOUDFLARE_CACHE_PURGE_TOKEN` is empty the script falls back to
`CLOUDFLARE_API_TOKEN`, which may not carry the Cache Purge permission.

## Zone

The zone id is not recorded in this repo (the id in `wrangler.toml` is the KV namespace, not a zone). The script looks it up at runtime with `GET /zones?name=freesandboxes.com` using the same token; set `CLOUDFLARE_ZONE_ID` (or pass `--zone-id`) to skip the lookup. The lookup needs Zone:Read on the token; if the purge token only has Cache Purge permission, add the zone id as the `CLOUDFLARE_ZONE_ID` repository variable.

## Manual run

```bash
CLOUDFLARE_CACHE_PURGE_TOKEN=... python3 scripts/purge_cache.py --domain freesandboxes.com
```
