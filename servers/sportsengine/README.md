# SportsEngine MCP server

> Read teams, rosters, events and registrations, and update event details or scores in SportsEngine. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SportsEngine).

- Server URL: https://sportsengine.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sportsengine/

## Connect SportsEngine to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SportsEngine by UsefulAPI, URL https://sportsengine.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SportsEngine%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsportsengine.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sportsengine https://sportsengine.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sportsengine@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SportsEngine by UsefulAPI' https://sportsengine.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sportsengine --url https://sportsengine.usefulapi.io/mcp`, then `codex mcp login sportsengine`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SportsEngine by UsefulAPI, URL https://sportsengine.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SportsEngine by UsefulAPI, URL https://sportsengine.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sportsengine.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own SportsEngine app's client ID and secret, then sign in with your SportsEngine account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An organization admin gets the Client ID and Client Secret from **API Settings** in the SportsEngine account (request them there if none exist) and adds **https://sportsengine.usefulapi.io/callback** there as a redirect URI. The secret is stored encrypted and is used only to sign you in and refresh your SportsEngine access.

This server reads organizations, teams, events and registrations, and can change an event's details or score when you ask it to. Organization admins can revoke access any time in SportsEngine.

## Example requests

- Which SportsEngine organizations can this connection see?
- What games are scheduled for my organization next week?
- Show the roster and rostering status of our 12U team.
- Set the score of tonight's game to 3-1.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SportsEngine server only.

## Tools (13)

### Read only (7)

- `sportsengine_list_organizations`: List SportsEngine organizations. List the organizations this connection can access, with their IDs, names and sports. Start here: most other tools need an organization ID.
- `sportsengine_get_organization`: Get a SportsEngine organization. Get one organization by ID: its acronym, name and sports.
- `sportsengine_list_teams`: List teams of an organization. List the teams of an organization with their sport, status, roster status and program (season and division names).
- `sportsengine_get_team`: Get a team with its roster. Get one team by its SportsEngine team ID (a UUID), with the players and staff on its official roster. Roster lists are not paginated.
- `sportsengine_list_events`: List events of an organization. List the events (games, practices, meetings) of an organization with their time, location, status and team scores.
- `sportsengine_list_registrations`: List registrations of an organization. List the sign-up registrations of an organization: name, status, open and close dates, results count and the sign-up URL.
- `sportsengine_get_registration`: Get a registration. Get one registration by its SportsEngine ID: name, status, open and close dates, monetary flag, results count and sign-up URL.

### Changes data (2)

- `sportsengine_update_event`: Update an event. Change the name, description, start or end time of one event. Only the given fields change. Times are UTC, like 2026-09-12T18:00:00.000Z.
- `sportsengine_update_event_score`: Update an event score. Set the score of one game event. Only game events that have two teams assigned can be scored.

### Your UsefulAPI plan (4)

- `sportsengine_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sportsengine_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SportsEngine tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sportsengine_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SportsEngine (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sportsengine_cancel_subscription`: Cancel the paid plan. Cancel every paid SportsEngine subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sportsengine\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SportsEngine in Claude or ChatGPT?

Check the games and events of an organization. Review teams and their rosters. Track sign-up registrations. Correct the details of an event. Enter the score of a game. See [what you can do](https://usefulapi.io/sportsengine/#uses) for the details.

### Is this an official SportsEngine product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SportsEngine. The server calls the SportsEngine API with your own SportsEngine access, so it sees only the data that your account can see.

### How do I connect SportsEngine to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SportsEngine by UsefulAPI** and the URL `https://sportsengine.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **SportsEngine** app's client ID and secret, then sign in and approve the access. Then turn on **SportsEngine by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sportsengine https://sportsengine.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sportsengine/#connect).

### How do I connect SportsEngine to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SportsEngine by UsefulAPI** and the URL `https://sportsengine.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **SportsEngine** app's client ID and secret, then sign in and approve the access. Then install **SportsEngine by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SportsEngine MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own SportsEngine API app (see [Before you connect](https://usefulapi.io/sportsengine/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A SportsEngine account with API access and your own SportsEngine API app (its client ID and secret). See [Before you connect](https://usefulapi.io/sportsengine/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own SportsEngine app's client ID and secret, then sign in with your SportsEngine account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SportsEngine credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SportsEngine API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in SportsEngine at any time.

### Can the AI change my SportsEngine data?

Yes, if you approve it. 2 of the 9 SportsEngine tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sportsengine_usage_status` is free). They do not change the limits of the SportsEngine API, which still apply. Each subscription covers this SportsEngine server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sportsengine_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sportsengine_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sportsengine_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SportsEngine tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sportsengine_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SportsEngine MCP server page](https://usefulapi.io/sportsengine/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
