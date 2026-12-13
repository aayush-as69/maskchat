# MaskChat Setup

## Requirements

- Node.js 22+
- pnpm (`corepack enable`)
- Optional: PostgreSQL 17 and Redis 7 (or Docker Compose)

## Install

```bash
pnpm install                 # root (concurrently)
pnpm --dir server install    # Express + Socket.IO server
pnpm --dir client install    # React + Vite client
```

`ioredis` and `@socket.io/redis-adapter` are optional dependencies of the server; they are only imported when `REDIS_URL` is set.

## Start

```bash
pnpm start
```

This builds the client into `client/dist` and starts `server/index.js`, which serves the client, the `/admin` moderator pages and the API on port 3001.

For client/server hot reload:

```bash
pnpm --dir server dev    # node --watch index.js on :3001
pnpm --dir client dev    # Vite dev server on :5173
```

In Vite dev mode the client connects to `http://localhost:3001` unless `VITE_SERVER_URL` is set. The server's CORS list automatically includes `localhost:5173`, `localhost:3001` and `127.0.0.1:4173` outside production.

## Development defaults

With no environment variables:

- `AUTH_MODE` is `development`: `POST /api/auth/preview` (and `identity:verify` with an email) accepts an address from a configured institution domain, and unknown domains are accepted as throwaway demo institutions.
- `IDENTITY_VERIFICATION_SECRET` is generated randomly per process, so session cookies stop working after a restart.
- An in-memory store is used (single instance only) and PostgreSQL is not required.
- `ADMIN_TOKEN` is empty, so admin endpoints return 503.

## Configuration

The server calls `dotenv/config`, which reads `.env` from the working directory. Both `pnpm start` and `pnpm --dir server dev` run inside `server/`, so put local settings in `server/.env`. There is no committed `.env.example`; the project [README](../README.md#%EF%B8%8F-configuration) lists every variable the code reads, with defaults.

Typical local file:

```dotenv
ADMIN_TOKEN=<32+ random characters>
# Optional durable storage / multi-instance state
# POSTGRES_URL=postgres://user:password@localhost:5432/maskchat
# REDIS_URL=redis://localhost:6379
# INSTITUTIONS=[{"id":"my-college","name":"My College","domain":"my-college.edu"}]
```

When `POSTGRES_URL` is set, the server creates its tables on startup (`CREATE TABLE IF NOT EXISTS`); `server/schema.sql` is a reference copy of the schema.

## Production

Setting `NODE_ENV=production` turns on fail-closed checks. Startup fails unless:

- `AUTH_MODE=trusted-token` (OIDC, if enabled, issues these trusted tokens);
- `ALIAS_SECRET`, `IDENTITY_VERIFICATION_SECRET` and `ADMIN_TOKEN` are at least 32 characters;
- `POSTGRES_URL` is set;
- `OIDC_POST_LOGIN_REDIRECT` (or `CLIENT_ORIGIN`) is set when `OIDC_ENABLED=1`.

HTTPS is enforced by default in production (`REQUIRE_HTTPS=0` disables it); set `TRUST_PROXY=1` behind a TLS-terminating proxy. See [SSO.md](SSO.md) for OIDC and [DEPLOYMENT.md](DEPLOYMENT.md) for topologies.
