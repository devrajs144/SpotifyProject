# PRD — Personal Spotify Music Intelligence Platform

Status: v1.0 (documentation phase, pre-code)
Last verified against Spotify docs: August 2026

## 1. Vision

A time-aware, explainable music-intelligence layer on top of a user's own Spotify listening history. The system should notice how a person's relationship with music changes — not just report static stats — and turn that into concrete, personalized actions: songs to rediscover, adjacent territory to explore, and real playlists written back to Spotify.

## 2. Problem statement

Spotify's native UI shows *what* you listened to, not *how your taste is moving*. Three specific, recurring problems this product solves:

1. **Forgetting**: songs a user loved intensely for a period, then drifted away from, disappear from view entirely — Spotify never resurfaces them with context.
2. **Bubble fatigue**: heavy personalization narrows exposure over time; users sense they're hearing "the same stuff" but don't want random content, they want *adjacent* content.
3. **No sense of change over time**: taste evolves, but there's no artifact that shows a user their own trajectory — more like a fitness tracker for musical behavior than a snapshot.

## 3. Personas

- **The primary user (you)**: intermediate-advanced technical user, wants both a genuinely useful personal tool and a portfolio-grade build.
- **A small set of allowlisted testers** (friends/family, up to the Spotify Developer Mode cap): casual users who just want the insights and playlists, no interest in the mechanics.

## 4. User journeys

1. **First-time**: Landing page → "Connect Spotify" → OAuth → consent screen → authenticated session → initial data collection (may be thin if the account has little history) → Music DNA dashboard populated with whatever data is available, clearly labeled as "building your profile" if data is sparse.
2. **Returning, same week**: Login → dashboard reflects any new listening since last visit; recent vs. long-term comparisons remain stable (not enough time has passed for major shifts).
3. **Returning after months**: Login → Taste Evolution Matrix highlights what changed since the last monthly snapshot(s), in plain language, with real trend lines.
4. **Rediscovery flow**: User opens Memory page → sees ranked rediscovery candidates with explanations → can play, save, or add to a generated playlist.
5. **Playlist flow**: User opens Playlists page → picks a recipe (Nostalgia / Discovery / Shift Mix) → adjusts Adventurousness slider → generates → a real 20-track private playlist is created in their Spotify account → confirmation with link to open in Spotify.

## 5. Functional requirements

- Real Spotify OAuth (Authorization Code flow) with session-based auth on our backend; no client secret or tokens ever exposed to frontend JS.
- Per-user data isolation at the database level; no cross-user data leakage.
- Scheduled and on-demand collection of the user's play history, saved library, top items, playlists, and followed artists within scopes the user has granted.
- Four analytical engines (Music DNA, Spotify Memory, Bubble Detector, Taste Evolution) computed from first-party Spotify metadata and our own stored history — **no dependency on Spotify's Audio Features/Audio Analysis/Recommendations/Related Artists endpoints, which are deprecated for new apps** (see Data Availability Matrix).
- Smart Playlist Generator that writes real playlists via `POST /me/playlists` + `POST /playlists/{id}/tracks`.
- Monthly automated snapshotting of each user's Music DNA state for trend analysis.
- Settings page: view granted scopes, disconnect/revoke, delete stored data.

## 6. Non-functional requirements

- **Security**: tokens encrypted at rest, refresh-token rotation handled server-side, HTTPS everywhere in any non-local deployment, secrets only in environment variables.
- **Performance**: dashboard initial load under ~2s for a returning user with cached analysis; background jobs handle the expensive recomputation.
- **Explainability**: every score on screen must be traceable to a plain-language reason and the underlying factors.
- **Time-awareness**: every engine must compute against rolling/short/medium/long-term windows and the user's own historical baseline — never a fixed global threshold.
- **Accessibility**: WCAG 2.1 AA target — keyboard nav, contrast, reduced-motion support, semantic HTML.
- **Data minimization**: store only what's needed to power the features; no storage of raw audio, no third-party data sharing.

## 7. Success criteria

- A returning user, after 3+ months, can point to at least one insight that is *specifically about their own behavior change* and correctly explains why the system says so.
- A generated playlist is playable directly from Spotify with zero manual steps.
- The Adventurousness slider produces measurably different track sets at different settings (not four fixed playlists).

## 8. Known limitations (documented honestly, not hidden)

- **Spotify Developer Mode caps this app at 5 authorized users** without a formal extended-quota grant, and extended quota now requires being a registered organization with 250k+ monthly active users. The product is architected as if for public launch (per your direction), but real-world deployment beyond the 5-user allowlist is currently blocked by Spotify policy, not by our design. This is flagged as a future business/legal blocker, not an engineering one.
- No access to Spotify Audio Features/Audio Analysis (deprecated Nov 2024, no replacement) — "musical characteristics" in this product means genre/artist/behavioral metadata, not DSP-derived audio attributes like tempo or key.
- No access to `/recommendations` or `/related-artists` (also deprecated) — adjacency and similarity are computed by us, from metadata we collect ourselves, not sourced from Spotify's own similarity graph.
- 30-second preview URLs are also gone, so there is no path to self-computed audio DSP features either.
- Search result page size is capped at 10 (down from 50) as of the February 2026 migration — affects how we paginate candidate-track discovery.
- Historical listening data is limited to what Spotify's Recently Played (last ~50 tracks) and Top Items (short/medium/long_term) endpoints expose — we cannot backfill a user's full lifetime history on day one; genuine longitudinal insight builds up over the weeks/months we run our own collection.

## 9. Non-goals

- Not a social/multi-user comparison product (no friend leaderboards, no cross-user recommendations) in v1.
- Not a general-purpose music player or Spotify client replacement.
- Not claiming psychological/personality diagnosis — behavior only.
- No deep learning models purely for the sake of looking advanced; every technique must be justified.
