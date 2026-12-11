---
name: tastebuds-ingest-spotify
description: Propose TasteBuds drafts from the member's Spotify liked tracks and followed artists (their Spotify top-items observed mode is designed but not yet accepted by the server — see the skill). Use when setting up or running Spotify taste ingestion, manually or as a scheduled job.
---

# TasteBuds ingestion: Spotify

Spotify holds two deliberate judgments: the tracks a member **liked**
(the heart / saved-to-library button) and the artists they **follow**.
Both are one-tap verdicts, and the Web API serves them under the
member's own app credentials and OAuth consent. This skill turns the
new ones into TasteBuds **drafts** via `ingest_propose`. Drafts are
proposals in the member's inbox — never answers. This skill never
adopts one.

The shared contract and mapping tables live in
`docs/ingest-mapping.md` (machine-readable: `docs/ingest-mapping.json`).
They win over anything summarized here.

Wire format: `ingest_propose` takes `{ "proposals": [ ... ] }` — up to
50 payloads per call; each payload below is one element of that array.
`source`, `action`, and `subject_text` are required on every payload,
and the `action` strings below are exact — the server rejects any
other verb for that source, per item.

## What counts

| Spotify action | Counts? | Proposes |
|---|---|---|
| Liked / saved track | yes | `liked` → a **song instance** (`instance: {kind: "song", parent_text: <album>}`), valence `like` |
| Followed artist | yes | `followed` → `musicians`, valence `like` |
| Top tracks / top artists | **not yet — do not submit** | `top_track_observed` → a song instance, observed; `top_artist_observed` → `musicians`; no valence, drafts labeled **observed, not stated** — designed, but the live server does not accept these actions yet and will reject them |
| Recently played / play history | **never** | — |

A play is not a judgment — Spotify's own top-items lists are
*computed* from behavior, which is exactly why they are quarantined
behind the observed mode, off by default — and not submittable yet
at all: the live `ingest_propose` accepts only `liked`, `saved_album`,
and `followed` for Spotify (this skill collects liked tracks and
followed artists; saved albums are not collected yet — do not
improvise a `saved_album` payload shape).

A liked track is a judgment about *that song*, so it proposes as a
media instance, not a category answer. A followed artist is a
judgment about a continuing creator, so it stays a category item on
`musicians`.

## The route (official Web API, member's own app + OAuth)

Spotify has no personal API key; each member registers **their own
app** and consents to it. Everything runs in the member's harness.

Setup (once, by the member):

1. The member creates an app at developer.spotify.com/dashboard and
   adds the redirect URI `http://127.0.0.1:8910/callback` (a loopback
   address on their own machine).
2. Store in the harness's secret store or environment — never in a
   file that ships anywhere:
   - `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`
3. Run the OAuth authorization-code flow once, in the harness, with
   scopes `user-library-read user-follow-read` (do not request
   `user-top-read` yet — the observed mode it would feed is not
   accepted by the server; add it only when that changes and the
   member enables the mode). The member signs in
   on Spotify's own page; the harness keeps the **refresh token** in
   its secret store (`SPOTIFY_REFRESH_TOKEN`). Access tokens are
   minted from it per run and never stored.
4. Confirm the TasteBuds MCP connection grants `ingest_propose`.

A run:

1. Read state: `~/.tastebuds/ingest/spotify.json`
   (`{ last_run_at, items }` — id + action + fingerprint, see Identity
   below; create empty on first run, migrate `seen_ids` by
   resubmitting once).
2. Mint an access token from the refresh token
   (`POST https://accounts.spotify.com/api/token`,
   `grant_type=refresh_token`).
3. Liked tracks — page `GET https://api.spotify.com/v1/me/tracks?limit=50`
   following `next` until a page's oldest `added_at` predates the
   last run (first run: the member chooses a depth — suggest the most
   recent 200, or all). For each track that is new or whose
   fingerprint changed, submit:

   ```json
   { "source": "spotify", "action": "liked",
     "subject_text": "<track name> — <first artist name>",
     "source_item_id": "spotify:track:<track id>",
     "source_url": "<track external_urls.spotify>",
     "acted_at": "<added_at>",
     "instance": { "kind": "song", "parent_text": "<album name>" } }
   ```

   Spotify ids are the identity ids (`spotify:track:` / `album:` /
   `artist:`). Omit `subject_key`: the catalog
   key for a song instance is a MusicBrainz recording id, and Spotify
   does not provide one — never fabricate a key from the ISRC.
4. Followed artists — page
   `GET https://api.spotify.com/v1/me/following?type=artist&limit=50`
   and propose each new or changed artist as `followed` with
   `source_item_id: "spotify:artist:<id>"` and `subject_text` = the
   artist name. (This endpoint gives no follow
   date; `acted_at` is omitted, and the draft's date is the run date.)
5. Observed mode — **not yet submittable; do not send it.** The
   design (only if the member enabled it):
   `GET /v1/me/top/artists?time_range=long_term&limit=25` and
   `/v1/me/top/tracks?time_range=long_term&limit=25`, unseen ids
   proposed with the `_observed` actions and no `rating`/`scale_max`.
   The live server does not accept `top_track_observed` or
   `top_artist_observed` yet and rejects them per item, so skip this
   step entirely — don't fetch, don't submit, and never relabel a top
   item as `liked` or `followed` to get it in. If the member enabled
   the mode, tell them it is waiting on the server.
6. Record every submitted id's action + fingerprint, save state, and
   report counts by kind and any refusal at the end of the run. A run
   that paged a collection to its genuine end may carry the opt-in
   `full_snapshot` (see Identity); a delta run never does.

## Identity: ids, fingerprints, and who decides (phase 34)

The server is the only authority on identity. This skill's local state
is a cache that saves bandwidth — if it is lost, stale, or wrong, the
worst outcome is resubmitting things the server quietly recognizes.
Never treat local state as proof something was or was not proposed,
and never suppress a changed item because its id looks familiar: that
is exactly how changed taste used to vanish.

- **Every payload carries `source_item_id`** — `spotify:track:<id>` / `album:` / `artist:` — plus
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

> **TasteBuds Spotify ingestion.** Run the tastebuds-ingest-spotify
> skill: refresh my Spotify token from the stored refresh token,
> fetch liked tracks and followed artists since the last run (state
> in ~/.tastebuds/ingest/spotify.json), compare fingerprints, and
> submit each new or changed item via ingest_propose (source_item_id
> on every payload; the server decides identity). Never adopt a draft. If
> the refresh token has been revoked, stop and tell me to re-consent.
> Observed mode is not submittable yet (the server accepts only
> `liked`, `saved_album`, and `followed` for Spotify) — skip it.

## Guardrails

- Client secret and refresh token are used only against Spotify, from
  this harness. They are never sent to TasteBuds, never written into
  a proposal, never logged in plain text.
- If Spotify returns 401 after a refresh attempt, the consent is
  gone: stop, tell the member, and let them re-run the OAuth flow.
  Do not loop.
- Rate limits are real (429 + `Retry-After`): honor the header and
  end the run; the next scheduled run picks up where this one left
  off, because state is only saved for accepted proposals.
- New and changed actions on scheduled runs; unlikes surface only
  through an opted-in full snapshot, as retraction drafts the member
  decides — never as silent removals.
