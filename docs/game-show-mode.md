# Game-show mode — filling in your profile as a conversation

Filling in a taste profile shouldn't feel like a form. The game show is **hosted by Game Show Sam** — Sam himself, in the host's suit. In the web app he runs it in person; over MCP, your agent stages his show for you: one question at a time, in your own words, at whatever pace you like. Your agent deals the questions and takes your answers down — it is the stage manager, never the host, and neither is Pebble, the companion. There are **no points, no buzzer, and no way to lose** — the only prize is your friends actually knowing what you love. Whatever you don't get to is never a failure; it's just *still to go*, waiting for next time.

## How a show runs

1. **Open the show** — your agent calls `gameshow_start`. It gets Sam's framing to read you, and the *rundown*: every profile question, round by round — Enjoy, Eat & Drink, Do Together, Wish For, Show Up For Me, Know Before — marked with what you've already answered and what's still to go. Keep the `started_at` it returns; that's the show's start time.
2. **One question at a time** — `gameshow_next` deals the next still-to-go question (or a specific one, if you'd rather pick — revisiting a question you've already answered is always allowed, and the deal shows you what's stored now). Each question arrives with its *capture spec*: the shape a correct answer takes for that question.
3. **Answer in your own words** — `gameshow_answer` records it. It writes through exactly the same answer path as everything else in TasteBuds — same item model, same rules — plus the show's shape enforcement below.
4. **Close the show** — `gameshow_recap`, given the `started_at` from step 1, reads back what you answered during the show, grouped by round, plus what's still to go. With no start time, it returns your full profile rundown instead.

A show is **stateless** — the server keeps no session. The rundown is derived from your profile, and the recap from your answers' dates. You can pause mid-show, switch agents, come back next week: the still-to-go list is always just your profile, honestly read.

### Worked example: The game show over MCP — question, readback, confirmation, save

> Sample data: Marcus Bell is a sample persona and his answers were
> invented for the docs. Tool output is trimmed. Game Show Sam hosts
> the show; over MCP your agent is the stage manager — it deals the
> questions and takes the answers down.

**Marcus:** Run the game show with me. One question at a time, and read
each answer back before you save it.

**Agent** *(calls `gameshow_start` — it returns Sam's framing, the
rundown of every question marked answered or still to go, and a
`started_at` to close the show with later. Nothing about the session is
stored; the rundown is just Marcus's profile, honestly read)*

**Agent:** Sam's framing, as written: *"Welcome to the show! There are
no points, no buzzer, and no way to lose — the only prize is your
friends actually knowing what you love. … Answer in your own words.
Both sides count: what you love AND what you can't stand are equally
good answers. Skip anything, revisit anything, stop whenever — whatever
is left is just 'still to go' for next time."*

Eat & Drink still has questions to go. Dealing the next one.

*(calls `gameshow_next` with `section: "eat"`)*

```json
{
  "question_key": "foods",
  "section": "eat",
  "section_label": "Eat & Drink",
  "prompt": "Favorite foods",
  "type": "pills",
  "capture": {
    "shape": "taste",
    "answer_type": "pills",
    "capture": "both sides in one answer: the loves/likes AND the don'ts, as items",
    "valences": ["love", "like", "dislike", "no-go"]
  },
  "answered": false,
  "current_answer": null
}
```

**Agent:** **Favorite foods.** Both sides, per the capture spec — what
you love or like, and what you don't. Conditions are welcome and they
count: "only when…", "except when…".

**Marcus:** Ramen, I love it, but only when the broth is tonkotsu or
shoyu — and not the instant kind, that's a different food. I like
peaches in summer. And I can't stand runny eggs.

**Agent:** Before anything is saved, here's how I parsed that. A saved
answer has no undo, so check me:

- **ramen** — love; *only* when the broth is tonkotsu or shoyu; *except*
  when the format is instant
- **peaches** — like, in summer
- **runny eggs** — dislike

Two notes on my own work: "I can't stand" could be `dislike` or `no-go`
and I picked the gentler one — say the word if it's a no-go. And I
didn't add a rating to anything you didn't rate. Save it as read back?

**Marcus:** Runny eggs are a no-go. Otherwise yes, save it.

**Agent** *(calls `gameshow_answer` — only now, on the explicit
confirmation, with the correction in)*

```json
{
  "question_key": "foods",
  "items": [
    { "t": "ramen", "valence": "love",
      "mods": [
        { "kind": "only",   "facet": "broth",  "values": ["tonkotsu", "shoyu"] },
        { "kind": "except", "facet": "format", "values": ["instant"] }
      ] },
    { "t": "peaches", "valence": "like", "condition": "in summer" },
    { "t": "runny eggs", "valence": "no-go" }
  ]
}
```

**Agent:** Saved — ramen with both modifiers intact, so nobody's agent
will ever read it back as a plain "loves ramen" and hand you an instant
cup. Values inside one modifier are OR (tonkotsu *or* shoyu);
modifiers across the item are AND (and still not instant).

Next question, a different round, or shall I close the show with a recap
of what you answered and what's still to go?

### Sidebar: the shape is enforced, not suggested

Taste questions take both sides. **Show Up For Me** does not: care
answers are the member's own words, with no ratings and no conditions —
and a modifier *is* a condition. The capture spec says so up front, so a
well-behaved agent sends plain text. If an agent gets it wrong anyway and
submits a care answer as items carrying a modifier, the server refuses it
whole rather than quietly stripping the part it didn't like:

> Refused — nothing was stored. This is a Show Up For Me (care) question,
> and care answers are the member's own words — no ratings, no
> conditions, no modifiers. Resubmit as plain text, exactly what they
> said, without a modifier on an item.

"When I'm sick, what I want is…" doesn't take a love/like score, and the
show won't attach one. Refusals teach the correct shape; nothing is
stored on a refusal, and the right response is to fix the answer and
resubmit — never to argue with it.

## The three shapes

The section a question lives in decides what a correct answer looks like. The server enforces this — an out-of-shape answer is refused with an explanation, never quietly fixed.

- **Taste** (Enjoy, Eat & Drink, Do Together, Wish For): *both sides count.* One answer can carry what you love, what you like, **and** what you can't stand — each item with its own rating (love / like / dislike / no-go), its condition ("mustard — loved with pastrami, hated on turkey"), and its why. Conditions can also be structured **modifiers** (`mods`): only/except, by facet — "steak, only when the cut is ribeye or strip, except when the grade is choice." Values OR within a modifier, modifiers AND across the item, and the same word under different conditions is a different item, not a duplicate. Your agent records modifiers exactly as you state them and never flattens them into a plainer claim. A rating is stored only when you actually state it; the show never invents one for you.
- **Care** (Show Up For Me): *your own words only — no ratings.* "When I'm sick, what I want is…" doesn't take a love/like score, and the show won't attach one. A care answer submitted with a rating, a condition, or a modifier is refused, with the reason spelled out — a modifier is a condition, and care doesn't take conditions.
- **Boundaries** (Know Before): *plain statements.* A boundary is stated, not negotiated — "no surprise parties," plus a condition, structured modifiers, or a why if you have one. Ratings and sensory flags come only from the question's own presets; an invented rating is refused.

## Playing over text or messaging

In a chat surface (iMessage, SMS, any messaging thread) the show runs by message, under a stricter contract: one question per message, and before anything is saved your agent **reads the parsed answer back** and saves only on your explicit confirmation of that readback — a saved answer has no undo, so the readback is the safety net. Reactions (a thumbs-up, a tapback) can confirm a save but never *are* an answer: love and dislike come from your words only. The show is played one-to-one, never in a group thread. The full protocol is the `tastebuds-gameshow-text` skill.

## Try it

> "Run the TasteBuds game show with me. Start the show, deal me one question at a time, read each answer back before you save it, and take my answers down in my own words — both sides where both sides count."

> "What's still to go on my profile? Deal me the next question in Eat & Drink."

> "Recap the show: what did I answer today, and what's still to go?"

## Good to know

- The show only ever touches **your own** profile. There is no version of it that reads, deals, or answers anyone else's questions.
- Skipping is a complete move. An unanswered question simply stays on the still-to-go list — it is not shown to anyone as missing, because nobody else can see your rundown at all.
- "I don't have an opinion about that yet" is also a complete move. In the app that state settles quietly; over MCP there is no field for it, so your agent saves nothing, infers nothing, and doesn't keep asking.
- `gameshow_answer` is a **write** tool; the other three are reads. On the consent page they sit together in "The game show" group — tick the write only if you want your agent recording answers as you play.
