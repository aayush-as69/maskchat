# MaskChat Deployment

## Supported deployment shapes

| Shape | Files | Notes |
|---|---|---|
| Single container + Redis + PostgreSQL | `Dockerfile`, `docker-compose.yml` | App on port 3001, `redis:7-alpine` (AOF), `postgres:17-alpine` |
| Two app instances behind nginx | `docker-compose.ha.yml`, `deploy/nginx/nginx.conf` | `maskchat-1` / `maskchat-2`, `least_conn` upstream with WebSocket upgrade, readiness health checks |
| Vercel Services (client + API on one domain) | `vercel.json` | Untested public-beta path; see [VERCEL.md](VERCEL.md) |

The repository has no Render or other hosted-platform config. Pushing to GitHub does not deploy anything unless a Vercel project is linked to the repository.

## Container image

The `Dockerfile` builds the client in a `node:22-alpine` stage (build arg `VITE_SERVER_URL`, empty by default so the client uses the page origin), then installs production server dependencies with pnpm and copies `client/dist`. It sets `NODE_ENV=production`, exposes 3001 and runs `node server/index.js`.

## Docker Compose (single instance)

`docker-compose.yml` runs the image in production mode with Redis and PostgreSQL. Production startup checks require `ALIAS_SECRET`, `IDENTITY_VERIFICATION_SECRET` and `ADMIN_TOKEN` of at least 32 characters, so the built-in `change-me-in-production` fallbacks fail on purpose. Provide real values in a `.env` file next to the Compose file:

```dotenv
ALIAS_SECRET=
IDENTITY_VERIFICATION_SECRET=
OFFENDER_REF_SECRET=
ADMIN_TOKEN=
POSTGRES_PASSWORD=
# optional
CLIENT_ORIGIN=http://localhost:3001
INSTITUTIONS=[{"id":"my-college","name":"My College","domain":"my-college.edu"}]
```

```bash
docker compose up --build
```

Compose defaults `AUTH_MODE=trusted-token`, `REQUIRE_HTTPS=0` and `TRUST_PROXY=0` for local use, and passes through the OIDC, alerting, retention and observability variables listed in the [README](../README.md#%EF%B8%8F-configuration). The container health check calls `/api/health`.

## High availability (nginx + two instances)

`docker-compose.ha.yml` requires `POSTGRES_PASSWORD`, `CLIENT_ORIGIN`, `ADMIN_TOKEN`, `ALIAS_SECRET`, `IDENTITY_VERIFICATION_SECRET`, `OFFENDER_REF_SECRET` and `INSTITUTIONS` (Compose fails if any is missing). It forces `AUTH_MODE=trusted-token` and `TRUST_PROXY=1`, defaults `REQUIRE_HTTPS=1`, assigns `INSTANCE_ID`s, and health-checks `/api/ready`. nginx (`nginx:1.29-alpine`) listens on host port 80. Put a TLS load balancer in front of nginx, or terminate TLS in nginx; do not expose the app containers directly.

## Production architecture

For multiple realtime instances, shared Socket.IO state requires Redis (`REDIS_URL`). Durable reports, bans, feedback, schedules and audit events use PostgreSQL (`POSTGRES_URL`), which is mandatory in production. Tables are created automatically on startup.

## HTTPS

Production enforces HTTPS by default (requests that are not `req.secure` get 400, and HSTS is sent). Behind a TLS-terminating proxy set `TRUST_PROXY=1`; to terminate TLS in Node, set `SSL_KEY_PATH` and `SSL_CERT_PATH`. Use `COOKIE_SAMESITE=none` only when the client is on a different site from the API.

## Before institutional rollout

- Complete the institution's OIDC/trusted-token integration.
- Provision strong HMAC secrets.
- Configure durable Postgres storage.
- Configure Redis for multi-instance realtime operation.
- Set strict allowed origins (`CLIENT_ORIGIN`).
- Enable monitoring and backups ([DISASTER-RECOVERY.md](DISASTER-RECOVERY.md)).
- Run pilot readiness and disaster-recovery checks ([PILOT-READINESS.md](PILOT-READINESS.md), `scripts/pilot-preflight.sh`, `scripts/dr-smoke-test.sh`).
- Complete an independent security/privacy review.

## Status

This repository is pilot-stage software. Deployment configuration is not evidence of institutional approval or production operation.
