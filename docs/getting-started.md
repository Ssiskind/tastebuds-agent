# Getting started with TasteBuds and your agent

## Prerequisites

1. **A TasteBuds membership.** TasteBuds is invite-only. You need an account that the host, Sam, has approved — signing up alone is not membership. If you can sign in to the TasteBuds web app and see your own profile and street, you're a member.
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
