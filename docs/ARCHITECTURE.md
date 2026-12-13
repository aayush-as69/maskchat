# MaskChat Architecture

## High-level flow

```text
Institution authentication
          |
          v
     Identity shield
          |
          +--> stable internal identity
          |
          +--> daily public alias
          |
          v
      Topic matching
          |
          v
    Session creation
          |
          v
 Socket.IO realtime room
          |
          +--> moderation filter
          |
          +--> report / feedback
          v
       Session end
```

## Identity boundary

The system separates verified identity from the identity shown to the other participant. The public alias is derived from a secret. A separate internal identity reference is used for moderation and rate limiting.

## Matching

Mentors publish availability, tags, expertise, year and optional capacity. Seekers are matched by topic overlap and mentor feedback, with a queue when no mentor is immediately available. Matching is isolated per institution.

## Realtime

Socket.IO rooms carry session messages. A 25-second rejoin grace period (`session:rejoin`) allows a participant to reconnect after a refresh. Mentors can host group rooms up to their configured capacity; a freed seat is offered to the next waiting seeker. Mentors can also publish schedules that seekers book (`session:book`).

## Components

| Component | File | Role |
|---|---|---|
| Server | `server/index.js` | Express routes, Socket.IO handlers, matching, startup checks |
| Core helpers | `server/core.js` | Aliases, identity keys, filters, sanitizers, signed tokens |
| Store | `server/store.js` | In-memory store, or Redis store + Socket.IO Redis adapter when `REDIS_URL` is set; wrapped by a durable store when PostgreSQL is configured |
| Durable storage | `server/postgres.js` | Reports, offenders, bans, feedback, schedules, scheduled sessions, audit events (tables created on start) |
| Auth | `server/oidc.js` | Optional OIDC login issuing short-lived trusted tokens |
| Institutions | `server/institutions.js` | Registry from `INSTITUTIONS` with built-in defaults |
| Pilot | `server/pilot.js`, `server/pilot-ops.js` | Pilot gates, KPIs, incidents, exit assessment |
| Operations | `server/observability.js`, `server/alerts.js`, `server/logger.js` | Metrics windows, Slack alerts, hashed structured logs |
| Client | `client/src/main.jsx` | React PWA; moderator pages in `client/public/admin` |

## Storage model

Redis (or memory) holds realtime coordination: queues, rooms, rate limits, cooldowns and counters. PostgreSQL is the system of record for moderation, feedback, schedules and audit data and is required in production. A daily retention job prunes reports, audit events and feedback.

## Moderation

Messages are checked before delivery. Reports can include visible message evidence for moderator review.