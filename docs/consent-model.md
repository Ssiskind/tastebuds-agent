# The TasteBuds consent model, plainly

## Your agent acts as you

An agent connected to your account calls the tools **as you**, under your identity. It sees only what you see, and the database enforces the same sharing rules on its calls as on yours in the web app. There is no agent back door and no elevated view.

Membership itself is human-gated: TasteBuds is **invite-only; members may invite, and Sam approves** every member personally. An invitation is an introduction, nothing more — it creates no sharing rows, grants the inviter no view of the new member, and no agent tool can invite, approve, or admit anyone.

## Section-level sharing

Every profile has six sections:

- **Enjoy**
- **Eat & Drink**
- **Do Together**
- **Wish For**
- **Show Up For Me**
- **Know Before**

You share each section separately, with a person or with a circle. Someone may see your Eat & Drink and nothing else. Sharing is set in the web app, the in-world devices, or — since Sam's 2026-12-07 ruling — through your own agent under the confirmation protocol below. An agent can tell you what your current sharing looks like (`my_audience`) and answer "what can <person> see about me?" (`what_can_see`).

Effective access resolves as the union of direct grants and every circle the person is in, minus any per-person exception — **deny beats grant**, so an exception blocks a section even when a circle would share it. The per-person view prints the result and its source on every line.

<img src="../assets/sharing-per-person-priya.png" alt="The Sharing page for Priya Raman, priya@example.com, with the reason printed on every line: Enjoy, Eat and Drink, and Do Together on via Friends; Wish For off, blocked by your exception, differing from the circle default; Show Up For Me on, direct; Know Before not shared. Sample data." width="720">

*One person, six sections, the reason on every line (sample data; priya@example.com is fictional). Wish For would come via the Friends circle, but a per-person exception blocks it — deny beats grant. A switch off is a revoke, and it takes effect immediately.*

## Privacy as absence

Sharing is enforced by existence, not by redaction. If a member shares nothing with you, they have **no house at all on your street** — there is nothing to knock on. The same rule applies to agents: what isn't shared simply returns nothing. An empty or refused tool result means the consent isn't there. It is never an invitation to work around it with another tool, a guess, or something seen in a different context.

## The preview, and changing sharing through your agent

Two tools carry the sharing surface into your agent (see the
`tastebuds-sharing-review` skill for the guided walk):

- **`what_can_see({ viewer })`** — the MCP form of the "View as"
  preview. Caller-scoped and read-only: it resolves what one viewer
  can see of **your** profile — each of the six sections with its
  source (`direct`, `via:<circle name>`, `blocked` by your per-person
  exception, or `none`), and the contact area's state — plus a
  plain-words summary. It says nothing about your emergency card:
  not its contents, not its grants, not even whether the viewer is
  named on it.
  It can only ever answer about the caller's own graph.
- **`sharing_change`** — the one agent write path for sharing, under
  Sam's confirmation protocol (ruled 2026-12-07). Called without a
  token it only previews: the exact change, the resulting effective
  access, and a `confirmation_prompt` that spells out the consequence
  in plain words — "Are you sure? This will share your Know Before
  with Priya Raman." Your agent presents that prompt verbatim and
  applies the change — by calling back with the single-use
  confirmation token — **only on your live yes to that stated effect**
  in that conversation. No confirmation, no write; the confirmation
  covers exactly what was shown, and the applied change is exactly
  the encoded one. Effect flips on a share row are delete + insert
  (the data layer has no update path for them), which changes nothing
  about the semantics: a revoke or a block still takes effect on the
  very next read.

### Worked example: Changing sharing through your agent — preview, verbatim prompt, live yes

> Sample data: Priya Raman is a sample persona. Tool output is trimmed —
> the real result also carries the viewer's email and a single-use
> confirmation token, neither of which is shown here.

**You:** Priya should be able to see my Know Before. Can you set that up?

**Agent** *(calls `sharing_change` with no token — this call writes
nothing; it only previews)*

```json
{
  "applied": false,
  "confirmation_required": true,
  "confirmation_prompt": "Are you sure? This will share your Know Before with Priya Raman.",
  "change": { "viewer_name": "Priya Raman", "section": "know",
              "section_name": "Know Before", "action": "grant" },
  "before": { "visible": false, "source": "none" },
  "resulting_access": [
    { "section": "enjoy", "name": "Enjoy",          "visible": true,  "source": "direct" },
    { "section": "eat",   "name": "Eat & Drink",    "visible": true,  "source": "via:Close friends" },
    { "section": "do",    "name": "Do Together",    "visible": true,  "source": "via:Close friends" },
    { "section": "wish",  "name": "Wish For",       "visible": true,  "source": "direct" },
    { "section": "care",  "name": "Show Up For Me", "visible": false, "source": "none" },
    { "section": "know",  "name": "Know Before",    "visible": true,  "source": "direct" }
  ]
}
```

**Agent:** Nothing has changed yet — that was a preview. Here's exactly
what it would do. Priya can already see your Enjoy and Wish For
directly, and your Eat & Drink and Do Together through the Close
friends circle. She can't see Show Up For Me or Know Before. This change
touches one section only: afterwards she'd see five of your six
sections, with Show Up For Me still not shared with her.

Are you sure? This will share your Know Before with Priya Raman.

**You:** Yes.

**Agent** *(calls `sharing_change` again with only the confirmation
token from the preview — the token encodes that one change for that one
caller and expires in about ten minutes, so nothing else can ride
along)*

```json
{
  "applied": true,
  "change": { "viewer_name": "Priya Raman", "section": "know",
              "section_name": "Know Before", "action": "grant" },
  "summary": "Priya Raman can see 5 of your six sections — everything except Show Up For Me."
}
```

**Agent:** Done, and it took effect on the very next read — there's no
cache window where the old access still works. Priya Raman can see 5 of
your six sections — everything except Show Up For Me.

*A no, a maybe, or silence would have changed nothing. The yes has to be
live, in this conversation, to that stated effect — a yes to something
else is not a yes to this change. And the preview says nothing about
the emergency card: not its contents, not who is named on it, not even
whether one exists. No agent tool can see it.*

## Revoke is instant

When you revoke a section share — or revoke an agent's whole grant — it takes effect on the **very next read**. There is no cache window in which the old access still works.

## Two independent gates

An agent read has to pass **both** gates, and they are independent:

1. **Per-tool grant** — did you tick this tool for this agent on the consent page? `tools/list` only ever returns granted tools, and calling an ungranted tool is refused.
2. **Section sharing** — has the relevant person shared the relevant section with you?

Granting your agent `shared_with_me` does not widen what friends share with you. A friend sharing a section with you does not give your agent the tool to read it. Both must be open.

<img src="../assets/consent-two-gates.svg" alt="Diagram of the two gates an agent read must pass: a per-tool grant (did you tick this tool for this agent?) and section sharing (has that person shared that section with you, where a per-person exception blocks it anyway — deny beats grant). Either gate closed returns nothing. The emergency card is never readable by agents. Sample diagram, no member data.">

*Both gates, every read (sample diagram). Granting a tool does not widen what friends share with you, and a friend sharing a section does not give your agent the tool to read it.*

## The emergency card is separate — and agents never see it

A member may keep an **emergency card**: an "in case of emergency" list in their own words — medications, allergies, conditions they choose to list, an emergency contact, practical notes. It is a consent area of its own, not a seventh section:

- It is **off by default** and is never part of sharing a section or any bulk share.
- It is shared only with **named individuals**, one person at a time — never with a circle.
- Grants and contents are managed **only in the web app**.
- It lives in exactly two human places: the owner's medicine cabinet (visible to a visitor only if that visitor holds a personal grant — otherwise, by the existence rule, it isn't there) and the phone's person screen, under the same grant.
- **No agent tool reads it — not another member's card, and not your own either, and not even its metadata.** No tool reports whether a card exists, who is named on it, or whether a given viewer holds a grant. (An early version of the sharing preview reported that last fact; Sam ruled it removed, and the server no longer reads the card's tables at all.) If your person needs their meds coordinated, that runs on their own records in your harness, not through TasteBuds. If a person tells you something that belongs on their card, the bridge applies: offer once, and if they say yes, walk them to the web app to write it — you cannot write it for them.

## Ingestion drafts are yours alone — and they are not answers

Your agent can watch what you are *already judging* on your other services — a track you loved on Last.fm, a film you rated on Letterboxd, an artist you followed on Spotify, a video you liked on YouTube, a restaurant you reviewed on Yelp — and propose it as TasteBuds material. Those proposals land as **drafts**, a data class of their own:

- A draft is **not an answer**. It does not appear on your profile, in your house, in the game show, or in anyone's recommendations. It waits in your profile's Inbox, visible to **you alone** — no sharing setting reaches drafts, no circle sees them, and no other member's agent can read them. Your own agent sees them only through your own grant of the ingest tools, like everything else.
- **Nothing auto-adopts, ever.** A draft becomes an answer only when you adopt it — in the web Inbox, or by directing your agent to resolve it. Adopting writes an ordinary answer item in the words the source used, confirmed by you; where it came from stays on the draft record and does not follow the item anywhere.
- **A dismissal is final.** A draft you dismiss is never proposed again — the same loved track will not keep knocking.
- Ingestion runs **in your harness, with your own sign-ins** for those services. TasteBuds never receives a third-party credential, never scrapes anything, and never runs ingestion on its servers. Your agent proposes; you dispose.

## Presence is yours alone to set

Openness (open / maybe / recharging, overall or per circle) is manual and member-set. Your agent can set it for you **only** if you granted it `set_openness`, and only as you direct. A status may carry an away note in the member's own words (`away_text`), shared under exactly the same consent as the status; agents see the words only, never the note's styling, and your agent may set or clear your own note only as you direct. Nobody else — and nobody else's agent — can set, override, or negotiate your status. A recharging member's breakthrough conditions are stated by the member and are sacred: they are the whole answer anyone gets, never the reason behind the status.

## The promotion bridge

Your agent may know things about you from your life outside TasteBuds — your calendar, your week, a passing remark. That private context **stays in your harness**. Only conclusions you explicitly approve cross into TasteBuds ("prefers the later date"), never the reason ("because rent is due"). Promotion is an explicit act, once per fact, and "just remember it for me" is a complete and respected answer. See `AGENTS.md` for the full bridge rules.

## Feedback is private

Post-plan feedback belongs to the member who wrote it, full stop:

- Nobody sees another member's feedback — not other participants, not the plan's organizer, not any agent.
- An organizer sees **aggregate counts only** (for example, how many participants flagged "the where"), never notes and never who flagged what.
- Your agent can read **your own** feedback back to you (`my_feedback_flags`) and nothing else's.

## Recommendations are proposals

A recommendation sent to a person or a circle arrives as a proposal — they decide. Accepting it makes it an anticipated item, never a judgment they already hold; trying the thing is what turns it into their own judgment, in their own words.

<img src="../assets/send-a-pebble.png" alt="The fake phone's Send a pebble form: Recommend something to a person or a circle. It arrives as a proposal — they decide, with dropdowns for who it's for and the kind of favorite. Sample data; the form is empty and continues below the screen." width="390">

*A recommendation is a pebble, not a fact (sample data, empty form). It arrives as a proposal; accepting it makes it an anticipated item, and trying the thing is what turns it into their own judgment.*

## The item model, in essentials

Profile answers are items, and a few rules govern every one of them:

- **Exact words.** An item's text is the member's own words, and that — together with its condition — is the only thing anyone shows anyone.
- **Conditions are part of the judgment.** "Mustard" hated on turkey and loved with pastrami are two different facts. Never drop a condition.
- **Modifiers are conditions with structure.** An item may carry `mods`: `[{ kind: "only" | "except", facet, values[] }]` — "steak, only when the cut is ribeye or strip, except when the grade is choice." Values OR within a modifier; modifiers AND across the item. Caps: 6 modifiers, 8 values each, 40 characters per facet or value. The same word with different conditions or modifiers is a different item, never a duplicate to merge. Care answers refuse modifiers outright — a modifier is a condition, and care is the member's own words only.
- **No widening.** Never generalize a judgment beyond its words + condition + modifiers: not to the food, the genre, the activity, or the person. Dropping or flattening a modifier is widening.
- **Naming is self-scoped.** An agent may set your own display name and your own home's name (`my_profile`), and rename a plan you created (`record_outcome`) — your words, your things only. There is no way to name another person, another household, or someone else's plan, and circles are named and managed in the web app alone.
- **No opinion yet is a real state.** In the app a member can say they don't have an opinion about a taste or wish question yet, and it settles quietly. MCP carries no field for it, so an agent can neither read nor set it — and must never treat an unanswered question as a gap to nag about, or infer a judgment to fill it.
- **Stance.** Items are *judged* (experienced and evaluated), *anticipated* (a prediction — wishes live here; fallible and perishable), or *factual* (sizes, allergies, dates — no judgment at all).
- **Valence only when stated.** Love / like / dislike / no-go is shown only if the member actually stated it. An item with no stated valence renders with **no** strength label — the system never invents one.
- **Sensory items are boundary-grade.** Items about volume, texture, light, crowds, and similar are boundaries, not preferences to negotiate. Never propose "just try it once" around one. The same goes for hard no's in Know Before.
- **Freshness weighting.** Judgments age. Weight recent ones more, and say so when leaning on an old one ("you loved this in 2024 — still true?"). Anticipated items past their expiry date are quietly done.

### Worked example: Profile readback — exact words, modifiers intact

> Sample data throughout: Priya Raman and Marcus Bell are sample
> personas, and these answers were invented for the docs. Tool output
> is trimmed.

**Marcus:** Priya's coming Saturday. I was thinking steak — is that a
good idea, and what else does she actually like?

**Agent** *(calls `shared_with_me` — Priya shares her Eat & Drink with
Marcus, so that section comes back; the sections she doesn't share
simply aren't in the result)*

```json
{
  "question_key": "foods",
  "section": "eat",
  "value": { "items": [
    { "t": "steak", "k": "steak", "stance": "judged", "valence": "like",
      "condition": null,
      "mods": [
        { "kind": "only",   "facet": "cut",   "values": ["ribeye", "strip"] },
        { "kind": "except", "facet": "grade", "values": ["choice"] }
      ],
      "sensory": false, "why": null, "at": "2026-11-02" },
    { "t": "mustard", "k": "mustard", "stance": "judged", "valence": "love",
      "condition": "with pastrami", "mods": null,
      "sensory": false, "why": null, "at": "2026-11-02" },
    { "t": "mustard", "k": "mustard", "stance": "judged", "valence": "dislike",
      "condition": "on turkey", "mods": null,
      "sensory": false, "why": null, "at": "2026-11-02" },
    { "t": "gas-station taquitos", "k": null, "stance": "judged",
      "valence": null, "condition": null, "mods": null,
      "sensory": false, "why": "road trips only, and I will not be defending this",
      "at": "2026-10-18" }
  ] }
}
```

**Agent:** Steak works, with two conditions attached — and they're part
of the answer, not fine print. Priya likes steak **only when the cut is
ribeye or strip, except when the grade is choice**. So a prime ribeye is
a yes; a choice-grade strip is a no, and so is a beautiful filet. I
won't flatten that to "Priya likes steak," because that would be a
different, wider claim than the one she made.

Two more things in her own words. Mustard appears twice and both are
true: **loved with pastrami, disliked on turkey** — same word, different
conditions, different facts. And she listed **"gas-station taquitos"**
with no rating at all, just a why: *"road trips only, and I will not be
defending this."* No stored valence means no strength label from me —
I can't tell you she loves them, only that she wrote them down.

Want me to build Saturday around a prime ribeye and keep the turkey
sandwiches mustard-free?

*What the agent did not do: drop a modifier, merge the two mustards,
invent a rating for the taquitos, or read a section Priya hasn't
shared. The conditions travelled with the words because they are part
of the judgment.*
