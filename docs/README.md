# MaskChat Documentation

Technical documentation for the original MaskChat implementation. Start with the [project README](../README.md) for quick start, configuration and the API summary.

| Document | Purpose |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Identity shielding, matching, realtime chat and storage architecture |
| [SETUP.md](SETUP.md) | Local setup, development defaults and production startup checks |
| [SSO.md](SSO.md) | Institution OIDC login |
| [SECURITY.md](SECURITY.md) | Identity privacy, moderation and abuse controls |
| [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md) | Security hardening and privacy checklist |
| [MODERATION.md](MODERATION.md) | Content filtering, reports and bans |
| [TESTING.md](TESTING.md) | Unit, security, end-to-end and load testing |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Docker, Redis/Postgres, nginx HA and hosting options |
| [VERCEL.md](VERCEL.md) | Vercel Services deployment (untested beta path) |
| [DISASTER-RECOVERY.md](DISASTER-RECOVERY.md) | Backups, verification and restore drills |
| [PILOT-READINESS.md](PILOT-READINESS.md) | Controlled institution pilot rollout |
| [PILOT-OPERATIONS.md](PILOT-OPERATIONS.md) | Running and closing a pilot |

## Product boundary

MaskChat is an anonymous peer-mentorship platform. Identity is verified by the institution-facing authentication layer, then hidden from the other participant through derived aliases and server-side identity separation.

## Source of truth

Implementation, tests and deployment configuration are authoritative. This repository is the original MaskChat implementation; the newer `MaskChat-MERN` repository should be treated as the current rebuilt portfolio version where the two differ.
