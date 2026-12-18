# Lalamove MCP server

> Read Lalamove cities, vehicles, quotations and orders; quote, place, tip and cancel deliveries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lalamove).

- Server URL: https://lalamove.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lalamove/

## Connect Lalamove to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lalamove by UsefulAPI, URL https://lalamove.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lalamove%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flalamove.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lalamove https://lalamove.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lalamove@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lalamove by UsefulAPI' https://lalamove.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lalamove --url https://lalamove.usefulapi.io/mcp`, then `codex mcp login lalamove`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lalamove by UsefulAPI, URL https://lalamove.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lalamove by UsefulAPI, URL https://lalamove.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lalamove.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key**, **API secret**, **Market** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find them in the **Lalamove Partner Portal** (partnerportal.lalamove.com) under the **Developers** tab; switch the environment at the top right to see the sandbox or the production pair. Production keys (pk_prod / sk_prod) need a topped-up wallet. Choose the market the keys were issued for. Your secret is used only to sign requests to the Lalamove API on your behalf; it is never shown to anyone.

## Example requests

- How much would a motorcycle delivery from our shop in Kowloon Tong to Central cost right now?
- Where is order 107900701184 and which driver has it?
- Which vehicle types does Lalamove offer in Bangkok?
- Place the delivery with that quotation (the price is fine) and add a 20 priority fee if no driver accepts it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Lalamove server only.

## Tools (14)

### Read only (5)

- `lalamove_list_cities`: List cities, vehicles and special requests. The cities of the connected market with the vehicle types (serviceType keys such as MOTORCYCLE or CAR), their size and load, and the special requests each vehicle accepts. Use these exact keys in lalamove\_create\_quotation.
- `lalamove_get_quotation`: Get quotation. A quotation by id: stops (with stopId), vehicle, price breakdown, currency, distance and expiresAt (a quotation can be ordered for 5 minutes).
- `lalamove_get_order`: Get order. One delivery order: status (ASSIGNING\_DRIVER, ON\_GOING, PICKED\_UP, COMPLETED, CANCELED, REJECTED, EXPIRED), price breakdown, driver id, share link, distance, stops with proof of delivery and metadata. Only orders from the last 60 days can be read.
- `lalamove_get_driver`: Get driver and location. The driver of an order: name, phone, masked plate number, photo and last known coordinates (updated about every 10 seconds). Lalamove only shares this from 1 hour before the scheduled pickup (or the driver's arrival, whichever is earlier) until the order is completed; outside that window it answers 403.
- `lalamove_track_order`: Track order. Where is my delivery: the order status, stop-level proof of delivery and share link, plus (when a driver has the order and it is on its way) the driver's name and live coordinates. Two reads: GET /v3/orders/{orderId} and, if a driver is assigned and the order is ON\_GOING or PICKED\_UP, GET /v3/orders/{orderId}/drivers/{driverId}.

### Changes data (5)

- `lalamove_create_quotation`: Get a delivery quotation. Price a delivery: 2-16 stops (the first is the pickup, the rest are drop-offs), a vehicle type and optional extras. Returns quotationId, per-stop stopId, the price breakdown and currency, distance and expiresAt (about 5 minutes). It creates a quotation only: nothing is ordered and nothing is charged. Get the vehicle keys from lalamove\_list\_cities. Show the price to the user before placing an order.
- `lalamove_place_order`: Place delivery order (charges the wallet). WRITE, SPENDS MONEY: order a delivery from a quotation. In production the total price is charged to the prepaid Lalamove wallet and a driver is dispatched; cancellation is only free within Lalamove's policy. Only call it after the user has seen the quotation price and said yes. confirm\_total must equal the quotation total (it is checked against Lalamove, and an expired quotation is refused). The recipients are given in stop order and matched to the quotation's drop-off stops by the tool. The order is placed once: do not retry after an error without checking lalamove\_get\_order.
- `lalamove_add_priority_fee`: Add priority fee (tip, charges the wallet). WRITE, SPENDS MONEY: add a priority fee (tip) to an order to attract a driver. Only possible before a driver accepts the order. The amount replaces the earlier fee and must be higher than it; the difference is charged to the wallet. Amount in the market's currency (see the order's priceBreakdown.currency).
- `lalamove_cancel_order`: Cancel order. WRITE, DESTRUCTIVE: cancel a delivery order. Lalamove only allows it while the order is ASSIGNING\_DRIVER, or less than 5 minutes after a driver accepted it; otherwise it answers ERR\_CANCELLATION\_FORBIDDEN. A cancelled order cannot be revived, only re-placed from a new quotation.
- `lalamove_change_driver`: Change driver. WRITE: ask Lalamove to replace the driver of an order (no extra fee). Allowed 15 minutes after the driver was matched and before pickup; the order goes back to ASSIGNING\_DRIVER and a new driver is looked for. Needs the current driver id from lalamove\_get\_order.

### Your UsefulAPI plan (4)

- `lalamove_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lalamove_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lalamove tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lalamove_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lalamove (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lalamove_cancel_subscription`: Cancel the paid plan. Cancel every paid Lalamove subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lalamove\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lalamove in Claude or ChatGPT?

Check which vehicle types a city offers. Track a delivery and see its driver. Get a price quote for a delivery. Place a delivery order from a quotation. Add a priority fee, change the driver or cancel. See [what you can do](https://usefulapi.io/lalamove/#uses) for the details.

### Is this an official Lalamove product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lalamove. The server calls the Lalamove API with your own Lalamove access, so it sees only the data that your account can see.

### How do I connect Lalamove to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lalamove by UsefulAPI** and the URL `https://lalamove.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key**, **API secret**, **Market** and **Environment**. Then turn on **Lalamove by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lalamove https://lalamove.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lalamove/#connect).

### How do I connect Lalamove to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lalamove by UsefulAPI** and the URL `https://lalamove.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key**, **API secret**, **Market** and **Environment**. Then install **Lalamove by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lalamove MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key**, **API secret**, **Market** and **Environment**. See [Before you connect](https://usefulapi.io/lalamove/#setup) for where to find them.

### Do I put my Lalamove key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key**, **API secret**, **Market** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lalamove credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lalamove API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lalamove.

### Can the AI change my Lalamove data?

Yes, if you approve it. 5 of the 10 Lalamove tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lalamove_usage_status` is free). They do not change the limits of the Lalamove API, which still apply. Each subscription covers this Lalamove server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lalamove_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lalamove_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lalamove_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lalamove tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lalamove_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lalamove MCP server page](https://usefulapi.io/lalamove/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
