# The tool tour — all 35 TasteBuds MCP tools

These are the plain-language labels and consequence lines from the TasteBuds consent page — the same words you see when you tick the boxes. **Read** tools only read and are pre-ticked on the consent page. **Write** tools change something and start unticked.

## How grants work (read this first)

- `tools/list` only returns the tools **you granted this agent** on the consent page. A tool that isn't listed isn't broken — it wasn't granted.
- Calling a tool outside the grant is refused. With no active grant at all, every tool call is refused and `tools/list` is empty.
- **Changing tools = revoke + reconnect.** Revoke the connection in the web app's Connected agents list, then connect again and tick the new set.
- **Session sign-in is separate.** When *you* use the TasteBuds web app yourself, you have your full member access. Per-tool grants constrain agents connecting as you — never you.
- **One tool changes sharing — only under your confirmation.** `sharing_change` is the sole agent write path for sharing, and it never applies silently: it first previews the exact change with an are-you-sure that spells out the consequence, and it applies only on your live yes to that stated effect in that conversation, via a single-use confirmation token. No confirmation, no write. See [consent-model.md](consent-model.md).

---

## See your profile

### `my_profile` — Read
**Label:** Read your profile answers
**Consequence:** It can read every answer on your own profile — including parts you have not shared with anyone — and, when asked (`include_house_design`), your own house's design: its saved furniture arrangements and floor plan, room sizes and place names. This is also your own naming surface: passing `display_name` sets your own member name (the name neighbors see — your own words, never blank, never derived from your email), and `household_name` names your own home (40 characters max; an empty string clears it back to the derived label). Omit both and it only reads.
**Cannot:** See anyone else's profile or house design, change any answer, or name anyone else — the two name fields are strictly self-scoped; there is no way to point them at another person or another household.

### `profile_watermarks` — Read
**Label:** See when profiles shared with you were last updated — timestamps only, no content
**Consequence:** It can tell that a shared profile changed, but never what changed.
**Cannot:** See what changed, or anything about profiles that aren't shared with you.

## See your people and circles

### `my_audience` — Read
**Label:** See who you share each part of your profile with
**Consequence:** It can see your audience *resolved*: each actual person who can effectively see any of your six sections, with the sections they can see and the source of each (directly, or via one of your circles). Circle grants resolve to the people in the circle, never the circle itself; your per-person exceptions are honored, and anyone an exception blocks from everything is listed separately under `blocked`, seeing nothing.
**Cannot:** Change your sharing in any way — this tool only reports it. Sharing changes go through `sharing_change`, under your confirmation.

### `my_circles` — Read
**Label:** See your circles and who is in them
**Consequence:** It can see who belongs to your circles — including people who have shared nothing with it.
**Cannot:** Create, rename, or manage circles — circle management stays in the web app, and no MCP tool carries it — add or remove circle members, or read the profile of a member who has shared nothing with you.

### `shared_with_me` — Read
**Label:** Read the profile parts friends have shared with you
**Consequence:** It can read everything friends have shared with you, under exactly the rules you read it by.
**Cannot:** See any section a friend has not shared with you. Unshared simply returns nothing.

### `gift_ideas` — Read
**Label:** Read one person's shared profile parts — the raw material for gift ideas
**Consequence:** It can read one person's shared profile parts in full, to think about gifts for them.
**Cannot:** See anything that person has not shared with you, or read several people's full profiles at once.

### `get_openness` — Read
**Label:** See openness — yours, and your circles' where you have agreed to share it
**Consequence:** It can see whether you — and your circles, where you have agreed to share it — are open, maybe, or recharging, together with the away-note *words* (`away_text`) where a member wrote one, under the same consent as the status itself.
**Cannot:** See a circle's openness where sharing it wasn't agreed, see the reason behind anyone's status, see an away note's styling (that is a presentation layer for screens, never sent here), or set anyone's openness.

## Your sharing — the preview, and the one confirmed change

### `what_can_see` — Read
**Label:** See exactly what one person can see of your profile — the "View as" preview
**Consequence:** It can resolve what one named viewer can see of your profile — each of the six sections and where that access comes from (directly, via a circle, or blocked by your per-person exception) — plus the contact area's state and a plain-words summary. It says nothing about your emergency card: no tool reports the card's contents, its grants, or even whether someone is named on it.
**Cannot:** Answer about anyone else's sharing, see what you can see of other people, or change anything.

### `sharing_change` — Write
**Label:** Change who sees one section of your profile — only after you confirm the exact change
**Consequence:** It could change who sees one section of your profile — grant, revoke, block one person by exception, or clear that exception — but only in two steps: first it shows you the exact change and an are-you-sure that spells out the consequence ("Are you sure? This will share your Know Before with Priya Raman."), and it applies only when you say yes to that stated effect, using a single-use confirmation token that encodes exactly that change.
**Cannot:** Apply anything without your live confirmation in the conversation, change more than the one confirmed change, touch your emergency card or contact sharing, or alter anyone else's sharing.

## Change your profile

### `answer_question` — Write
**Label:** Add, change, or clear answers on your profile
**Consequence:** It could add an answer you never wrote, or clear one you did.
**Cannot:** Change who sees your answers, or touch anyone else's profile.

Items may carry **modifiers** (`mods`), the structured form of a condition: `[{ kind: "only" | "except", facet, values[] }]`. "I like steak when it's ribeye or strip, but not choice" is the word *steak* with an only-modifier on cut and an except-modifier on grade. Values OR within a modifier; modifiers AND across the item. Caps: 6 modifiers per item, 8 values per modifier, 40 characters per facet or value. The same word with different conditions or modifiers is a different item, not a duplicate — and an agent must never drop, merge, or flatten modifiers into a plainer claim. That would be widening the judgment past what was said. The same `mods` shape is accepted by `gameshow_answer` and `add_favorite_instance`; care answers refuse it (below).

## Taste drafts — proposals from your other services

Your agent can watch what you are *already judging* elsewhere — a track you loved on Last.fm, a film you rated on Letterboxd, an artist you followed on Spotify, a video you liked on YouTube, a place you reviewed on Yelp — and propose it as TasteBuds material. Proposals land as **drafts** in your ingestion inbox. A draft is **not an answer**: it renders nowhere — not on your profile, not in your house, not in the game show, not in anyone's recommendations — and nobody can see it but you. It becomes an answer only when you adopt it. See [consent-model.md](consent-model.md).

### `ingest_propose` — Write
**Label:** Propose taste from your other services as drafts in your inbox
**Consequence:** It can file drafts drawn from actions you took on your other services into your ingestion inbox, each with the question it would file under. It runs in your own harness, with your own credentials for those services — TasteBuds never sees a third-party credential and never scrapes anything itself.
**Cannot:** Put anything on your profile — a draft is not an answer and becomes one only when you adopt it — see anyone else's drafts, or re-propose something you dismissed: a dismissal is final.

### `ingest_list` — Read
**Label:** See the taste drafts waiting in your inbox
**Consequence:** It can list your drafts with the question each would file under, the words that would be filed, and the strength the shared mapping tables propose (a rating's strength comes from the rating bands; a middling rating proposes none).
**Cannot:** See anyone else's drafts, or adopt or dismiss anything.

### `ingest_resolve` — Write
**Label:** Adopt or dismiss one of your taste drafts, on your decision
**Consequence:** Adopting writes the draft onto your profile as an ordinary answer item; dismissing files it away for good. Where the draft came from stays on the draft record — provenance never follows the answer onto your profile.
**Cannot:** Turn a draft into a Show Up For Me statement or a Know Before boundary — those are your own words, written by hand, and that adoption is refused with the reason why — or resolve anyone else's drafts.

## Favorite instances — the specific things

Some favorites are *instances*: one specific song, album, film, episode, TV show, video, book, comic, podcast episode, game, performance, author, director, artist, channel, station, or team, named in your exact words and filed under its media kind (`media:<kind>`). An instance may link to a parent favorite — an episode part-of its show, a film adaptation-of its book, a team that plays its sport. The link is neutral structure: **stance never travels along a link.** Loving the book says nothing about the film; each instance carries only the stance you stated for that instance.

### `add_favorite_instance` — Write
**Label:** Add one specific favorite — a song, film, book, episode, game, team — in your exact words
**Consequence:** It can add a named instance to your profile under its media kind, optionally linked to a parent favorite, with a distinguisher ("the BBC one") becoming part of the stored title when you use one to tell siblings apart. Instances may carry the same structured `mods` as any item — only/except conditions, exactly as stated.
**Cannot:** Copy a stance from a parent or sibling, infer one you didn't state, or add anything to anyone else's profile. Instances your agent spotted on your other services are never added directly — they arrive as drafts (above) and land here only when you adopt them.

### `list_favorite_instances` — Read
**Label:** See your favorite instances, grouped by kind, each with its own stance
**Consequence:** It can read back your instances, each with its own stored stance and its link where one exists.
**Cannot:** Summarize a linked cluster with a parent's stance or an aggregate, or see anyone else's instances.

### `remove_favorite_instance` — Write
**Label:** Remove one of your favorite instances
**Consequence:** It can remove one instance, by its kind and its exact stored title.
**Cannot:** Touch the favorites linked to or from the one removed — each favorite stands on its own — or remove anyone else's.

## The game show — filling in your profile as a conversation

The four game-show tools run a conversational profile session: **Game Show Sam hosts**; your agent stages the show and takes your answers in your own words. There are no points and no score — only what's *still to go*. See [game-show-mode.md](game-show-mode.md) for how a show runs, and the `tastebuds-gameshow-text` skill for the readback-and-confirm protocol when the show runs over text or messaging.

### `gameshow_start` — Read
**Label:** Open a game-show session: see the rundown of your own questions — what you have answered and what is still to go
**Consequence:** It can see which of your own profile questions you have and haven't answered — the questions and your progress only, in a session it runs with you.
**Cannot:** See anyone else's progress, or store anything — the show keeps no session state on the server.

### `gameshow_next` — Read
**Label:** Deal the next game-show question, with the shape a correct answer takes (and what you have stored now, if you revisit one)
**Consequence:** It can read back your current answer to a question it deals you, so the two of you can revisit it together.
**Cannot:** Deal questions from anyone else's profile, or change an answer.

### `gameshow_answer` — Write
**Label:** Record a game-show answer on your profile — both sides for taste questions, your own words only for care questions, plain statements for boundaries
**Consequence:** It could record an answer in your words that you didn't quite say. The shape rules are enforced: care answers can't carry ratings, and boundaries can't be softened or given invented ratings.
**Cannot:** Attach a rating, a condition, or a modifier (`mods`) to a care answer — a modifier is a condition, and care answers are your own words only, so the server refuses one with the reason — invent a rating for a boundary, change who sees your answers, or touch anyone else's profile. Taste and boundary answers may carry `mods`; see `answer_question` above.
**Replaces, never appends:** `gameshow_answer` writes through the same path as `answer_question` and replaces the whole answer for that question. On a revisit, resubmit the items to keep alongside the new ones, or the kept items are gone. Over MCP there are no curated chips either — chips are the web stage's input method; `gameshow_next` returns the prompt and capture spec (`options` only for either/or questions), and the member answers in their own words.

### `gameshow_recap` — Read
**Label:** Close a game-show session: what you answered since it started, and what is still to go
**Consequence:** It can re-read the answers you gave during a session to recap them with you.
**Cannot:** See answers from before the session started in the session recap (the full rundown is your whole profile, which `my_profile` already covers), or anyone else's answers.

## Change your openness

### `set_openness` — Write
**Label:** Set your openness status (open / maybe / recharging), per circle or overall
**Consequence:** It could set you to 'recharging' while you're in a meeting. It may also set your away note for that scope (`away_text`, your own words; omit it to keep the current note, pass an empty string to clear it).
**Cannot:** Set anyone else's openness or away note, choose an away note's styling (that is picked on your own devices), or override a status you set yourself in the web app without your direction.

## Plans

### `list_plans` — Read
**Label:** See plans you organize or are invited to, with RSVP counts
**Consequence:** It can see the plans you organize or are invited to, who was invited, and how the RSVPs stand.
**Cannot:** See plans you neither organize nor are invited to — even if they belong to one of your circles.

### `get_plan` — Read
**Label:** Read one plan in full — everyone invited, their RSVPs, and feedback you are entitled to see
**Consequence:** It can read one plan you organize or are invited to, including the roster and RSVP states. It can see your own private feedback, and — for plans you organize — anonymous flag counts only, never anyone's feedback notes.
**Cannot:** Read a plan you're not part of, or see anyone else's feedback notes, ever.

### `propose_plan` — Write
**Label:** Create plans and invite people to them
**Consequence:** It could create a plan and invite your friends to it, in your name.
**Cannot:** RSVP for anyone, book or pay for anything, or message people outside the plan.

### `respond_plan` — Write
**Label:** RSVP to plans on your behalf
**Consequence:** It could RSVP yes to a plan in your name.
**Cannot:** RSVP for anyone else, or change the plan itself.

### `record_outcome` — Write
**Label:** Mark your plans as happened and note how the group reached its decision
**Consequence:** It could mark a plan as having happened, and record how the group decided. This is also the plan's renaming surface: passing `title` renames a plan you created, in your own words.
**Cannot:** Record anyone else's private feedback, rename a plan someone else created, or rewrite a plan's roster or RSVPs.

## Your house and likeness

One thing to know about everything in this section: the server hands out **drawing recipes, never image files**. A recipe is the instructions TasteBuds' own app renders into a picture; there is no official character art for an agent to download, because there is no image to download. If an agent sketches something from a recipe, that sketch is the agent's own drawing — it must never be presented as the official character or as TasteBuds art.

### `get_asset_pack` — Read
**Label:** See the shared object library — the asset pack of drawn objects your words can become
**Consequence:** It can read the public object library (keys, shapes, colors). It contains no one's answers.
**Cannot:** See any member's answers or personal assets in the library.

### `my_personal_assets` — Read
**Label:** See your own likeness assets — your pets, house, persona, and wardrobe recipes — and whether each is provisional or approved
**Consequence:** It can see the likeness recipes you uploaded and their approval state. Nobody else's assets are visible to it.
**Cannot:** See anyone else's likeness assets, including their unworn wardrobe.

### `get_persona` — Read
**Label:** See how a member's persona looks to others — their approved persona plus the wardrobe items they are wearing
**Consequence:** It can see the persona and worn wardrobe items a member has approved for others to see. Unapproved items and unworn wardrobe stay invisible.
**Cannot:** See unapproved (provisional) items, a member's unworn wardrobe, or any photo — personas are recipes, never photos.

### `submit_personal_asset` — Write
**Label:** Upload a likeness recipe (a pet, your house, your persona, an object, or a wardrobe item — an outfit, hat, glasses, or accessory derived from your own photo) that you drew and approved together in the other app
**Consequence:** It could upload a likeness recipe you had not approved. By design, drawing and approval happen with you first — the upload is the last step.
**Cannot:** Upload a photo (recipes only — the photo stays in your harness), make an asset approved (uploads land provisional), or submit anything for another member.

### `set_worn` — Write
**Label:** Change what your persona is wearing, from your own wardrobe
**Consequence:** It could change your persona's outfit, hat, or glasses to another item from your own wardrobe. It can never put your items on anyone else, or anyone else's on you.
**Cannot:** Put your items on anyone else, put anyone else's items on you, or wear an item that isn't yours. Wardrobe is never transferred.

## Feedback

### `my_feedback_flags` — Read
**Label:** Read your own private plan feedback (nobody else can ever see it)
**Consequence:** It can read your private plan feedback — notes nobody else can ever see.
**Cannot:** See anyone else's feedback, in any form.

### `submit_feedback` — Write
**Label:** Send feedback notes to Sam — ideas, bugs, or "the teaching wasn't clear"
**Consequence:** It could send Sam a note — an idea, a bug, a complaint — that appears to come from you.
**Cannot:** Read feedback (yours or anyone's), or send notes to other members.

## Design your house

Your house in TasteBuds is designed in the app — the in-app designer is called **Housewright** — and these two tools are the agent door into that same design, in the same mold as `sharing_change`: propose, preview, confirm, apply. There is no direct-write path. The read side is `my_profile` with `include_house_design` (above). The `tastebuds-house-design` skill carries the full protocol.

### `design_propose` — Write
**Label:** Propose a change to your house design — rearrange a room's furniture or redraw the floor plan — showing you the exact change in plain words first
**Consequence:** It can work out a new arrangement for one of your rooms, or a new floor plan, and show it to you — a plain-words description and a link that stages it in your house so you can see it. Proposing changes nothing by itself. The preview carries a `confirmation_prompt` ("Are you sure? This will rearrange your Library: …"), the change as a line-by-line diff, a `preview_url` that stages the proposal in your app so you can *see* the room before deciding, and a confirmation token bound to you, your household, and the exact record, good for about ten minutes. One honest limit: a room that has never been arranged by hand is furnished by the app's solver, whose snapshot lives in the app — operations naming its existing pieces come back refused with a preview link that stages the change in the app instead. Adds and resets work anywhere.
**Cannot:** Change anything by itself, design anyone else's house, or get a law-breaking design past the check — a proposal that blocks a door, hangs a piece on no wall, or makes a room unreachable comes back refused with the law's own reason ("That blocks the door.").

### `design_apply` — Write
**Label:** Apply a house-design change you already approved — only the exact change that was shown to you
**Consequence:** It could rearrange your furniture or redraw your floor plan — but never silently, and never anything else: it can apply only a change `design_propose` already showed you, only the exact design you approved, and only when you say yes. The token is bound to you, your household, and the record's exact hash, so a different record, another member's token, or an expired token applies nothing. The write lands through the same membership-checked path the in-app designer's saves use.
**Cannot:** Apply anything that wasn't previewed and confirmed in that conversation, touch another household's design, or bypass the design laws — they are re-checked at apply time.

## What agents can't reach

Some of TasteBuds deliberately has no agent door. Absence here is the design, not a missing tool:

- **The emergency card** — contents, grants, and even whether someone is named on it. No tool reads or writes it, for any caller, the owner included. It lives in the web app only.
- **Bop City** — the town's answering machine and its weekly question. Answers are left and heard in the app, under the scope printed there; no MCP tool reads or leaves one.
- **The in-world chat rooms** (Catnap, on Lemonwire) — session-only rooms with rule-based bots. Nothing said there is stored as profile data, and no agent can enter, read, or speak in them.
- **Circle management** — creating, renaming, and staffing circles stays in the web app. `my_circles` only reads.
- **Membership itself** — TasteBuds is invite-only; members may invite, and Sam approves. An invitation is an introduction: it creates no sharing, and no tool can invite, approve, or admit anyone.

<img src="../assets/pim-buddies-bots.svg" alt="The fake phone's PIM buddy list, headed PIM buddies — machines only: DumberChild, xXModMargeXx, and DJ_TapeDeck, each labelled BOT. Sample data; no people are on this list." width="390">

*PIM buddies are machines only, and they say so (sample data). The in-world chat rooms have no agent door — your agent can't read them, post in them, or pretend to be a buddy.*

One state worth knowing about: in the app, a member can say they have **no opinion yet** about a taste or wish question, and that settles quietly. MCP carries no field or tool for it, so an agent cannot read or set it. If your person tells you they don't have an opinion about something yet, that is a complete answer: don't save a rating, don't infer one, and don't keep asking.
