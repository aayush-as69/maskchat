<div align="center">

# 🎭 MaskChat

**Anonymous peer mentorship for verified campus communities.**

Connect seekers with mentors by topic, in realtime, without ever revealing who anyone really is.

[![Node.js](https://img.shields.io/badge/Node.js-22+-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socket.io&logoColor=white)](https://socket.io)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](docker-compose.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-pilot-orange)](docs/PILOT-READINESS.md)

[Quick start](#-quick-start) · [Features](#-features) · [Architecture](#-architecture) · [Configuration](#%EF%B8%8F-configuration) · [Deployment](#-deployment) · [Docs](#-documentation)

</div>

---

## 📖 Overview

MaskChat lets students ask for help, and offer it, without exposing their identity to each other. Participants sign in through their institution, get a rotating public alias, and are matched by topic into short realtime chat sessions. Moderation runs before every message is delivered, and real identities stay on the server.

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🔐 | **Institution-verified access** | Trusted-token or OIDC sign-in, scoped to configured institution domains |
| 🕶️ | **Identity shield** | Daily public aliases; stable internal identity references never leave the server |
| 🎯 | **Topic matching** | Matches on topic overlap, mentor availability, feedback and queue position |
| 💬 | **Realtime sessions** | Socket.IO rooms with a short grace period for refresh and rejoin |
| 🛡️ | **Pre-delivery moderation** | Filters contact details, links, attachments and abuse before a message is sent |
| 🚩 | **Reports and bans** | Moderator queue, opaque offender references, temporary and permanent bans |
| ⭐ | **Anonymous feedback** | Post-session ratings that feed back into matching |
| 📊 | **Operations** | Health and readiness endpoints, admin dashboard, alerting, metrics and audit trail |
| 📱 | **Installable PWA** | Works on mobile and desktop with a service worker and web manifest |

## 🧭 Architecture

```mermaid
flowchart LR
    A[Institution auth<br/>OIDC / trusted token] --> B[Identity shield<br/>alias + opaque refs]
    B --> C[Topic matching]
    C --> D[Realtime session<br/>Socket.IO]
    D --> E[Moderation filter]
    E --> F[Feedback + reports]
    F --> G[Session end]
```

```mermaid
flowchart TB
    Client["React 18 + Vite PWA"] <-->|HTTP + WebSocket| Server["Express + Socket.IO"]
    Server --> Redis[("Redis<br/>shared realtime state")]
    Server --> PG[("PostgreSQL<br/>reports, feedback, audit")]
    Server --> Slack["Slack alerts<br/>optional"]
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full design.

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| Client | React 18, Vite 5, PWA (service worker + manifest) |
| Server | Node.js 22, Express 4, Socket.IO 4 |
| Storage | PostgreSQL (durable data), Redis (multi-instance realtime, optional) |
| Auth | OpenID Connect or institution-issued trusted tokens |
| Ops | Docker, Docker Compose, nginx, Vercel (client/API option) |
| Testing | Node's built-in test runner, Socket.IO end-to-end tests |

## 🚀 Quick start

**Requirements:** Node.js 22+ and [pnpm](https://pnpm.io).

```bash
git clone https://github.com/aayush-as69/maskchat.git
cd maskchat

pnpm install
pnpm --dir server install
pnpm --dir client install

pnpm start        # builds the client and serves everything on :3001
```

Open <http://localhost:3001>.

**Hot reload** (run each in its own terminal):

```bash
pnpm --dir server dev
pnpm --dir client dev
```

### 🐳 Docker

```bash
docker compose up --build
```

This starts the app, Redis and PostgreSQL. The app listens on port `3001` and exposes `/api/health`.
Set real secrets before exposing it anywhere; see [Configuration](#%EF%B8%8F-configuration).

## ⚙️ Configuration

Set these as environment variables (a `.env` file works for local development).

| Variable | Purpose |
|---|---|
| `AUTH_MODE` | Authentication mode (`trusted-token` or OIDC) |
| `ALIAS_SECRET` | Derives daily public aliases |
| `IDENTITY_VERIFICATION_SECRET` | Verifies trusted identity tokens |
| `OFFENDER_REF_SECRET` | Derives opaque offender references for reports and bans |
| `ADMIN_TOKEN` | Protects admin endpoints |
| `CLIENT_ORIGIN` | Allowed CORS origin |
| `INSTITUTIONS` | JSON list of institutions: `id`, `name`, `domain` |
| `OIDC_*` | OIDC issuer, client, redirect and allowed-domain settings |
| `POSTGRES_URL` | Durable storage for reports, feedback, schedules and audit events |
| `REDIS_URL` | Shared Socket.IO state for multi-instance deployments |
| `REQUIRE_HTTPS` | Enforce HTTPS in production |

> [!IMPORTANT]
> Production must use trusted-token or OIDC authentication, strong unique secrets, and HTTPS. The `change-me` defaults in `docker-compose.yml` are for local use only.

More detail in [docs/SETUP.md](docs/SETUP.md) and [docs/SSO.md](docs/SSO.md).

## 🔒 Trust and safety

- Real identities are never exposed to the other participant.
- Public aliases and internal identity references use separate secrets.
- Messages are filtered before delivery.
- Reports and bans use opaque internal offender references.
- Rate limits and cooldowns reduce abuse.
- Admin endpoints are token-gated.

> [!NOTE]
> The content filter is heuristic. It is not a guarantee against every evasion technique.

See [docs/SECURITY.md](docs/SECURITY.md), [docs/SECURITY-PRIVACY.md](docs/SECURITY-PRIVACY.md) and [docs/MODERATION.md](docs/MODERATION.md).

## 🧪 Testing

```bash
pnpm test         # server unit and security regression tests
pnpm test:e2e     # Socket.IO end-to-end tests
```

Before a release, also smoke-test: authentication, mentor availability, matching, anonymous aliases, realtime messaging, refresh/rejoin, session end, feedback, reports, blocked content and moderator review. Details in [docs/TESTING.md](docs/TESTING.md).

## 🌐 Deployment

| Option | Guide |
|---|---|
| Single container with Redis and PostgreSQL | [`docker-compose.yml`](docker-compose.yml) |
| Multiple instances behind nginx | [`docker-compose.ha.yml`](docker-compose.ha.yml), [`deploy/nginx`](deploy/nginx) |
| Vercel-style client and API hosting | [docs/VERCEL.md](docs/VERCEL.md) |

Multi-instance realtime requires Redis for shared Socket.IO state. Reports, feedback, schedules and audit events are durable when PostgreSQL is configured. Backup, restore and disaster-recovery helpers live in [`scripts/`](scripts) and [docs/DISASTER-RECOVERY.md](docs/DISASTER-RECOVERY.md).

Before an institutional rollout, complete OIDC or trusted-token integration, durable storage, monitoring, backups, [pilot readiness checks](docs/PILOT-READINESS.md) and an independent security and privacy review.

## 🗂️ Project structure

```text
maskchat/
├── client/     React 18 + Vite PWA and admin pages
├── server/     Express + Socket.IO API, matching, moderation, tests
├── docs/       Architecture, security, deployment and operations guides
├── deploy/     nginx reverse-proxy configuration
├── scripts/    Backup, restore, verification and pilot tooling
├── Dockerfile
└── docker-compose.yml
```

## 📚 Documentation

| Guide | Purpose |
|---|---|
| [Documentation index](docs/README.md) | Complete documentation map |
| [Architecture](docs/ARCHITECTURE.md) | Identity, matching and realtime design |
| [Setup](docs/SETUP.md) | Local configuration |
| [Security](docs/SECURITY.md) | Privacy and abuse boundaries |
| [Moderation](docs/MODERATION.md) | Filtering, reports and bans |
| [Testing](docs/TESTING.md) | Automated and manual verification |
| [Deployment](docs/DEPLOYMENT.md) | Production topology |
| [Pilot operations](docs/PILOT-OPERATIONS.md) | Running a pilot |

## 📌 Status

MaskChat is a **pilot-stage** project. This repository is the original implementation; the newer **MaskChat-MERN** repository is the current rebuilt portfolio version where the two differ.

## 📄 License

Released under the [MIT License](LICENSE).
