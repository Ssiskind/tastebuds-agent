# Where can this live?

TasteBuds data is surface-agnostic. The same openness status, plan card,
or buddy list can live wherever your harness can put it. Most people
don't know this is possible yet — teaching it is part of the product.

## Surfaces people have actually imagined with us

- **Glasses and headphones, by voice.** Set your status while walking;
  hear "three of your circle are open to a movie tonight" while you're
  looking at a garden, not a screen. Pebble moments happen out in the
  world.
- **A phone card.** The plan card spec, rendered by your harness as a
  glanceable card: who's in, when, your RSVP one tap away.
- **A TV across the room.** The buddy list as an ambient display —
  aggregate form ("4 friends nearby are open to a movie") unless it's
  your own screen and your own room. Consider who's in the room before
  names go up.
- **A desktop app your harness builds for you.** "Make me a little window
  that shows my circles' away messages" is now a sentence a person can
  say, and get it.
- **A cyberdeck.** The millennial Palm Pilot / Cybiko, rebuilt custom:
  a small dedicated device that talks to TasteBuds over MCP and exists
  purely to keep you close to your people. People are building these
  out of single-board computers and spare parts.
- **A desk robot.** A Raspberry Pi, a speaker, and your harness walking
  you through the build: it announces aloud when someone in your circle
  adds a new favorite band. No engineering background required — the
  harness is the patient teacher standing next to you.

We ship none of these clients. We ship the data, the consent, and the
tools. The surfaces are member-built, and that's the point.

## The local path — right-sized compute

Nothing here requires a frontier model. The day-to-day agent work —
polling a watermark, diffing a profile, reading an away status aloud —
is deliberately small: TasteBuds tool outputs are small, flat JSON
designed for the smallest model that might call them.

So the happy path is:

1. Use a big harness (Muse, Claude, ChatGPT) to design and build your
   setup — that's the hard part, and it's occasional.
2. Run the daily rhythm on a small local model, on your own machine:
   cheaper, lower-power, more private, more yours.

Renting a supercomputer to notice that a friend added a favorite band is
the future we're *not* building. Individual inventors with local control
is the end-state this was designed for.
