# ShipHero MCP server

> Read orders, stock, shipments, returns and warehouse locations in ShipHero. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ShipHero).

- Server URL: https://shiphero.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shiphero/

## Connect ShipHero to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ShipHero by UsefulAPI, URL https://shiphero.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ShipHero%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshiphero.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shiphero https://shiphero.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shiphero@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ShipHero by UsefulAPI' https://shiphero.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shiphero --url https://shiphero.usefulapi.io/mcp`, then `codex mcp login shiphero`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ShipHero by UsefulAPI, URL https://shiphero.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ShipHero by UsefulAPI, URL https://shiphero.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shiphero.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShipHero Bearer Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In ShipHero, open **Dashboard → Users**, click **+ Add Third-Party Developer**, then copy the **Bearer Token**. It expires after 28 days; create a new one then. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which SKUs are low on stock in our warehouse right now?
- Show me orders that are still pending and were placed this week.
- What is the tracking number and status of the shipment for order 10582?
- List the returns opened in the last seven days and their reasons.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ShipHero server only.

## Tools (15)

### Read only (11)

- `shiphero_get_account`: Get the connected account. Show the ShipHero user and account behind the access token: user id, email, and account id, whether the account is a 3PL, and whether it runs several warehouses. Good first call to check the connection. ShipHero GraphQL: me.
- `shiphero_list_orders`: List orders. List orders with status, totals, hold-related tags and dates. Filter by order number, store order id, SKU, email, fulfillment status, warehouse, tag, or update/order-date range. Use shiphero\_get\_order for shipping address and line items. ShipHero GraphQL: orders.
- `shiphero_get_order`: Get an order. Get one order by its ShipHero id (from shiphero\_list\_orders), with the shipping address, totals, tags and line items (SKU, quantity, fulfillment status, warehouse). ShipHero GraphQL: order.
- `shiphero_list_products`: List products. List products (SKUs) with name, barcode, price and kit or dropship flags. Filter by SKU, tag, or update range. Use shiphero\_get\_product for stock per warehouse. ShipHero GraphQL: products.
- `shiphero_get_product`: Get a product and its stock. Get one product by id, SKU or barcode, with stock per warehouse: on hand, allocated, available, backorder and in-tote quantities. Give one of id, sku or barcode. ShipHero GraphQL: product.
- `shiphero_list_shipments`: List shipments. List shipments with the order they belong to, warehouse, creation date and shipped or delivered flags. Filter by order id, date range, or customer account (3PL). Use shiphero\_get\_shipment for tracking numbers. ShipHero GraphQL: shipments.
- `shiphero_get_shipment`: Get a shipment. Get one shipment by ShipHero id, with its shipping labels (carrier, tracking number, status) and line items. ShipHero GraphQL: shipment.
- `shiphero_list_returns`: List returns. List returns (RMAs) with their order, reason, status and label type. Filter by order id, warehouse, or update range. ShipHero GraphQL: returns.
- `shiphero_get_return`: Get a return. Get one return by ShipHero id, with its status, reason, label type, label cost and return labels (carrier and tracking number). ShipHero GraphQL: return.
- `shiphero_list_locations`: List warehouse locations. List warehouse bin locations with their zone, type, and whether they are pickable or sellable. Filter by warehouse, SKU, name, or pickable and sellable flags. ShipHero GraphQL: locations.
- `shiphero_list_vendors`: List vendors. List the vendors (suppliers) of the account with name, email, account number and currency. Use them with purchase order data. ShipHero GraphQL: vendors.

### Your UsefulAPI plan (4)

- `shiphero_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shiphero_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ShipHero tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shiphero_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ShipHero (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shiphero_cancel_subscription`: Cancel the paid plan. Cancel every paid ShipHero subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shiphero\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ShipHero in Claude or ChatGPT?

Check stock levels per SKU and warehouse. Review pending orders and their line items. Find the tracking number of an order. Review returns and their reasons. Check which bin locations can be picked. See [what you can do](https://usefulapi.io/shiphero/#uses) for the details.

### Is this an official ShipHero product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ShipHero. The server calls the ShipHero API with your own ShipHero access, so it sees only the data that your account can see.

### How do I connect ShipHero to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ShipHero by UsefulAPI** and the URL `https://shiphero.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ShipHero Bearer Token**. Then turn on **ShipHero by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shiphero https://shiphero.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shiphero/#connect).

### How do I connect ShipHero to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ShipHero by UsefulAPI** and the URL `https://shiphero.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ShipHero Bearer Token**. Then install **ShipHero by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ShipHero MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ShipHero Bearer Token**. See [Before you connect](https://usefulapi.io/shiphero/#setup) for where to find it.

### Do I put my ShipHero key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShipHero Bearer Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ShipHero credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ShipHero API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ShipHero.

### Can the AI change my ShipHero data?

All 11 ShipHero tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shiphero_usage_status` is free). They do not change the limits of the ShipHero API, which still apply. Each subscription covers this ShipHero server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shiphero_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shiphero_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shiphero_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ShipHero tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shiphero_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ShipHero MCP server page](https://usefulapi.io/shiphero/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
