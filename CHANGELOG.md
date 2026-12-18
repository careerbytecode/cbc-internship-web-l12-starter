# Changelog

## v2.5 (Level 11 Guardian)
### Safer
- Fields named constructor or __proto__ are refused (found by the fuzz test)
- Security headers on every answer (app/secure.js)
- 10 wrong API keys from one address = that address waits a minute
- Strangers never see what people typed
- 8 security checks in CI (tools/sec_check.js, .github/workflows/security.yml)

## v2.4 (Level 10 Optimizer)
### Faster
- Search by label reads only that label (rows per label in app/store.js)
- /api/stats from running totals: 0 rows read
- A cache for repeated questions (app/cache.js)
- gzip for answers over 1 KB (app/compress.js)
- A benchmark with budgets in CI (tools/bench.js, .github/workflows/perf.yml)

## v2.3 (Level 8 Deployer)
### Added
- CI on every push: lint, secret scan, tests on 3 Node.js versions (.github/workflows/ci.yml)
- CD on a v* tag: build, deploy hook, live /ready check (.github/workflows/deploy.yml)
- tools/build.js (SHA-256 manifest), tools/migrate.js, tools/deploy.js (health gate), tools/rollback.js
- deploy/dev, staging, prod .env.example (names only)
### Settings
- GitHub secret DEPLOY_HOOK_URL, variable LIVE_URL

## v2.2 (Level 7 Integrator)
### Added
- Partner client (app/partner.js): timeout, retries with backoff, 429 waits, Idempotency-Key, ETag cache
- POST /hooks/partner: signed webhooks, each event once
- GET /ready: store + settings check
- openapi.json, Dockerfile, render.yaml
### Settings
- PARTNER_URL, PARTNER_TOKEN, WEBHOOK_SECRET from the environment

## v2.1 (Level 6 Team Player)
- GET /api/range and GET /api/version, 4 team tests, CI, every change reviewed in a PR.

## v2.0 (Level 5 Builder)
- 6 customer features (export, search, stats, batch, answer, docs), each accepted.

## v1.1 (Level 4 Problem Solver)
- 8 bugs from user reports fixed, each proven by its report.

## v1.0
- The Level 3 mini app.
