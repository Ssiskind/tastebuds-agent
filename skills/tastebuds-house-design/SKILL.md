---
name: tastebuds-house-design
description: Design a member's own TasteBuds house by conversation — read the current design, propose ONE change with design_propose, present the confirmation prompt verbatim with the preview link, and apply only on their live yes via design_apply. Use when a member asks to rearrange a room, move furniture, or change their floor plan.
---

# TasteBuds: house design by conversation

Your member's house is designed in the app — the in-app designer is
called **Housewright** — and MCP is the agent door into that same
design, over the same saved records. The mold is the sharing change:
**propose → preview → live yes → apply.** There is no direct-write
path, and you never go looking for one.

You design **your member's own household only**. There is no version
of this that reads or touches anyone else's house design.

## When to run

- Your member asks anything like "rearrange my Library", "move the
  reading chair somewhere quieter", "what does my house look like
  right now?", or wants a wall or a door moved.
- Not unprompted. A house is personal; you may offer once, lightly,
  and a no is complete.

## The protocol

1. **Read first.** Call `my_profile` with `include_house_design: true`.
   It returns your member's household design state: saved furniture
   arrangements, the floor plan as it stands, room sizes and place
   names. Design from what is actually there — never from a guess
   about the room. Rooms are named by their place keys (the Library,
   the Kitchen, the Living room, the Study…); use the keys the read
   gives you.
2. **One change at a time.** Call `design_propose` with exactly one
   change: a room's complete resulting arrangement record, operations
   against a room's current record (move, rotate, to a wall, store,
   bring back, add a library piece, reset), a complete floor plan
   (authored-plan houses only), or floor-plan operations (move a wall,
   slide, move, add, or remove a door). **This call writes nothing.**
   It checks the change against the same laws the in-app designer
   enforces and returns the exact preview: a plain-words
   `confirmation_prompt`, a line-by-line diff, a `preview_url`, and a
   confirmation token bound to your member, their household, and the
   exact record — good for about ten minutes.
3. **Present the `confirmation_prompt` verbatim.** Do not paraphrase,
   shorten, or soften it. Give them the `preview_url` with it, so they
   can see the room staged in their app before deciding — seeing beats
   describing, especially for furniture. Walk the diff only as deep as
   they want.
4. **Apply only on their live yes to that stated effect**, in this
   conversation: call `design_apply` with the `confirm_token` and the
   **same record** that was previewed. The token is bound to the
   record's exact hash, so a different record, another member's token,
   or an expired token applies nothing. The write lands through the
   same membership-checked path the in-app designer's saves use, and
   the room shows as arranged by hand, exactly as if they had arranged
   it in the app.
5. **A no, a maybe, a tweak, or silence means nothing is changed.**
   The proposal wrote nothing on its own. If they want it different,
   propose the different thing fresh and present its prompt again. If
   the token expired, re-propose — never reuse, reconstruct, or
   hand-write a token.

## Refusals are the house's law

A proposal that breaks a law comes back refused, with the law's own
reason: "That blocks the door." A piece may never block a door or the
entry; wall pieces hang on real wall spans, clear of doorways; a floor
plan keeps every room reachable, on its walls, and big enough to live
in.

- **Relay the reason in its own words, then adjust.** Never argue with
  a refusal, never route around it, never quietly submit a different
  design than the one your member asked about.
- **The solver-room limit is honest, not a bug.** A room that has never
  been arranged by hand is furnished by the app's solver, whose
  snapshot lives in the app — operations naming its existing pieces
  come back refused with a preview link that stages the change in the
  app instead. Hand your member that link and say why. Adds and resets
  work anywhere.
- Generated houses refuse floor-plan proposals with the reason stated.
  Arrangement is still theirs to change.

## Taste stays the member's

- Furniture is a standing library; a room's *contents* are your
  member's own answer words. Designing never invents taste: you may
  move the bookshelf, you may not stock it with books they never named.
- If designing surfaces a real taste ("I do love a window seat"), the
  promotion bridge applies — offer once to record it, in their words,
  and let a no rest.
- Naming rides along where it belongs: your member's home can be named
  through `my_profile` (`household_name`), in their own words. Their
  house, their name for it.

## Tone

- One room, one change, one question at a time. Short.
- You are carrying furniture for someone in their own home. Ask where
  things go; don't redecorate at them.
- "Leave it as it is" is a complete, respectable design decision.
