---
name: tastebuds-ingest-letterboxd
description: Propose TasteBuds drafts from the member's Letterboxd ratings, likes, and watchlist, parsed from Letterboxd's official data export — handed over by the member, or downloaded for them by their own agent with their explicit consent. Use when setting up or running Letterboxd taste ingestion, manually or as a scheduled job.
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

Wire format: `ingest_propose` takes `{ "proposals": [ ... ] }` — up to
50 payloads per call; each payload below is one element of that array.
`source`, `action`, and `subject_text` are required on every payload,
and the `action` strings below are exact — the server rejects any
other verb for that source, per item.

## What counts

| Letterboxd action | Counts? | Proposes |
|---|---|---|
| Rating (0.5–5★) | yes | `rated` → a **film instance** (`instance: {kind: "film"}`), valence by the band table: 5★ love · 4–4.5★ like · 3–3.5★ neutral (no valence) · ≤2.5★ dislike |
| Like (heart, no rating) | yes | `liked` → a film instance, valence `like` |
| Watchlist add | yes | `watchlisted` → `wishes_now`, stance anticipated, no valence |
| Watched / diary entry with no rating and no like | **no** | — |

Seeing a film is not judging it. A diary entry alone proposes
nothing.

A film is a specific work, so ratings and likes propose as media
instances, not category answers. The rare episode log is also a
`film` instance, with the series name as `parent_text`.

## The route (official export first; API only if the member has it)

**Primary: the member's own data export.** Letterboxd lets every
member download their data (Settings → Data → Export Your Data).
There are two ways to get that ZIP, and the choice is the member's —
both end at exactly the same export, the same parse, and the same
drafts:

1. **Member-provided ZIP (the default).** The member downloads the
   ZIP in their own browser and hands it to the harness. No sign-in,
   no credentials anywhere. This route always remains available, and
   it is the one to offer first and to fall back to.
2. **Agent-assisted export.** Some members would rather just ask:
   "log me into Letterboxd and download my export." With the member's
   **explicit request or consent in that conversation**, the member's
   own agent may do the fetching for them:
   - Open Letterboxd in a browser and sign the member in to their
     **own** account through the harness's secure login flow — a
     saved login or the harness's secure entry page. Credentials
     never travel through chat, are never asked for in chat, and are
     never stored by this skill; the agent and the skill never handle
     the password themselves. If the member offers a password in
     chat, decline it warmly and point them at the secure flow. If
     the harness has no browser or no secure login flow, do not
     improvise a scripted login — use the member-provided ZIP instead.
   - Navigate to Settings → Data → Export Your Data and request the
     export, then download the ZIP when Letterboxd offers it. That
     export request is the only action taken in the account: nothing
     else is clicked, rated, followed, or changed.
   - If Letterboxd queues the export or says it will arrive by email
     instead of downloading on the spot, say so plainly and stop
     there — do not keep refreshing or re-requesting. The member can
     hand over the ZIP when it arrives, or ask again later.
   - Then parse the ZIP exactly as in the manual route below. Same
     files, same payloads, same dedupe, drafts only, never adopt.
     How the ZIP arrived changes nothing downstream.

   Consent here is specific, not ambient. A member asking once, in
   one conversation, has consented to that fetch — not to future
   fetches, and not to a schedule. Each new setup needs its own
   explicit yes, and scheduled re-exports happen only if the member
   explicitly authorized that recurring sign-in (see Scheduling).
   Never assume consent from a past run, a saved login existing, or
   the member having set up ingestion at all.

Whichever route produced it, the export contains, among other files:

- `ratings.csv` — `Date, Name, Year, Letterboxd URI, Rating`
- `likes/films.csv` — `Date, Name, Year, Letterboxd URI`
- `watchlist.csv` — `Date, Name, Year, Letterboxd URI`

A run:

1. Read state: `~/.tastebuds/ingest/letterboxd.json`
   (`{ last_run_at, seen_ids }`; create empty on first run). The
   dedupe id for a film is its **Letterboxd URI** — stable across
   exports, which is what makes an export-based source delta-safe.
2. Get the export by the route the member chose: the ZIP they
   provided (ask them where it is), or — only on their explicit
   request or consent in this conversation, or under a recurring
   authorization they explicitly gave that schedule — the
   agent-assisted download above. Unzip it locally in the member's harness. The
   export holds more than this skill needs (reviews, lists, profile
   details); read only the three CSVs below and leave the rest
   untouched.
3. Parse `ratings.csv`. For each row whose URI is not in `seen_ids`,
   submit:

   ```json
   { "source": "letterboxd", "action": "rated",
     "subject_text": "<Name> (<Year>)",
     "rating": <Rating as a number>, "scale_max": 5,
     "source_url": "<Letterboxd URI>",
     "acted_at": "<Date>",
     "instance": { "kind": "film" } }
   ```

   `rating` and `scale_max` travel together or not at all — the
   server rejects a rating without its scale's maximum (Letterboxd's
   is 5). `subject_key` is omitted unless the harness can resolve the film
   to a TMDB id from a public catalog lookup the member approves —
   the export itself carries no TMDB id, and an unresolved key is
   better than an invented one.
4. Parse `likes/films.csv`. Skip any film already proposed as a
   rating in this run or present in `seen_ids` — **a rating outranks
   a like**; only unrated likes propose, as action `liked`, same
   payload minus `rating` and `scale_max`.
5. Parse `watchlist.csv`. Each new URI proposes as action
   `watchlisted` with no `rating`/`scale_max` and no `instance` — a want-to-see is
   an anticipation on `wishes_now`, not a judged instance.
6. Record every accepted URI in `seen_ids`, save state, and report
   counts and any refusals to the member.

**API variant:** if the member personally holds Letterboxd API access
(rare; it is partner-gated), the same three feeds exist as API lists
and the same payloads apply. The export remains the default — do not
send a member hunting for API keys they almost certainly cannot get.

## Scheduling (optional, member's choice)

By default the scheduled job is a *reminder plus a parse*: the job
asks for a fresh export only if the member wants one, and otherwise
parses the newest export file in the place the member keeps them.

Paste-ready cron brief — weekly or monthly, the member's pick:

> **TasteBuds Letterboxd ingestion.** Run the tastebuds-ingest-letterboxd
> skill on the newest Letterboxd export in <the folder the member
> named>: parse ratings.csv, likes/films.csv, and watchlist.csv,
> dedupe against ~/.tastebuds/ingest/letterboxd.json, and submit new
> items via ingest_propose. A rating outranks a like. Never adopt a
> draft. If no new export has appeared since the last run, do
> nothing and say so in one line.

**Scheduled agent-assisted re-exports** are also possible, but only
when the member has explicitly authorized that recurring sign-in —
in so many words, for that schedule. A one-off "download it for me,"
a saved login, or an existing manual schedule never adds up to that
authorization, and the member can withdraw it at any time, which
returns the job to reminder-plus-parse. When they do authorize it,
the brief says so out loud, so the consent travels with the job:

> **TasteBuds Letterboxd ingestion (agent-assisted, authorized by
> me).** I have authorized this recurring job to sign me in to my own
> Letterboxd account through my harness's secure login flow, request
> my data export at Settings → Data → Export Your Data, and download
> the ZIP — that export request is the only action it may take in my
> account. Then run the tastebuds-ingest-letterboxd skill on it: parse
> ratings.csv, likes/films.csv, and watchlist.csv, dedupe against
> ~/.tastebuds/ingest/letterboxd.json, and submit new items via
> ingest_propose. A rating outranks a like. Never adopt a draft. One
> export request per run; if Letterboxd queues or emails the export,
> or shows a block or challenge, stop and tell me instead of
> retrying.

## Guardrails

- **The member's own account, or no account.** Agent-assisted export
  signs in only to the member's own Letterboxd account, only on their
  explicit request or consent for that setup — a one-off yes for a
  one-off fetch, an explicit recurring authorization for a schedule.
  Never anyone else's account, never a friend's "public" data by this
  route, never on consent inferred from a past run. If the browser
  turns out to be signed in as someone else, stop and say so.
- **No password handling.** Sign-in goes through the harness's secure
  login flow (saved login or secure entry) and nowhere else.
  Credentials never appear in chat, and this skill stores no
  Letterboxd password, cookie, or session of its own. No secure flow
  in the harness means the manual ZIP, not a workaround.
- **Read-only in the account.** Requesting and downloading the export
  is the whole visit. Never change ratings, likes, reviews, lists,
  follows, settings, or the profile, and never wander the account
  reading things the export was not asked for.
- **The export is private member data.** The ZIP stays in the member's
  own harness — never uploaded, shared, or sent anywhere. The only
  thing that leaves is the draft payloads to TasteBuds, exactly as in
  the manual route. Keep or delete the ZIP afterward as the member
  prefers.
- **Letterboxd's terms and pace.** One export request per run, at
  human pace, within Letterboxd's terms and rate limits. If the
  export is queued or emailed, report that and wait. If a block,
  captcha, or other challenge appears, pause for the member to clear
  it themselves; if they don't, stop and report — never route around
  one, and never retry in a loop.
- **The manual ZIP always remains available.** Agent-assisted export
  is a convenience the member may ask for, never a requirement, never
  the only door. If anything about the assisted route is unavailable,
  unclear, or uncomfortable, offer the member-provided ZIP and carry
  on without fuss.
- If a CSV is missing a column or a row is malformed, skip the row
  and report it; never guess a rating.
- New actions only per export; re-proposing a changed rating happens
  only on a member-requested full re-sync.
