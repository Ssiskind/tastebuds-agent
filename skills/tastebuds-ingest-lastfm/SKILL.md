---
name: tastebuds-ingest-lastfm
description: Propose TasteBuds drafts from the member's Last.fm loved tracks (their long-run top-artists observed mode is designed but not yet accepted by the server — see the skill). Use when setting up or running Last.fm taste ingestion, manually or as a scheduled job.
---

# TasteBuds ingestion: Last.fm

Last.fm is the friendliest source: a member's **loved tracks** are a
deliberate judgment, one click per song, and the API serves them with
the member's own key. This skill turns new loves into TasteBuds
**drafts** via `ingest_propose`. Drafts are proposals in the member's
inbox — never answers. This skill never adopts one.

The shared contract and mapping tables live in
`docs/ingest-mapping.md` (machine-readable: `docs/ingest-mapping.json`).
They win over anything summarized here.

Wire format: `ingest_propose` takes `{ "proposals": [ ... ] }` — up to
50 payloads per call; each payload below is one element of that array.
`source`, `action`, and `subject_text` are required on every payload,
and the `action` strings below are exact — the server rejects any
other verb for that source, per item.

## What counts

| Last.fm action | Counts? | Proposes |
|---|---|---|
| Loved track | yes | `loved` → a **song instance** (`instance: {kind: "song", parent_text: <artist>}`), valence `love` |
| Top artists (long-run) | **not yet — do not submit** | `top_artist_observed` → `musicians`, no valence, draft labeled **observed, not stated** — designed, but the live server does not accept this action yet and will reject it |
| Scrobbles | **never** | — |

Scrobbles are behavior: a play is not a judgment, and half of them are
a song the member skipped after twenty seconds. They are read for
nothing. The observed mode exists for one honest use — "you have
played this artist for years; is that a taste?" — and it stays off
unless the member turns it on, in those words — and it is not
submittable yet at all: the live `ingest_propose` accepts only `loved`
for Last.fm, so until the server adds the observed action, this skill
proposes loves only and says so if the member asks for top artists.

A loved track is a judgment about *that song*, so it proposes as a
media instance, not a category answer. Last.fm carries the artist,
not the album, for loved tracks — the artist is the parent.

## The route (official API, member's own key)

Last.fm API, read-only, no OAuth dance: loved tracks for an account
are served to anyone holding an API key, and the member uses **their
own key on their own account**.

Setup (once, by the member):

1. The member creates an API account at last.fm/api and gets an API key.
2. Store it in the harness's secret store or environment — never in a
   file that ships anywhere:
   - `LASTFM_API_KEY` — the member's key
   - `LASTFM_USER` — the member's Last.fm username
3. Confirm the TasteBuds MCP connection grants `ingest_propose`.

A run:

1. Read state: `~/.tastebuds/ingest/lastfm.json` (`{ last_run_at,
   items }` — id + action + fingerprint, see Identity below; create it
   empty on first run, migrate `seen_ids` by resubmitting once).
2. Fetch loved tracks, newest first, paging until you reach a track
   whose date is older than the last run's newest seen date (fetch at
   least one full page regardless — dates can tie):

   ```
   GET https://ws.audioscrobbler.com/2.0/?method=user.getlovedtracks
       &user=<LASTFM_USER>&api_key=<LASTFM_API_KEY>&format=json&limit=200&page=<n>
   ```

   Each track carries `name`, `artist.name`, `date.uts`, `url`, and
   usually an `mbid`.
3. For each track that is new or whose fingerprint changed (identity
   id: the track `mbid` when present; if empty, the track URL — never
   a name string dressed as an id), submit:

   ```json
   { "source": "lastfm", "action": "loved",
     "subject_text": "<track name> — <artist name>",
     "subject_key": "musicbrainz:<mbid, if present>",
     "source_item_id": "<mbid if present, else the track url>",
     "source_item_aliases": ["<the track url, when the mbid was primary>"],
     "source_url": "<track url>", "acted_at": "<date as ISO 8601>",
     "instance": { "kind": "song", "parent_text": "<artist name>" } }
   ```

   `rating` and `scale_max` are both omitted (they travel together
   or not at all) — a love is binary on Last.fm, and the mapping
   table supplies valence `love`.
4. Record every submitted id's action + fingerprint, set
   `last_run_at`, save state, report counts by kind. The mbid is also
   the cross-source join: a song Spotify already filed as a like and
   Last.fm states as a love becomes one thing with one change card —
   the stronger statement proposed, never an average. If a submission
   is refused, do not record it; report the refusal at the end.
5. Observed mode — **not yet submittable; do not send it.** The
   design: fetch `user.gettopartists&period=overall&limit=25` once
   per run (only if the member enabled the mode) and propose unseen
   artists as `{ "source": "lastfm", "action": "top_artist_observed",
   ... }` with no `rating`/`scale_max`, the draft labeled
   observed-not-stated by the mapping. The live server does not
   accept `top_artist_observed` yet and rejects it per item, so skip
   this step entirely — don't fetch, don't submit, and never relabel
   a top artist as `loved` to get it in. If the member enabled the
   mode, tell them it is waiting on the server.

## Identity: ids, fingerprints, and who decides (phase 34)

The server is the only authority on identity. This skill's local state
is a cache that saves bandwidth — if it is lost, stale, or wrong, the
worst outcome is resubmitting things the server quietly recognizes.
Never treat local state as proof something was or was not proposed,
and never suppress a changed item because its id looks familiar: that
is exactly how changed taste used to vanish.

- **Every payload carries `source_item_id`** — the MusicBrainz mbid when present, else the track URL — plus
  `source_item_aliases` when you hold another form of the same thing's
  id. The server normalizes; send the form you actually have, never an
  invented one.
- **State is id + action + fingerprint**, not a bag of seen ids:
  `{ last_run_at, items: { "<source_item_id>": { "action": "…",
  "fingerprint": "v1|<action>|<rating>/<scale_max>" } } }` (rating
  and scale empty when the action has none: `v1|liked|/`). Migrate an
  old `seen_ids` file by treating every old id as fingerprint-unknown:
  resubmit it once and record what the server says. Title and date are
  not in the fingerprint — a corrected title is not news.
- **Resubmit changed items.** New id, or same id with a different
  fingerprint (a rating added, a 5 become a 3, a watchlisted thing
  finally judged): submit it. The server turns it into exactly one
  draft of the right kind (`new` / `changed` / `transition` /
  `conflict`), or silence if nothing materially changed. Report the
  kinds back to the member in plain words ("3 new, 1 rating changed,
  1 moved off your watchlist") — the results carry them.
- **Dismissals are the server's memory, not yours.** A dismissed thing
  resubmitted unchanged is silent server-side; materially changed, it
  asks the member once, labeled (the ruled default). Do not pre-filter
  on their behalf and do not apologize for the server's one labeled
  question.
- **New things bundle; changes are cards.** In the member's Inbox,
  new drafts arrive in *bundles* (one source, one action, one
  destination — that is the member-facing word, use it), while
  changed / transition / conflict / retracted drafts are one
  decision each, never swept in bulk. Adopting a *transition*
  takes the catalog/source title — title only: a wish the member
  typed in their own words files under its real title, their why
  and conditions follow the usual rules, and they can rename it
  anytime. Every other resolution keeps the member's words.
- **Full snapshot (opt-in, off by default).** Only when a run paged the
  collection genuinely to its end *and* the member has opted in
  (`full_snapshot_opt_in: true` in state, their explicit yes) may the
  last `ingest_propose` call carry
  `full_snapshot: { source, actions, present_source_item_ids }`.
  Things live on the profile that the collection no longer lists become
  `retracted` drafts for the member to decide — never auto-removed. A
  delta run that stopped paging early is never a snapshot; when in
  doubt, send none.

## Scheduling (optional, member's choice)

Paste-ready cron brief for the member's own agent scheduler — daily
or weekly, their pick:

> **TasteBuds Last.fm ingestion.** Run the tastebuds-ingest-lastfm
> skill: fetch my loved tracks since the last run (state in
> ~/.tastebuds/ingest/lastfm.json), compare fingerprints, and
> submit each new or changed love via ingest_propose (source_item_id
> on every payload; the server decides identity). Never adopt a draft. If
> any submission is refused, tell me which and why. Observed mode is
> not submittable yet (the server accepts only `loved` for Last.fm) —
> skip it.

## Guardrails

- The API key is used only against Last.fm, from this harness. It is
  never sent to TasteBuds, never written into a proposal, never logged
  in plain text.
- New and changed actions on scheduled runs; unloves surface only
  through an opted-in full snapshot on a run that paged to the genuine
  end, as retraction drafts the member decides.
- If Last.fm returns an error or the key is rejected, stop and tell
  the member; do not retry in a loop and do not fall back to scraping.
