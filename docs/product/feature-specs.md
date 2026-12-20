# Feature Specs

All specs below assume the **metadata-first methodology**: no Audio Features/Analysis/Recommendations/Related Artists (see Data Availability Matrix). "Similarity" and "musical characteristics" are computed from genre vectors, artist identity, album/release era, and co-occurrence — not audio DSP.

---

## 🧬 Music DNA

**User problem**: "What does my listening actually look like, and is it changing?"

**Inputs**: play_events (accumulated), top_items snapshots (short/medium/long_term), saved_tracks, saved_albums, playlists, followed_artists, artist metadata cache.

**Core metrics & math**:
- **Genre diversity** — normalized Shannon entropy over the genre-tag distribution of the user's recent plays: `H = -Σ p_i·log2(p_i)`, normalized by `log2(n_unique_genres)` to a 0–1 score. Genres come from artist metadata (an artist can carry multiple tags — split weight evenly across an artist's tags).
- **Artist diversity** — same entropy formula over artist play-share.
- **Top-5 artist concentration** — Herfindahl-style: share of total plays held by the top 5 artists in the current window.
- **Discovery rate** — fraction of a window's distinct artists that are new to the user relative to their full historical artist set (rolling, not global).
- **Repetition rate** — fraction of plays that are repeat plays of a track already played ≥1 time in the prior N days.
- **Nostalgia score** — share of current-window plays going to tracks whose original "peak period" (see Rediscovery Score) is more than 12 months prior.
- **Bubble radius** — see Bubble Detector; surfaced here as a single number.
- **Exploration tendency / listening stability** — variance of the above metrics across the last N rolling windows; low variance = stable, high = exploratory phase.

**Dynamic behavior**: every metric is computed for `recent` (last 30 days, rolling) and `baseline` (the user's own trailing 6–12 month average of that same metric, computed from stored history/snapshots). The dashboard shows recent vs. baseline delta and direction (↑/↓/flat) with a minimum-change threshold (e.g. ±5 percentage points) before calling something "changed," to avoid noise being reported as signal.

**Explanation logic**: each metric card renders `value`, `delta vs personal baseline`, `trend arrow`, and one templated plain-language sentence built from those three, e.g. "Your genre diversity is 0.62, up from your typical 0.51 — you've been exploring more than usual this month."

**Edge cases**: new user with <2 weeks of history → show "still building your profile," compute only what's statistically meaningful (no baseline comparison until ≥30 days of data exist). Extremely low-diversity accounts (single-genre listeners) → entropy near 0 is valid, not an error state.

**Evaluation**: no ground truth exists for "correct" diversity — validate via unit tests on synthetic distributions (known entropy values) and via face-validity review (does the number match what a human would say about that listening pattern).

---

## 🕰️ Spotify Memory — Rediscovery Score

**User problem**: surfacing tracks the user once loved and has since forgotten.

**Inputs**: play_events history (needs weeks/months of our own accumulation — Spotify doesn't give us lifetime history on day one, so this feature genuinely improves the longer the app is used), current top items for "current taste" comparison.

**Rediscovery Score** = weighted combination of:
1. **Historical strength** — peak play frequency during the track's strongest 4-week window in our stored history.
2. **Persistence** — number of distinct weeks the track was played above a minimal threshold (rewards sustained past love over one-off spikes).
3. **Recency of absence** — time since last play, transformed with exponential decay so "forgotten" tracks score higher the longer the gap, up to a cap (very old + never revisited caps out rather than growing unbounded).
4. **Current-taste compatibility** — genre/artist overlap between the candidate track's artist and the user's current top-genre/top-artist vector (cosine similarity over genre-tag vectors).
5. **Repeat behavior** — did the user replay it many times during its peak period (signal of genuine attachment vs. a single accidental play).

`score = w1·strength + w2·persistence + w3·decay(time_since_last_play) + w4·taste_similarity + w5·repeat_behavior`, weights tunable and documented as config, not magic numbers scattered in code.

**Dynamic behavior**: recomputed on each collection run; ranking shifts naturally as `time_since_last_play` grows and as current-taste vectors move.

**Explanation logic**: template pulls the actual computed factors, e.g. "You played this heavily during a strong month in [period], haven't returned to it in [N] months, and it still overlaps with your current top genres."

**Edge cases**: tracks with a peak period too recent (<3 months) are excluded — that's not "forgotten," that's just paused. Tracks with only 1–2 total plays ever are excluded (persistence threshold).

**Evaluation**: qualitative — does the top-10 list, reviewed by the actual user, feel right? No labeled dataset exists; this is a face-validity feature, documented as such rather than faked with a precision/recall number that has no ground truth.

---

## 🫧 Music Bubble Detector + Adjacent Taste Engine + Adventurousness Index

**User problem**: "I want something different, not something random."

**Bubble measurement**: reuses Music DNA's concentration/diversity numbers (artist/genre entropy, top-5 concentration, discovery rate) over a short window to define the user's current "bubble" as a genre-tag vector + artist set.

**Adjacent Taste Engine (candidate similarity, metadata-only)**:
- Build a genre-tag vector per artist the user listens to (TF-style: which genre tags Spotify attaches to that artist).
- Compute the user's current bubble centroid as the play-weighted average of their recent artists' genre vectors.
- Score candidate artists (sourced via `search` by adjacent genre tags, and via genre overlap with followed/top artists — see Data Availability Matrix for why `related-artists` can't be used) by cosine distance from the bubble centroid: **too close = not adjacent, too far = not adjacent, a target band = adjacent**.
- Secondary factors where available: release era proximity, whether the candidate artist co-occurs with the user's known artists in public playlist data we can see (their own playlists only, per scope limits).

**Adventurousness Index (continuous, not four presets)**: a single 0–100 slider maps to the *distance band* used in the scoring step above — low values narrow the acceptable cosine-distance band (near-duplicates of current taste), high values widen and shift it outward (further genre distance, more new artists, lower weight on "already familiar" artists). The slider changes actual scoring parameters passed into the same scoring function — not a switch between pre-built lists.

**Edge cases**: very narrow-taste users (single genre) — widen candidate genre pool algorithmically so "adjacent" doesn't collapse to nothing. Sparse metadata artists (no genre tags returned) — excluded from candidate pool rather than mis-scored.

**Evaluation**: same face-validity approach as Rediscovery — documented honestly as non-ground-truth.

---

## 🎵 Smart Playlist Generator

**User problem**: turn insight into something actually usable — a real playlist.

**Modes**: Pure Nostalgia (100% weight on Rediscovery Score ranking), Pure Discovery (100% weight on Adjacent Taste Engine ranking), Shift Mix (50/50 blend, default 10 rediscovered + 10 discovery tracks).

**Adventurousness Index integration**: same slider from Bubble Detector reweights the Discovery-side candidate scoring within playlist generation.

**Candidate sourcing (since `/recommendations` is dead)**: rediscovery candidates come from our own play_events history (Rediscovery Score output); discovery candidates come from `search` queries built from adjacent genre tags + the user's followed/top artists' other tracks, paginated (10 results/call) until enough candidates are scored.

**Write flow**: `POST /me/playlists` (private, named e.g. "Your [Month] Mix — generated"), then `POST /playlists/{id}/tracks` with the final 20 track URIs. Store a `generated_playlists` record (mode, adventurousness value, track list, spotify_playlist_id, created_at) so history/re-generation is possible.

**Edge cases**: not enough discovery candidates found (very niche taste) → backfill with slightly wider genre distance and inform the user in the UI rather than silently returning fewer tracks.

---

## 📈 Taste Evolution Matrix + Monthly Snapshots

**User problem**: "Show me how I've actually changed."

**Mechanism**: a scheduled job snapshots each user's full Music DNA metric set on the 1st of each month (stored as an immutable row, never recomputed retroactively). The Evolution page compares any two snapshots (or snapshot vs. current live state) and computes percentage/absolute deltas per metric, plus a simple trend classification (rising/falling/stable) over the last 3–6 snapshots using linear regression slope with a significance threshold.

**Output**: plain-language trend sentences per metric (e.g. "discovery rate declined 12% while repetition rose 9% over the last quarter") plus a visual timeline.

**Edge cases**: fewer than 2 snapshots exist yet → show "come back after your first full month" state, never fabricate a trend from one data point.

**Dependency**: requires the scheduled snapshot job to be running in production from day one — this is infrastructure, not just a UI feature (see Architecture doc for the job scheduler decision).
