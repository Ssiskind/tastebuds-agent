# Game-show mode — filling in your profile as a conversation

Filling in a taste profile shouldn't feel like a form. The game show is **hosted by Game Show Sam** — Sam himself, in the host's suit. In the web app he runs it in person; over MCP, your agent stages his show for you: one question at a time, in your own words, at whatever pace you like. Your agent deals the questions and takes your answers down — it is the stage manager, never the host, and neither is Pebble, the companion. There are **no points, no buzzer, and no way to lose** — the only prize is your friends actually knowing what you love. Whatever you don't get to is never a failure; it's just *still to go*, waiting for next time.

## How a show runs

1. **Open the show** — your agent calls `gameshow_start`. It gets Sam's framing to read you, and the *rundown*: every profile question, round by round — Enjoy, Eat & Drink, Do Together, Wish For, Show Up For Me, Know Before — marked with what you've already answered and what's still to go. Keep the `started_at` it returns; that's the show's start time.
2. **One question at a time** — `gameshow_next` deals the next still-to-go question (or a specific one, if you'd rather pick — revisiting a question you've already answered is always allowed, and the deal shows you what's stored now). Each question arrives with its *capture spec*: the shape a correct answer takes for that question.
3. **Answer in your own words** — `gameshow_answer` records it. It writes through exactly the same answer path as everything else in TasteBuds — same item model, same rules — plus the show's shape enforcement below.
4. **Close the show** — `gameshow_recap`, given the `started_at` from step 1, reads back what you answered during the show, grouped by round, plus what's still to go. With no start time, it returns your full profile rundown instead.

A show is **stateless** — the server keeps no session. The rundown is derived from your profile, and the recap from your answers' dates. You can pause mid-show, switch agents, come back next week: the still-to-go list is always just your profile, honestly read.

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
