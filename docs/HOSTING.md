# Hosting and settings

[Back to the front page](../README.md)

## Staying up on a free host

The engine runs on Render's free tier, which sleeps after 15 idle minutes and
takes about a minute to wake. The page is built so a visitor rarely notices:

- **Edge-cached demo answers.** `GET /api/public/answer` returns
  `CDN-Cache-Control: s-maxage=3600, stale-while-revalidate=86400`, which
  Vercel honours on external rewrites, so repeat questions are served from
  the CDN and a stale answer is served while it revalidates
  ([Vercel: caching external rewrites](https://vercel.com/docs/routing/rewrites)).
  Demo document ids are derived from case + file name, so cached answers stay
  valid across restarts.
- **Saved answers while it wakes.** `site/snapshot.js` holds the engine's
  answers to the suggested questions; a test keeps it equal to the live engine.
- **Polite retries.** The page probes with capped exponential backoff and full
  jitter, honours `Retry-After`, and stops probing in hidden tabs
  ([AWS: Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/);
  [Brooker: backoff only helps short-term overload](https://brooker.co.za/blog/2022/08/11/backoff.html),
  which is why the cache, not retries, carries the load).
- **Graceful restarts.** Header and request timeouts against slow clients;
  `SIGTERM` drains in-flight requests before a deploy replaces the instance.
- **Continuous checks.** [`ci.yml`](../.github/workflows/ci.yml) runs the whole
  gate plus a real-browser smoke test on every push;
  [`canary.yml`](../.github/workflows/canary.yml) asks production the hero's
  questions every 14 minutes from 08:00 to 24:00 IST, fails if an answer drifts
  from the shipped snapshot, and keeps the engine warm within the free hours.

## Run locally

```sh
npm ci
npm run build
node scripts/site-dev.mjs     # landing + engine at http://127.0.0.1:4500
npm start                     # owner workspace (uploads, voice lab) at http://127.0.0.1:4317
```

`node scripts/build-snapshot.mjs` regenerates `site/snapshot.js` (engine answers
shown while the free host wakes up; a test keeps it equal to the live engine).

### Configuration (Render)

| Variable                                                                          | Purpose                                                                |
| --------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `BOLNA_API_KEY`, `BOLNA_AGENT_ID`                                                 | Server-side Bolna web-call minting (`/web-call/freeswitch-session`)    |
| `VM_VOICE_CAPABILITY`, `VM_VOICE_HARD_EXPIRES_AT`                                 | Bearer Bolna uses for the custom-LLM endpoint, and its absolute expiry |
| `VM_PUBLIC_CALLS_PER_IP_HOUR`, `VM_PUBLIC_CALLS_PER_DAY`, `VM_PUBLIC_CALL_GAP_MS` | Public call caps (3 / 30 / 30 s on the buildathon deploy)              |
| `VM_PUBLIC_ASK_PER_MIN`                                                           | Typed-question rate limit per visitor (default 40)                     |
| `VM_OWNER_SIGNIN`                                                                 | `off` removes the hosted owner workspace (buildathon deploy)           |
| `VM_PUBLIC_HOST`, `VM_PUBLIC_ORIGIN`, `VM_LANDING_URL`                            | Public host and where it redirects                                     |
| `VM_DATA_DIR`, `VM_STORE_KEY`, `VM_DENSE`, `VM_GLOBAL_DOC_MB`                     | Encrypted storage, dense retrieval, memory budgets                     |

## Your own voice key

Bring-your-own voice is disabled by default (`VM_BYO_VOICE` unset). Only an
explicit `VM_BYO_VOICE=on` enables its key, session and visitor-provider Listen
routes and shows its controls. Existing server-funded public calling is separate.
Real visitor-account call integration has not been verified; this gate does not
approve provider terms or spending.
