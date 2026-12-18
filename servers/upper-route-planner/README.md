# Upper Route Planner MCP server

> Read Upper drivers and stops; create and optimize routes, assign drivers, share routes to the app. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Upper Route Planner).

- Server URL: https://upper-route-planner.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/upper-route-planner/

## Connect Upper Route Planner to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Upper Route Planner by UsefulAPI, URL https://upper-route-planner.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Upper%20Route%20Planner%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fupper-route-planner.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http upper-route-planner https://upper-route-planner.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install upper-route-planner@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Upper Route Planner by UsefulAPI' https://upper-route-planner.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add upper-route-planner --url https://upper-route-planner.usefulapi.io/mcp`, then `codex mcp login upper-route-planner`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Upper Route Planner by UsefulAPI, URL https://upper-route-planner.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Upper Route Planner by UsefulAPI, URL https://upper-route-planner.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://upper-route-planner.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Upper API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Upper (crew.upperinc.com) under **Settings → Webhooks → API Token** (copy button). The token gives full programmatic access to your Upper account, so treat it like a password. It is used only to call the Upper API on your behalf and is never shown to anyone.

## Example requests

- Which stops are not on a route yet?
- Create a route for tomorrow called North Loop and add these five addresses to it.
- Assign Jordan and Alex to route 18452, optimize it, and tell me when it is done.
- List the stops on route 502 with their time windows.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Upper Route Planner server only.

## Tools (16)

### Read only (5)

- `upper_list_drivers`: List drivers. List the active drivers on the Upper team that owns the API token: id, name, email and phone. Use the ids with upper\_assign\_drivers and upper\_share\_route\_to\_drivers.
- `upper_list_stops`: List stops. List the team's stops in optimized order: address, coordinates, contact, time window, duration, status, route\_id and custom ids. Pass route\_id for one route (optionally scheduled=true/false); pass unscheduled=true (without route\_id) for stops not on any route; with no filter all active stops are returned. Upper has no paging, so this tool pages locally: `limit` stops (default 100, max 500) starting at `offset`; the reply says if more remain (truncated, next\_offset).
- `upper_get_optimization_status`: Get route optimization status. Check whether a route is optimized: status is optimized, pending (still running) or not\_optimized, plus the queue\_id of the last job. Poll this after upper\_optimize\_route.
- `upper_get_custom_fields`: Get stop custom fields. The workspace's five stop custom-field slots (custom1 - custom5: type, label, enabled, required) and which are enabled. Needs the Custom fields feature in the Upper plan.
- `upper_get_capacity_fields`: Get capacity fields. The workspace's five capacity-field slots (capacity1 - capacity5: label, unit, enabled) used for load planning.

### Changes data (7)

- `upper_create_route`: Create route. WRITE: create a new, empty route (name, date, optimization preference, units, pickup sequencing, service time). Omitted settings fall back to the account's defaults. Returns the new route\_id; add stops with upper\_create\_stop. Calling it twice creates two routes.
- `upper_update_route`: Update route. WRITE: change settings of an existing route (name, date, optimize\_for, units, pickup\_settings, service\_time). Only the fields you pass change.
- `upper_create_stop`: Create stop. WRITE: create a stop. The address is geocoded by Upper. Pass route\_id to put it on a route (the route must not be active/in progress; an optimized route is flagged for re-optimization); omit it for an unscheduled stop. Calling it twice creates two stops.
- `upper_update_stop`: Update stop. WRITE: change an existing stop; only the fields you pass change. A new address is re-geocoded (city/state/zipcode you pass with it are ignored); city/state/zipcode apply only without an address. Passing route\_id moves the stop to that route. Editing a stop on an optimized route flags the route for re-optimization; stops on an active route cannot be edited.
- `upper_assign_drivers`: Assign drivers to a route. WRITE: assign one or more drivers (ids from upper\_list\_drivers) to a route, replacing the route's drivers. Every id must be an active driver on the team. If the route was already optimized it is reset to unoptimized (needs\_optimization: true), so run upper\_optimize\_route again.
- `upper_optimize_route`: Optimize route. WRITE: start optimizing a route's stop order. The route needs at least one stop and one assigned driver (upper\_assign\_drivers). It runs asynchronously: this returns status pending and a queue\_id, then poll upper\_get\_optimization\_status. If a job is already running, that job is returned.
- `upper_share_route_to_drivers`: Share route to drivers. WRITE: push a route to the drivers' mobile app NOW, which sends each driver a notification. Without driver\_ids the route's assigned drivers are used; with them, every id must be an active driver on the team. Sending twice notifies twice. Confirm with the user before calling.

### Your UsefulAPI plan (4)

- `upper_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `upper_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Upper Route Planner tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `upper_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Upper Route Planner (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `upper_cancel_subscription`: Cancel the paid plan. Cancel every paid Upper Route Planner subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run upper\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Upper Route Planner in Claude or ChatGPT?

Find stops that are not on a route yet. Review the stops of one route. Set up tomorrow's route from a list of addresses. Assign drivers, optimize and wait for the result. Move or correct a stop. Send a finished route to the drivers' app. See [what you can do](https://usefulapi.io/upper-route-planner/#uses) for the details.

### Is this an official Upper Route Planner product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Upper Route Planner. The server calls the Upper Route Planner API with your own Upper Route Planner access, so it sees only the data that your account can see.

### How do I connect Upper Route Planner to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Upper Route Planner by UsefulAPI** and the URL `https://upper-route-planner.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Upper API token**. Then turn on **Upper Route Planner by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http upper-route-planner https://upper-route-planner.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/upper-route-planner/#connect).

### How do I connect Upper Route Planner to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Upper Route Planner by UsefulAPI** and the URL `https://upper-route-planner.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Upper API token**. Then install **Upper Route Planner by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Upper Route Planner MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Upper API token**. See [Before you connect](https://usefulapi.io/upper-route-planner/#setup) for where to find it.

### Do I put my Upper Route Planner key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Upper API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Upper Route Planner credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Upper Route Planner API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Upper Route Planner.

### Can the AI change my Upper Route Planner data?

Yes, if you approve it. 7 of the 12 Upper Route Planner tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`upper_usage_status` is free). They do not change the limits of the Upper Route Planner API, which still apply. Each subscription covers this Upper Route Planner server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `upper_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `upper_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `upper_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Upper Route Planner tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `upper_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Upper Route Planner MCP server page](https://usefulapi.io/upper-route-planner/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
