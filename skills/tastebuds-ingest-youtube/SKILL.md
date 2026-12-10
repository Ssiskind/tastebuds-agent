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
| Channel subscription | yes | `subscribed` → question `creators` †PROPOSED, valence `like` |
| Watch history / views / search history | **never** | — |

A liked video is a judgment about *that video*, so it proposes as a
media instance with its channel as the parent. A subscription is a
judgment about a continuing creator, so it stays a category item.

† `creators` is a PROPOSED bank question ("Favorite channels &
creators"). Subscriptions have no honest home in the current bank —
`phone_apps` and `podcasts` are both wrong-shaped — so the mapping
aims subscriptions at `creators` and the drafts wait rather than
being forced into a wrong question. (The payload itself carries no
question key; placement is the mapping's job, server-side.) The server accepts the `subscribed`
draft itself today; it is the placement that waits — the draft
arrives unplaced until the question exists or the member places it.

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
   (`{ last_run_at, seen_ids }`; create empty on first run).
2. Mint an access token from the refresh token.
3. Liked videos: resolve the account's liked-videos playlist
   (`GET /youtube/v3/channels?part=contentDetails&mine=true` →
   `contentDetails.relatedPlaylists.likes`), then page
   `GET /youtube/v3/playlistItems?part=snippet,contentDetails&playlistId=<likes>&maxResults=50`.
   The playlist is newest-first; stop paging when a page's oldest
   item predates the last run. For each video id not in `seen_ids`,
   submit:

   ```json
   { "source": "youtube", "action": "liked",
     "subject_text": "<video title>",
     "source_url": "https://www.youtube.com/watch?v=<video id>",
     "acted_at": "<the like's publishedAt from the playlist item>",
     "instance": { "kind": "video", "parent_text": "<channel title>" } }
   ```

   Private or deleted videos arrive with placeholder titles — skip
   them and say so in the run report; never guess what they were.
4. Subscriptions: page
   `GET /youtube/v3/subscriptions?part=snippet&mine=true&maxResults=50`.
   For each channel id not in `seen_ids`, submit action `subscribed`
   with `subject_text` = the channel title and `source_url` = the
   channel URL. (The API gives no subscription date for old subs;
   `acted_at` rides along when present, and is omitted otherwise.)
5. Record accepted ids in `seen_ids`, save state, report refusals.

**Unlikes and unsubscribes are not retractions.** A draft already in
the inbox is the member's to dismiss there; this skill never reaches
into the inbox, and a vanished like does not generate a counter-draft.

## Scheduling (optional, member's choice)

Paste-ready cron brief for the member's own agent scheduler — daily
or weekly, their pick:

> **TasteBuds YouTube ingestion.** Run the tastebuds-ingest-youtube
> skill: fetch my liked videos and subscriptions since the last run
> (state in ~/.tastebuds/ingest/youtube.json), dedupe against
> seen_ids, and submit each new item via ingest_propose. Never read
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
