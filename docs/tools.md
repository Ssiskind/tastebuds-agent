# The tool tour — all 27 TasteBuds MCP tools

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
**Consequence:** It can read every answer on your own profile — including parts you have not shared with anyone.
**Cannot:** See anyone else's profile, or change any answer.

### `profile_watermarks` — Read
**Label:** See when profiles shared with you were last updated — timestamps only, no content
**Consequence:** It can tell that a shared profile changed, but never what changed.
**Cannot:** See what changed, or anything about profiles that aren't shared with you.

## See your people and circles

### `my_audience` — Read
**Label:** See who you share each part of your profile with
**Consequence:** It can see the names of everyone you share each part of your profile with.
**Cannot:** Change your sharing in any way — this tool only reports it. Sharing changes go through `sharing_change`, under your confirmation.

### `my_circles` — Read
**Label:** See your circles and who is in them
**Consequence:** It can see who belongs to your circles — including people who have shared nothing with it.
**Cannot:** Add or remove circle members, or read the profile of a member who has shared nothing with you.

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
**Consequence:** It can see whether you — and your circles, where you have agreed to share it — are open, maybe, or recharging.
**Cannot:** See a circle's openness where sharing it wasn't agreed, see the reason behind anyone's status, or set anyone's openness.

## Your sharing — the preview, and the one confirmed change

### `what_can_see` — Read
**Label:** See exactly what one person can see of your profile — the "View as" preview
**Consequence:** It can resolve what one named viewer can see of your profile — each of the six sections and where that access comes from (directly, via a circle, or blocked by your per-person exception) — plus whether that viewer is named on your emergency card. Never the card's contents.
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
**Cannot:** Attach a rating to a care answer, invent a rating for a boundary, change who sees your answers, or touch anyone else's profile.

### `gameshow_recap` — Read
**Label:** Close a game-show session: what you answered since it started, and what is still to go
**Consequence:** It can re-read the answers you gave during a session to recap them with you.
**Cannot:** See answers from before the session started in the session recap (the full rundown is your whole profile, which `my_profile` already covers), or anyone else's answers.

## Change your openness

### `set_openness` — Write
**Label:** Set your openness status (open / maybe / recharging), per circle or overall
**Consequence:** It could set you to 'recharging' while you're in a meeting.
**Cannot:** Set anyone else's openness, or override a status you set yourself in the web app without your direction.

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
**Consequence:** It could mark a plan as having happened, and record how the group decided.
**Cannot:** Record anyone else's private feedback, or rewrite a plan's roster or RSVPs.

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
