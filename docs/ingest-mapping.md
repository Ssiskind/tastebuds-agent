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
  "proposals": [
    {
      "source": "spotify",
      "action": "liked",
      "subject_text": "Hyperballad — Björk",
      "source_item_id": "spotify:track:example",
      "source_url": "https://open.spotify.com/track/example",
      "acted_at": "2026-11-02T14:03:00Z",
      "instance": { "kind": "song", "parent_text": "Post" }
    }
  ]
}
```

`ingest_propose` takes `{ "proposals": [ ... ] }` — **up to 50
payloads per call**, each payload one element of the array (split
larger batches and call again). Validation is per item: the return
says, per proposal, accepted, duplicate, or rejected with the reason,
so one bad payload never sinks a batch. On every payload, `source`,
`action`, and `subject_text` are **required**; everything else is
optional, with one coupling — `rating` and `scale_max` travel
together or not at all (below).

- `source` — one of `youtube`, `letterboxd`, `lastfm`, `spotify`, `yelp`.
- `action` — the verb from the tables below, in the member's own
  service. These strings are **exact, past-tense, and closed**: the
  server accepts only `loved` (lastfm); `liked`, `saved_album`,
  `followed` (spotify); `rated`, `liked`, `watchlisted` (letterboxd);
  `liked`, `subscribed` (youtube); `reviewed`, `bookmarked` (yelp) —
  and rejects any other verb for that source, per item. (`rate`,
  `like_track`, `subscribe` and friends are stale names from an
  earlier draft of this contract; a payload using one is rejected.)
  Actions ending in `_observed` are computed behavior, never a stated
  judgment (see "Stated vs observed") — and they are **designed, not
  yet accepted**: the live server does not take them, so no skill
  submits one today. `saved_album` is the mirror case: the server
  accepts it, but no skill collects saved albums yet — do not
  improvise its payload shape.
- `subject_text` — the title / name as the source shows it. This is
  what the member sees in their draft; it becomes their exact words
  only if they adopt the draft.
- `subject_key` — a canonical key from a public catalog
  (`tmdb:…`, `musicbrainz:…`, `places:…`), when the source provides
  one. Omit it when there isn't one; never invent one.
- `rating` + `scale_max` — the member's rating **in the source's own
  scale**, and that scale's maximum, when the action carries one
  (Letterboxd: `"rating": 4.5, "scale_max": 5`; Yelp: `"rating": 4,
  "scale_max": 5`). The two travel **together or not at all** — the
  server rejects a rating without its scale's maximum, and a
  `scale_max` without a rating. Unrated actions (a heart, a
  watchlist add, a follow) send neither. Normalization happens by
  the band table below, server-side, so the raw value is what travels.
- `source_item_id` — **the source's own stable id for the thing, on
  every payload** (see "Identity" below). Optional only in the sense
  that the server will not reject its absence; without it, identity
  degrades to matching words, and changed taste can be lost.
- `source_item_aliases` — other id forms for the same thing, when the
  skill holds them.
- `full_snapshot` — top-level, not per payload; opt-in only, complete
  exports only (see "Identity").
- `source_url` — a link back to the thing on the source, when there is
  one. It lives on the draft so the member can check the source; it is
  not part of the answer if they adopt.
- `acted_at` — when the member took the action (rated, loved, saved),
  ISO 8601. Drafts carry it as the item's `at`.
- `subject_kind` — an optional placement hint from the source's own
  categories (YouTube: `music` | `podcast`; Yelp: `restaurant` |
  `bar`). Never required, and no skill below sends one today — omit
  it rather than guess a category.
- `instance` — present when the action is **per-work** (one specific
  song, film, video): `{ "kind": ..., "parent_text": ... }`, with
  `kind` required whenever `instance` is present. See "Media
  instances".

There is **no question, stance, or valence field** in a payload:
the skill reports the source action faithfully, and the mapping
tables below (server-side) decide where the draft proposes to land
and with what strength. Do not add `question_key`, `valence`, or
similar fields hoping to steer placement.

**A payload is a draft, never an answer.** It lands in the member's
ingestion inbox. Nothing enters a profile until the member reviews
and adopts it there. Skills never adopt, never edit a draft into an
answer. Resubmitting is safe and changed items MUST be resubmitted
(see Identity, below) — the server, not the skill, decides what is
new.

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
  `restaurants`, and `creators`) exactly as the per-source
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
  aggregates, and only when the member turns that mode on. **Status:
  designed, not yet accepted.** The live `ingest_propose` takes only
  the stated verbs listed in the contract above and rejects every
  `_observed` action per item, so the Last.fm and Spotify skills skip
  their observed steps entirely today — no fetching top items, no
  submitting them, and never relabeling a top item with a stated verb
  (`loved`, `liked`, `followed`) to get it in. The tables below keep
  the observed rows as the design of record for when the server adds
  them.

## Rating normalization (starred sources)

Letterboxd and Yelp both rate on a 5-star scale (Letterboxd in
half-star steps), so both send `"scale_max": 5` alongside the rating.
One band table covers both — this is the mapping of record:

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
| `liked` (a video) | yes | **video instance** (`kind: video`, parent = the channel) | judged | like |
| `subscribed` (a channel) | yes | `creators` (the TV's Channels group) | judged | like |
| watch history / views | **no** | — | — | — |

A view is not a judgment, so watch history is never read for taste.

### Letterboxd — `tastebuds-ingest-letterboxd`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `rated` (a film) | yes | **film instance** (`kind: film`) | judged | by the band table |
| `liked` (a film, unrated) | yes | **film instance** (`kind: film`) | judged | like |
| `watchlisted` (a film) | yes | `wishes_now` | anticipated | *(none — wanting to see it is the whole claim)* |
| watched / diary (no rating, no like) | **no** | — | — | — |

### Last.fm — `tastebuds-ingest-lastfm`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `loved` (a track) | yes | **song instance** (`kind: song`, parent = the artist, which is what Last.fm carries) | judged | love |
| `top_artist_observed` (long-run top artists) | **not yet — do not submit** (designed; server does not accept it) | `musicians` | observed | *(none)* |
| scrobbles | **no** (behavior) | — | — | — |

### Spotify — `tastebuds-ingest-spotify`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `liked` (saved/liked track) | yes | **song instance** (`kind: song`, parent = the album) | judged | like |
| `followed` (an artist) | yes | `musicians` | judged | like |
| `top_track_observed` | **not yet — do not submit** (designed; server does not accept it) | **song instance** (`kind: song`, parent = the album) | observed | *(none)* |
| `top_artist_observed` | **not yet — do not submit** (designed; server does not accept it) | `musicians` | observed | *(none)* |
| play history / recently played | **no** (behavior) | — | — | — |

The server also accepts a Spotify `saved_album` action; no skill
collects saved albums yet, so it has no row above and no payload
shape of record — do not improvise one.

### Yelp — `tastebuds-ingest-yelp`

| Action | Counts? | Target | Stance | Valence |
|---|---|---|---|---|
| `reviewed` (a business) | yes | `restaurants` | judged | by the band table |
| `bookmarked` (a business) | yes | `wishes_now` | anticipated | *(none — a want-to-try)* |

A restaurant is a place, not a media instance — reviews stay
category-question items. Yelp reviews of non-restaurant businesses (a
plumber, a park) propose against `restaurants` only when the business
is a food/drink place; the skill skips other categories rather than
forcing them into a food question.

## `creators` — channels live at the TV

- **`creators`** (section `enjoy`, pills, stance `judged`):
  "Favorite channels & creators" is a real bank question. A YouTube
  **subscription** is a judgment about a continuing creator, not an
  instance; adopted subscriptions file under `creators` and appear
  in the house TV's **Channels** group, beside TV channels — category
  answers sit with their instances. `phone_apps` and `podcasts` are
  both wrong-shaped for a video channel.

The media-instance model retired the other proposed question: tracks
no longer need a `songs` category question, because a liked or loved
track is a song *instance* (see above).

## Identity, dedupe, and watermarks (every skill)

The thing, the judgment, and the observation are three different
facts, and **the server is the only authority on identity**. A skill's
local state is a cache that saves bandwidth; lost or stale, the worst
outcome is resubmitting things the server quietly recognizes. The old
rule — an id in `seen_ids` is never proposed again — is retired: it
made identical re-exports safe and every *changed* judgment silently
lost.

- **Every payload carries `source_item_id`**, the source's own stable
  id: the film's Letterboxd URI, `spotify:track:`/`album:`/`artist:`,
  `youtube:video:`/`channel:`, the Yelp business alias, the
  MusicBrainz mbid (else the track URL — never a name string dressed
  as an id). `source_item_aliases` carries other forms of the same
  thing's id when the skill holds them (the `letterboxd.com/film/` URL
  beside the export's `boxd.it` URI; neither is derivable from the
  other and TasteBuds never fetches third-party URLs). The server
  normalizes ids; skills send the form they actually have.
- Each harness keeps a small state file per source:
  `~/.tastebuds/ingest/<source>.json` —
  `{ last_run_at, items: { "<id>": { action, fingerprint } } }`, where
  the fingerprint is `v1|<action>|<rating>/<scale_max>` (empty rating
  when the action has none). Title and date are not in it. An old
  `seen_ids` file migrates by resubmitting once.
- **New or fingerprint-changed items are submitted, always.** The
  server drafts exactly one of `new` / `changed` / `transition` /
  `conflict` (or silence), with the baseline attached: a rating added
  or changed is a change card, a watchlisted film finally hearted is a
  transition, a thing that merely resembles something on the profile
  is a "same film?" question — never a silent merge, never an average.
  Same title and year under different URIs at one source are two
  things. Results carry the kind; skills report counts by kind.
- **Dismissal binds thing + state, server-side.** Unchanged, silent
  forever; materially changed, the member is asked once, labeled
  (server flag `TASTEBUDS_ASK_ONCE_AFTER_DISMISSAL`, default on —
  ruled). Skills never pre-filter dismissals.
- **New things bundle; changes are cards.** In the member's Inbox,
  new drafts arrive in *bundles* (one source, one action, one
  destination — that is the member-facing word, use it), while
  changed / transition / conflict / retracted drafts are one
  decision each, never swept in bulk. Adopting a *transition*
  takes the catalog/source title — title only: a wish the member
  typed in their own words files under its real title, their why
  and conditions follow the usual rules, and they can rename it
  anytime. Every other resolution keeps the member's words.
- **Retractions only through the front door:** a member-opted-in
  `full_snapshot` on a genuinely complete export or a collection
  paged to its end. Delta runs and session reads never send one.
  Retracted drafts are questions, never auto-removals.
- Re-running a skill is always safe. An identical re-export produces
  nothing — that is now the server's promise, not the state file's.

## Credentials (every skill)

Credentials live in the member's harness — environment variables or
the harness's secret store — and are used only against the source
itself. They never appear in a skill file, never travel to TasteBuds,
and nothing about a member's third-party accounts transits TasteBuds
servers. The TasteBuds side sees only the proposal payloads above.
