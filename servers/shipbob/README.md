# ShipBob MCP server

> Read orders, shipments, tracking and stock; create or cancel orders in ShipBob. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ShipBob).

- Server URL: https://shipbob.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shipbob/

## Connect ShipBob to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ShipBob by UsefulAPI, URL https://shipbob.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ShipBob%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshipbob.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shipbob https://shipbob.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shipbob@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ShipBob by UsefulAPI' https://shipbob.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shipbob --url https://shipbob.usefulapi.io/mcp`, then `codex mcp login shipbob`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ShipBob by UsefulAPI, URL https://shipbob.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ShipBob by UsefulAPI, URL https://shipbob.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shipbob.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShipBob Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in ShipBob under **Integrations → API Tokens → Generate New Token**, signed in as the **root user**. The token does not expire; you can revoke it there at any time. It is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which orders shipped yesterday, and what is the tracking number for each one?
- Show me the inventory levels for SKU ABC-123 in each fulfillment center.
- List the warehouse receiving orders that are still in transit.
- Cancel order 123456 if it has not shipped yet.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ShipBob server only.

## Tools (24)

### Read only (17)

- `shipbob_list_channels`: List sales channels. List the sales channels of the account behind this token. Call this first: the channel id it returns is the `channel_id` that the write tools need.
- `shipbob_list_orders`: List orders. List orders, newest first by default. Filter by your reference ids, a created-date window, or a last-updated window.
- `shipbob_get_order`: Get order. Get one order by its ShipBob order id, with its products and recipient.
- `shipbob_list_order_shipments`: List order shipments. List the shipments (parcels) that ShipBob created for one order.
- `shipbob_get_shipment`: Get shipment. Get one shipment by its ShipBob shipment id: status, carrier, tracking and line items.
- `shipbob_get_shipment_timeline`: Get shipment timeline. Get the status history of one shipment, step by step, with timestamps.
- `shipbob_get_tracking`: Get tracking by tracking number. Get carrier tracking events for one or more carrier tracking numbers.
- `shipbob_list_products`: List products. List products in the catalog. Search by name, SKU or free text.
- `shipbob_get_product`: Get product. Get one product with its variants, by ShipBob product id.
- `shipbob_list_inventory`: List inventory items. List inventory items (one per SKU) with their status.
- `shipbob_list_inventory_levels`: List inventory levels. List on-hand, committed and available stock per inventory item across fulfillment centers.
- `shipbob_list_receiving_orders`: List warehouse receiving orders. List inbound warehouse receiving orders (WROs): stock on its way to a fulfillment center.
- `shipbob_get_receiving_order`: Get warehouse receiving order. Get one warehouse receiving order (WRO) by id, with its status and expected items.
- `shipbob_list_returns`: List returns. List return orders, filtered by return id, reference id (RMA number), status or date.
- `shipbob_list_fulfillment_centers`: List fulfillment centers. List the ShipBob fulfillment centers (warehouses) of the account.
- `shipbob_list_locations`: List locations. List the account's inventory locations, with receiving and access flags.
- `shipbob_list_invoices`: List invoices. List ShipBob invoices for a date window (default: the last month).

### Changes data (3)

- `shipbob_create_order`: Create order. Create a fulfillment order that ShipBob will pick, pack and ship. This is a live write: it can incur shipping and fulfillment fees. Get channel\_id from shipbob\_list\_channels.
- `shipbob_cancel_order`: Cancel order. Cancel an order that has not shipped. A cancel is final for that order; ShipBob may refuse it after picking starts.
- `shipbob_update_shipment_address`: Update shipment address. Replace the delivery address of a shipment that has not shipped yet. Sends the full new address.

### Your UsefulAPI plan (4)

- `shipbob_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shipbob_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ShipBob tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shipbob_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ShipBob (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shipbob_cancel_subscription`: Cancel the paid plan. Cancel every paid ShipBob subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shipbob\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ShipBob in Claude or ChatGPT?

Follow an order from shipment to delivery. Check stock across fulfillment centers. Follow inbound stock still in transit. Create a fulfillment order for a channel. Cancel an order that has not shipped. See [what you can do](https://usefulapi.io/shipbob/#uses) for the details.

### Is this an official ShipBob product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ShipBob. The server calls the ShipBob API with your own ShipBob access, so it sees only the data that your account can see.

### How do I connect ShipBob to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ShipBob by UsefulAPI** and the URL `https://shipbob.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ShipBob Personal Access Token**. Then turn on **ShipBob by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shipbob https://shipbob.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shipbob/#connect).

### How do I connect ShipBob to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ShipBob by UsefulAPI** and the URL `https://shipbob.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ShipBob Personal Access Token**. Then install **ShipBob by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ShipBob MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ShipBob Personal Access Token**. See [Before you connect](https://usefulapi.io/shipbob/#setup) for where to find it.

### Do I put my ShipBob key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShipBob Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ShipBob credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ShipBob API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ShipBob.

### Can the AI change my ShipBob data?

Yes, if you approve it. 3 of the 20 ShipBob tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shipbob_usage_status` is free). They do not change the limits of the ShipBob API, which still apply. Each subscription covers this ShipBob server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shipbob_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shipbob_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shipbob_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ShipBob tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shipbob_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ShipBob MCP server page](https://usefulapi.io/shipbob/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
