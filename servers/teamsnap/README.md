# TeamSnap MCP server

> Read teams, rosters, events and locations; create team events in TeamSnap. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TeamSnap).

- Server URL: https://teamsnap.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teamsnap/

## Connect TeamSnap to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TeamSnap by UsefulAPI, URL https://teamsnap.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TeamSnap%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteamsnap.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teamsnap https://teamsnap.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teamsnap@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TeamSnap by UsefulAPI' https://teamsnap.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teamsnap --url https://teamsnap.usefulapi.io/mcp`, then `codex mcp login teamsnap`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TeamSnap by UsefulAPI, URL https://teamsnap.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TeamSnap by UsefulAPI, URL https://teamsnap.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teamsnap.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your TeamSnap account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your teams, divisions, members, events and locations, and can create events and set RSVPs when you ask it to. Team members are not notified unless you ask. You can revoke access any time from your TeamSnap account.

## Example requests

- Which teams am I on, and what is coming up for them this week?
- Who is on the roster of my U12 team, and who is a manager?
- What events are scheduled for my team in the next 14 days, and where?
- Add a practice for my team next Tuesday at 18:00 at our usual field.
- As commissioner: list the teams in each division of our organization and their games this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TeamSnap server only.

## Tools (13)

### Read only (7)

- `teamsnap_get_me`: Get my TeamSnap profile. Return the signed-in TeamSnap user, including the user id that teamsnap\_list\_teams and teamsnap\_list\_divisions use.
- `teamsnap_list_divisions`: List divisions. List divisions (an organization, its seasons and its divisions) with name, season\_name, parent\_id and league. Without arguments: the divisions the signed-in user is linked to (commissioners see the ones they manage); active\_only: true keeps only the active (current-season) ones. With parent\_division\_id: the direct child divisions of that division (walk down an organization's tree). With leaves\_of\_division\_id: every lowest-level division below that division (where the teams are) in one call, instead of walking the tree level by level. Use a division id in teamsnap\_list\_teams, teamsnap\_list\_division\_events and teamsnap\_list\_locations.
- `teamsnap_list_teams`: List teams. List teams with name, season\_name, division\_id, division\_name, league and sport. Without arguments: the teams of the signed-in user. With division\_id: the teams in that division (for commissioners and organization admins; find division ids with teamsnap\_list\_divisions). Paged: call again with next\_page\_number while it is set.
- `teamsnap_list_members`: List team members. List the members (roster) of a team: name, position, jersey number, manager flag and team id. Paged: call again with next\_page\_number while it is set.
- `teamsnap_list_events`: List team events. List the events (games, practices and other events) of a team: name, start\_date, duration\_in\_minutes, location\_id, is\_game, is\_canceled, time\_zone. Filter by start date with started\_after / started\_before; for a repeat refresh, updated\_since returns only events changed since then. Paged: call again with next\_page\_number while it is set. For events a league schedules for a whole division, use teamsnap\_list\_division\_events.
- `teamsnap_list_division_events`: List division events. List the events a division schedules (league games, ice or field times): name, event\_type, start\_date, duration\_in\_minutes, team\_ids, location\_id, is\_canceled. For commissioners and organization admins; find division ids with teamsnap\_list\_divisions. Paged: call again with next\_page\_number while it is set.
- `teamsnap_list_locations`: List locations. List saved locations (fields, rinks, venues) with name, address and notes: a team's locations (team\_id) or a division's locations (division\_id). Pass exactly one of team\_id or division\_id. Only a team location id works in teamsnap\_create\_event.

### Changes data (2)

- `teamsnap_create_event`: Create team event. Create a practice or other event for a team. This WRITES to TeamSnap. Team members are not notified unless notify\_team is true (default false).
- `teamsnap_set_rsvp`: Set event RSVP. WRITE: Set the availability (RSVP) of a team member for an event to yes, no, maybe, or unset. Without member\_id it answers for the signed-in user's own member on the team; ask the user before answering for another member. TeamSnap API: GET /v3/members/search?team\_id=&user\_id=, GET /v3/availabilities/search?event\_id=&member\_id=, then PUT the item or POST /v3/availabilities.

### Your UsefulAPI plan (4)

- `teamsnap_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teamsnap_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TeamSnap tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teamsnap_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TeamSnap (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teamsnap_cancel_subscription`: Cancel the paid plan. Cancel every paid TeamSnap subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teamsnap\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TeamSnap in Claude or ChatGPT?

Check the roster of a team. Review the events for the coming weeks. Find where a team plays and trains. Add a practice to the team calendar. See [what you can do](https://usefulapi.io/teamsnap/#uses) for the details.

### Is this an official TeamSnap product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TeamSnap. The server calls the TeamSnap API with your own TeamSnap access, so it sees only the data that your account can see.

### How do I connect TeamSnap to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TeamSnap by UsefulAPI** and the URL `https://teamsnap.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **TeamSnap** login page: sign in and approve the access. Then turn on **TeamSnap by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teamsnap https://teamsnap.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teamsnap/#connect).

### How do I connect TeamSnap to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TeamSnap by UsefulAPI** and the URL `https://teamsnap.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **TeamSnap** login page: sign in and approve the access. Then install **TeamSnap by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TeamSnap MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A TeamSnap account. You sign in to TeamSnap and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your TeamSnap account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TeamSnap credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TeamSnap API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in TeamSnap at any time.

### Can the AI change my TeamSnap data?

Yes, if you approve it. 2 of the 9 TeamSnap tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teamsnap_usage_status` is free). They do not change the limits of the TeamSnap API, which still apply. Each subscription covers this TeamSnap server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teamsnap_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teamsnap_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teamsnap_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TeamSnap tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teamsnap_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TeamSnap MCP server page](https://usefulapi.io/teamsnap/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
