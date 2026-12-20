# Database Schema

Relational (PostgreSQL recommended — see Architecture doc for reasoning). All tables scoped by `user_id` for isolation; no table exposes cross-user data.

```
users
  id (pk, uuid)
  spotify_user_id (unique, text)
  display_name (text)
  email (text, nullable — only if user-read-email granted)
  created_at, updated_at
  is_active (bool)               -- for revoke/disable without hard delete

oauth_tokens
  id (pk)
  user_id (fk -> users, unique)  -- one active token set per user
  access_token (encrypted text)
  refresh_token (encrypted text)
  scope (text)
  expires_at (timestamptz)
  updated_at

play_events                       -- our own accumulated history (Spotify only gives last ~50)
  id (pk)
  user_id (fk)
  track_id (text, spotify id)
  played_at (timestamptz)         -- from recently-played
  source (enum: recently_played, backfill)
  UNIQUE(user_id, track_id, played_at)   -- idempotent polling

top_items_snapshots
  id (pk)
  user_id (fk)
  item_type (enum: artist, track)
  term (enum: short_term, medium_term, long_term)
  rank (int)
  spotify_id (text)
  captured_at (timestamptz)

library_saved_tracks / library_saved_albums
  id (pk)
  user_id (fk)
  spotify_id (text)
  added_at (timestamptz)          -- real historical signal from Spotify

playlists_cache
  id (pk)
  user_id (fk)
  spotify_playlist_id (text)
  name (text)
  track_ids (jsonb array)
  synced_at (timestamptz)

followed_artists
  id (pk)
  user_id (fk)
  artist_spotify_id (text)
  followed_snapshot_at (timestamptz)

artist_metadata_cache               -- shared across users, not per-user
  spotify_artist_id (pk, text)
  name (text)
  genres (jsonb array)
  popularity (int, nullable)
  followers (int, nullable)
  refreshed_at (timestamptz)
  tier2_searched_at (timestamptz, nullable)  -- last Tier 2 collaborator search; NULL = never searched

track_metadata_cache                -- shared across users
  spotify_track_id (pk, text)
  name, album_id, artist_ids (jsonb array), release_date, duration_ms
  refreshed_at (timestamptz)

artist_collaborator_edges           -- shared across users
  id (pk, autoincrement)
  artist_id_a (text, indexed)       -- canonical order: artist_id_a < artist_id_b
  artist_id_b (text, indexed)
  hop_distance (int)                -- minimum ever observed for the pair
  occurrence_count (int)            -- distinct co-credited tracks, accumulated across runs
  discovered_at, last_confirmed_at (timestamptz)
  UNIQUE(artist_id_a, artist_id_b)

artist_name_cache                   -- shared across users; id -> name captured from Tier 2 search results
  spotify_artist_id (pk, text)
  name (text)
  seen_at (timestamptz)

dna_snapshots                       -- monthly, immutable
  id (pk)
  user_id (fk)
  snapshot_date (date)
  metrics (jsonb)                   -- full metric set at that point, versioned by `schema_version`
  schema_version (int)
  created_at

rediscovery_scores                  -- recomputed each run, latest wins (not historical)
  id (pk)
  user_id (fk)
  track_id (text)
  score (numeric)
  factors (jsonb)                   -- component breakdown for explanation text
  computed_at (timestamptz)

bubble_state
  id (pk)
  user_id (fk)
  bubble_centroid (jsonb)           -- sparse artist_id -> weight centroid in the merged co-occurrence (PPMI) space; see ADR-0002
  bubble_radius (numeric)
  computed_at (timestamptz)
  UNIQUE(user_id)                   -- one row per user, latest wins

adjacent_candidates                 -- exists but unused: not referenced by services/, jobs/ or analytics/ as of 2026-10-07; GET /api/bubble/adjacent recomputes distances per request
  id (pk)
  user_id (fk)
  artist_spotify_id (text)
  distance_score (numeric)
  computed_at (timestamptz)

generated_playlists
  id (pk)
  user_id (fk)
  spotify_playlist_id (text)
  mode (enum: nostalgia, discovery, shift_mix)
  adventurousness_value (int)
  track_ids (jsonb array)
  created_at

user_feedback (optional, v1.1)
  id (pk)
  user_id (fk)
  target_type (enum: rediscovery_track, adjacent_artist, playlist)
  target_id (text)
  feedback (enum: like, dislike, hide)
  created_at
```

## Notes

- Nothing sensitive stored beyond what's needed: no raw audio, no third-party data, tokens encrypted at rest (application-level encryption, not just relying on disk encryption).
- `artist_metadata_cache` / `track_metadata_cache` are **shared, not per-user** — same Spotify artist/track looks the same to everyone, no reason to duplicate per user; this also reduces API call volume against the 5-user-cap quota.
- Deleting a user (Settings → delete data) cascades through all `user_id`-scoped tables; metadata caches are untouched since they hold no personal data.
- `dna_snapshots.metrics` is `jsonb` with a `schema_version` field specifically so the metric set can evolve without breaking historical snapshot comparisons — the Evolution Matrix must handle reading older schema versions gracefully.
- `artist_collaborator_edges` / `artist_name_cache` are shared, not per-user, and hold no personal data, so user deletion leaves them untouched. `artist_name_cache` is deliberately separate from `artist_metadata_cache`: rows in the latter are Tier 2 traversal seeds (see ADR-0003).
