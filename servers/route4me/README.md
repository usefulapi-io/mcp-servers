# Route4Me MCP server

> Read routes, vehicles and orders; optimize routes and create or update orders in Route4Me. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Route4Me).

- Server URL: https://route4me.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/route4me/

## Connect Route4Me to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Route4Me by UsefulAPI, URL https://route4me.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Route4Me%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Froute4me.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http route4me https://route4me.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install route4me@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Route4Me by UsefulAPI' https://route4me.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add route4me --url https://route4me.usefulapi.io/mcp`, then `codex mcp login route4me`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Route4Me by UsefulAPI, URL https://route4me.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Route4Me by UsefulAPI, URL https://route4me.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://route4me.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Route4Me API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your Route4Me account settings (API key). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our routes are running late today, and which stops are at risk?
- Optimize these 20 delivery addresses into routes for our two vans, starting from the depot.
- Show me the GPS track of vehicle 12 for yesterday afternoon.
- Add this new customer address to the address book and geocode it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Route4Me server only.

## Tools (24)

### Read only (15)

- `route4me_get_account`: Get account. Get the signed-in Route4Me member: name, role, time zone and account status. A good first call to check the connection.
- `route4me_list_users`: List team members. List team members (sub-users), optionally only drivers, and filter by a search query.
- `route4me_list_vehicles`: List vehicles. List fleet vehicles, with an optional search text and an operational filter.
- `route4me_get_vehicle`: Get a vehicle. Get one vehicle by id, with its profile and current state.
- `route4me_get_vehicle_track`: Get vehicle track. Get the recorded GPS track of one vehicle between two times (Unix seconds). vehicle\_id is the vehicle's hex id from route4me\_list\_vehicles.
- `route4me_list_routes`: List routes. List routes with pagination, sorting, grouping and filters. Pass filters as the API expects them (object).
- `route4me_get_route`: Get a route. Get one route by id, with its stops and status.
- `route4me_list_orders`: List orders. List orders with pagination, sorting, a search text and filters (day, status, group).
- `route4me_list_customers`: List customers. List customers with filters, sorting and pagination.
- `route4me_get_customer`: Get a customer. Get one customer by id.
- `route4me_list_facilities`: List facilities. List facilities (depots, warehouses) with a search text and pagination.
- `route4me_list_addresses`: Search addresses. Search the address book with a text query, field selection, filters and paging.
- `route4me_list_groups`: List address groups. List the address book groups (sets of addresses).
- `route4me_geocode_address`: Geocode an address. Turn one street address into coordinates.
- `route4me_list_optimizations`: List or get optimizations. List route optimizations, or get one by optimization\_problem\_id, with state and date filters.

### Changes data (5)

- `route4me_create_optimization`: Create a route optimization. Create and run a route optimization for a list of addresses (lat/lng or address text) with routing parameters. It stores the optimization and its routes in the account.
- `route4me_rerun_optimization`: Re-run a route optimization. Re-optimize an existing optimization after changing its routing parameters or stops. It replaces the stored routes of that optimization.
- `route4me_create_order`: Create an order. Create one order (a delivery or service stop) with its address, time window and contact fields.
- `route4me_update_order`: Update an order. Update one order. order\_id and order\_uuid identify it (from route4me\_list\_orders); the other fields change only when passed.
- `route4me_create_address`: Create an address. Add one address to the address book with its coordinates and optional contact and time-window fields.

### Your UsefulAPI plan (4)

- `route4me_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `route4me_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Route4Me tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `route4me_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Route4Me (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `route4me_cancel_subscription`: Cancel the paid plan. Cancel every paid Route4Me subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run route4me\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Route4Me in Claude or ChatGPT?

Check the routes and stops of the day. Track a vehicle during an afternoon. Optimize a set of stops into routes. Add a new customer address with coordinates. Correct the fields of an order. See [what you can do](https://usefulapi.io/route4me/#uses) for the details.

### Is this an official Route4Me product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Route4Me. The server calls the Route4Me API with your own Route4Me access, so it sees only the data that your account can see.

### How do I connect Route4Me to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Route4Me by UsefulAPI** and the URL `https://route4me.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Route4Me API key**. Then turn on **Route4Me by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http route4me https://route4me.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/route4me/#connect).

### How do I connect Route4Me to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Route4Me by UsefulAPI** and the URL `https://route4me.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Route4Me API key**. Then install **Route4Me by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Route4Me MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Route4Me API key**. See [Before you connect](https://usefulapi.io/route4me/#setup) for where to find it.

### Do I put my Route4Me key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Route4Me API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Route4Me credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Route4Me API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Route4Me.

### Can the AI change my Route4Me data?

Yes, if you approve it. 5 of the 20 Route4Me tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`route4me_usage_status` is free). They do not change the limits of the Route4Me API, which still apply. Each subscription covers this Route4Me server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `route4me_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `route4me_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `route4me_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Route4Me tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `route4me_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Route4Me MCP server page](https://usefulapi.io/route4me/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
