# Shiprocket MCP server

> Read orders, shipments, couriers and tracking; create orders and book AWBs in Shiprocket. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shiprocket).

- Server URL: https://shiprocket.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shiprocket/

## Connect Shiprocket to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shiprocket by UsefulAPI, URL https://shiprocket.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shiprocket%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshiprocket.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shiprocket https://shiprocket.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shiprocket@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shiprocket by UsefulAPI' https://shiprocket.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shiprocket --url https://shiprocket.usefulapi.io/mcp`, then `codex mcp login shiprocket`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shiprocket by UsefulAPI, URL https://shiprocket.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shiprocket by UsefulAPI, URL https://shiprocket.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shiprocket.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shiprocket API user email** and **Shiprocket API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API user in Shiprocket under **Settings → API → Add New API User**. Give it only the modules you need; the password is shown once when the user is created. Your credentials are encrypted in your connection and are used only to sign in to the Shiprocket API. Changing or disabling the API user stops this connection. [API reference](https://apidocs.shiprocket.in/).

## Example requests

- What is my Shiprocket wallet balance, and which orders are still waiting for a pickup?
- Check whether Shiprocket can deliver from 110030 to 400001 as cash on delivery, 1.5 kg.
- Track the shipment with AWB 14112322108492 and tell me the last scan.
- Create a prepaid order for the two items in order 1044 and assign the cheapest courier.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shiprocket server only.

## Tools (17)

### Read only (10)

- `shiprocket_get_wallet_balance`: Get wallet balance. Get the prepaid wallet balance of the Shiprocket account. Shipments are charged from this wallet. Use it before booking a shipment.
- `shiprocket_list_pickup_locations`: List pickup locations. List the pickup addresses saved in the Shiprocket account. A new order must use one of these names as its pickup\_location.
- `shiprocket_list_channels`: List sales channels. List the sales channels (stores and marketplaces) integrated with the Shiprocket account, with their channel ids.
- `shiprocket_list_couriers`: List couriers. List the courier partners available to the account with their counts (serviceable and pickup pincodes, RTO and ODA counts). Use the courier ids in shiprocket\_assign\_awb.
- `shiprocket_list_orders`: List orders. List orders in the Shiprocket account, newest first by default. Filter by date range, status, payment method, channel or a search term (AWB or the merchant's channel order id). Use the returned Shiprocket order id with shiprocket\_get\_order.
- `shiprocket_get_order`: Get an order. Get one order with its products and shipment details, by the Shiprocket order id (not the merchant's order id).
- `shiprocket_list_shipments`: List shipments. List shipments in the account with their AWB codes, couriers and statuses. Filter by id or another field.
- `shiprocket_check_serviceability`: Check courier serviceability. Check which couriers serve a route between two postcodes, with the estimated delivery time and the rate for each. Give an order\_id, or give cod and weight.
- `shiprocket_track_awb`: Track a shipment by AWB. Get the tracking events of a shipment by its AWB code: current status, scans with locations and dates, and the expected delivery date.
- `shiprocket_track_shipment`: Track a shipment by id. Get the tracking events of a shipment by its Shiprocket shipment id.

### Changes data (3)

- `shiprocket_create_order`: Create a custom order. Create a custom order in Shiprocket (not stored in a catalogue). It is real account data: a second call with the same order\_id fails, so check the id first. Set shipping\_is\_billing to false to give separate shipping details. Use a pickup\_location name from shiprocket\_list\_pickup\_locations.
- `shiprocket_assign_awb`: Assign an AWB to a shipment. Book a courier for a shipment and get its AWB code. It charges the wallet. Give courier\_id from shiprocket\_list\_couriers, or omit it for the default courier. This tool does not request a courier pickup; request it in the Shiprocket panel.
- `shiprocket_cancel_orders`: Cancel orders. Cancel created orders by their Shiprocket order ids (the numeric id from shiprocket\_list\_orders, not your own order\_id). A cancelled order's own order\_id cannot be reused for a new order.

### Your UsefulAPI plan (4)

- `shiprocket_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shiprocket_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shiprocket tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shiprocket_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shiprocket (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shiprocket_cancel_subscription`: Cancel the paid plan. Cancel every paid Shiprocket subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shiprocket\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shiprocket in Claude or ChatGPT?

Check the wallet and orders waiting for pickup. Compare couriers for a route before booking. Track a shipment by AWB or shipment id. Create a custom order and book its courier. Cancel an order created by mistake. See [what you can do](https://usefulapi.io/shiprocket/#uses) for the details.

### Is this an official Shiprocket product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shiprocket. The server calls the Shiprocket API with your own Shiprocket access, so it sees only the data that your account can see.

### How do I connect Shiprocket to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shiprocket by UsefulAPI** and the URL `https://shiprocket.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shiprocket API user email** and **Shiprocket API user password**. Then turn on **Shiprocket by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shiprocket https://shiprocket.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shiprocket/#connect).

### How do I connect Shiprocket to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shiprocket by UsefulAPI** and the URL `https://shiprocket.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shiprocket API user email** and **Shiprocket API user password**. Then install **Shiprocket by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shiprocket MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shiprocket API user email** and **Shiprocket API user password**. See [Before you connect](https://usefulapi.io/shiprocket/#setup) for where to find them.

### Do I put my Shiprocket key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shiprocket API user email** and **Shiprocket API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shiprocket credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shiprocket API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shiprocket.

### Can the AI change my Shiprocket data?

Yes, if you approve it. 3 of the 13 Shiprocket tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shiprocket_usage_status` is free). They do not change the limits of the Shiprocket API, which still apply. Each subscription covers this Shiprocket server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shiprocket_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shiprocket_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shiprocket_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shiprocket tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shiprocket_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shiprocket MCP server page](https://usefulapi.io/shiprocket/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
