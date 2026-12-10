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
   (`{ last_run_at, seen_ids }`; create empty on first run).
2. Mint an access token from the refresh token
   (`POST https://accounts.spotify.com/api/token`,
   `grant_type=refresh_token`).
3. Liked tracks — page `GET https://api.spotify.com/v1/me/tracks?limit=50`
   following `next` until a page's oldest `added_at` predates the
   last run (first run: the member chooses a depth — suggest the most
   recent 200, or all). For each track whose Spotify id is not in
   `seen_ids`, submit:

   ```json
   { "source": "spotify", "action": "liked",
     "subject_text": "<track name> — <first artist name>",
     "source_url": "<track external_urls.spotify>",
     "acted_at": "<added_at>",
     "instance": { "kind": "song", "parent_text": "<album name>" } }
   ```

   Spotify ids are the dedupe ids. Omit `subject_key`: the catalog
   key for a song instance is a MusicBrainz recording id, and Spotify
   does not provide one — never fabricate a key from the ISRC.
4. Followed artists — page
   `GET https://api.spotify.com/v1/me/following?type=artist&limit=50`
   and propose each new artist id as `followed` with
   `subject_text` = the artist name. (This endpoint gives no follow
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
6. Record accepted ids in `seen_ids`, save state, and report any
   refusal to the member at the end of the run.

## Scheduling (optional, member's choice)

Paste-ready cron brief for the member's own agent scheduler — daily
or weekly, their pick:

> **TasteBuds Spotify ingestion.** Run the tastebuds-ingest-spotify
> skill: refresh my Spotify token from the stored refresh token,
> fetch liked tracks and followed artists since the last run (state
> in ~/.tastebuds/ingest/spotify.json), dedupe against seen_ids, and
> submit each new item via ingest_propose. Never adopt a draft. If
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
- New actions only on scheduled runs; a full re-sync happens only
  when the member asks.
