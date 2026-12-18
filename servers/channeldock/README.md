# ChannelDock MCP server

> Read orders, stock, shipments and returns; update stock and add order notes in ChannelDock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ChannelDock).

- Server URL: https://channeldock.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/channeldock/

## Connect ChannelDock to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ChannelDock by UsefulAPI, URL https://channeldock.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ChannelDock%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchanneldock.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http channeldock https://channeldock.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install channeldock@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ChannelDock by UsefulAPI' https://channeldock.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add channeldock --url https://channeldock.usefulapi.io/mcp`, then `codex mcp login channeldock`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ChannelDock by UsefulAPI, URL https://channeldock.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ChannelDock by UsefulAPI, URL https://channeldock.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://channeldock.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ChannelDock API key** and **ChannelDock API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in ChannelDock → **Settings → API & Webhooks** → Generate new API keys. Use one key pair for this integration. Your key pair is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which orders from the last 24 hours still have no shipment?
- How much stock do we have for the EAN 8719326583631, and in which stock sections?
- Show me the activity log of order 12345 and add a note that it was picked in warehouse A.
- List our open returns and the orders they belong to.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ChannelDock server only.

## Tools (25)

### Read only (19)

- `channeldock_check_auth`: Check API key. Check that the configured ChannelDock API key pair is valid. Returns the API's confirmation message. Calls GET /api/v2/.
- `channeldock_list_orders`: List orders. List the seller's orders with order lines, status, totals, and channel. Filter by sales channel, status, or last-updated window. Calls GET /api/v2/seller/orders.
- `channeldock_search_order`: Search order by number. Find one order by its order number: the ChannelDock order id, the channel's remote order id, or the sequence order id. Calls POST /api/v2/seller/searchorder.
- `channeldock_list_order_logs`: List order log. Read the activity log of one order: status changes, label events, and manual notes. Use the internal ChannelDock order id, not the channel order number. Calls GET /api/v2/seller/orderlogs.
- `channeldock_list_inventory`: List products and stock. List the seller's main products with stock levels, EAN, SKU, prices, and dimensions. Look up by EAN or SKU, or pass up to 50 values in eans or skus (comma-separated). Calls GET /api/v2/seller/inventory.
- `channeldock_list_listings`: List marketplace listings. List the seller's marketplace listings: title, description, price, category, and publish state per sales channel. Calls GET /api/v2/seller/listings.
- `channeldock_list_bundles`: List bundles. List bundle products (a parent product with child products and quantities). Filter by product id, EAN, or SKU of the parent. Calls GET /api/v2/seller/bundles.
- `channeldock_list_product_tags`: List product tags. List the seller's product tags with their colors. Calls GET /api/v2/seller/product-tags.
- `channeldock_list_variant_groups`: List variant groups. List variant groups (products that are variants of one family), or the group of one product. Calls GET /api/v2/seller/variant-groups.
- `channeldock_list_stock_locations`: List stock locations. List the stock locations (where stock sits on which shelf) of the seller's own warehouse. Calls GET /api/v2/seller/stocklocations.
- `channeldock_list_stock_sections`: List stock sections. List stock sections (physical shelves or locations) of the seller's warehouse. Calls GET /api/v2/seller/stocksections.
- `channeldock_list_warehouses`: List warehouses. List the seller's warehouses with their priority and whether they accept orders. Calls GET /api/v2/seller/warehouses.
- `channeldock_list_channels`: List connected channels. List the seller's connected integrations: sales channels, fulfillment, and carriers, with status. Credentials are not returned. Calls GET /api/v2/seller/channels.
- `channeldock_list_shipments`: List shipments. List shipments (shipping labels) with their carrier, tracking reference, status, and order lines. Labels are not included. Calls GET /api/v2/seller/shipment.
- `channeldock_list_returns`: List returns. List customer returns with their order, handling status, and comments. Calls GET /api/v2/seller/returns.
- `channeldock_list_carriers`: List carriers. List the carrier codes and carrier names that ChannelDock knows, for example postnl = PostNL. This is a catalog, not the seller's own shipping setup. Calls GET /api/v2/seller/carriers.
- `channeldock_list_deliveries`: List pending deliveries. List pending inbound deliveries (purchase orders from suppliers) and outbound replenishment deliveries, with dates and batch or expiry data. Calls GET /api/v2/seller/delivery.
- `channeldock_list_suppliers`: List suppliers. List suppliers with contact details, payment terms, and VAT number. Calls GET /api/v2/seller/suppliers.
- `channeldock_list_tasks`: List tasks. List the seller's internal tasks (for example, a stock count or a follow-up), with status and planned time. Returns all statuses unless status is set. Calls GET /api/v2/seller/tasks.

### Changes data (2)

- `channeldock_update_product`: Update a product. Update one product's stock (corrected\_stock), price, title, EAN, or product reference. Identify the product by product\_id. Other fields stay unchanged. Overwrites the given values. Calls PUT /api/v2/seller/inventory.
- `channeldock_add_order_log`: Add order log entry. Add a note to an order's activity log (for example, 'picked in warehouse A'). It adds an entry and changes no order data. Calls POST /api/v2/seller/orderlogs.

### Your UsefulAPI plan (4)

- `channeldock_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `channeldock_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ChannelDock tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `channeldock_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ChannelDock (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `channeldock_cancel_subscription`: Cancel the paid plan. Cancel every paid ChannelDock subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run channeldock\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ChannelDock in Claude or ChatGPT?

Find orders that still need a shipment. Check stock levels for a product. Correct the stock or price of a product. Add a note to an order log. Review open returns and internal tasks. See [what you can do](https://usefulapi.io/channeldock/#uses) for the details.

### Is this an official ChannelDock product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ChannelDock. The server calls the ChannelDock API with your own ChannelDock access, so it sees only the data that your account can see.

### How do I connect ChannelDock to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ChannelDock by UsefulAPI** and the URL `https://channeldock.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ChannelDock API key** and **ChannelDock API secret**. Then turn on **ChannelDock by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http channeldock https://channeldock.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/channeldock/#connect).

### How do I connect ChannelDock to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ChannelDock by UsefulAPI** and the URL `https://channeldock.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ChannelDock API key** and **ChannelDock API secret**. Then install **ChannelDock by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ChannelDock MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ChannelDock API key** and **ChannelDock API secret**. See [Before you connect](https://usefulapi.io/channeldock/#setup) for where to find them.

### Do I put my ChannelDock key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ChannelDock API key** and **ChannelDock API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ChannelDock credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ChannelDock API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ChannelDock.

### Can the AI change my ChannelDock data?

Yes, if you approve it. 2 of the 21 ChannelDock tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`channeldock_usage_status` is free). They do not change the limits of the ChannelDock API, which still apply. Each subscription covers this ChannelDock server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `channeldock_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `channeldock_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `channeldock_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ChannelDock tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `channeldock_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ChannelDock MCP server page](https://usefulapi.io/channeldock/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
