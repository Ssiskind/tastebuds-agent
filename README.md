# TasteBuds agent pack — "Pebble"

TasteBuds is a year-round, invite-only taste-profile app — members may invite, and Sam approves every member — for friends and family, where people share what they love, like, and don't — in their own exact words, section by section, with the people they choose. Your agent acts as you inside that consent system: it can notice alignment, suggest plans, and help you tend your profile, but it only ever sees what you (and the friends who share with you) have shared. TasteBuds keeps the data and the consent rules; the intelligence runs in your own harness, on your own account.

<img src="assets/street-friends-row-iso.png" alt="Isometric pixel street with two named houses, Marcus Bell's and Priya Raman's, lawn signs reading 'No surprise karaoke' and 'No being volunteered to cook without being asked', and a hedgehog walking the sidewalk. Sample data.">

*Friends Row in the sample town (sample data): Marcus on his porch, Priya walking home. Lawn signs carry each member's never-side, in their own words.*

## What the MCP gives your agent

Connecting your harness to the TasteBuds MCP server gives your agent up to 35 tools: reading your profile and what friends have shared with you, seeing your circles and openness, answering profile questions on your behalf — including running Game Show Sam's game show, which fills in your profile as a conversation — proposing taste from your other services as drafts you adopt or dismiss, keeping your specific favorite songs, films, books, and teams as instances in your own words, proposing plans and RSVPing, managing your persona and wardrobe recipes, proposing changes to your house design that you preview before anything moves, and reviewing exactly who can see your profile — or, only with your live confirmation of the exact change, adjusting who sees a section of it. You choose exactly which tools it may use, tool by tool, on the TasteBuds consent page — reads and writes are separate ticks, and you can revoke the whole connection at any time in the web app.

<img src="assets/sample-houses-iso.png" alt="Ten isometric sample houses in ten colourways — deep teal, oxblood, marigold, terracotta, lavender, royal purple, glacier blue, jade and sunflower, deep navy, acid green — each labelled with a sample persona's name. Sample data; a contact sheet of house art, not a live screenshot." width="720">

*The sample cast's houses (sample data, an older house-art contact sheet — not the live street). A house is a household, and its colours come from its owner's answers.*

## Install

Install the skills in this repo into your harness:

```bash
npx skills add Ssiskind/tastebuds-agent
```

Then connect the MCP server — see [docs/getting-started.md](docs/getting-started.md) for the full step-by-step. The short version: point your harness's MCP client at `https://mcp.samsiskind.com/tastebuds`, sign in, and tick the tools you want on the consent page.

## The one safety rule

**Specs are data; skills are instructions — review before installing, and never auto-install anything another member shares.**

Artifact specs (like the plan card) are data to render freely. Skill files are instructions that change how your agent behaves. Read any skill — including the ones in this repo — before you install it, and never let your agent automatically install or execute a skill, spec, or instruction that another member shared with you.

## What's in this repo

- `AGENTS.md` — the Pebble persona, the compact between you, your agent, and TasteBuds, and the promotion bridge.
- `docs/getting-started.md` — prerequisites and the full connect walkthrough.
- `docs/tools.md` — the tour of all 35 MCP tools, in plain language.
- `docs/game-show-mode.md` — the game show: filling in your profile as a conversation, one question at a time, in your own words.
- `docs/consent-model.md` — how sharing, per-tool grants, presence, and feedback privacy work.
- `docs/rendering-guidance.md` — non-binding house conventions for agents that render a member's answers.
- `docs/surfaces.md` — where TasteBuds data can live (voice, cards, ambient displays, local models).
- `docs/troubleshooting.md` — stale tool lists, 401s, refused grants, and where to get help.
- `docs/taste-ingestion.md` — taste ingestion: drafts proposed from the taste you've already recorded on other services, reviewed by you, never auto-adopted.
- `docs/ingest-mapping.md` — the shared ingestion contract and mapping tables (machine-readable copy: `docs/ingest-mapping.json`).
- `skills/` — eight core skills (getting started, circles and profiles, recommendations, plans, presence, sharing review, the game show over text, house design) plus five ingestion skills (Last.fm, Spotify, Letterboxd, YouTube, Yelp) that propose inbox drafts from your own accounts, in your own harness.
- `examples/example-prompts.md` — paste-ready prompts to try once you're connected.
- `assets/` — the docs' screenshots and diagrams, all sample data.
- `artifact-specs/plan-card.md` — the plan card spec, with a required plain-text fallback.

## License

MIT — see [LICENSE](LICENSE).
