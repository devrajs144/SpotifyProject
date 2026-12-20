# Spotify Data Availability Matrix

Verified against: `developer.spotify.com/blog/2024-11-27-changes-to-the-web-api`, the February 2026 Web API changelog, and the July 2026 Development Mode quota update. Re-verify before implementation — Spotify has changed this twice in the last 18 months.

**Endpoints confirmed DEAD for new apps (do not design around these):**
`GET /audio-features`, `GET /audio-features/{id}`, `GET /audio-analysis/{id}`, `GET /recommendations`, `GET /recommendations/available-genre-seeds`, `GET /artists/{id}/related-artists`, `GET /browse/featured-playlists`, `GET /browse/categories/{id}/playlists`, `GET /artists/{id}/top-tracks` (removed Feb 2026), `GET /browse/new-releases`, `GET /markets`, `GET /browse/categories`, `GET /albums` (several), `GET /artists` (several, batch), `POST /users/{user_id}/playlists` (use `POST /me/playlists` instead). 30-second preview URLs are also no longer populated for new apps.

| Metric / Feature need | Data required | Endpoint(s) | Scope | Historical or current only | Limitations | Do we store it? | Fallback if unavailable |
|---|---|---|---|---|---|---|---|
| Recently played tracks | Track, artist, played_at | `GET /me/player/recently-played` | `user-read-recently-played` | Rolling last ~50 plays only | No true full history from Spotify; we must accumulate our own history over time by polling | Yes — append-only play_events table | If empty (new user), show "profile building" state |
| Top artists/tracks | Ranked lists | `GET /me/top/artists`, `GET /me/top/tracks` | `user-top-read` | `short_term` (~4wk), `medium_term` (~6mo), `long_term` (~years) | Spotify-defined windows only, not custom ranges | Yes — snapshotted per collection run | N/A, always available once account has any history |
| Saved (liked) tracks/albums | Library contents + `added_at` | `GET /me/tracks`, `GET /me/albums` | `user-library-read` | Current snapshot, but `added_at` gives a real historical signal | Batch/list endpoints consolidated Feb 2026 — verify current shape before implementation | Yes | — |
| Playlists + contents | User's own playlists and tracks | `GET /me/playlists`, `GET /playlists/{id}/items` | `playlist-read-private`, `playlist-read-collaborative` | Current only | Cannot see other users' public playlists via "Get Artist's/Category's Playlists" (removed) `GET /playlists/{id}/tracks` returns 403 for Development Mode apps (Feb 2026 migration; confirmed live 2026-08-27, see `spotify/client.py`) — use `/items`. | Yes — used for co-occurrence features | — |
| Followed artists | Artist list | `GET /me/following?type=artist` | `user-follow-read` | Current only | — | Yes | — |
| Artist metadata (genres, popularity, followers) | Genre tags, popularity, follower count | `GET /artists/{id}` | none (app token) | Current only | Observed live 2026-10-07 (`GET /artists/{id}`, app token): the response carries only `external_urls`, `href`, `id`, `images`, `name`, `type`, `uri`. `genres`, `popularity` and `followers` are absent (silent, unannounced; see ADR-0002). `name` is reliable. `GET /artists` batch removed Feb 2026. | Cache locally, refresh periodically | Co-occurrence is the primary similarity signal (ADR-0002); genre tags, when present, are an opportunistic secondary boost and are never assumed to exist |
| Track/album metadata | Name, release date, album, duration | `GET /tracks/{id}`, `GET /albums/{id}` | none | Current only | Batch "Get Several" variants removed Feb 2026 — must fetch per-ID or verify replacement shape | Cache locally | — |
| "Musical characteristics" (tempo, energy, key, danceability, valence...) | — | **Dead** (`audio-features`) | — | — | Permanently deprecated for new apps, no official replacement, no preview audio to self-derive from | Not applicable | **Redesign metric as metadata/behavioral, not audio-DSP** (genre vectors, artist co-occurrence, release era, listening-time patterns) per your decision |
| Artist similarity / "related artists" | — | **Dead** (`related-artists`) | — | — | Permanently deprecated | Not applicable | Build our own co-occurrence/genre-overlap similarity from the user's own library + playlist data (see Bubble Detector spec) |
| Track recommendations | — | **Dead** (`/recommendations`) | — | — | Permanently deprecated | Not applicable | Adjacent Taste candidates come from the persisted `artist_collaborator_edges` table (filled by the weekly Tier 2 traversal via `search`), with no live Spotify calls in the request path (`adjacent_candidate_sourcing_service`) |
| Playlist creation (write) | New playlist | `POST /me/playlists` | `playlist-modify-private` | Write | Must use `/me/playlists`, not the deprecated user-scoped path | We store our own generated_playlists record | — |
| Add tracks to playlist | — | `POST /playlists/{id}/tracks` | `playlist-modify-private` | Write | UNVERIFIED: the sibling GET path was removed for Development Mode apps (see the playlists row); verify this path against Spotify's current reference and a live call before Smart Playlist Generator work | — | — |
| Search (candidate discovery) | Tracks by genre/artist/keyword | `GET /search` | none | Current only | Result limit is 10 per call as of Feb 2026 (was 50) — must paginate with `offset` for larger candidate pools | Raw results are not stored; derived data is: collaborator edges (`artist_collaborator_edges`) and artist names (`artist_name_cache`), written by the weekly Tier 2 traversal | — |
| User profile | Display name, id, images | `GET /me` | `user-read-private` | Current | — | Yes, minimal | — |
| Playback state (optional, for a "now playing" widget) | Current track | `GET /me/player/currently-playing` | `user-read-currently-playing` | Current | Polling only, no webhooks | Not stored | Omit if not needed for v1 |

## Required scopes (minimum set)

`user-read-private user-read-email user-read-recently-played user-top-read user-library-read playlist-read-private playlist-read-collaborative playlist-modify-private user-follow-read`

No `user-modify-playback-state` or streaming scopes needed unless we add playback control later — don't request scopes we don't use.

## Design implication

Every "musical characteristic" claim in the product (Music DNA, Rediscovery Score, Bubble Detector, Adjacent Taste Engine, Playlist similarity scoring) must be re-derived from: **genre tags, artist identity, album/release era, co-occurrence across the user's own playlists and library, and temporal listening patterns** — not audio DSP. This is documented in the feature specs as the "metadata-first" methodology.

## Corrections log

- 2026-10-07: `GET /playlists/{id}/tracks` returns 403 for Development Mode apps; the working path is `GET /playlists/{id}/items` (confirmed live 2026-08-27, see `spotify/client.py`). This matrix previously listed the old path as valid.
- 2026-10-07: live `GET /artists/{id}` returns only `external_urls, href, id, images, name, type, uri`; `genres`, `popularity` and `followers` are absent (ADR-0002).
- 2026-10-07: `POST /playlists/{id}/tracks` is unverified; check it before building the Smart Playlist Generator.
- 2026-10-07: search results are not stored raw, but Tier 2 traversal persists collaborator edges and artist names derived from them (ADR-0003).
