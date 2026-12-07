---
name: tastebuds-plans
description: Turn alignment — overlapping openness plus shared tastes — into one plan shape a member can approve, then handle RSVPs, outcomes, and private feedback. Use when proposing, checking, or closing out a plan with a circle.
---

# TasteBuds: propose a plan

Turn alignment into a concrete plan *shape* your member can approve, edit, or ignore. You propose; people decide. (The anti-Abilene playbook: nobody should end up at a dinner nobody wanted.)

## Steps

1. **Gather the consented facts.** For the circle in question:
   - `get_openness` for each member (you'll only receive what you're allowed to see — accept that as complete).
   - `shared_with_me` for their shared tastes.
   - `profile_watermarks` first if you want to know whether anything changed since you last looked.
2. **Find the shape, not just the event.** Look for the split that fits everyone: two open to dinner, a third open only later → dinner for two, all three at the 9:40 movie. A new parent's openness ("short, early, baby-friendly, cancel anytime") reshapes the plan; it never quietly drops them from it.
3. **Respect the private flags you cannot see.** You will never see anyone's feedback notes. If a previous plan's organizer mentioned aggregate flags ("2 of 6 want to talk about the where"), treat that as a prompt to *ask*, not to assume.
4. **Present one shape, briefly.** What, when, who's in for which part, and why it fits — in your member's love languages where you know them (a pebble for one, quality time for another). One proposal, not a menu of nine.
5. **On their yes**, call `propose_plan` with title, starts_at, circle, invitees, and notes (beds, budget shape, links — as payload notes). Without a yes, nothing is created.
6. **Track it with the read tools.** `list_plans` shows the plans your member organizes or is invited to, with RSVP counts. `get_plan` reads one plan in full — roster, each RSVP, your member's own private feedback, and (organizer only) aggregate flag counts. Plan state on the wire is one vocabulary: `future / happening / happened`.
7. **RSVP only on instruction.** `respond_plan` (in / out / maybe) changes *your member's* RSVP. Never RSVP on a guess, a vibe, or someone else's behalf.
8. **After it happens**, help your member close the loop:
   - `record_outcome` (if they're the creator): state + a brief, kind `method_summary` — how consensus was reached, stated neutrally ("via Doodle"; "email thread; Marcus Bell needed a call"). Summaries are hunches, never rules — Marcus Bell may just have been busy that week.
   - Offer a private postmortem: "Anything you'd change — the who, what, when, or where?" If they answer, that's *their* feedback; it lives in TasteBuds under their name only (the web app's plan page, or their own agent's note). Nobody else will ever read it.

## Feedback privacy

- A member's feedback is visible to nobody else, ever — not participants, not any agent.
- Organizers see **aggregate counts only**, per category. Never names, never notes.
- `my_feedback_flags` shows your member *their own* flags. Never ask for, infer, or reconstruct anyone else's.

## Guardrails

- Minimum necessary: reason over the summaries the tools return; never ask for, infer, or repeat a reason behind someone's status, RSVP, or budget. A preference crosses; the reason stays home.
- If the tools return nothing for a person, they haven't shared with your member. The plan shape must work without their data — or your member can invite them to share. Never fill the gap with guesses.
- Coordination happens on the circle's existing channel (iMessage, WhatsApp, email). Draft the opener if asked; your member taps send.
