<div align="center">

# 🎭 MaskChat

**Anonymous peer mentorship for verified campus communities.**

Connect seekers with mentors by topic, in realtime, without ever revealing who anyone really is.

[![Node.js](https://img.shields.io/badge/Node.js-22+-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)](https://expressjs.com)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socket.io&logoColor=white)](https://socket.io)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-pilot-orange)](docs/PILOT-READINESS.md)

[Quick start](#-quick-start) · [Features](#-features) · [Architecture](#-architecture) · [Configuration](#%EF%B8%8F-configuration) · [API](#-api-and-realtime-events) · [Deployment](#-deployment) · [Docs](#-documentation)

</div>

---

## 📖 Overview

MaskChat lets students ask for help, and offer it, without exposing their identity to each other. Participants are verified through their institution, get a rotating daily public alias, and are matched by topic into realtime chat sessions. Moderation runs before every message is delivered, and real identities stay on the server.

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🔐 | **Institution-verified access** | Short-lived HMAC trusted tokens, optional OIDC SSO (PKCE), scoped to configured institution email domains |
| 🕶️ | **Identity shield** | Daily public aliases; stable internal identity keys never leave the server |
| 🏫 | **Multi-institution** | Institution registry via `INSTITUTIONS`; matching is strictly isolated per institution |
| 🎯 | **Topic matching** | Matches on topic overlap, mentor availability, capacity and feedback, with a waiting queue |
| 💬 | **Realtime sessions** | Socket.IO rooms, typing indicators, group capacity and a 25-second grace period for refresh and rejoin |
| 📅 | **Scheduling** | Mentor schedules and bookable sessions |
| 🛡️ | **Pre-delivery moderation** | Blocks contact details, links, attachments and abuse (including common evasions) before a message is sent |
| 🚩 | **Reports and bans** | Moderator queue, opaque offender references, temporary and permanent bans, escalating cooldowns |
| ⭐ | **Anonymous feedback** | Post-session ratings that feed back into matching |
| 📊 | **Operations** | Health/readiness, admin dashboard pages, metrics, Slack alerts, audit trail, retention and erasure |
| 🧪 | **Pilot controls** | Time-boxed, capacity-capped institution pilots with incidents and an exit assessment |
| 📱 | **Installable PWA** | Service worker and web manifest |

## 🧭 Architecture

```mermaid
flowchart LR
    A[Institution auth<br/>trusted token / OIDC] --> B[Identity shield<br/>alias + opaque refs]
    B --> C[Topic matching]
    C --> D[Realtime session<br/>Socket.IO]
    D --> E[Moderation filter]
    E --> F[Feedback + reports]
    F --> G[Session end]
```

```mermaid
flowchart TB
    Client["React 18 + Vite PWA<br/>+ /admin pages"] <-->|HTTP + WebSocket| Server["Express + Socket.IO<br/>server/index.js"]
    Server --> Store{{"Store<br/>memory or Redis"}}
    Server --> PG[("PostgreSQL<br/>reports, bans, feedback,<br/>schedules, audit")]
    Server -.optional.-> Slack["Slack webhook alerts"]
    Server -.optional.-> IdP["Institution OIDC provider"]
```

Without `REDIS_URL` the server uses an in-memory store (single instance only). PostgreSQL is optional in development and required when `NODE_ENV=production`. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| Client | React 18, Vite 5, Socket.IO client, PWA (service worker + manifest) |
| Server | Node.js 22, Express 4, Socket.IO 4, `pg`, `dotenv` |
| Optional server deps | `ioredis` + `@socket.io/redis-adapter` (loaded only when `REDIS_URL` is set) |
| Storage | PostgreSQL 17 (durable data), Redis 7 (shared realtime state) |
| Auth | Trusted institution tokens, optional OpenID Connect |
| Ops | Docker, Docker Compose, nginx, Vercel Services config |
| Testing | Node's built-in test runner, Socket.IO end-to-end test, load-test script |

## 🚀 Quick start

**Requirements:** Node.js 22+ and [pnpm](https://pnpm.io) (`corepack enable`).

```bash
git clone https://github.com/aayush-as69/maskchat.git
cd maskchat

pnpm install
pnpm --dir server install
pnpm --dir client install

pnpm start        # builds the client, then serves client + API on :3001
```

Open <http://localhost:3001>. With no configuration the server runs in **development auth mode**: you sign in with an email from a configured institution domain (unknown domains become throwaway demo institutions), and an in-memory store is used.

**Hot reload** (each in its own terminal):

```bash
pnpm --dir server dev    # node --watch on :3001
pnpm --dir client dev    # Vite on :5173, talks to http://localhost:3001
```

### 🐳 Docker Compose

Compose runs the image with `NODE_ENV=production`, so the server refuses to start unless real secrets are provided. Create a `.env` next to `docker-compose.yml`:

```dotenv
ALIAS_SECRET=<32+ random characters>
IDENTITY_VERIFICATION_SECRET=<32+ random characters>
OFFENDER_REF_SECRET=<random>
ADMIN_TOKEN=<32+ random characters>
POSTGRES_PASSWORD=<strong password>
```

```bash
docker compose up --build
```

This starts the app (port `3001`, health check on `/api/health`), Redis and PostgreSQL. Production mode uses `AUTH_MODE=trusted-token`, so users need a token from your institution gateway or OIDC (see [docs/SSO.md](docs/SSO.md)).

## ⚙️ Configuration

The server loads environment variables with `dotenv` from its working directory, so for local runs put them in `server/.env`. There is no committed `.env.example`; the table lists what the code reads.

### Core

| Variable | Default | Purpose |
|---|---|---|
| `NODE_ENV` | | `production` enables fail-closed startup checks, HTTPS and required PostgreSQL |
| `PORT` | `3001` | HTTP port |
| `AUTH_MODE` | `development` (`trusted-token` in production) | `development` or `trusted-token`; production must be `trusted-token` |
| `ALIAS_SECRET` | dev placeholder | Derives daily public aliases; at least 32 chars in production |
| `IDENTITY_VERIFICATION_SECRET` | random per process in dev | Signs/verifies institution tokens; at least 32 chars in production |
| `OFFENDER_REF_SECRET` | falls back to the identity secret | Derives opaque offender references |
| `ADMIN_TOKEN` | empty (admin disabled) | `x-admin-token` for `/api/admin/*` and `/api/metrics`; at least 32 chars in production |
| `CLIENT_ORIGIN` | `http://localhost:3001` | Comma-separated allowed CORS origins (dev also allows localhost:5173/4173) |
| `INSTITUTIONS` | built-in list | JSON array of `{ id?, name, domain }` |
| `RESOURCES` | built-in list | JSON list of approved learning resources served by `/api/resources` (links in chat stay blocked) |

### Transport and cookies

| Variable | Default | Purpose |
|---|---|---|
| `REQUIRE_HTTPS` | on in production | `1`/`0`; rejects plain HTTP and sends HSTS |
| `TRUST_PROXY` | off | `1` behind a TLS-terminating proxy |
| `COOKIE_SAMESITE` | `lax` | `lax`, `strict` or `none` (cross-site client; forces Secure) |
| `SSL_KEY_PATH`, `SSL_CERT_PATH` | | Serve HTTPS directly from Node |
| `HTTP_BODY_LIMIT` | `32kb` | JSON body limit |
| `HTTP_RATE_LIMIT`, `HTTP_RATE_WINDOW_MS` | `120` / `60000` | Per-IP HTTP rate limit |

### Storage, retention and abuse

| Variable | Default | Purpose |
|---|---|---|
| `REDIS_URL` | | Shared store and Socket.IO adapter for multiple instances |
| `POSTGRES_URL` | | Durable reports, bans, feedback, schedules and audit events |
| `POSTGRES_SSL`, `POSTGRES_POOL_MAX` | `0` / `10` | PostgreSQL TLS and pool size |
| `REQUIRE_POSTGRES` | on in production | Fail startup without `POSTGRES_URL` |
| `RETENTION_REPORT_DAYS`, `RETENTION_AUDIT_DAYS`, `RETENTION_FEEDBACK_DAYS` | `90` / `365` / `180` | Daily retention job |
| `ABUSE_REPORT_*`, `ABUSE_FEEDBACK_*`, `ABUSE_MATCH_*` | see `server/index.js` | `_LIMIT` and `_WINDOW_MS` abuse windows |

### SSO, pilot and observability

| Variable group | Purpose | Guide |
|---|---|---|
| `OIDC_ENABLED`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI`, `OIDC_POST_LOGIN_REDIRECT`, `OIDC_STATE_SECRET`, `OIDC_ALLOWED_DOMAINS`, `OIDC_SCOPE`, `OIDC_MAX_AGE_SECONDS` | Institution OIDC login | [docs/SSO.md](docs/SSO.md) |
| `PILOT_MODE`, `PILOT_MAX_ACTIVE_USERS`, `PILOT_ALLOWED_INSTITUTIONS`, `PILOT_START_AT`, `PILOT_END_AT`, `PILOT_SUPPORT_CONTACT`, `PILOT_NOTICE`, `PILOT_REQUIRE_MENTOR_ACK` | Controlled pilot rollout | [docs/PILOT-READINESS.md](docs/PILOT-READINESS.md) |
| `SLACK_ALERT_WEBHOOK_URL`, `ALERT_COOLDOWN_MS`, `REPORT_SPIKE_THRESHOLD`, `REPORT_SPIKE_WINDOW_MS`, `OBSERVABILITY_WINDOW_MS`, `OBSERVABILITY_MAX_SAMPLES`, `ERROR_RATE_ALERT`, `HTTP_P95_ALERT_MS`, `EVENT_LOOP_P99_ALERT_MS`, `METRICS_LOG_INTERVAL_MS`, `INSTANCE_ID` | Alerts and metrics | [docs/PILOT-OPERATIONS.md](docs/PILOT-OPERATIONS.md) |

Client build: `VITE_SERVER_URL` points the client at a separate API origin. When unset the client uses `http://localhost:3001` in dev and the page origin in production builds.

> [!IMPORTANT]
> Production startup fails unless `AUTH_MODE=trusted-token`, the alias, identity and admin secrets are at least 32 characters, and `POSTGRES_URL` is set. The `change-me` fallbacks in `docker-compose.yml` are deliberately too short to pass these checks.

More detail in [docs/SETUP.md](docs/SETUP.md).

## 🔌 API and realtime events

**Public HTTP:** `GET /api/health` (liveness), `GET /api/ready` (store ping), `GET /api/auth/mode`, `GET /api/auth/session`, `POST /api/auth/preview` (development only), `GET /api/auth/oidc/start`, `GET /api/auth/oidc/callback`, `GET /api/institutions`, `GET /api/resources`, `GET /api/pilot/status`.

**Admin HTTP** (`x-admin-token` header): `/api/metrics`, `/api/admin/dashboard`, `/api/admin/observability`, `/api/admin/alerts`, `/api/admin/reports` (status, resolve, delete), `/api/admin/offenders` and bans, `/api/admin/audit`, `/api/admin/moderation/policy`, `/api/admin/privacy/retention`, `/api/admin/privacy/erase/:ref`, `/api/admin/pilot`, `/api/admin/pilot/operations`, `/api/admin/pilot/incidents`. Moderator pages are served at `/admin/`.

**Socket.IO events:** `identity:verify`, `mentor:available`, `mentor:unavailable`, `mentor:training:accept`, `mentor:schedule:set`, `mentor:block`, `match:request`, `queue:cancel`, `demo:start`, `message:send`, `typing`, `message:report`, `session:report`, `session:rejoin`, `session:end`, `session:book`, `schedule:list`, `session:scheduled:list`.

## 🔒 Trust and safety

- Real identities are never exposed to the other participant.
- Public aliases and internal identity references use separate secrets.
- Messages are filtered before delivery.
- Reports and bans use opaque internal offender references.
- Rate limits, escalating cooldowns and payload caps (32 KB HTTP, 64 KB Socket.IO) reduce abuse.
- Admin endpoints are token-gated with constant-time comparison.

> [!NOTE]
> The content filter is heuristic. It is not a guarantee against every evasion technique.

See [docs/SECURITY.md](docs/SECURITY.md), [docs/SECURITY-PRIVACY.md](docs/SECURITY-PRIVACY.md) and [docs/MODERATION.md](docs/MODERATION.md).

## 🧪 Testing

```bash
pnpm test         # server unit, store, OIDC, pilot and security regression tests
pnpm test:e2e     # Socket.IO end-to-end test (spawns its own server)
```

Both need the server dependencies (`pnpm --dir server install`). There is no CI workflow in this repository.

Load testing against a running development-mode server:

```bash
cd server && SERVER_URL=http://localhost:3001 PAIRS=20 pnpm loadtest
```

Thresholds are documented in [`server/loadtest.config.example.env`](server/loadtest.config.example.env). Before a release, also run the manual path in [docs/TESTING.md](docs/TESTING.md).

## 🌐 Deployment

| Option | Files | Guide |
|---|---|---|
| Single container with Redis and PostgreSQL | [`Dockerfile`](Dockerfile), [`docker-compose.yml`](docker-compose.yml) | [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) |
| Multiple instances behind nginx | [`docker-compose.ha.yml`](docker-compose.ha.yml), [`deploy/nginx/nginx.conf`](deploy/nginx/nginx.conf) | [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) |
| Vercel Services (client + API on one domain) | [`vercel.json`](vercel.json) | [docs/VERCEL.md](docs/VERCEL.md) |

Multi-instance realtime requires Redis. Backup, restore and DR helpers live in [`scripts/`](scripts) and are described in [docs/DISASTER-RECOVERY.md](docs/DISASTER-RECOVERY.md).

Before an institutional rollout, complete OIDC or trusted-token integration, durable storage, monitoring, backups, [pilot readiness checks](docs/PILOT-READINESS.md) and an independent security and privacy review.

## 🗂️ Project structure

```text
maskchat/
├── client/
│   ├── src/                 React app (main.jsx), demo data, suggestions
│   └── public/              PWA manifest, service worker, icons, /admin pages
├── server/
│   ├── index.js             Express + Socket.IO server (routes, matching, moderation)
│   ├── core.js              Aliases, filters, sanitizers, tokens
│   ├── store.js             Memory / Redis / durable store abstraction
│   ├── postgres.js          PostgreSQL store (creates tables on start)
│   ├── schema.sql           Reference schema
│   ├── oidc.js, pilot.js, pilot-ops.js, institutions.js, resources.js
│   ├── observability.js, alerts.js, logger.js
│   ├── loadtest.js          Socket.IO load test
│   └── *.test.js            Node test runner suites
├── scripts/                 Backup, restore, verify, DR smoke test, pilot tooling
├── deploy/nginx/            nginx reverse-proxy config for the HA topology
├── docs/                    Guides
├── Dockerfile
├── docker-compose.yml
├── docker-compose.ha.yml
└── vercel.json
```

## 📚 Documentation

| Guide | Purpose |
|---|---|
| [Documentation index](docs/README.md) | Complete documentation map |
| [Architecture](docs/ARCHITECTURE.md) | Identity, matching and realtime design |
| [Setup](docs/SETUP.md) | Local configuration |
| [SSO](docs/SSO.md) | Institution OIDC login |
| [Security](docs/SECURITY.md) | Privacy and abuse boundaries |
| [Security and privacy checklist](docs/SECURITY-PRIVACY.md) | Hardening checklist |
| [Moderation](docs/MODERATION.md) | Filtering, reports and bans |
| [Testing](docs/TESTING.md) | Automated and manual verification |
| [Deployment](docs/DEPLOYMENT.md) | Production topology |
| [Vercel](docs/VERCEL.md) | Vercel Services deployment |
| [Disaster recovery](docs/DISASTER-RECOVERY.md) | Backups and restore drills |
| [Pilot readiness](docs/PILOT-READINESS.md) | Controlled rollout |
| [Pilot operations](docs/PILOT-OPERATIONS.md) | Running a pilot |

## 📌 Status

MaskChat is a **pilot-stage** project. This repository is the original implementation; the newer **MaskChat-MERN** repository is the current rebuilt portfolio version where the two differ.

## 📄 License

Released under the [MIT License](LICENSE).
