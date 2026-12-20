# Architecture & Technology Stack

## System flow

```
React + Vite (frontend)
   -> FastAPI (backend, session cookie auth)
      -> Spotify OAuth (Authorization Code flow, PKCE)
      -> Spotify data layer (services/spotify/*)
      -> collection jobs (poll recently-played, top-items, library, playlists, follows)
      -> feature engineering (analytics/*)
      -> analysis engines (Music DNA, Rediscovery, Bubble, Evolution)
      -> recommendation/playlist layer (writes to Spotify)
      -> PostgreSQL
   -> scheduled jobs (monthly snapshot, periodic collection)
```

Backend stays modular: `api/` (routes only, thin), `core/` (config, security), `models/` (ORM), `schemas/` (pydantic I/O), `services/` (business logic), `analytics/` (the four engines' math), `recommendations/` (playlist generation), `spotify/` (all Spotify API calls, nowhere else). Spotify calls never happen from a route handler directly or from the frontend — always through `spotify/`.

## Technology stack

| Layer | Recommendation | Alternatives considered | Why this fits |
|---|---|---|---|
| Frontend framework | React 18 + Vite | Next.js | Fixed constraint (React ecosystem for animation libs). Vite over Next.js because we don't need SSR/routing-as-a-service for an authenticated SPA behind OAuth — Vite is simpler and faster to iterate in, and Next's server-rendering model adds complexity we don't need for a single-tenant-session app. |
| Backend framework | FastAPI (Python) | Django, Flask, Node/Express | Python fits the analytics/ML code naturally (same language as feature engineering), FastAPI gives typed request/response models via Pydantic, async support for I/O-bound Spotify calls, and auto-generated OpenAPI docs useful during development. |
| Database | PostgreSQL | SQLite, MongoDB | Relational fits the schema well (users, snapshots, cached metadata with real relationships); `jsonb` columns give flexibility for the versioned snapshot metrics without needing a document DB. SQLite is fine for local dev but not for scheduled jobs + concurrent access once deployed. |
| ORM | SQLAlchemy 2.0 (async) + Alembic migrations | Tortoise ORM, raw SQL | Mature, typed, works well with FastAPI async, Alembic gives real migration history — important since `dna_snapshots.schema_version` will evolve. |
| Auth/session | Server-side session (signed cookie, e.g. `itsdangerous` or a session table) + Spotify OAuth Authorization Code + PKCE | JWT-in-frontend | Tokens (Spotify access/refresh) must never reach the browser; a server-side session referencing a DB-stored token record is simpler to reason about and revoke than JWT refresh dances. |
| Background jobs | APScheduler (in-process) for v1; document a path to a real job queue (e.g. Celery/RQ) only if scale demands it later | Celery + Redis from day one | Brief explicitly asks to skip heavy infra unless justified. A single-process scheduler is enough for a 5-user-capped app running periodic polling + one monthly snapshot job. Documented as a deliberate "defer until needed" call — if user count or job volume grows, Celery+Redis is the upgrade path, not a rebuild. |
| Deployment | Single small VM or PaaS (e.g. Railway/Render) running backend + Postgres; static frontend build served via the same platform or a CDN | Kubernetes, serverless functions per engine | Simplest infra that does the job, per the brief's explicit constraint. No Kubernetes/microservices — one backend service, one database, one scheduled-job process. |
| Animation | Motion (everyday transitions), GSAP (landing sequence/scroll timelines), Anime.js (small SVG/data animation), React Bits/StringTune (creative text) | — | As specified in the brief; documented per-component in the Design System doc. |

## Backend module boundaries (enforced, not aspirational)

- `api/` never contains business logic — it validates input via `schemas/`, calls a `services/` function, returns.
- `analytics/` never calls Spotify directly — it receives already-fetched, already-cached data.
- `spotify/` never contains scoring/statistics logic — only API calls, pagination handling, and response parsing.
- `recommendations/` composes `analytics/` outputs into a playlist and calls `spotify/` to write it — it doesn't recompute analytics itself.

## Security architecture

- Access + refresh tokens encrypted at the application layer before storage (e.g. Fernet with a key from env), not just relying on DB-level encryption.
- CSRF protection on state-changing routes; OAuth `state` parameter validated on callback.
- Rate-limit our own API routes to protect against a runaway frontend loop hitting Spotify and burning the 5-user Dev Mode quota.
- Structured logging that never logs tokens or full response bodies containing personal data.

## Spotify API limitations baked into this architecture (see Data Availability Matrix for full detail)

- No Audio Features/Analysis/Recommendations/Related Artists — all analytics are metadata/behavior-based.
- 5-user Development Mode cap — the user table and session model don't hardcode this limit, but real-world usage is bounded by Spotify's allowlist until/unless extended quota is pursued.
- Search results capped at 10/call — candidate-sourcing code must paginate.
- Recently Played only exposes ~50 most recent plays — our own polling job is the actual source of historical depth over time, not a one-time Spotify fetch.
