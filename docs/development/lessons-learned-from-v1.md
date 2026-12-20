# Lessons learned from v1 (upload to Project knowledge)

Evidence: the v1 docs, the ADRs, and the git/pytest output from the v1 repo (Dec 2026). Chat transcripts were not available, so this is incomplete. Treat each item as a constraint to design around, and re-verify Spotify behavior against live docs before relying on it.

## Spotify API reality (verified in v1)
- Dead for new apps: Audio Features, Audio Analysis, Recommendations, Related Artists, 30s previews. See the data availability matrix for the full list.
- `GET /artists/{id}` returns no `genres`, `popularity` or `followers` (unannounced; confirmed in Spotify's own API Console). Genre-based similarity cannot be the primary signal.
- Search returns at most 10 results per call (paginate with `offset`). Batch "Get Several" endpoints were removed in Feb 2026.
- Recently Played exposes only about 50 plays, so history exists only if a collector runs continuously. Dev Mode caps the app at 5 users.

## Design decisions that worked
- **Co-occurrence as the primary similarity signal (ADR-0002).** Tier 1 uses the user's own playlists and saved library. Tier 2 uses collaborator edges found via search, persisted in an `artist_collaborator_edges` table. Tier 2 needed an explicit rule to count only tracks that credit the seed artist (bug fix in v1).
- **Coverage-gated genre metrics.** `coverage_ratio` bands: >=0.50 full confidence, 0.20-0.50 caveated, <0.20 footnote only. Metrics are versioned (`schema_version`) so old snapshots stay readable.
- **Artist name cache (ADR-0003):** a name-only table, because names are needed and the full artist metadata is stripped.
- **Module boundary:** all Spotify calls inside `spotify/` (client, auth, app_auth, rate_limiter). Analytics never calls Spotify.
- **Baseline fallback chain:** snapshot, then computed from history, then none, with explanation text saying which was used.

## Mistakes to avoid
1. **No snapshot writer in v1.** The `dna_snapshots` table and reader were built, but nothing wrote rows. Build the writer in the same phase as the metrics, and decide up front how history is backfilled.
2. **API did not expose genre coverage/confidence**, so the UI could not show the caveat the ADR requires. Put coverage fields in the response schema from the start.
3. **Stray file** (`tests/api/dna.py`, a copy of the route handler) lived in the tests folder. Keep one test layout and run pytest in CI from day one.
4. **Docs drifted from code.** Update the matrix and specs in the same PR as the behavior change, and write ADRs when a decision changes (v1 lacked ADR-0001 and an ADR for Tier 2).
5. **Security fixes found late:** open redirect via `next` on login (reject non-relative values), logout should return 204 for the SPA, and a tamper test flipped a padding-only base64 bit. Design these in from the start.
6. **Test environment:** import app modules lazily in tests so `Settings` isn't cached before the test env is set. Run pytest inside the project venv.
7. **Commit hygiene:** one commit per logical change with distinct messages; gitignore `tsconfig.tsbuildinfo` and caches from the first commit.
8. **No tests for API routes** (DNA, bubble). The Definition of Done requires one integration test per route.

## Environment
- Windows 11, PowerShell, VS Code, Python venv in `backend/.venv`, Postgres, Node for the Vite frontend. Use `git` commands instead of `grep`/`tree`. Set `git config --global core.pager cat` to avoid the pager hiding output.
