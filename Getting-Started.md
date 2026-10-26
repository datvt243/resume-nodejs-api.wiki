# Getting Started

## Requirements

- Node.js `>=20.19.0 <23.0.0` (Node 24+ breaks `jsonwebtoken`'s dependency chain — see [Deployment](Deployment))
- npm (uses `package-lock.json`)
- A MongoDB instance (Atlas or self-hosted) — or use Docker, see below
- Redis (optional — falls back to an in-memory store for rate limiting and token blacklist if `REDIS_URL` is unset or unreachable)

## Setup

```bash
git clone https://github.com/datvt243/resume-nodejs-api.git
cd resume-nodejs-api
npm install
npm run env:setup   # cp .env.example .env, then fill in real values
```

## Environment variables

```
NODE_ENV=development
LOCAL_PORT=3001              # unset → 3001 dev / 3008 prod
MONGO_URI=...                # full URI, or use MONGOBD_USER + MONGOBD_PASSWORD
MONGOBD_USER=...
MONGOBD_PASSWORD=...
TOKEN_SECRET=...             # 32+ chars, signs access tokens
TOKEN_REFRESH=...            # signs refresh tokens
TOKEN_EXP_IN=...             # access token expiry (e.g. 3h)
TOKEN_REFRESH_EXP_IN=...     # optional, defaults to 7d — refresh token expiry
SESSION_SECRET=...
REDIS_URL=redis://localhost:6379   # optional; fallback to in-memory if absent/unreachable
MONGO_MAX_POOL_SIZE=10       # optional
MONGO_MIN_POOL_SIZE=2        # optional
CORS_ORIGIN=...              # comma-separated allow-list, REQUIRED for the httpOnly cookie
                              # auth flow (credentials:true can't combine with a wildcard origin);
                              # unset in dev reflects the caller's origin, unset in prod fails closed
```

## Commands

```bash
npm run dev                  # ts-node + nodemon hot reload (port 3001)
npm run build                # tsc + copy public → dist/ (this is the typecheck)
npm start                    # build + NODE_ENV=production node dist/server.js
npm test                     # jest --passWithNoTests
npx jest <path>              # one test file
npm run lint                 # eslint . (type-aware flat config); lint:fix to autofix

npm run env:setup            # cp .env.example .env
npm run env:dev              # cp .env.development .env
npm run env:prod             # cp .env.production .env
npm run copy                 # cp -R ./src/public ./dist/ (runs as part of build; re-run if static files/uploads break in prod)

npm run migrate:localize-text  # one-off migration: wraps existing plain-string CV content
                                # into { vi, en } — see Data Models. Idempotent, safe to re-run.
```

Set `CI_NO_CHROME=1` to skip the real-Puppeteer ATS integration test on machines without Chrome.

## Running with Docker instead

No local Node/Mongo install needed:

```bash
docker compose up --build
```
→ `http://localhost:3001/health` — dev mode, hot reload, insecure built-in dev secrets, no `.env` required, includes a MongoDB 7 container with a persistent volume.

For a production-shaped image (compiled, real secrets required):
```bash
cp .env.example .env   # fill in real TOKEN_SECRET/TOKEN_REFRESH/SESSION_SECRET/CORS_ORIGIN
docker compose -f docker-compose.prod.yml up -d --build
```
→ `http://localhost:3008/health`

Redis is intentionally not containerized in either stack — the app already falls back to in-memory.

## Verifying it's running

```bash
curl http://localhost:3001/health
# {"status":"ok","timestamp":"...","uptime":...}
# /health is also exempt from the production HTTP→HTTPS redirect
```

Swagger UI is available at `http://localhost:3001/api-docs` (raw spec at `/api-docs.json`).

## A note on Node version managers (nvm)

If you use `nvm` and also have Node installed via Homebrew, make sure your shell's `nvm` sourcing happens **after** any Homebrew `PATH` export in your shell rc file — otherwise `nvm use` silently has no effect and you'll run whatever Homebrew's `node` resolves to, which can be newer than this project's supported range.
