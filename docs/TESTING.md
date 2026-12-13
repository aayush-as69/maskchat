# MaskChat Testing

Install the server dependencies first: `pnpm --dir server install`.

## Automated tests

```bash
pnpm test        # runs `pnpm --dir server test`
```

Uses Node's built-in test runner over `server/*.test.js`:

| Suite | Covers |
|---|---|
| `index.test.js` | Daily aliases and identity keys, tag matching, privacy and profanity filters, link/attachment blocking, rate limiters, violation escalation, mentor cards, group capacity, trusted token signing |
| `store.test.js` | Memory store: mentor and waiting queues, rooms, cooldowns, rates, feedback, counters, reports, locks, bans, schedules |
| `security.regression.test.js` | Opaque offender refs, token tampering/expiry, fail-closed production controls, admin API redaction, schema boundaries, no live credentials in examples |
| `postgres.test.js` | Durable tables exist; no raw email column |
| `oidc.test.js` | OIDC fail-closed config, signed state, PKCE, authorization URL, ES256 ID-token verification |
| `institutions.test.js`, `pilot.test.js`, `pilot-ops.test.js` | Institution registry, pilot gates, incidents and exit assessment |
| `observability.test.js`, `alerts.test.js`, `logger.test.js` | HTTP/socket metrics and alert conditions, Slack alerts disabled without a webhook, one-way `shortHash` for logs |

`pnpm --dir server test:unit` runs the same set.

## End-to-end

```bash
pnpm test:e2e    # runs `node --test socket.e2e.test.js` in server/
```

The test spawns its own server process on a random port (3200–3699) with `NODE_ENV=test`, `REDIS_URL` cleared and an in-memory store, then drives real Socket.IO clients through group joins, seat release and queue matching, mentor-ended rooms, live reporting and refresh/rejoin within the grace window. It needs `socket.io-client` (a server dev dependency) but no external services.

## Load test

`server/loadtest.js` opens seeker/mentor pairs against a running server in development auth mode and checks failure-rate and p95 thresholds:

```bash
cd server
SERVER_URL=http://localhost:3001 PAIRS=20 MESSAGES_PER_SESSION=4 pnpm loadtest
```

Staging thresholds are listed in `server/loadtest.config.example.env` (`PAIRS`, `MESSAGES_PER_SESSION`, `RAMP_MS`, `TIMEOUT_MS`, `MAX_FAILURE_RATE`, `MAX_MATCH_P95_MS`, `MAX_MESSAGE_P95_MS`, `REPORT_FILE`, `JSON_OUTPUT`). The process exits non-zero when a threshold is exceeded.

## Continuous integration

The repository has no CI workflow; run the commands above locally before merging.

## Manual release path

1. Institution authentication.
2. Mentor availability.
3. Seeker matching.
4. Anonymous aliases.
5. Bidirectional realtime messaging.
6. Refresh and session rejoin.
7. Session end.
8. Feedback.
9. Report flow.
10. Blocked contact/link/abuse content.
11. Moderator review.
12. Admin health/readiness.

## Test boundary

Local tests do not prove institutional SSO integration, production Redis/Postgres behavior or deployment-provider reliability.
