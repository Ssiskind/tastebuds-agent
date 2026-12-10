# Rendering guidance — the placement map, as a recommendation

If your agent renders a member's answers — as a house, a card, a page, anything — TasteBuds publishes its placement map as guidance so you can follow the house's own conventions without reverse-engineering the web app.

**This guidance is explicitly non-binding.** Render a member's answers however you want, in whatever client you build. The map exists so every renderer starts from the same intentional defaults instead of improvising.

## The one invariant

Placement is a suggestion; two things are not:

- **Exact words.** Wherever answers are rendered, they are rendered in the owner's exact words, together with their conditions. A renderer may move the furniture; it may never change the words.
- **Consent by existence.** A renderer may only stock a view with answers the viewer was actually shared. If it wasn't shared with the viewer, it does not exist in their rendering — no placeholder, no silhouette, no "something is hidden here."

## The house conventions

| Answers | Home in the house |
| --- | --- |
| Favorite ice cream | In the **freezer** |
| Favorite restaurants | **Takeout menus** in the kitchen drawer |
| Favorite bars | **Matchbooks** |
| Favorite musicians | On the **record console**, and in the computer's music library |
| Favorite shows and movies | At the **TV** |
| Favorite board games and video games | On the **basement game shelf** |
| Emoji | **Fridge magnets** |
| Favorite colors | The **palette by the easel** — and colors also power the house's wallpaper, furniture, and palette choices |
| Favorite plants and flowers | In the **garden beds** |
| Boundaries and hard no's | **Lawn signs** — shown only to viewers who have permission to see that section |

The pattern behind the table: each kind of answer has one decided home — which place in the house, which container or surface, what treatment — and it is the same home no matter how many answers there are. Containers are the snoop grammar: a visitor who may see a section can open the containers holding that section's answers — wherever in the house they stand — and discover the taste inside, in the owner's words.

**Places, not section rooms.** A home is a *place* — kitchen, basement, attic, bathroom vanity — never a "section room." Sections (Enjoy, Eat & Drink, Do Together, Wish For, Show Up For Me, Know Before) are the consent unit and the questionnaire's grouping, nothing more: an answer's section says who may see it, not where it lives. Games are Enjoy and Do Together answers that live in the basement; scents are Enjoy answers on the bathroom vanity; wine is an Eat & Drink answer in the cellar. A renderer that groups answers by section and labels the groups as rooms will misplace all of them — group by the placement, and use sections only for consent.

<img src="../assets/house-placement-cross-section.svg" alt="A schematic house cross-section showing where answers live: ice cream in the freezer, emoji as fridge magnets, restaurants and bars as takeout menus and matchbooks, shows and movies at the TV, musicians on the record console, colors by the easel, scents on the bathroom vanity, games on the basement shelf, wine in the cellar, plants in garden beds, and boundaries as lawn signs only for viewers who may see that section. Sample diagram.">

*Places, not section rooms (sample diagram — schematic, not app art). The map is guidance a renderer may rearrange; exact words and consent by existence are not.*

## What a renderer may and may not do

- **May:** rearrange the house, choose a different visual language, build a surface that isn't a house at all (a card, a voice readout, an ambient display) — using the map as defaults where it fits.
- **May:** substitute display labels for plan states ("Upcoming" for `future`, "Done" for `happened`) — display only, never stored or sent back.
- **Never:** alter, paraphrase, or "improve" the owner's words; drop a condition; invent a strength label for an item that carries no valence; or render an answer to a viewer it wasn't shared with.

## Media instances and their links

Members also name favorite INSTANCES — one specific song, episode, film, book, channel, team — stored as items under `media:<kind>` answer keys, in the member's exact words, each with its own stance. An instance item may carry a `rel` — a typed link to a parent favorite: `part-of` (an episode of its show), `created-by` (a book by its author), `adaptation-of` (a film of its book), `plays` (a team of its sport). The parent's name rides in `rel.parent_t` and is shown as quiet context with the instance ("Pilot — Twin Peaks").

**Stance never travels along a link.** This is the no-widening rule applied to instances, and it is absolute:

- A `rel` is neutral structure, never an endorsement. Loving a book implies NOTHING about its film adaptation; hating a team says nothing about its sport; a loved episode does not make its show loved. Never infer, inherit, copy, or reconcile a stance across a link — not in rendering, not in summaries, not in matching.
- Never generate a recommendation across a link. "You love the book, so you'd love the film" is a forbidden pebble, however obvious it feels. Recommendations come from a member's own stated taste, never from a relative's.
- When linked favorites disagree, SURFACE the contrast in the member's own terms ("The film adaptation — not for them." on the book; "Loves the book." on the film). Do not smooth it, average it, or omit the inconvenient half. Agreement may be noted the same quiet way.
- Links are one-to-many: a parent may have several linked instances (the 1995 adaptation and the 2005), each judged on its own. Show the spread; never aggregate siblings into one stance. A distinguisher inside an instance's words (a year, "the BBC one") is part of its name — render it, never strip it.
- Ingested ratings for linked works import independently and are never reconciled with each other or with the member's stated stances.
