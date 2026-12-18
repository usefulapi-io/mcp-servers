# Shipday MCP server

> Read Shipday orders, carriers and delivery status; create orders and assign drivers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shipday).

- Server URL: https://shipday.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shipday/

## Connect Shipday to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shipday by UsefulAPI, URL https://shipday.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shipday%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshipday.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shipday https://shipday.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shipday@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shipday by UsefulAPI' https://shipday.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shipday --url https://shipday.usefulapi.io/mcp`, then `codex mcp login shipday`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shipday by UsefulAPI, URL https://shipday.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shipday by UsefulAPI, URL https://shipday.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shipday.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shipday API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Shipday Dispatch Dashboard → **My Account** → API key. Your key is used only to call the Shipday API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which delivery orders are active right now?
- Which drivers are on shift at the moment?
- How many delivery orders did we place yesterday and what are their statuses?
- Assign delivery order 1055 to our driver Tom Brown.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this Shipday server only.

## Tools (18)

### Read only (10)

- `shipday_list_active_orders`: List active orders. List the account's active (not yet completed) delivery orders with customer, pickup location (restaurant), assigned carrier/driver, timeline (activityLog), costs, payment method and orderStatus.orderState. Good first call.
- `shipday_get_order`: Get order by order number. Get the details of a delivery order by its order number (the merchant's reference, `orderNumber`). Returns an array, since several orders can share one order number. Includes the numeric orderId needed by the write tools, the carrier, tracking link and status.
- `shipday_query_orders`: Search orders (history). Search delivery orders, including completed ones, by placement-time window and status, with row-based paging: start\_cursor/end\_cursor select rows (10 per call by default, e.g. 1–10, then 11–20; at most 100 per call) sorted newest first. Dates must be real ISO 8601 times with a timezone; they are sent in UTC, and start\_time must not be later than end\_time. Each row has timestamps (placement, assigned, picked up, delivered, failed), totals, driver payment, distance and carrier.
- `shipday_get_pickup_order`: Get a pickup order. Get a pickup (customer collects it) order by its numeric id, with restaurant, customer, items, costs, expected pickup date/time and status.
- `shipday_get_delivery_progress`: Get delivery progress and ETA. Real-time delivery progress of an order by its tracking id: status (STARTED, PICKED\_UP, ...), timestamps, the driver's current location and the ETA in minutes. The tracking id is the last part of the order's trackingLink. Shipday's Business Advanced plan only; at most 3 requests per minute per tracking id.
- `shipday_list_carriers`: List carriers (drivers). List the account's carriers (drivers) with id, name, phone, email, isOnShift, isActive and last known location. Use an id here with shipday\_assign\_order\_to\_carrier.
- `shipday_list_on_demand_services`: List on-demand delivery services. List the third-party on-demand delivery services (DoorDash, Uber, ...) available to the account and whether each is enabled.
- `shipday_get_on_demand_estimate`: Get on-demand delivery estimates. Get fee and time estimates from the third-party on-demand delivery services for an existing order (fee, pickup/delivery time, durations, per-service errors). Read only: nothing is booked.
- `shipday_get_on_demand_details`: Get on-demand delivery details. Details of the third-party on-demand delivery booked for an order: provider, reference id, third-party fee, Shipday charge, total billable amount and tracking URL.
- `shipday_check_on_demand_availability`: Check on-demand delivery availability. Quote third-party on-demand delivery for a pickup and delivery address before creating an order: which services can deliver, their fee and pickup/delivery times. Read only: nothing is booked.

### Changes data (4)

- `shipday_create_order`: Create a delivery order. WRITE: insert a new delivery order into Shipday (it appears on the dispatch board; it is not assigned to a driver). Returns the new orderId. Times are UTC.
- `shipday_assign_order_to_carrier`: Assign an order to a driver. WRITE: assign a delivery order to one of the account's own carriers (drivers); the driver is notified in the Shipday driver app. Re-assigning to the same driver changes nothing.
- `shipday_unassign_order`: Unassign an order from its driver. WRITE: remove the driver from a delivery order (it goes back to unassigned).
- `shipday_set_order_ready_to_pickup`: Mark an order ready for pickup. WRITE: set or clear an order's ready-to-pickup flag (tells the driver the order is ready at the pickup location).

### Your UsefulAPI plan (4)

- `shipday_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shipday_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shipday tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shipday_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shipday (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shipday_cancel_subscription`: Cancel the paid plan. Cancel every paid Shipday subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shipday\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shipday in Claude or ChatGPT?

See active delivery orders and their status. Search past orders by time and status. Check which drivers are on shift. Compare on-demand delivery options and fees. Create an order and assign or remove a driver. Mark an order ready for pickup. See [what you can do](https://usefulapi.io/shipday/#uses) for the details.

### Is this an official Shipday product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shipday. The server calls the Shipday API with your own Shipday access, so it sees only the data that your account can see.

### How do I connect Shipday to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shipday by UsefulAPI** and the URL `https://shipday.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shipday API key**. Then turn on **Shipday by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shipday https://shipday.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shipday/#connect).

### How do I connect Shipday to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shipday by UsefulAPI** and the URL `https://shipday.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shipday API key**. Then install **Shipday by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shipday MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shipday API key**. See [Before you connect](https://usefulapi.io/shipday/#setup) for where to find it.

### Do I put my Shipday key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shipday API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shipday credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shipday API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shipday.

### Can the AI change my Shipday data?

Yes, if you approve it. 4 of the 14 Shipday tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shipday_usage_status` is free). They do not change the limits of the Shipday API, which still apply. Each subscription covers this Shipday server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shipday_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shipday_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shipday_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shipday tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shipday_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shipday MCP server page](https://usefulapi.io/shipday/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
