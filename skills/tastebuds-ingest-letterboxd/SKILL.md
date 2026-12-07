---
name: tastebuds-ingest-letterboxd
description: Propose TasteBuds drafts from the member's Letterboxd ratings, likes, and watchlist, parsed from Letterboxd's official data export. Use when setting up or running Letterboxd taste ingestion, manually or as a scheduled job.
---

# TasteBuds ingestion: Letterboxd

Letterboxd is where film taste is already written down: star ratings,
hearts, and a watchlist. There is no general member API — but
Letterboxd's **official data export** is complete and member-owned,
so this skill parses the export. It turns new ratings, likes, and
watchlist adds into TasteBuds **drafts** via `ingest_propose`. Drafts
are proposals in the member's inbox — never answers. This skill never
adopts one.

The shared contract and mapping tables live in
`docs/ingest-mapping.md` (machine-readable: `docs/ingest-mapping.json`).
They win over anything summarized here.

## What counts

| Letterboxd action | Counts? | Proposes |
|---|---|---|
| Rating (0.5–5★) | yes | `rate` → a **film instance** (`instance: {kind: "film"}`), valence by the band table: 5★ love · 4–4.5★ like · 3–3.5★ neutral (no valence) · ≤2.5★ dislike |
| Like (heart, no rating) | yes | `like` → a film instance, valence `like` |
| Watchlist add | yes | `watchlist` → `wishes_now`, stance anticipated, no valence |
| Watched / diary entry with no rating and no like | **no** | — |

Seeing a film is not judging it. A diary entry alone proposes
nothing.

A film is a specific work, so ratings and likes propose as media
instances, not category answers. The rare episode log is also a
`film` instance, with the series name as `parent_text`.

## The route (official export first; API only if the member has it)

**Primary: the member's own data export.** Letterboxd lets every
member download their data (Settings → Data → Export Your Data). The
member downloads the ZIP in their browser and hands it to the harness
— no credentials are stored anywhere for this source.

The export contains, among other files:

- `ratings.csv` — `Date, Name, Year, Letterboxd URI, Rating`
- `likes/films.csv` — `Date, Name, Year, Letterboxd URI`
- `watchlist.csv` — `Date, Name, Year, Letterboxd URI`

A run:

1. Read state: `~/.tastebuds/ingest/letterboxd.json`
   (`{ last_run_at, seen_ids }`; create empty on first run). The
   dedupe id for a film is its **Letterboxd URI** — stable across
   exports, which is what makes an export-based source delta-safe.
2. Unzip the export the member provided (ask them where it is; never
   go fetch it from their account — there is nothing to log into).
3. Parse `ratings.csv`. For each row whose URI is not in `seen_ids`,
   submit:

   ```json
   { "source": "letterboxd", "action": "rate",
     "subject_text": "<Name> (<Year>)",
     "rating": <Rating as a number>,
     "source_url": "<Letterboxd URI>",
     "acted_at": "<Date>",
     "instance": { "kind": "film" } }
   ```

   `subject_key` is omitted unless the harness can resolve the film
   to a TMDB id from a public catalog lookup the member approves —
   the export itself carries no TMDB id, and an unresolved key is
   better than an invented one.
4. Parse `likes/films.csv`. Skip any film already proposed as a
   rating in this run or present in `seen_ids` — **a rating outranks
   a like**; only unrated likes propose, as action `like`, same
   payload minus `rating`.
5. Parse `watchlist.csv`. Each new URI proposes as action
   `watchlist` with no `rating` and no `instance` — a want-to-see is
   an anticipation on `wishes_now`, not a judged instance.
6. Record every accepted URI in `seen_ids`, save state, and report
   counts and any refusals to the member.

**API variant:** if the member personally holds Letterboxd API access
(rare; it is partner-gated), the same three feeds exist as API lists
and the same payloads apply. The export remains the default — do not
send a member hunting for API keys they almost certainly cannot get.

## Scheduling (optional, member's choice)

An export is a manual artifact, so the scheduled job is a *reminder
plus a parse*: the job asks for a fresh export only if the member
wants one, and otherwise parses the newest export file in the place
the member keeps them.

Paste-ready cron brief — weekly or monthly, the member's pick:

> **TasteBuds Letterboxd ingestion.** Run the tastebuds-ingest-letterboxd
> skill on the newest Letterboxd export in <the folder the member
> named>: parse ratings.csv, likes/films.csv, and watchlist.csv,
> dedupe against ~/.tastebuds/ingest/letterboxd.json, and submit new
> items via ingest_propose. A rating outranks a like. Never adopt a
> draft. If no new export has appeared since the last run, do
> nothing and say so in one line.

## Guardrails

- The export is the member's data, downloaded by the member. This
  skill stores no Letterboxd password and never logs into Letterboxd.
- If a CSV is missing a column or a row is malformed, skip the row
  and report it; never guess a rating.
- New actions only per export; re-proposing a changed rating happens
  only on a member-requested full re-sync.
