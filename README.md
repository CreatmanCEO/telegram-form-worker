# telegram-form-worker

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/CreatmanCEO/telegram-form-worker?style=social)](https://github.com/CreatmanCEO/telegram-form-worker/stargazers)
[![Validate](https://github.com/CreatmanCEO/telegram-form-worker/actions/workflows/validate.yml/badge.svg)](https://github.com/CreatmanCEO/telegram-form-worker/actions/workflows/validate.yml)
[![Status: Production](https://img.shields.io/badge/status-production-green)](#status)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)

Cloudflare Worker that forwards website form submissions to a Telegram chat. ~50 lines of JavaScript, free tier, sub-100 ms latency.

## Why this exists

Static landing pages need a way to receive contact form submissions without spinning up a server. Off-the-shelf form services charge per submission and add latency. A Cloudflare Worker is free for the first 100k requests/day, runs at the edge, and Telegram is already where the operator reads alerts — so the Worker just relays the form payload to the Bot API.

This Worker is currently deployed for [itpovar.ru](https://itpovar.ru) and routes contact-form submissions to the owner's Telegram.

## How it works

```
Browser ──POST──▶ Cloudflare Worker ──POST──▶ Telegram Bot API
   ▲                     │
   └────── CORS preflight + JSON response ──────┘
```

1. Browser sends `POST { name, phone, message }` to the Worker URL
2. Worker validates origin + method, formats a Telegram message
3. Worker calls `api.telegram.org/bot<TOKEN>/sendMessage` with the configured `chat_id`
4. Telegram response is forwarded back to the browser

CORS preflight (`OPTIONS`) is handled explicitly with a single allowed origin.

## Tech stack

| Layer | Tool |
|-------|------|
| Runtime | Cloudflare Workers (V8 isolate) |
| Language | JavaScript (ES Modules) |
| Tooling | wrangler 3.x |
| Tests | vitest 2 + `@cloudflare/vitest-pool-workers` |
| Lint | prettier + editorconfig |

## Quick start

```bash
git clone https://github.com/CreatmanCEO/telegram-form-worker.git
cd telegram-form-worker
npm install
npx wrangler login
npm run dev          # local preview at http://127.0.0.1:8787
npm test             # vitest
npm run deploy       # wrangler deploy
```

## Configuration

The current `src/index.js` reads three values:

| Value | Description |
|-------|-------------|
| `BOT_TOKEN` | Telegram Bot API token |
| `CHAT_ID` | Telegram chat that receives messages |
| `ALLOWED_ORIGIN` | Single allowed CORS origin |

> **Recommendation:** these should be moved out of source and into Wrangler **secrets** (`wrangler secret put BOT_TOKEN`). See [Cloudflare docs on secrets](https://developers.cloudflare.com/workers/configuration/secrets/).

## Frontend usage

```js
const r = await fetch('https://your-worker.workers.dev', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name, phone, message }),
});
```

The form HTML can live anywhere — only the configured `ALLOWED_ORIGIN` will be accepted.

## Status

Production. Single deployment, single tenant. Stable since 2024.

## Limitations

- Single allowed origin per deployment — if you need multi-tenant, fork or templatize
- No anti-abuse layer (rate limit, CAPTCHA, honeypot) — if you expose the URL publicly, add Cloudflare Turnstile
- No persistence; submissions go straight to Telegram
- No retry on Telegram API failure
- Hardcoded fields (`name`, `phone`, `message`) — schema changes require a code edit
- Telegram message uses HTML `parse_mode`, but field values are not HTML-escaped — sanitize input on the frontend until that's hardened

## Tests

```bash
npm test
```

Test runs through `@cloudflare/vitest-pool-workers`, which executes specs inside a real Workers runtime.

## Related — Claude Code ecosystem by the same author

- [claude-code-antiregression-setup](https://github.com/CreatmanCEO/claude-code-antiregression-setup) — guard rails against regressions in Claude Code sessions
- [ai-context-hierarchy](https://github.com/CreatmanCEO/ai-context-hierarchy) — Level 0/1/2 context layout for Claude projects
- [claude-statusline](https://github.com/CreatmanCEO/claude-statusline) — status bar for Claude Code
- [notebooklm-claude-workflows](https://github.com/CreatmanCEO/notebooklm-claude-workflows) — NotebookLM + Claude research loops
- [webtest-orch](https://github.com/CreatmanCEO/webtest-orch) — universal e2e test orchestrator
- [hydrowatch](https://github.com/CreatmanCEO/hydrowatch) — water/utility monitoring tooling
- [lingua-companion](https://github.com/CreatmanCEO/lingua-companion) — voice-first English learning
- [security-scanner](https://github.com/CreatmanCEO/security-scanner) — Telegram security scanning bot
- [diabot](https://github.com/CreatmanCEO/diabot) — KBJU-by-photo bot for type 1 diabetes
- [ghost-showcase](https://github.com/CreatmanCEO/ghost-showcase) — GHOST AI desktop overlay (paused)
- [cc-janitor](https://github.com/CreatmanCEO/cc-janitor) — Claude Code workspace janitor (in active development)

## Author

**Nick Podolyak**
- GitHub: [@CreatmanCEO](https://github.com/CreatmanCEO)
- Habr: [creatman](https://habr.com/ru/users/creatman/)
- dev.to: [@creatman](https://dev.to/creatman)
- Telegram: [@Creatman_it](https://t.me/Creatman_it)
- Site: [creatman.site](https://creatman.site)

## License

MIT — see [LICENSE](LICENSE).
