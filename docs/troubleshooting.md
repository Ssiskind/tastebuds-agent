# Troubleshooting

## My agent shows fewer tools than the current set of 35

Your connection is older than the current tool set — the grant was made when fewer tools existed, so `tools/list` returns the older, smaller grant. (A grant of 33, for example, predates the two house-design tools; 17, 19, 21, 25, and 27 are older still. Fewer can also simply be a narrower grant you chose deliberately — that part is fine.) Fix: **revoke and reconnect.** In the web app, open the Connected agents list, revoke this agent, then connect again and tick the tools on the consent page. The new grant covers the current set and `tools/list` refreshes.

## Not connected, or calls fail with 401

Your access token has expired or the connection was dropped. Tokens are short-lived by design and normally refresh themselves (`offline_access` is what makes that possible). If calls keep failing with 401:

1. Ask your harness to reconnect / re-authorize the TasteBuds server.
2. If that fails, revoke the connection in the web app's Connected agents list and connect again from scratch.

Note on hosts: the authorization server lives on the TasteBuds Supabase host, while the MCP resource lives at `https://mcp.samsiskind.com/tastebuds`. That split is normal — the server's metadata names its authorization server, and your client follows it. Don't "fix" either URL to match the other.

## A tool call is refused as "not granted"

Two different refusals, two different fixes:

- **Tool not in your grant:** the agent is connected, but you didn't tick that tool on the consent page. Revoke and reconnect, ticking it this time. (There is no edit-grant flow.)
- **No grant at all:** the consent flow never completed — the consent page was closed, denied, or approved before the grant saved. Reconnect and complete the consent page.

## I signed up, but my agent reads nothing

Identity is not membership. TasteBuds is invite-only — members may invite, and Sam approves — so you can have a working sign-in and a completed OAuth flow and still read nothing, because reads return data only for **approved members**. If you signed up recently, wait for the host to approve your membership — until then, empty results are the system working as designed.

## I revoked a grant — what does my agent see now?

Exactly what a never-granted agent sees: `tools/list` returns **empty**, and every tool call is refused. Revocation takes effect immediately, on the next read. To give access back, connect again and tick a fresh grant on the consent page.

## A friend's profile suddenly returns nothing

That's sharing, not a bug. If they revoked a section — or never shared it with you — the read returns nothing, and their house may disappear from your street entirely. Privacy as absence: there is nothing to troubleshoot, and no other tool will get around it.

## Where to get help

- **In your agent:** if you granted it, the `submit_feedback` tool sends a note to Sam — ideas, bugs, or "the teaching wasn't clear."
- **In the web app:** use the in-world Talk-to-Sam feedback in your house.
- Either way, say which harness you're using, what you asked the agent to do, and the exact refusal or error it reported.
