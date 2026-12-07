# The TasteBuds consent model, plainly

## Your agent acts as you

An agent connected to your account calls the tools **as you**, under your identity. It sees only what you see, and the database enforces the same sharing rules on its calls as on yours in the web app. There is no agent back door and no elevated view.

## Section-level sharing

Every profile has six sections:

- **Enjoy**
- **Eat & Drink**
- **Do Together**
- **Wish For**
- **Show Up For Me**
- **Know Before**

You share each section separately, with a person or with a circle. Someone may see your Eat & Drink and nothing else. Sharing is set **only in the web app** — no tool, and therefore no agent, can change who sees what. An agent can tell you what your current sharing looks like (`my_audience`); changing it is always your hand on the web app.

## Privacy as absence

Sharing is enforced by existence, not by redaction. If a member shares nothing with you, they have **no house at all on your street** — there is nothing to knock on. The same rule applies to agents: what isn't shared simply returns nothing. An empty or refused tool result means the consent isn't there. It is never an invitation to work around it with another tool, a guess, or something seen in a different context.

## Revoke is instant

When you revoke a section share — or revoke an agent's whole grant — it takes effect on the **very next read**. There is no cache window in which the old access still works.

## Two independent gates

An agent read has to pass **both** gates, and they are independent:

1. **Per-tool grant** — did you tick this tool for this agent on the consent page? `tools/list` only ever returns granted tools, and calling an ungranted tool is refused.
2. **Section sharing** — has the relevant person shared the relevant section with you?

Granting your agent `shared_with_me` does not widen what friends share with you. A friend sharing a section with you does not give your agent the tool to read it. Both must be open.

## Presence is yours alone to set

Openness (open / maybe / recharging, overall or per circle) is manual and member-set. Your agent can set it for you **only** if you granted it `set_openness`, and only as you direct. Nobody else — and nobody else's agent — can set, override, or negotiate your status. A recharging member's breakthrough conditions are stated by the member and are sacred: they are the whole answer anyone gets, never the reason behind the status.

## The promotion bridge

Your agent may know things about you from your life outside TasteBuds — your calendar, your week, a passing remark. That private context **stays in your harness**. Only conclusions you explicitly approve cross into TasteBuds ("prefers the later date"), never the reason ("because rent is due"). Promotion is an explicit act, once per fact, and "just remember it for me" is a complete and respected answer. See `AGENTS.md` for the full bridge rules.

## Feedback is private

Post-plan feedback belongs to the member who wrote it, full stop:

- Nobody sees another member's feedback — not other participants, not the plan's organizer, not any agent.
- An organizer sees **aggregate counts only** (for example, how many participants flagged "the where"), never notes and never who flagged what.
- Your agent can read **your own** feedback back to you (`my_feedback_flags`) and nothing else's.

## The item model, in essentials

Profile answers are items, and a few rules govern every one of them:

- **Exact words.** An item's text is the member's own words, and that — together with its condition — is the only thing anyone shows anyone.
- **Conditions are part of the judgment.** "Mustard" hated on turkey and loved with pastrami are two different facts. Never drop a condition.
- **No widening.** Never generalize a judgment beyond its words + condition: not to the food, the genre, the activity, or the person.
- **Stance.** Items are *judged* (experienced and evaluated), *anticipated* (a prediction — wishes live here; fallible and perishable), or *factual* (sizes, allergies, dates — no judgment at all).
- **Valence only when stated.** Love / like / dislike / no-go is shown only if the member actually stated it. An item with no stated valence renders with **no** strength label — the system never invents one.
- **Sensory items are boundary-grade.** Items about volume, texture, light, crowds, and similar are boundaries, not preferences to negotiate. Never propose "just try it once" around one. The same goes for hard no's in Know Before.
- **Freshness weighting.** Judgments age. Weight recent ones more, and say so when leaning on an old one ("you loved this in 2024 — still true?"). Anticipated items past their expiry date are quietly done.
