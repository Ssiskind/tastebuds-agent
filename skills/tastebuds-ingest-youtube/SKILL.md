---
name: tastebuds-ingest-youtube
description: Propose TasteBuds drafts from the member's YouTube likes and channel subscriptions via the YouTube Data API with the member's own OAuth. Watch history is never used. Use when setting up or running YouTube taste ingestion, manually or as a scheduled job.
---

# TasteBuds ingestion: YouTube

YouTube holds two deliberate judgments: the videos a member **liked**
and the channels they **subscribed to**. It also holds watch history,
which is *not* a judgment — a view can be curiosity, hate-watching, a
shared screen, or an autoplay nobody chose. This skill reads the two
judgments and never the history. It turns new likes and subscriptions
into TasteBuds **drafts** via `ingest_propose`. Drafts are proposals
in the member's inbox — never answers. This skill never adopts one.

The shared contract and mapping tables live in
`docs/ingest-mapping.md` (machine-readable: `docs/ingest-mapping.json`).
They win over anything summarized here.

Wire format: `ingest_propose` takes `{ "proposals": [ ... ] }` — up to
50 payloads per call; each payload below is one element of that array.
`source`, `action`, and `subject_text` are required on every payload,
and the `action` strings below are exact — the server rejects any
other verb for that source, per item.

## What counts

| YouTube action | Counts? | Proposes |
|---|---|---|
| Liked video | yes | `liked` → a **video instance** (`instance: {kind: "video", parent_text: <channel name>}`), valence `like` |
| Channel subscription | yes | `subscribed` → question `creators` (the TV's Channels group), valence `like` |
| Watch history / views / search history | **never** | — |

A liked video is a judgment about *that video*, so it proposes as a
media instance with its channel as the parent. A subscription is a
judgment about a continuing creator, so it stays a category item.

`creators` ("Favorite channels & creators") is a real bank question:
adopted subscriptions file there and appear in the house TV's
**Channels** group, beside TV channels. (The payload itself carries
no question key; placement is the mapping's job, server-side.)

## The route (official Data API, member's own OAuth)

YouTube Data API v3, read-only, under a Google Cloud project the
member owns. No shared keys, no scraping.

Setup (once, by the member):

1. The member creates a Google Cloud project, enables "YouTube Data
   API v3", and creates an OAuth client (Desktop type).
2. Store in the harness's secret store or environment — never in a
   file that ships anywhere:
   - `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`
3. Run the OAuth flow once in the harness with the single scope
   `https://www.googleapis.com/auth/youtube.readonly`. The member
   signs in on Google's own page and consents to *their own project*
   reading *their own account*. The harness keeps the refresh token
   in its secret store (`YOUTUBE_REFRESH_TOKEN`).
4. Confirm the TasteBuds MCP connection grants `ingest_propose`.

Quota note: a fresh project gets 10,000 units/day; a full run of this
skill costs well under 100. If the member's project is shared with
other tools, schedule accordingly.

A run:

1. Read state: `~/.tastebuds/ingest/youtube.json`
   (`{ last_run_at, items }` — id + action + fingerprint, see Identity
   below; create empty on first run, migrate `seen_ids` by
   resubmitting once).
2. Mint an access token from the refresh token.
3. Liked videos: resolve the account's liked-videos playlist
   (`GET /youtube/v3/channels?part=contentDetails&mine=true` →
   `contentDetails.relatedPlaylists.likes`), then page
   `GET /youtube/v3/playlistItems?part=snippet,contentDetails&playlistId=<likes>&maxResults=50`.
   The playlist is newest-first; stop paging when a page's oldest
   item predates the last run. For each video that is new or whose
   fingerprint changed, submit:

   ```json
   { "source": "youtube", "action": "liked",
     "subject_text": "<video title>",
     "source_item_id": "youtube:video:<video id>",
     "source_url": "https://www.youtube.com/watch?v=<video id>",
     "acted_at": "<the like's publishedAt from the playlist item>",
     "instance": { "kind": "video", "parent_text": "<channel title>" } }
   ```

   Private or deleted videos arrive with placeholder titles — skip
   them and say so in the run report; never guess what they were.
4. Subscriptions: page
   `GET /youtube/v3/subscriptions?part=snippet&mine=true&maxResults=50`.
   For each channel that is new or changed, submit action
   `subscribed` with `source_item_id: "youtube:channel:<channel id>"`,
   `subject_text` = the channel title, and `source_url` = the channel
   URL. (The API gives no subscription date for old subs;
   `acted_at` rides along when present, and is omitted otherwise.)
5. Record every submitted id's action + fingerprint, save state,
   report counts by kind and refusals.

**Unlikes and unsubscribes are retractions only through the front
door.** This skill never reaches into the inbox and never generates a
counter-draft on its own; the one honest path is the member's opted-in
`full_snapshot` on a run that paged a collection to its genuine end
(see Identity), which drafts a `retracted` question for the member to
decide. A delta run that stopped early proves nothing about absence.

## Identity: ids, fingerprints, and who decides (phase 34)

The server is the only authority on identity. This skill's local state
is a cache that saves bandwidth — if it is lost, stale, or wrong, the
worst outcome is resubmitting things the server quietly recognizes.
Never treat local state as proof something was or was not proposed,
and never suppress a changed item because its id looks familiar: that
is exactly how changed taste used to vanish.

- **Every payload carries `source_item_id`** — `youtube:video:<id>` or `youtube:channel:<id>` — plus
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

> **TasteBuds YouTube ingestion.** Run the tastebuds-ingest-youtube
> skill: fetch my liked videos and subscriptions since the last run
> (state in ~/.tastebuds/ingest/youtube.json), compare fingerprints,
> and submit each new or changed item via ingest_propose
> (source_item_id on every payload; the server decides identity). Never read
> watch history. Never adopt a draft. If the refresh token has been
> revoked, stop and tell me to re-consent.

## Guardrails

- Client secret and refresh token are used only against Google, from
  this harness. They are never sent to TasteBuds, never written into
  a proposal, never logged in plain text.
- The scope is read-only and the skill keeps it that way: no
  `youtube.force-ssl`, no write scopes, ever — this skill proposes
  drafts about YouTube actions; it takes none.
- If the API returns 403 quota errors, end the run and report; state
  is only saved for accepted proposals, so the next run resumes
  cleanly.
