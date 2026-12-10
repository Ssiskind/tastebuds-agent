# Artifact spec: Plan card (v0)

A plan card is an **ephemeral view** a harness renders from live tool
data. It is not stored in TasteBuds; only decisions write back. Re-fetch
before rendering and before acting — a stale card must never act on old
data.

## Data

Fetch with the TasteBuds MCP tools: `list_plans` to find the plans
your person organizes or is invited to, then `get_plan` for the one
being rendered. Re-fetch with `get_plan` immediately before acting.

- The plan: id, title, starts_at, state (future / happening / happened),
  payload.notes, method_summary (after the fact). These three state
  values are the only state vocabulary on the wire; "Upcoming" and
  "Done" are display labels a renderer may substitute, never values to
  store, compare, or send back.
- Participants with RSVP (in / out / maybe / invited).
- The viewer's own RSVP, highlighted.
- Optionally, for the creator only: aggregate feedback flags per category
  (counts — the card must never contain feedback notes, because there is
  no tool that returns them; that is deliberate).

## Intent

"Show this plan so its people can see who's in, what's settled, and what
needs a decision — and let the viewer change their own RSVP."

## Actions (write back through tools, after re-fetching)

- **RSVP** → `respond_plan` (in / out / maybe).
- **Creator: mark state** → `record_outcome` (state, method_summary).

## Rendering guidance

- Lead with the human facts: title, when, who's in. State is a small
  badge, not the headline.
- Notes (payload) render as plain text under the roster.
- If starts_at is null, show "time not set yet" — a plan can be a shape
  before it's a schedule.
- On a shared or ambient screen, prefer the aggregate form: "Movie
  night — 4 in, 2 maybe" with no names, unless the viewer is alone with
  their own device. (Guidance, not governance: teach the judgment.)

## Theme hooks (skins)

A card is rendered in the **viewer's** theme, not the plan creator's.
Themes are the Winamp / AIM / MySpace lineage, done our way: a theme is
**declarative data** — a small JSON document of named tokens — stored as
the member's preference (`member_settings.theme`) and applied by
whatever renders the artifact. A theme is never code: no scripts, no
markup, no expressions, only values for these tokens. A renderer that
doesn't know a token ignores it; a member with no theme gets the
renderer's own defaults.

Tokens a skin may set for this card:

| Token | Meaning | Example values |
| --- | --- | --- |
| `palette.bg` | Card background | `"#1a1033"`, `"paper"` |
| `palette.surface` | Raised areas (roster, notes) | `"#2a1b52"` |
| `palette.text` | Primary text | `"#f5eeda"` |
| `palette.muted` | Secondary text (times, counts) | `"#b8a888"` |
| `palette.accent` | RSVP highlight, state badge | `"#7fd4a8"` |
| `font.feel` | Type personality, one of a small vocabulary | `"rounded"`, `"typewriter"`, `"clean"`, `"chunky"` |
| `texture` | Surface feel, one of a small vocabulary | `"flat"`, `"paper"`, `"gloss"`, `"denim"`, `"starfield"` |
| `density` | Breathing room | `"cozy"`, `"roomy"` |
| `badge.style` | How the state badge reads | `"pill"`, `"stamp"`, `"plain"` |

Rules that keep skins safe and shareable:

- **Data, never code.** If a value isn't a plain string/number from the
  vocabularies above (hex colors, or a named feel/texture), the renderer
  drops it. There is no way for a theme to run anything.
- **Skins are shareable and remixable like artifact specs** — through
  the same consent machinery as profile sections, fetched via MCP,
  carrying attribution ("remixed from June Park's"). A skin is a gift of
  taste, not an install: receiving one changes nothing until the member
  chooses it as their theme.
- **The text fallback is unthemed.** Plain text stays plain text;
  `font.feel` may be hinted in a caption, nothing more.
- Ambient/shared screens: the *room's* context wins over any one
  member's skin — a loud theme on a TV at a dinner party is a judgment
  call, and the guidance is the same as for names: consider who's in
  the room.

## Text fallback (required)

```
Movie night — Fri 9:40pm — Upcoming
In: June Park, Marcus Bell (2) · Maybe: Priya Raman
Notes: Dinner for June Park + Marcus Bell at 7; everyone at the movie.
Your RSVP: in  [reply: in / maybe / out]
```

Any harness that cannot render the card renders these five lines instead.

## The same plan, rendered

<img src="../assets/plan-card-named.svg" alt="A plan card for Movie night, Friday 9:40pm, marked Upcoming. In: June Park and Marcus Bell. Maybe: Priya Raman. Notes: dinner for June Park and Marcus Bell at 7; everyone at the movie. The viewer's RSVP is set to In, with Maybe and Out beside it. Sample data." width="440">

<img src="../assets/plan-card-aggregate.svg" alt="The same Movie night plan card in its shared-screen form: Friday 9:40pm, Upcoming, 2 in and 1 maybe — counts only, no names and no notes. Sample data." width="440">

*One plan, two forms (sample data, from this spec's own text fallback). Alone with your own device, the card leads with who's in and what's settled; on a shared or ambient screen it drops to counts. The notes go too — they name people. Rendered in the viewer's theme, here the spec's example tokens; 'Upcoming' is a display label for the wire state `future`, never a value to store.*
