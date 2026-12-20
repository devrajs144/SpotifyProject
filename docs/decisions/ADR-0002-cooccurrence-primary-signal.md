# ADR-0002: Co-occurrence as primary similarity signal (genre tags degraded)

**Status**: Accepted
**Date**: 2026-08-22
**Supersedes**: parts of feature-specs.md (Music DNA, Bubble Detector, Adjacent
Taste Engine) as written — those sections still describe genre-tag vectors as
the primary signal and need updating before Day 3 work starts.

## Context

The metadata-first methodology (ADR-0001 / PRD §8) already accounted for
Spotify's *announced* deprecations — Audio Features, Audio Analysis,
Recommendations, Related Artists — and replaced them with genre-tag vectors,
artist identity, release era, and co-occurrence, sourced from
`GET /artists/{id}`.

During Day 2 pipeline verification against a real account, `GET /artists/{id}`
was found to return artist objects with the `genres` field **entirely absent**
(not just empty) for every artist tested, including major-label acts (Charlie
Puth, Justin Bieber) where genre data was historically reliable. `popularity`
and `followers` were absent too. This was confirmed directly against Spotify's
own API Console (bypassing our client entirely), ruling out a bug in our code.

This is *not* an announced deprecation — unlike Audio Features/Recommendations/
Related Artists, there is no changelog entry for it. Public developer reports
(Spotify Community, March 2025 onward) describe the same pattern: artists that
previously had genre tags returning none, and at least one independent
longitudinal count showing a genre-tag corpus shrinking by roughly two-thirds
over about a year of periodic re-runs against the same growing dataset. The
consistent read across these reports is a silent, ongoing stripping of the
field, not a temporary outage or an artist-specific gap.

## Decision

Promote **co-occurrence** — artists/tracks appearing together across the
user's own playlists and library — to the **primary** similarity signal for:

- Bubble Detector's bubble centroid / radius
- Adjacent Taste Engine's candidate scoring
- Smart Playlist Generator's discovery-candidate ranking

Genre tags (when present — coverage will vary and should be treated as
opportunistic, not guaranteed) are used as a **secondary boost** on top of
co-occurrence-based scores, not as the primary vector space.

Music DNA's genre-diversity entropy metric is **reframed as a
best-effort/partial-coverage metric**, explicitly labeled in the UI as such
when genre coverage for a user's recent artists falls below a
to-be-determined threshold (candidate default: 50% of distinct artists in the
window have at least one genre tag) — rather than silently computing entropy
over whatever fraction of artists happen to have tags, which would produce a
number that looks precise but isn't representative. Artist-diversity entropy
(computed over artist identity, not genre tags) is unaffected by this issue
and remains a fully reliable metric.

## Consequences

- **Feature specs need updating** before Day 3 (Music DNA) work starts:
  the "Core metrics & math" section's genre diversity formula needs the
  coverage-threshold caveat above; Bubble Detector / Adjacent Taste Engine
  sections need co-occurrence promoted from "secondary factor" to primary in
  the written spec, matching this decision.
- **Data availability matrix needs updating**: the `artist_metadata_cache`
  row's "Limitations" column should note the observed `genres` absence as an
  active, unannounced degradation — not just the field-stripping risk it
  already flagged for popularity/followers.
- Co-occurrence data comes entirely from `playlists_cache` and
  `library_saved_tracks`/`library_saved_albums` — for a brand-new user with
  few playlists, co-occurrence signal will itself be sparse early on. This
  compounds the existing "new user has almost no data" risk already
  documented in the roadmap's risk table — worth explicit UI handling in
  Day 3/4, not just genre-related edge cases.
- `refresh_stale_metadata`'s per-artist fetch behavior in
  `services/collection_service.py` is unchanged — still correct to fetch and
  cache whatever `GET /artists/{id}` returns, including a genre-empty result.
  No pipeline code changes needed from this decision alone; this is a Day 3
  analytics-layer decision.

## Alternatives considered

- **Query `/search` with genre-filtered queries as an alternate genre
  source.** Deferred, not rejected — unverified whether this actually
  returns reliable per-artist genre membership or just filters search
  results by a different mechanism. Worth a quick test before Day 3 if
  genre coverage turns out to matter more than expected once co-occurrence
  is implemented.
- **Third-party genre enrichment API.** Rejected for now — introduces a new
  external dependency and data-sharing surface not currently in the
  architecture, and the PRD's data-minimization/no-third-party-sharing
  principle (§6) means this would need its own explicit decision, not a
  quiet addition.
