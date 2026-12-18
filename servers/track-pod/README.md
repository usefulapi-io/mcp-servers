# Track-POD MCP server

> Read Track-POD orders, routes, drivers, vehicles and proof of delivery; create orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Track-POD).

- Server URL: https://track-pod.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/track-pod/

## Connect Track-POD to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Track-POD by UsefulAPI, URL https://track-pod.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Track-POD%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftrack-pod.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http track-pod https://track-pod.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install track-pod@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Track-POD by UsefulAPI' https://track-pod.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add track-pod --url https://track-pod.usefulapi.io/mcp`, then `codex mcp login track-pod`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Track-POD by UsefulAPI, URL https://track-pod.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Track-POD by UsefulAPI, URL https://track-pod.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://track-pod.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Track-POD API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Track-POD go to **Settings → API key** and copy the key. API access depends on your Track-POD plan. Your key is used only to call the Track-POD API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which deliveries are planned for today and what is their status?
- Show today's routes with their drivers and vehicles.
- Show the proof of delivery for order 2031.
- Which orders changed delivery status in the last few hours?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Track-POD server only.

## Tools (20)

### Read only (15)

- `trackpod_list_orders`: List orders for a day. List the orders of one day — by order date (GET /Order/Date/{date}) or by planned route date (GET /Order/Route/Date/{date}) — with optional filters on delivery status, driver and route number. Track-POD returns the whole day at once; this tool pages it (offset/limit) and reports the total. Times are the account's local times.
- `trackpod_list_orders_changed_since`: List orders with a recent status change. List orders whose delivery status changed after a moment in the last 24 hours (GET /Order/Status/Date/{date-time}; Track-POD accepts no earlier time than UTC now − 1 day). Good for 'what was delivered / failed since this morning'. Paged here (offset/limit).
- `trackpod_list_route_orders`: List the orders of a route. List the orders on one route, in route order, by route code (GET /Order/Route/Code/{code}). Paged here (offset/limit).
- `trackpod_get_order`: Get an order. Get one order with every field: client, address, time slot, goods lines, route, driver, delivery status, ETA, signature/photo links and tracking link. Pass exactly one of number, order\_id or track\_id (GET /Order/Number|Id|TrackId/{…}). A removed order answers with who removed it (HTTP 410).
- `trackpod_find_orders_by_number`: Find orders by number. List the last 25 orders that share one order number (re-deliveries, repeated jobs) — GET /Order/Number/{number}/List. Use it when an order number was reused and trackpod\_get\_order returns only one of them.
- `trackpod_get_proof_of_delivery`: Get proof of delivery. Get the electronic proof of delivery (ePOD) of one order: status and status time/GPS, who signed, signature and photo links (valid 24 h), driver comment, reject reasons, delivered vs ordered goods quantities, cash collected, customer feedback and the PDF delivery-note link (ReportUrl, valid 1 h). Pass exactly one of number, order\_id or track\_id.
- `trackpod_list_reject_reasons`: List reject reasons. List the account's reasons for not delivering / not collecting: site, order, goods and scanning issues.
- `trackpod_list_routes`: List routes for a day. List the routes of one day (GET /Route/Date/{date}): code, status (Draft, Ready, Loaded, InProgress, Closed), driver, vehicle, planned vs actual start/finish, distance, cost, current GPS position, and per-route order counts by status. Paged here (offset/limit).
- `trackpod_get_route`: Get a route. Get one route with its status, driver, vehicle, timings, distance, cost, current GPS position and its orders. Pass exactly one of route\_code or route\_id.
- `trackpod_get_route_track`: Get a route's GPS track. Get the driver's recorded GPS track of a route (latitude, longitude, speed in m/s, time) — GET /Route/Track/Code|Id/{…}. Pass exactly one of route\_code or route\_id. Points are paged here (offset/limit, max 1000 per call).
- `trackpod_list_drivers`: List drivers. List the account's drivers: name, username, phone, vehicle, depot, zone, teams and active flag (GET /Driver). Paged here.
- `trackpod_get_driver`: Get a driver. Get one driver by Track-POD id (UUID) or by username (GET /Driver/Id/{id} or /Driver/Username/{username}). Pass exactly one.
- `trackpod_list_vehicles`: List vehicles. List the account's vehicles: plate number, assigned driver, depot, capacity (weight/volume/pallets/size), limits, costs, type and carrier (GET /Vehicle, optional plate-number filter). Paged here.
- `trackpod_get_vehicle`: Get a vehicle. Get one vehicle by its Track-POD id (an integer, from trackpod\_list\_vehicles) — GET /Vehicle/{id}.
- `trackpod_list_vehicle_checks`: List vehicle checks. Driver vehicle inspections (before/after route): checklist items with pass/fail, notes, photo links (valid 24 h), odometer and signature. date only: every check of that day (GET /VehicleCheck/Date/{date}); date + vehicle\_number: that vehicle's checks of the day; vehicle\_number only: that vehicle's last check.

### Changes data (1)

- `trackpod_create_order`: Create an order. Create ONE REAL unscheduled order in Track-POD (POST /Order): a delivery or a collection for a client at an address, ready to be planned into a route by a dispatcher. It does not create or optimise routes. Depending on the account's notification settings the customer may later receive SMS/e-mail updates about it. Confirm the details with the user first. Address and client are required; Track-POD geocodes the address unless you pass address\_lat/address\_lon.

### Your UsefulAPI plan (4)

- `trackpod_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `trackpod_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Track-POD tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `trackpod_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Track-POD (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `trackpod_cancel_subscription`: Cancel the paid plan. Cancel every paid Track-POD subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run trackpod\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Track-POD in Claude or ChatGPT?

Review a day's orders by delivery status. Check the proof of delivery for an order. Follow a route and its driver. Review driver vehicle inspections. Look up drivers and vehicles. Create a delivery or collection order. See [what you can do](https://usefulapi.io/track-pod/#uses) for the details.

### Is this an official Track-POD product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Track-POD. The server calls the Track-POD API with your own Track-POD access, so it sees only the data that your account can see.

### How do I connect Track-POD to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Track-POD by UsefulAPI** and the URL `https://track-pod.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Track-POD API key**. Then turn on **Track-POD by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http track-pod https://track-pod.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/track-pod/#connect).

### How do I connect Track-POD to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Track-POD by UsefulAPI** and the URL `https://track-pod.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Track-POD API key**. Then install **Track-POD by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Track-POD MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Track-POD API key**. See [Before you connect](https://usefulapi.io/track-pod/#setup) for where to find it.

### Do I put my Track-POD key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Track-POD API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Track-POD credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Track-POD API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Track-POD.

### Can the AI change my Track-POD data?

Yes, if you approve it. 1 of the 16 Track-POD tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`trackpod_usage_status` is free). They do not change the limits of the Track-POD API, which still apply. Each subscription covers this Track-POD server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `trackpod_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `trackpod_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `trackpod_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Track-POD tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `trackpod_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Track-POD MCP server page](https://usefulapi.io/track-pod/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
