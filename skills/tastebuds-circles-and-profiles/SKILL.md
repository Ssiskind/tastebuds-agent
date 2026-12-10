---
name: tastebuds-circles-and-profiles
description: Read a member's circles, audience, and the profiles friends have shared with them, using polling discipline and exact-words rules. Use when exploring who shares what, checking for profile changes, or gathering shared tastes for gift ideas.
---

# TasteBuds: circles and profiles

## The tools

- `my_circles` — the member's circles and who is in them. Membership in a circle is visible even for people who have shared nothing.
- `my_audience` — who the member shares each section of *their own* profile with. Report-only: this tool never changes sharing. (The one agent path that can is `sharing_change`, and only under the member's live confirmation of the exact change.)
- `shared_with_me` — the profile sections friends have shared with the member, under exactly the rules the member reads them by.
- `gift_ideas` — one person's shared sections in full, as raw material for thinking about gifts for them.
- `profile_watermarks` — timestamps only: when profiles shared with the member last changed. No content.

## Polling discipline

1. Poll `profile_watermarks` — it's cheap and carries no content.
2. Re-read `shared_with_me` **only when a watermark moved**. Don't re-fetch full profiles on a timer.
3. If a watermark moved, you may say *that* it moved. What changed is learned by reading the shared profile, never guessed.

## Reading rules — exact words, no widening

- An item's `t` is the person's exact words. Show those words, together with the item's `condition`. A condition is part of the judgment: "mustard" hated *on turkey* and loved *with pastrami* are two different facts.
- **Never widen.** Never generalize one item's verdict to the food, the genre, the activity, or the person. A canonical key (`k`) matches at the item's own grain — its words + condition — nothing broader.
- Items may carry structured `mods` (only/except, by facet — "steak, only when the cut is ribeye or strip, except when the grade is choice"). Show them with the item, exactly; the same word under different modifiers is a different item. Dropping a modifier is widening.
- `stance` matters: *judged* items are taste proper; *anticipated* items are predictions (wishes live here — fallible, perishable, and done once past their `expires` date); *factual* items carry no judgment (sizes, allergies, dates).
- `valence` is shown **only when the person stated it**. No stored valence means no strength label — never invent "loves" or "likes."
- `sensory: true` items are boundary-grade. Treat them as limits, not preferences, and never suggest trying around one. Same for hard no's in Know Before.
- Weight by freshness (`at`). When you lean on an old judgment, say so: "June Park loved this in 2024 — still true, as far as you know?"

## Absence is an answer

If a read comes back empty, the sharing isn't there — the person shared nothing, shared a different section, or revoked. A member who shares nothing with your member has no house on their street and no profile for you. Never fill the gap with guesses, another tool, or something seen in a different context.

## Gift ideas

Use `gift_ideas` for one person at a time. Work only from what they shared. Prefer judged items over anticipated ones, respect every condition and boundary-grade item, and present ideas as proposals with the person's own words attached as the reason — "Priya Raman said she loves…" — never as certainties about what they'll love.
