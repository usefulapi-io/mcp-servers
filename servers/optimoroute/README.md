# OptimoRoute MCP server

> Check OptimoRoute routes, orders and driver events, and create orders or start route planning. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OptimoRoute).

- Server URL: https://optimoroute.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/optimoroute/

## Connect OptimoRoute to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OptimoRoute by UsefulAPI, URL https://optimoroute.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OptimoRoute%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foptimoroute.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http optimoroute https://optimoroute.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install optimoroute@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OptimoRoute by UsefulAPI' https://optimoroute.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add optimoroute --url https://optimoroute.usefulapi.io/mcp`, then `codex mcp login optimoroute`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OptimoRoute by UsefulAPI, URL https://optimoroute.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OptimoRoute by UsefulAPI, URL https://optimoroute.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://optimoroute.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OptimoRoute WS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the OptimoRoute web app → **Administration → Settings → WS API** (enable the WS API there; the key is generated for you — it needs an active trial or paid plan). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the planned routes for tomorrow with distance and duration per driver.
- Which orders are still unscheduled for this week?
- Have tomorrow's routes been sent to the drivers yet?
- Which of yesterday's deliveries were completed, and which failed?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this OptimoRoute server only.

## Tools (19)

### Read only (8)

- `optimoroute_get_routes`: Get routes for a date. Get the planned routes for one date: per driver/vehicle the duration, distance, loads and the ordered list of stops with scheduled times. Optionally filter to one driver or vehicle and include the encoded polyline, start/end locations and dispatch status.
- `optimoroute_get_orders`: Get orders. Fetch full order data (location, time windows, assignment, loads, skills, contact) for up to 500 orders by orderNo or id. Each result has its own success flag; missing orders come back with ERR\_ORD\_NOT\_FOUND rather than failing the call. Read-only despite using POST.
- `optimoroute_search_orders`: Search orders. Find orders in a date range (at most 35 days) or by a list of orderNo/id, optionally filtered by status (e.g. failed, rejected, unscheduled), with order data and/or scheduling info. Up to 500 per page; pass the returned after\_tag with the SAME other parameters to get the next page. Read-only despite using POST.
- `optimoroute_get_scheduling_info`: Get an order's scheduling info. Is this order scheduled, and if so on which driver/vehicle, at which stop number and time, plus the live ETA from the routes sent to drivers. Give orderNo or id.
- `optimoroute_get_completion_details`: Get order completion details. Get the completion status of up to 500 orders (unscheduled, scheduled, on\_route, servicing, success, failed, rejected, cancelled) with service start/end times and positions, proof-of-delivery form data (notes, signature and photo URLs, barcodes), the tracking URL and optionally customer feedback. Read-only despite using POST.
- `optimoroute_get_events`: Get mobile events. Read driver-app events for the live routes — on\_duty, off\_duty, start\_route, end\_route, start\_service, success, failed, rejected, start\_time\_changed — up to 500 per call. Pass the returned tag as after\_tag next time to get only newer events; remainingEvents says whether more are waiting. Events can arrive out of order when devices were offline.
- `optimoroute_get_planning_status`: Get planning status. Check a planning (route optimization) run started with optimoroute\_start\_planning: status N new, R running, C cancelled, F finished, E error, plus percentageComplete.
- `optimoroute_get_dispatch_status`: Get dispatch status. Have the routes (and customer notifications) for a date been sent to drivers, when, and are they the live routes? Optionally counts routes added, modified or removed since sending. Omit date for the currently live date.

### Changes data (7)

- `optimoroute_create_order`: Create or update an order. Create one order, or update an existing one, with address geocoding. operation: CREATE (new; errors if orderNo exists), UPDATE (existing only), MERGE (create or update only the fields you send — safest for edits), SYNC (create or REPLACE all fields with what you send). CREATE/SYNC/MERGE of a new order need date, type, location and orderNo or id. A location is either an existing locationNo alone, an address to geocode, or latitude+longitude+locationName.
- `optimoroute_create_or_update_orders`: Create or update orders in bulk. Create, update or replace up to 500 orders in one call. No geocoding here: each location must be an existing locationNo or carry latitude+longitude (+ locationNo, address or locationName). Per order, operation MERGE/SYNC/CREATE/UPDATE works as in optimoroute\_create\_order; by default an order matched by id or orderNo is updated with only the fields sent, otherwise created. Returns a per-order success list.
- `optimoroute_start_planning`: Start route planning. Start OptimoRoute's route optimization for a date (or a dateRange for weekly planning, if the plan allows). With the default startWith EMPTY, existing routes for that date are REPLACED; use startWith CURRENT (+ lockType) to keep them. Returns a planningId — poll it with optimoroute\_get\_planning\_status, then read the result with optimoroute\_get\_routes. Can be cancelled with optimoroute\_stop\_planning.
- `optimoroute_stop_planning`: Stop route planning. Stop a running planning (optimization) process by its planningId.
- `optimoroute_update_driver_parameters`: Update a driver's parameters for a date. Change one driver's setup for one date: enable/disable, work hours, assigned vehicle, vehicle capacities, start/end location. WARNING: any existing route for that driver on that date is UNSCHEDULED; re-run planning afterwards. Start/end locations also apply to future optimizations.
- `optimoroute_update_completion_details`: Update order completion status. Set the completion status of up to 500 orders (e.g. mark success, failed or cancelled from an external system), optionally with service start/end times. Each time takes unixTimestamp, utcTime or localTime. Reversible by setting the status again. Returns a per-order success list.
- `optimoroute_send_routes`: Send routes to drivers. Dispatch the routes for a date to the drivers' mobile app (the web app's Send Routes). This makes that date the live routes and CANNOT be unsent. sendNotifications defaults to FALSE here (OptimoRoute's own default is true); set it true only when you mean to email/SMS customers per the account's Order Tracking settings. Returns ERR\_NOTHING\_TO\_SEND if nothing changed since the last send. Confirm with optimoroute\_get\_dispatch\_status.

### Your UsefulAPI plan (4)

- `optimoroute_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `optimoroute_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OptimoRoute tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `optimoroute_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OptimoRoute (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `optimoroute_cancel_subscription`: Cancel the paid plan. Cancel every paid OptimoRoute subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run optimoroute\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OptimoRoute in Claude or ChatGPT?

See the planned routes for a day. Check delivery status, ETA and proof of delivery. Find failed, rejected or unscheduled orders. Follow driver events on the live routes. Create or update delivery orders. Plan routes for a date and send them to drivers. See [what you can do](https://usefulapi.io/optimoroute/#uses) for the details.

### Is this an official OptimoRoute product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OptimoRoute. The server calls the OptimoRoute API with your own OptimoRoute access, so it sees only the data that your account can see.

### How do I connect OptimoRoute to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OptimoRoute by UsefulAPI** and the URL `https://optimoroute.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **OptimoRoute WS API key**. Then turn on **OptimoRoute by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http optimoroute https://optimoroute.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/optimoroute/#connect).

### How do I connect OptimoRoute to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OptimoRoute by UsefulAPI** and the URL `https://optimoroute.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **OptimoRoute WS API key**. Then install **OptimoRoute by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OptimoRoute MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **OptimoRoute WS API key**. See [Before you connect](https://usefulapi.io/optimoroute/#setup) for where to find it.

### Do I put my OptimoRoute key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OptimoRoute WS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OptimoRoute credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OptimoRoute API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OptimoRoute.

### Can the AI change my OptimoRoute data?

Yes, if you approve it. 7 of the 15 OptimoRoute tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`optimoroute_usage_status` is free). They do not change the limits of the OptimoRoute API, which still apply. Each subscription covers this OptimoRoute server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `optimoroute_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `optimoroute_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `optimoroute_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OptimoRoute tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `optimoroute_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OptimoRoute MCP server page](https://usefulapi.io/optimoroute/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
