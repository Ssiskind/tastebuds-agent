# Taste ingestion mapping — the shared tables

This file is the one mapping every ingestion skill shares, and the
contract the TasteBuds server side consumes. The machine-readable copy
is [`ingest-mapping.json`](ingest-mapping.json) beside it; if the two
ever disagree, this file wins and the JSON is a bug.

## The contract

A skill running in a member's own harness, with the member's own
credentials, turns something the member already did on another service
into a **proposal payload** and submits it with the MCP tool
`ingest_propose`:

```json
{
  "source": "spotify",
  "action": "like_track",
  "subject_text": "Hyperballad — Björk",
  "source_url": "https://open.spotify.com/track/example",
  "acted_at": "2026-11-02T14:03:00Z",
  "instance": { "kind": "song", "parent_text": "Post" }
}
```

- `source` — one of `youtube`, `letterboxd`, `lastfm`, `spotify`, `yelp`.
- `action` — the verb from the tables below, in the member's own
  service. Actions ending in `_observed` are computed behavior, never a
  stated judgment (see "Stated vs observed").
- `subject_text` — the title / name as the source shows it. This is
  what the member sees in their draft; it becomes their exact words
  only if they adopt the draft.
- `subject_key` — a canonical key from a public catalog
  (`tmdb:…`, `musicbrainz:…`, `places:…`), when the source provides
  one. Omit it when there isn't one; never invent one.
- `rating` — the member's rating **in the source's own scale**, when
  the action carries one. Normalization happens by the table below,
  server-side, so the raw value is what travels.
- `source_url` — a link back to the thing on the source, when there is
  one. It lives on the draft so the member can check the source; it is
  not part of the answer if they adopt.
- `acted_at` — when the member took the action (rated, loved, saved),
  ISO 8601. Drafts carry it as the item's `at`.
- `instance` — present when the action is **per-work** (one specific
  song, film, video). See "Media instances".

**A payload is a draft, never an answer.** It lands in the member's
ingestion inbox. Nothing enters a profile until the member reviews
and adopts it there. Skills never adopt, never edit a draft into an
answer, and never submit the same action twice (see dedupe, below).

## Media instances vs category questions

TasteBuds has two shapes of taste, and ingestion respects the split:

- **Per-work actions produce media instances.** Loving one track,
  rating one film, liking one video is a judgment about *that
  instance* — a specific song, film, or video — not about a category.
  These payloads carry `instance: { kind, parent_text? }`:
  - `kind` — `song`, `film`, or `video`.
  - `parent_text` — the parent work as the source names it, when the
    source provides one: a song's album (or its artist, when that's
    what the source carries), a video's channel, an episode's series.
    Omit it when the source doesn't name a parent.
  - A rated or liked series episode is a `film` instance with the
    series as `parent_text` (Letterboxd logs are films in practice;
    the rare episode follows the same rule).
- **Creator-level and place-level actions stay category-question
  items.** Following an artist, subscribing to a channel, reviewing a
  restaurant are judgments about a continuing thing, not an instance.
  They map to the bank's category questions (`musicians`,
  `restaurants`, and the PROPOSED `creators`) exactly as the per-source
  tables say.
- **Want-to-try lists are neither.** A watchlist or a bookmark is an
  anticipation, not a judgment of an instance and not a category
  verdict; those propose against `wishes_now` in the Wish For section.

## Stated vs observed

Two kinds of actions exist, and they are never mixed:

- **Stated** — the member deliberately judged something: rated it,
  loved it, saved it, followed it, reviewed it, bookmarked it. These
  map to the profile's normal stances (`judged`, or `anticipated` for
  want-to-try lists).
- **Observed** — a service *computed* something from behavior:
  Spotify's top items, a long-run Last.fm top-artists list. A play
  count is not a judgment. Observed actions carry the `_observed`
  suffix, propose with **no valence**, and their drafts are labeled
  **"observed, not stated"** in the inbox, so the member always knows
  the difference before adopting. Scrobbles and watch history are
  behavior, not taste: they are never proposed directly — the only
  behavior-derived proposals are these clearly-labeled long-run
  aggregates, and only when the member turns that mode on.

## Rating normalization (starred sources)

Letterboxd and Yelp both rate on a 5-star scale (Letterboxd in
half-star steps). One band table covers both:

| Source rating | Valence | Reading |
|---|---|---|
| 5 | `love` | loved it |
| 4 – 4.5 | `like` | liked it |
| 3 – 3.5 | *(none)* | neutral statement — "it was fine"; the draft keeps the raw rating, no strength label |
| 0.5 – 2.5 | `dislike` | didn't like it — proposed on the same target as the loves; dislikes live with their topic |

Half-stars fall out of the bands naturally: 4.5 is a like, 3.5 is
neutral, 2.5 is a dislike. An unrated like (a Letterboxd heart with no
stars) is a `like`. A rating always outranks a like for the same
subject: if a film is both rated and liked, only the rating proposes.

## Per-source tables

### YouTube — `tastebuds-ingest-youtube`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `like` (a video) | yes | **video instance** (`kind: video`, parent = the channel) | judged | like |
| `subscribe` (a channel) | yes | `creators` †PROPOSED | judged | like |
| watch history / views | **no** | — | — | — |

A view is not a judgment, so watch history is never read for taste.

### Letterboxd — `tastebuds-ingest-letterboxd`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `rate` (a film) | yes | **film instance** (`kind: film`) | judged | by the band table |
| `like` (a film, unrated) | yes | **film instance** (`kind: film`) | judged | like |
| `watchlist` (a film) | yes | `wishes_now` | anticipated | *(none — wanting to see it is the whole claim)* |
| watched / diary (no rating, no like) | **no** | — | — | — |

### Last.fm — `tastebuds-ingest-lastfm`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `love` (a track) | yes | **song instance** (`kind: song`, parent = the artist, which is what Last.fm carries) | judged | love |
| `top_artist_observed` (long-run top artists) | optional mode | `musicians` | observed | *(none)* |
| scrobbles | **no** (behavior) | — | — | — |

### Spotify — `tastebuds-ingest-spotify`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `like_track` (saved/liked track) | yes | **song instance** (`kind: song`, parent = the album) | judged | like |
| `follow_artist` | yes | `musicians` | judged | like |
| `top_track_observed` | optional mode | **song instance** (`kind: song`, parent = the album) | observed | *(none)* |
| `top_artist_observed` | optional mode | `musicians` | observed | *(none)* |
| play history / recently played | **no** (behavior) | — | — | — |

### Yelp — `tastebuds-ingest-yelp`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `review` (a business) | yes | `restaurants` | judged | by the band table |
| `bookmark` (a business) | yes | `wishes_now` | anticipated | *(none — a want-to-try)* |

A restaurant is a place, not a media instance — reviews stay
category-question items. Yelp reviews of non-restaurant businesses (a
plumber, a park) propose against `restaurants` only when the business
is a food/drink place; the skill skips other categories rather than
forcing them into a food question.

## † PROPOSED mapping — waiting on a ruling

One mapping points at a question the bank does not have yet. It is
marked PROPOSED everywhere it appears, and the skill proposes against
the proposed key so the drafts wait, correctly labeled, instead of
being forced into a wrong question:

- **`creators`** (PROPOSED; section `enjoy`, pills, stance `judged`)
  — "Favorite channels & creators". A YouTube **subscription** is a
  judgment about a continuing creator, not an instance, and it has no
  honest home in the current bank; `phone_apps` and `podcasts` are
  both wrong-shaped for a video channel.

The media-instance model retired the other proposed question: tracks
no longer need a `songs` category question, because a liked or loved
track is a song *instance* (see above).

## Dedupe and watermarks (every skill)

- Each member's harness keeps a small state file per source:
  `~/.tastebuds/ingest/<source>.json` — `{ last_run_at, seen_ids }`.
- A proposal's dedupe id is source-scoped and stable: the video id,
  the film's Letterboxd URI, the track's MusicBrainz id or
  ISRC (falling back to artist + title), the Spotify id, the Yelp
  business alias, the channel id.
- A skill checks `seen_ids` **before** proposing and adds an id only
  after `ingest_propose` accepts it. Re-running a skill is always
  safe; it proposes only what is new.
- Ratings can change. If a member re-rates something already
  proposed, the skill proposes the new rating as a fresh draft only
  when the member asks for a full re-sync; scheduled runs propose
  new actions only.

## Credentials (every skill)

Credentials live in the member's harness — environment variables or
the harness's secret store — and are used only against the source
itself. They never appear in a skill file, never travel to TasteBuds,
and nothing about a member's third-party accounts transits TasteBuds
servers. The TasteBuds side sees only the proposal payloads above.
