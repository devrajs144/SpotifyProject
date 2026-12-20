# ADR-0003: Shared artist_name_cache for Adjacent Taste candidate names

**Status**: Accepted
**Date**: 2026-10-01
**Relates to**: ADR-0002 (co-occurrence as primary signal)

## Context

GET /api/bubble/adjacent returns candidate artists as Spotify ids only. A live
check against a real account (adventurousness 0 / 50 / 100) found that only 4 of
21, 4 of 27 and 5 of 45 returned candidates (11-19%) had a name in
artist_metadata_cache. That table only holds artists some user's own collection
job has touched, while candidates come from artist_collaborator_edges, which
Tier 2 traversal fills with artists nobody has collected.

Tier 2 search responses already include each credited artist's id and name, but
_search_collaborators_for_artist kept only the id.

## Decision

Add a shared table artist_name_cache (spotify_artist_id PK, name, seen_at).
Tier 2 traversal upserts the name of every credited collaborator it sees, in the
same transaction as its tier2_searched_at checkpoints.
services/artist_name_service.get_artist_names resolves names with
artist_metadata_cache taking precedence and artist_name_cache as the fallback;
ids with no known name are simply absent. ScoredCandidateOut gains
artist_name: str | None (None when no name is known).

## Why not artist_metadata_cache rows

_select_seed_artists treats rows with tier2_searched_at IS NULL as traversal
seeds, so inserting every discovered collaborator there would silently grow the
traversal frontier and spend Dev Mode search quota. Its refreshed_at would also
claim a metadata refresh that never happened.

## Consequences

- Coverage only improves as traversal re-searches artists (weekly cadence,
  MAX_SEEDS_PER_RUN seeds per run, currently 25), so candidates will return
  artist_name = null for a while. A one-off backfill job through spotify/ is a
  planned follow-up; it needs the live GET /artists/{id} response shape verified
  first (see ADR-0002 on silent field stripping).
- The frontend must render candidates without a name (the field is nullable).
- Tests mock the session and pg_insert. Postgres ON CONFLICT behavior was
  verified once by a live smoke run (0 -> 4 rows), not by a repeatable
  integration test.
- database-schema.md gains artist_name_cache.

## Alternatives considered

- Flag column on artist_metadata_cache plus a filter in _select_seed_artists:
  rejected. Every seed query would have to remember the filter, and
  refreshed_at stays ambiguous.
- Resolving names live from Spotify at request time: rejected. It adds Spotify
  calls to the request path.
