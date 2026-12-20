# Roadmap, Risks & Definition of Done

## Seven-day implementation roadmap (maps to Chats 2–7 of the project structure)

1. **Day 1 — Environment, repo, auth**: scaffold repo/VS Code workspace, DB models, working OAuth (Authorization Code + PKCE) end-to-end with a real Spotify account.
2. **Day 2 — Data pipeline**: collection jobs for recently-played, top-items, library, playlists, followed artists; metadata caching; first `play_events` accumulating.
3. **Day 3 — Music DNA engine**: entropy/concentration/diversity math, recent-vs-baseline comparison, explanation templates.
4. **Day 4 — Rediscovery + Bubble/Adjacent engines**: Rediscovery Score, bubble centroid + adjacent-candidate scoring, Adventurousness Index parameterization.
5. **Day 5 — Smart Playlist Generator**: candidate sourcing via search, the three recipe modes, real playlist writes; monthly snapshot job scheduled.
6. **Day 6 — Design system + landing page**: typography/color/component system, cinematic landing sequence.
7. **Day 7 — App shell + polish**: dashboard/memory/bubble/playlists/evolution/settings pages wired to the backend, accessibility pass, README, deploy.

This is a compressed reference sequence, not a strict deadline — each "day" is really "phase," and phases can span multiple real sessions.

## Future scalability roadmap (deferred, not built now)

- If user count needs to exceed the 5-user Dev Mode cap: pursue Spotify's extended-quota organization application (250k+ MAU requirement currently makes this unrealistic for a personal project — documented as a known ceiling).
- If background job volume grows: migrate `jobs/` from in-process APScheduler to Celery + Redis (or a managed queue) — the job functions themselves shouldn't need to change, only the scheduler/transport.
- If genuine audio-characteristic data becomes available again (Spotify reverses course, or a licensed third-party source becomes worth the cost/ToS trade-off): the `analytics/` layer's genre-vector similarity functions are the seam to extend, not replace.

## Risks & mitigations

| Risk | Mitigation |
|---|---|
| Spotify changes API surface again mid-build | All Spotify calls isolated in `spotify/` module; re-verify against live docs before each new endpoint use, not just at doc-writing time |
| Analytics feel arbitrary without audio features | Lean harder into genuinely meaningful statistics (real entropy, real cosine similarity, real temporal decay) on the metadata we do have — documented reasoning per engine, not vibes-based scores |
| 5-user cap makes "multi-user" hard to demonstrate | Architecture stays genuinely multi-user (isolation, sessions, per-user data) even though live testing is capped — this is provable in code/tests even without 250k real users |
| New user has almost no data | Every engine has an explicit "profile building" edge case, tested, not just assumed |
| Token security | Encryption at rest, no tokens in frontend, session-based access only |

## Definition of Done (per feature)

A feature is done when: it's built against the documented architecture and data availability constraints (not hypothetical endpoints), it has unit tests for its core math and at least one integration test for its API route, it has explanation-text output verified against real account data (not just synthetic), it renders a real empty/loading/error state in the UI, it's covered by a README section, and it's committed with a conventional-commit message plus a docs update if it touched schema or architecture.

Project-level Definition of Done: OAuth works end-to-end with a real account, all four engines produce explainable output from real data, playlist generation writes a real playlist, the monthly snapshot job runs and Evolution Matrix can render at least a synthetic multi-snapshot comparison in dev, the landing sequence and app shell are responsive and accessible, and the README documents setup, architecture, ML methodology, limitations (including the Spotify API constraints above), and roadmap.
