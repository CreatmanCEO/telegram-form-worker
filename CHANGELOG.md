# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `LICENSE` — MIT
- `README.md` with badges, why/how, tech stack, configuration, limitations, Related ecosystem block
- `CHANGELOG.md` reconstructed from git history
- `CONTRIBUTING.md` with priority list and PR checklist
- `.github/workflows/validate.yml` — package.json validation, JS syntax check, meta-files presence, README sections

### Notes
- README flags that `BOT_TOKEN` should be migrated to Wrangler secrets

## [0.0.1] — Initial deploy

### Added
- Cloudflare Worker scaffolded via `create-cloudflare` CLI
- `src/index.js` — POST handler that validates origin, formats message, forwards to Telegram Bot API; OPTIONS handler for CORS preflight
- `wrangler.toml` with observability enabled
- `vitest.config.js` and `test/index.spec.js` using `@cloudflare/vitest-pool-workers`
- `package.json` scripts: `dev`, `start`, `deploy`, `test`
- `.editorconfig` and `.prettierrc`

[Unreleased]: https://github.com/CreatmanCEO/telegram-form-worker/compare/v0.0.1...HEAD
[0.0.1]: https://github.com/CreatmanCEO/telegram-form-worker/releases/tag/v0.0.1
