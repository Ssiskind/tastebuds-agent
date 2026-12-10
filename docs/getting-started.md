# Getting started with TasteBuds and your agent

## Why connect an agent at all?

You can use TasteBuds entirely on the web: that's where you browse your friends' profiles, set your own, and govern who sees what. Connecting your own assistant (ChatGPT, Muse, or any MCP-capable agent) adds a second way in: the assistant can work with your tastes *inside the conversations you're already having*, instead of you coming back here to look things up.

The point is that it compounds. TasteBuds is the taste layer your other tools don't have — so each connection makes your assistant itself more useful, and everything it does more personal. Some examples:

- **Groceries.** Your assistant is also connected to your grocery app (say, Instacart). That app alone only knows your past purchases. With TasteBuds connected, it knows your favorite dishes, snacks, favorite snack brands, and ice cream flavors — and can suggest building a cart from your *taste*, which no purchase history can tell it.
- **Dinner party.** You're at the market, shopping for a dinner party, and talking it through with your assistant. Through TasteBuds it knows who is coming and what each guest likes — and doesn't like — so it can suggest a wine or a dish that fits everyone at the table. Guest list, guests' shared tastes, and the store: three sources compounding into one quick, personal decision.
- **Cooking.** You're talking recipes and say you want to cook something this weekend. It knows Brussels sprouts are one of your favorite foods, so it builds a suggestion on them — and when something new about your taste surfaces in that conversation, it can ask: “Want to save that to TasteBuds?”
- **Festivals.** Your friends have shared what they've been listening to and loving lately. Your assistant can overlap that with a festival lineup and help you pitch the friends who'd actually want to go: “some of your favorite bands are playing — and two of your friends have been loving them too.”

And the horizon all of this points at: you don't have to ask for the taste angle. Ask a plain, general question — “what music festival should I go to?” — and a TasteBuds-connected assistant already treats *festivals your friends would want to join, based on who's playing* as one of the things worth weighing, because it knows that's part of what makes a festival good for you. Your tastes, and your people's, become a standing lens on ordinary questions — not a special mode you have to remember to switch on.
- **Plans.** If your taste and a friend's line up, your assistant can suggest getting together, using only what that friend has shared with you.
- **Music and more.** What you've been rating and listening to can come back as suggested profile updates — always as drafts for your approval.
- **People.** If a friend has shared how they like to be shown up for, your assistant can remind you at a moment when it matters.

Two mechanics worth knowing before you connect. First, what saving means depends on where the taste came from. Taste your assistant spots on your other services always arrives as a **draft** you approve, edit, or dismiss — never auto-adopted. But when *you* direct your assistant to record something — an answer in conversation, a game-show answer — and you granted it the write tools, those writes land directly on your profile. That is why the write ticks start unticked, and why the pack's protocol is readback-and-confirm before saving: your profile should only ever change on your say-so, and the grant is what makes that your choice. Second, your assistant reads under the same consent rules as you do on the web: your own profile, plus what others have shared with you, and nothing else. You choose its tools on the consent page (start read-only), and you can revoke the connection at any time from your house's utility room in the web app.

## Prerequisites

1. **A TasteBuds membership.** TasteBuds is invite-only: members may invite, and the host, Sam, approves every member personally. An invitation is an introduction — it creates no sharing by itself. You need an account Sam has approved — signing up alone is not membership. If you can sign in to the TasteBuds web app and see your own profile and street, you're a member.
2. **Your own harness (agent).** TasteBuds does not host an agent for you. Bring your own: Muse, Claude, ChatGPT, or a local model running in an MCP-capable harness. The agent runs on your account, in your harness, at your cost.
3. **These skills (recommended).** Install this pack so your agent knows the consent rules before it touches your data:

   ```bash
   npx skills add Ssiskind/tastebuds-agent
   ```

## Connect, step by step

### (a) Point your harness at the server

Add this MCP server URL to your harness's MCP client configuration:

```
https://mcp.samsiskind.com/tastebuds
```

That is the canonical endpoint. There is no API key to paste and no secret to configure.

### (b) Your client registers itself

Your client fetches the server's protected-resource metadata, discovers the authorization server from it, and registers itself automatically using dynamic client registration. You do not create an app, copy a client ID, or manage a client secret. (The resource server and the authorization server live on different hosts — that split is normal and expected.)

### (c) Sign in and choose the tools

Your browser opens. Sign in to TasteBuds, and you land on the **consent page**. It shows:

- the name of the client that is connecting,
- your email address and the identity scopes in plain words, and
- a checklist of the TasteBuds tools this agent may use, grouped in plain language.

**Tick exactly the tools the agent may use — no more.** Read tools come pre-ticked; write tools start unticked. Our advice: **start read-only.** Let the agent read your profile, your circles, and what friends have shared with you for a while. Add write tools (answering questions, setting openness, proposing plans, RSVPing) later, one at a time, when you know what you want it doing.

Then approve. Denying saves nothing and connects nothing.

<img src="../assets/oauth-consent-reading.svg" alt="The TasteBuds consent page for a connection request from Example Assistant, connecting as priya@example.com. Section 1 lists what signing in alone allows — sign in as you, see your name, see your email address, stay signed in between visits. Section 2, Reading, has an Allow all reading switch on and ticked tools under See your profile. Sample data." width="640">

*The consent page, top half (sample data; priya@example.com is fictional). Signing in only proves who you are; the ticked reading tools below it are the actual data decision, tool by tool.*

<img src="../assets/oauth-consent-writes-gate.svg" alt="Section 3 of the consent page, Changing things, with the Let this agent change things switch off: this section is closed and the agent will not be able to change anything. Below, a decision bar summarizes the decision in plain words, with Approve — reading only and Deny buttons. Sample data." width="640">

*The writes gate, shut (sample data). Changing things starts off, and while the gate is shut nothing in that section is allowed, whatever was ticked before. The bar at the bottom summarizes the decision in plain words before you approve or deny.*

### (d) What success looks like

Ask your agent to call `my_profile`. If it can answer questions about your taste **in your own words** — quoting the answers on your profile, with their conditions attached — you are connected. Try the first prompts in [../examples/example-prompts.md](../examples/example-prompts.md).

## Scopes, grants, and consent — three different things

- **OAuth scopes are identity-only:** `openid profile email offline_access`. They establish *who you are* (and `offline_access` is what makes a durable, refreshable connection possible). They grant **no data access at all**.
- **Data access is TasteBuds' own layer, on top of identity:** first the member-approval gate (identity is not membership), then **per-tool grants** — the checkboxes you ticked on the consent page — then **section-level sharing**, which decides what any reader can see of anyone's profile. All three must allow a read before data comes back.
- **Changing tools means revoke + reconnect.** There is no edit-grant flow. Revoke the connection in the web app's Connected agents list, then connect again and tick the new set.
- **Your own session sign-in is separate.** When you use the TasteBuds web app yourself, you are not limited by any agent's grant. Grants constrain agents (OAuth clients), never you.

## The first three things to try

From [../examples/example-prompts.md](../examples/example-prompts.md):

1. "Read my TasteBuds profile back to me — in my own words, with the conditions attached. Don't summarize my tastes into broader claims than I actually made."
2. "Who is in my circles, and what parts of their profiles have they shared with me?"
3. "What's my openness set to right now, and what are my circles seeing?"

## The in-world version: the MCP utility room

Inside the TasteBuds web app, the same surface lives in-world: your house has an MCP utility room where you can connect an agent, check a connection's status, see which tools each connected agent holds in plain words, and revoke one. It is the same connect / status / revoke machinery as the Connected agents list — just reached by walking there (or teleporting straight to it) instead of opening a settings menu.

<img src="../assets/mcp-connected-agents-panel.svg" alt="The Your connected agents panel listing Example Assistant, connected 12/1/2026, with the tools it may use grouped as See your profile and See your people and circles, a Revoke button, and an Is it working section with safe read-only first questions. Sample data." width="560">

*Connected agents, with each agent's tools grouped the same way the consent page grouped them (sample data). Revoking takes effect immediately — the agent is refused from that moment; changing an agent's tools means revoking it and connecting again.*
