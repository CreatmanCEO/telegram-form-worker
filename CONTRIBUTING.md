# Contributing to telegram-form-worker

Small project, so contributions stay focused.

## Priority list

1. Move `BOT_TOKEN`, `CHAT_ID`, `ALLOWED_ORIGIN` to Wrangler secrets / env vars
2. HTML-escape user input before composing the Telegram message
3. Add Cloudflare Turnstile (or a honeypot) anti-spam layer
4. Configurable form schema instead of hardcoded `name`/`phone`/`message`
5. Multi-origin support behind an allowlist
6. Retry / dead-letter on Telegram API failure
7. Expand vitest coverage (currently scaffold only)

## Dev setup

```bash
git clone https://github.com/CreatmanCEO/telegram-form-worker.git
cd telegram-form-worker
npm install
npx wrangler login
npm run dev
npm test
```

## PR checklist

- [ ] Branch from `main`, named `feat/...` or `fix/...`
- [ ] `npm test` passes
- [ ] `npx prettier --check .` passes
- [ ] `CHANGELOG.md` updated under `[Unreleased]`
- [ ] No real bot tokens, chat IDs, or production origins committed
- [ ] PR description explains the *why*, not just the *what*

## Commit style

Conventional Commits — `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
