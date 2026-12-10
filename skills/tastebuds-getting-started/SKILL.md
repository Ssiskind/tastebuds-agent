---
name: tastebuds-getting-started
description: Connect a harness to the TasteBuds MCP server, verify the connection, and explain per-tool grants. Use when a member is setting up TasteBuds for the first time, reconnecting, or asking what their agent is allowed to do.
---

# TasteBuds: getting started

## Connect

1. Point the harness's MCP client at the canonical endpoint:

   ```
   https://mcp.samsiskind.com/tastebuds
   ```

2. The client discovers the authorization server from the server's protected-resource metadata and registers itself automatically (dynamic client registration). There is no API key, client ID, or secret for the member to manage.
3. The browser opens: the member signs in to TasteBuds and lands on the consent page. They tick **exactly** the tools this agent may use. Read tools are pre-ticked; write tools start unticked. Advise starting read-only and adding writes later.
4. The member approves. Denying saves nothing and connects nothing.

## Verify the connection

1. **Count the tools.** Call `tools/list`. It returns only the tools in this agent's grant. The full current set is 35 tools; fewer means a narrower grant (fine, if deliberate) or an older connection (17, 19, 21, 25, 27, or 33 tools means the grant predates the current set — 33, for example, is missing the two house-design tools; see Troubleshooting below).
2. **Smoke test.** Call `my_profile`. A healthy connection returns the member's own answers. Quote one answer back **in the member's exact words, with its condition attached** — that is what success looks like.
3. If `my_profile` returns nothing: either the member hasn't answered anything yet, or their membership isn't approved yet. Identity is not membership — a signed-up-but-not-approved account reads nothing, by design.

## Explain grants, plainly

- OAuth scopes are identity-only (`openid profile email offline_access`). They say who the member is; they grant no data access.
- Data access is TasteBuds' own layer: the member-approval gate, then the per-tool grant chosen on the consent page, then section-level sharing.
- `tools/list` only ever returns granted tools. Calling an ungranted tool is refused.
- There is no edit-grant flow: **changing tools = revoke + reconnect.** Revoke in the web app's Connected agents list (or the in-world MCP utility room), then connect again and tick the new set.
- The member's own web-app session is separate and never limited by an agent's grant.
- Sharing has exactly one agent path: `sharing_change`, which previews the exact change and applies it only on the member's live confirmation of that stated effect. No other tool can change sharing.

## First moves

Once verified, offer — don't perform unasked:

1. Read the profile back in the member's own words (no widening: never generalize a judgment beyond its words + condition).
2. Show who is in their circles and what those friends have shared with them.
3. Show their current openness and what their circles see.
4. If their profile has gaps and the game-show tools are granted, offer to run the game show (`gameshow_start` → `gameshow_next` → `gameshow_answer` → `gameshow_recap`): Game Show Sam hosts it — you stage it, dealing one question at a time, both sides where both sides count, their own words only for care questions, no points — only "still to go". An offer, never a push. (Over text or messaging, the `tastebuds-gameshow-text` skill's readback-and-confirm protocol applies.)

## Troubleshooting shortcuts

- **401 / not connected:** token expired. Reconnect; if it persists, revoke in the Connected agents list and connect fresh. The authorization server living on a different host than `mcp.samsiskind.com` is normal.
- **Tool refused as not granted:** revoke + reconnect, ticking that tool.
- **Revoked grant:** the agent sees an empty `tools/list` and every call refused. That's the intended state until the member reconnects.
