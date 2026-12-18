# Locate2u MCP server

> Read stops, orders, trips and ratings; add notes to stops and shipments in Locate2u. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Locate2u).

- Server URL: https://locate2u.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/locate2u/

## Connect Locate2u to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Locate2u by UsefulAPI, URL https://locate2u.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Locate2u%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flocate2u.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http locate2u https://locate2u.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install locate2u@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Locate2u by UsefulAPI' https://locate2u.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add locate2u --url https://locate2u.usefulapi.io/mcp`, then `codex mcp login locate2u`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Locate2u by UsefulAPI, URL https://locate2u.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Locate2u by UsefulAPI, URL https://locate2u.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://locate2u.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Locate2u Client Id** and **Locate2u Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Locate2u open **Team settings → Apps** and click **+** (a Team Owner can do this). Copy the Client Secret at once: Locate2u shows it only one time. Your credentials are used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which stops are scheduled for tomorrow, and which of them have no driver yet?
- Show me today's trips for every driver with distance and stop counts.
- Find the order with purchase order number PO-1042 and tell me where it is.
- Which deliveries got a low customer rating this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Locate2u server only.

## Tools (38)

### Read only (32)

- `locate2u_get_me`: Get the current user. Get the user that owns the connected app: name, email, role, time zone.
- `locate2u_get_team`: Get the team. Get the connected team with its settings and branding.
- `locate2u_list_team_members`: List team members. List the drivers and staff in the team, optionally with their current location.
- `locate2u_get_team_member`: Get a team member. Get one team member by public user id.
- `locate2u_list_team_regions`: List team regions. List the regions of the team.
- `locate2u_list_warehouses`: List warehouses. List the team's warehouses.
- `locate2u_list_services`: List services. List all services the team offers.
- `locate2u_list_customers`: List customers. List the team's customers.
- `locate2u_search_customers`: Search customers. Search customers by text (name, company, email, phone).
- `locate2u_get_customer`: Get a customer. Get one customer by id.
- `locate2u_search_orders`: Search orders. Search orders by order number, purchase order number, status, payment status, customer or date.
- `locate2u_get_order`: Get an order. Get one order by id.
- `locate2u_find_order`: Find an order by reference. Find a single order by its order number, or by a source and source reference pair.
- `locate2u_list_orders_created`: List orders created in a date range. List orders created between two dates, optionally with stops and items.
- `locate2u_get_stop`: Get a stop. Get one stop (a delivery or pickup) with status, contact, address and time window.
- `locate2u_search_stops`: Find stops by source reference. Find stops by the source reference that the integration stored on them.
- `locate2u_list_scheduled_stops`: List scheduled stops. List stops scheduled for a day (default: today in the team's zone), with paging.
- `locate2u_list_unassigned_stops`: List unassigned stops. List stops that no driver has yet.
- `locate2u_list_stop_notes`: List notes of a stop. List all notes on a stop, with attachments.
- `locate2u_get_stop_pod_answers`: Get proof-of-delivery answers of a stop. Get the answers a driver gave to the proof-of-delivery questions on a stop.
- `locate2u_get_shipment`: Get a shipment. Get a shipment with its pickup and drop stops and items.
- `locate2u_list_unassigned_shipments`: List unassigned shipments. List shipments that no team member has yet.
- `locate2u_list_shipment_notes`: List notes of a shipment. List all notes on a shipment.
- `locate2u_get_team_trips_summary`: Summarize the team's trips for a day. Summary of every trip in the team on a day: driver, distance, time, stop counts, status.
- `locate2u_list_team_trips`: List all trips of the team for a day. All trips (assigned and unassigned) for a day, each with its driver and stops.
- `locate2u_get_driver_trip`: Get a driver's trip for a day. Get the trip of one team member on a day, optionally filtered by status.
- `locate2u_get_trip`: Get a trip by id. Get one trip by id with its stops.
- `locate2u_list_runs`: List runs for a day. List the runs scheduled for a day, optionally for one team member, customer or run number.
- `locate2u_team_travel_statistics`: Team travel statistics. Distance and time driven by the team's members and asset groups over a date range.
- `locate2u_list_customer_ratings`: List delivery ratings. Delivery ratings that customers left for the team's stops over a date range.
- `locate2u_search_items`: Search inventory items. Search inventory items by keyword, warehouse or status.
- `locate2u_get_item`: Get an inventory item. Get one inventory item by id.

### Changes data (2)

- `locate2u_add_stop_note`: Add a note to a stop. WRITE: add a text note to a stop. It is visible to the team and the driver. Each call adds a new note (do not retry blindly).
- `locate2u_add_shipment_note`: Add a note to a shipment. WRITE: add a text note to a shipment, optionally tied to one of its stops. Each call adds a new note (do not retry blindly).

### Your UsefulAPI plan (4)

- `locate2u_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `locate2u_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Locate2u tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `locate2u_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Locate2u (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `locate2u_cancel_subscription`: Cancel the paid plan. Cancel every paid Locate2u subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run locate2u\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Locate2u in Claude or ChatGPT?

Plan tomorrow: stops and missing drivers. Review the trips of every driver for a day. Find an order by its reference. Check proof of delivery and customer ratings. Report the distance driven by the team. Leave a note for the driver on a stop. See [what you can do](https://usefulapi.io/locate2u/#uses) for the details.

### Is this an official Locate2u product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Locate2u. The server calls the Locate2u API with your own Locate2u access, so it sees only the data that your account can see.

### How do I connect Locate2u to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Locate2u by UsefulAPI** and the URL `https://locate2u.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Locate2u Client Id** and **Locate2u Client Secret**. Then turn on **Locate2u by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http locate2u https://locate2u.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/locate2u/#connect).

### How do I connect Locate2u to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Locate2u by UsefulAPI** and the URL `https://locate2u.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Locate2u Client Id** and **Locate2u Client Secret**. Then install **Locate2u by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Locate2u MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Locate2u Client Id** and **Locate2u Client Secret**. See [Before you connect](https://usefulapi.io/locate2u/#setup) for where to find them.

### Do I put my Locate2u key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Locate2u Client Id** and **Locate2u Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Locate2u credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Locate2u API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Locate2u.

### Can the AI change my Locate2u data?

Yes, if you approve it. 2 of the 34 Locate2u tools can create or change data. The other 32 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`locate2u_usage_status` is free). They do not change the limits of the Locate2u API, which still apply. Each subscription covers this Locate2u server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `locate2u_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `locate2u_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `locate2u_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Locate2u tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `locate2u_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Locate2u MCP server page](https://usefulapi.io/locate2u/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
