---
name: tastebuds-ingest-yelp
description: Propose TasteBuds drafts from the member's own Yelp reviews and bookmarks. There is no official route to a member's own Yelp data — this skill is the explicitly fragile, ToS-gray one, with a manual fallback. Use when setting up or running Yelp taste ingestion, manually or as a scheduled job.
---

# TasteBuds ingestion: Yelp

Yelp reviews are some of the most deliberate taste judgments a member
has written anywhere — full stars, in their own words, about places
they actually went. Bookmarks are their want-to-try list. Both belong
in TasteBuds as drafts. But Yelp offers **no official way** for a
member to read their own reviews or bookmarks programmatically: the
Yelp Fusion API searches businesses; it does not expose user
accounts. Read this whole skill before running any of it — it is the
one ingestion source that works by collecting from the member's own
logged-in session, and it is labeled accordingly everywhere.

This skill turns new reviews and bookmarks into TasteBuds **drafts**
via `ingest_propose`. Drafts are proposals in the member's inbox —
never answers. This skill never adopts one.

The shared contract and mapping tables live in
`docs/ingest-mapping.md` (machine-readable: `docs/ingest-mapping.json`).
They win over anything summarized here.

Wire format: `ingest_propose` takes `{ "proposals": [ ... ] }` — up to
50 payloads per call; each payload below is one element of that array.
`source`, `action`, and `subject_text` are required on every payload,
and the `action` strings below are exact — the server rejects any
other verb for that source, per item.

## What counts

| Yelp action | Counts? | Proposes |
|---|---|---|
| Review (1–5★) of a food/drink business | yes | `reviewed` → `restaurants`, valence by the band table: 5★ love · 4★ like · 3★ neutral (no valence) · ≤2★ dislike |
| Bookmark | yes | `bookmarked` → `wishes_now`, stance anticipated, no valence |
| Review of a non-food business | **no** | — skipped, never forced into a food question |

A restaurant is a place, not a media instance, so reviews stay
category-question items on `restaurants`.

## The honest route situation

- **No official route exists.** No API key, export button, or data
  feed gives a member their own reviews and bookmarks. (Yelp does
  honor personal-data requests through its privacy channels — see the
  fallback below — but the response is neither timely nor shaped for
  this.)
- **The working route is session-based collection**: the member's
  own browser session, already logged in as them, in their own
  harness, reads their own profile pages — their reviews page and
  their bookmarks page — at a human pace. This is **fragile** (page
  markup changes break it, silently or loudly) and **ToS-gray**
  (Yelp's terms restrict automated access, even to your own data).
  The member must say, in so many words, that they understand both
  and want it anyway, before the first run. That consent is recorded
  in the state file (`member_acknowledged: true`) and the skill
  refuses to collect without it.
- Nothing about this route is shared infrastructure: it runs only in
  the member's harness, only against the member's own account, only
  at personal scale.

## How a run works (with the member's acknowledgment on file)

1. Read state: `~/.tastebuds/ingest/yelp.json`
   (`{ last_run_at, items, member_acknowledged }` — id + action +
   fingerprint, see Identity below; create empty on first run, migrate
   `seen_ids` by resubmitting once). Identity id: the business alias
   (the slug in the business URL), sent as `source_item_id`.
2. Using the member's existing logged-in browser session — never a
   stored password, never a fresh scripted login — open the member's
   reviews page and read the reviews newest-first until reaching one
   already recorded unchanged in state. (A review whose stars moved
   since last run is changed taste — resubmit it; the server drafts
   one change card.) Pace: **at most one page request every 2
   seconds**, no parallel fetching, own reviews and bookmarks pages
   only. The moment any page shows a captcha, a block, or a login
   wall, **stop the run immediately** and tell the member; do not
   solve, route around, or retry.
3. For each new or changed review of a food/drink business, submit:

   ```json
   { "source": "yelp", "action": "reviewed",
     "subject_text": "<business name>",
     "subject_key": "places:<business alias, if the catalog resolves it — otherwise omit>",
     "rating": <stars as a number>, "scale_max": 5,
     "source_item_id": "<business alias>",
     "source_url": "<business URL>",
     "acted_at": "<review date>" }
   ```

   `rating` and `scale_max` travel together or not at all — the
   server rejects a rating without its scale's maximum (Yelp's is 5).
   The review's *text* is never copied into the payload — the stars
   and the place are the taste signal; the member's words stay on
   Yelp unless the member adds them to a draft themselves.
4. Repeat on the bookmarks page with action `bookmarked`, no
   `rating`/`scale_max`.
5. Record every submitted alias's action + fingerprint, save state,
   report counts by kind, skips (non-food businesses), and any stop
   condition.

## The fallback (always available, zero gray)

If the session route is broken, blocked, or simply not worth it to
the member:

- **Manual pass**: the member reads their own Yelp reviews page and
  names the places and stars aloud (or pastes them); the agent turns
  each into the same payload by hand. Slow, honest, complete.
- **Data request**: the member can request their data from Yelp under
  its privacy policy; if a usable file arrives, the agent parses it
  with the same mapping.

The skill's scheduled form (below) uses the manual pass by default
unless the member has explicitly opted into session collection.

## Identity: ids, fingerprints, and who decides (phase 34)

The server is the only authority on identity. This skill's local state
is a cache that saves bandwidth — if it is lost, stale, or wrong, the
worst outcome is resubmitting things the server quietly recognizes.
Never treat local state as proof something was or was not proposed,
and never suppress a changed item because its id looks familiar: that
is exactly how changed taste used to vanish.

- **Every payload carries `source_item_id`** — the business alias — plus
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
- **No full snapshot from this skill.** A session read is never provably
  complete, so this skill never sends `full_snapshot` — a place missing
  from a partial page must not draft as a retraction. (If a complete
  data-request file ever arrives and the member opts in, that file's
  parse may carry one; the session route may not.)

## Scheduling (optional, member's choice)

Paste-ready cron brief — weekly or monthly (Yelp taste changes
slowly), the member's pick:

> **TasteBuds Yelp ingestion.** Run the tastebuds-ingest-yelp skill.
> If I have opted into session collection (member_acknowledged in
> ~/.tastebuds/ingest/yelp.json), collect my new reviews and
> bookmarks at the skill's pace limits, compare fingerprints, and
> submit new and changed items via ingest_propose (source_item_id on
> every payload; the server decides identity; never a full_snapshot
> from a session read). Stop instantly on any captcha, block,
> or login wall and tell me. If I have not opted in, remind me once
> that a manual pass is available and do nothing else. Never adopt a
> draft.

## Guardrails

- The member's Yelp password is never stored, typed, or handled by
  this skill. Session only, and only the session the member already
  has in their own browser.
- Personal scale means personal scale: the member's two pages, at
  reading pace. No business pages, no other members, no bulk anything.
- If Yelp's markup has changed and fields can't be read with
  confidence, stop and say so. A wrong star rating proposed as a
  draft is worse than no draft.
- Nothing collected here is shared with anyone; payloads go only to
  the member's own TasteBuds inbox via `ingest_propose`.
