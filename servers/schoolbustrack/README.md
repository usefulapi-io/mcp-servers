# SchoolBusTrack MCP server

> Read pupils, routes, bus positions, trips, boarding lists and incidents in SchoolBusTrack. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SchoolBusTrack).

- Server URL: https://schoolbustrack.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/schoolbustrack/

## Connect SchoolBusTrack to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SchoolBusTrack by UsefulAPI, URL https://schoolbustrack.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SchoolBusTrack%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fschoolbustrack.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http schoolbustrack https://schoolbustrack.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install schoolbustrack@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SchoolBusTrack by UsefulAPI' https://schoolbustrack.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add schoolbustrack --url https://schoolbustrack.usefulapi.io/mcp`, then `codex mcp login schoolbustrack`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SchoolBusTrack by UsefulAPI, URL https://schoolbustrack.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SchoolBusTrack by UsefulAPI, URL https://schoolbustrack.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://schoolbustrack.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SchoolBusTrack school key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your school administrator creates the key in the admin portal under **Settings → Integrations → Create a key**. It is shown once and starts with **sbt_live_**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which buses are running right now, and where are they?
- List the trips scheduled for today and their status.
- Show the boarding list for this morning's trip on route 4.
- Which incidents or SOS alerts were raised this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SchoolBusTrack server only.

## Tools (16)

### Read only (12)

- `schoolbustrack_ping`: Check the key. Show which school this key acts for, its name, its scopes and its rate limit. Good first call.
- `schoolbustrack_list_students`: List pupils. List pupils with their class, campus, route assignment and active flag. Guardian and emergency contact details are never returned. Needs students:read.
- `schoolbustrack_get_student`: Get a pupil. Get one pupil by id: class, campus, route assignment and status. Guardian and emergency contact details are never returned. Needs students:read.
- `schoolbustrack_list_routes`: List routes. List bus routes with their type, schedule, stop count, bus and driver. Needs routes:read.
- `schoolbustrack_get_route`: Get a route. Get one route by id, with its ordered stops. Needs routes:read.
- `schoolbustrack_list_buses`: List buses. List buses with registration, seats, status, tracker state and last known location. Needs buses:read.
- `schoolbustrack_list_bus_locations`: List bus positions. Get the latest position of every bus, with speed, heading and whether the fix is stale. Needs locations:read.
- `schoolbustrack_get_bus_location`: Get a bus position. Get the latest position of one bus by id. Needs locations:read.
- `schoolbustrack_list_trips`: List trips. List scheduled, running and completed trips. Filter by school day or time range, status, route, bus, driver or campus. Needs trips:read.
- `schoolbustrack_get_trip`: Get a trip. Get one trip by id: status, times, distance, duration, its stops and student count. Needs trips:read.
- `schoolbustrack_get_trip_manifest`: Get a trip manifest. Get the boarding list of one trip: each pupil with status and last event, grouped by stop, plus unlisted pupils and counts. Needs trips:read.
- `schoolbustrack_list_incidents`: List incidents. List incidents and SOS alerts, newest first, with status, severity, bus, trip and driver. Needs incidents:read.

### Your UsefulAPI plan (4)

- `schoolbustrack_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `schoolbustrack_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SchoolBusTrack tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `schoolbustrack_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SchoolBusTrack (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `schoolbustrack_cancel_subscription`: Cancel the paid plan. Cancel every paid SchoolBusTrack subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run schoolbustrack\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SchoolBusTrack in Claude or ChatGPT?

See where the buses are right now. Check the trips of a school day. Prepare the boarding list for a trip. Review incidents and SOS alerts. Look up a pupil's class and route. See [what you can do](https://usefulapi.io/schoolbustrack/#uses) for the details.

### Is this an official SchoolBusTrack product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SchoolBusTrack. The server calls the SchoolBusTrack API with your own SchoolBusTrack access, so it sees only the data that your account can see.

### How do I connect SchoolBusTrack to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SchoolBusTrack by UsefulAPI** and the URL `https://schoolbustrack.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SchoolBusTrack school key**. Then turn on **SchoolBusTrack by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http schoolbustrack https://schoolbustrack.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/schoolbustrack/#connect).

### How do I connect SchoolBusTrack to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SchoolBusTrack by UsefulAPI** and the URL `https://schoolbustrack.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SchoolBusTrack school key**. Then install **SchoolBusTrack by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SchoolBusTrack MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SchoolBusTrack school key**. See [Before you connect](https://usefulapi.io/schoolbustrack/#setup) for where to find it.

### Do I put my SchoolBusTrack key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SchoolBusTrack school key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SchoolBusTrack credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SchoolBusTrack API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SchoolBusTrack.

### Can the AI change my SchoolBusTrack data?

All 12 SchoolBusTrack tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`schoolbustrack_usage_status` is free). They do not change the limits of the SchoolBusTrack API, which still apply. Each subscription covers this SchoolBusTrack server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `schoolbustrack_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `schoolbustrack_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `schoolbustrack_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SchoolBusTrack tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `schoolbustrack_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SchoolBusTrack MCP server page](https://usefulapi.io/schoolbustrack/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
