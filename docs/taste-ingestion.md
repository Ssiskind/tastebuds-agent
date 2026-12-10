# Taste ingestion — your taste is already written down

You have been judging things for years, in public, one tap at a time:
the track you loved, the film you gave five stars, the restaurant you
reviewed after the good meal and the bad one. That record is yours,
and it is a head start on a TasteBuds profile — if, and only if, it
arrives the way everything else in TasteBuds arrives: **as proposals
you review, in your control, revocable like everything else.**

Ingestion is how it arrives. A small skill runs in *your* harness,
with *your* credentials, reads a source you already use, and submits
what it finds to your TasteBuds **ingestion inbox** as drafts, via
the `ingest_propose` tool. Nothing about your accounts on those
services ever transits TasteBuds servers — the skills talk to the
source; TasteBuds sees only the drafts you would see.

## Drafts, never answers

This is the whole principle, and it has no exceptions:

- An ingested draft is a **proposal**, like a recommendation from a
  friend. It is not your taste until you say it is.
- You review drafts in your inbox and adopt the ones that still ring
  true. A five-star rating from six years ago might be a stranger's
  opinion now — you are the only judge of that, which is rather the
  point of the exercise.
- Skills never adopt. No setting makes adoption automatic. If a
  skill, a schedule, or another member's agent offers to "just import
  everything," that is not this pack's behavior — decline it.

## What counts as taste

Not everything on those services is a judgment, and ingestion is
picky on purpose:

- **Stated judgments count.** Ratings, loves, likes, saves, follows,
  subscriptions, reviews, bookmarks — deliberate acts where you
  rendered a verdict.
- **Behavior does not.** Watch history, play counts, scrobbles: a
  view is not a judgment, and a play might be a song you skipped.
  These are never proposed.
- **Computed aggregates are quarantined — and not live yet.** Some
  services compute "top artists" from your behavior. The design lets
  two skills (Spotify, Last.fm) propose those, only if you turn that
  mode on, with drafts labeled **"observed, not stated"** so you
  always know which kind of claim you are looking at. The server does
  not accept the observed actions yet, so today those skills propose
  only what you deliberately judged, and say so if you ask for top
  items.

Per-work judgments become **media instances** — that specific song,
film, or video, with its parent work (the album, the channel) attached
— because loving one track is not the same claim as loving an artist.
Judgments about continuing things (an artist you follow, a restaurant
you reviewed) land on the matching profile question. Want-to-try lists
(a Letterboxd watchlist, Yelp bookmarks) become wishes, stated as
anticipations, with no invented enthusiasm.

The exact contract, the rating bands, and every source's mapping live
in [ingest-mapping.md](ingest-mapping.md) — one table set that the
skills and the server both follow.

## The five sources

| Source | Skill | Route | Honesty note |
|---|---|---|---|
| Last.fm | `tastebuds-ingest-lastfm` | Official API, your own key | The easy one. Loved tracks; scrobbles never. |
| Spotify | `tastebuds-ingest-spotify` | Official Web API, your own app + OAuth | Liked tracks, followed artists; top items designed as observed, not yet accepted. |
| Letterboxd | `tastebuds-ingest-letterboxd` | Your official data export (CSV) | No member API exists; the export is complete and yours. |
| YouTube | `tastebuds-ingest-youtube` | Official Data API, your own OAuth | Likes and subscriptions; watch history never. |
| Yelp | `tastebuds-ingest-yelp` | **No official route** | Session-based collection in your own browser, explicitly fragile and ToS-gray, at reading pace, with a manual fallback. The skill says all of this up front and asks your explicit go-ahead. |

Each skill can run once, by hand, whenever you like — and each ships
a paste-ready brief for a lightweight scheduled job (daily or weekly,
your choice) that proposes only what's new since the last run. A
small state file in your harness remembers what has already been
proposed, so re-running is always safe and never duplicates a draft.

## Credentials stay home

Every credential in this system — an API key, an OAuth refresh token,
a logged-in session — lives in your harness's secret store and is
used only against the service it belongs to. No skill file contains
a credential. Nothing is sent to TasteBuds except the draft payloads
themselves: a source, an action, a title, maybe a rating with its
scale's maximum, a link back, a date. If you revoke a source's credential, ingestion from it simply
stops; drafts already in your inbox are yours to keep or dismiss.

## Where drafts fit the rest of TasteBuds

Adopting a draft makes it an ordinary profile item — your words
(the draft shows the source's title; edit it into your own phrasing
if you like), in the matching section or as a media instance, shared
or not exactly as you choose everywhere else. Ingestion changes how
taste *arrives*. It changes nothing about how taste is *kept*: yours,
section by section, under your consent, in your words.
