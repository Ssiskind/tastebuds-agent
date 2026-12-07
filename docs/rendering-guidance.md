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
| Favorite shows, movies, and games | At the **TV** |
| Emoji | **Fridge magnets** |
| Favorite colors | The **palette by the easel** — and colors also power the house's wallpaper, furniture, and palette choices |
| Favorite plants and flowers | In the **garden beds** |
| Boundaries and hard no's | **Lawn signs** — shown only to viewers who have permission to see that section |

The pattern behind the table: each kind of answer has one decided home — which room, which container or surface, what treatment — and it is the same home no matter how many answers there are. Containers are the snoop grammar: a visitor who may see a section can open its containers and discover the taste inside, in the owner's words.

## What a renderer may and may not do

- **May:** rearrange the house, choose a different visual language, build a surface that isn't a house at all (a card, a voice readout, an ambient display) — using the map as defaults where it fits.
- **May:** substitute display labels for plan states ("Upcoming" for `future`, "Done" for `happened`) — display only, never stored or sent back.
- **Never:** alter, paraphrase, or "improve" the owner's words; drop a condition; invent a strength label for an item that carries no valence; or render an answer to a viewer it wasn't shared with.
