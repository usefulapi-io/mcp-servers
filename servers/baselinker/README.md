# BaseLinker MCP server

> Read orders, shipments, catalogs and stock; set order status and stock levels in BaseLinker. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BaseLinker).

- Server URL: https://baselinker.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/baselinker/

## Connect BaseLinker to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BaseLinker by UsefulAPI, URL https://baselinker.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BaseLinker%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbaselinker.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http baselinker https://baselinker.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install baselinker@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BaseLinker by UsefulAPI' https://baselinker.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add baselinker --url https://baselinker.usefulapi.io/mcp`, then `codex mcp login baselinker`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BaseLinker by UsefulAPI, URL https://baselinker.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BaseLinker by UsefulAPI, URL https://baselinker.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://baselinker.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BaseLinker API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in BaseLinker → **My account → API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me the orders confirmed today that are still waiting for shipment.
- Which products in our main catalog have less than 5 units in stock?
- Change the status of order 12345 to shipped.
- List the shipments and tracking numbers of order 12345.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BaseLinker server only.

## Tools (19)

### Read only (12)

- `baselinker_list_inventories`: List catalogs. List the product catalogs (inventories) of the account, with their warehouses, price groups and default language. Start here: catalog ids are needed by the product tools. BaseLinker API: getInventories.
- `baselinker_list_order_statuses`: List order statuses. List the order statuses created in the order manager, with their ids, names and status groups. Use the ids with baselinker\_set\_order\_status and as the status\_id filter of baselinker\_list\_orders. BaseLinker API: getOrderStatusList.
- `baselinker_list_order_sources`: List order sources. List the connected order sources (shops, marketplace accounts, personal sources) with their ids. Use the ids as filters of baselinker\_list\_orders. BaseLinker API: getOrderSources.
- `baselinker_list_orders`: List orders. List orders from the order manager. Returns at most 100 orders per call. Unconfirmed orders are left out unless get\_unconfirmed\_orders is true. To read all confirmed orders since a time: pass date\_confirmed\_from; when 100 orders come back, pass the last order's date\_confirmed plus 1 second as date\_confirmed\_from, and repeat until fewer than 100 come back. BaseLinker API: getOrders.
- `baselinker_get_order_payments`: Get order payments. Get the payment history of one order, including external payment ids from the payment gateway. By default only payments with an external id are returned. BaseLinker API: getOrderPaymentsHistory.
- `baselinker_get_order_packages`: Get order shipments. List the shipments (packages) of one order with courier, tracking number and tracking status. BaseLinker API: getOrderPackages.
- `baselinker_list_order_events`: List order events. List the order event log (order created, confirmed, paid, product edited, shipment created and so on) from last\_log\_id on, or for one order. Use it to find recently changed orders. BaseLinker API: getJournalList.
- `baselinker_list_invoices`: List invoices. List invoices issued from the order manager (at most 100 per call), with numbers, dates and totals. Filter by invoice, order, date or series. BaseLinker API: getInvoices.
- `baselinker_list_warehouses`: List warehouses. List the warehouses of the account with their ids (format type\_id, for example bl\_123) and whether manual stock editing is allowed. Use the ids in baselinker\_update\_inventory\_stock. BaseLinker API: getInventoryWarehouses.
- `baselinker_list_inventory_products`: List catalog products. List the products of one catalog (ids, names, SKUs, EANs, prices), one page at a time with filters. BaseLinker API: getInventoryProductsList.
- `baselinker_get_inventory_products`: Get catalog product details. Get the full data of selected catalog products by product id (descriptions, prices, stock, images and so on, with optional blocks). BaseLinker API: getInventoryProductsData.
- `baselinker_get_inventory_product_stock`: Get catalog stock. List the stock of catalog products per warehouse, with filters and paging (1000 products per page for the Base warehouse). BaseLinker API: getInventoryProductsStock.

### Changes data (3)

- `baselinker_set_order_status`: Set order status. Change the status of one order. The order's customer and any automation tied to the status can react. Get status ids from baselinker\_list\_order\_statuses. BaseLinker API: setOrderStatus.
- `baselinker_set_order_fields`: Edit order fields. Edit selected fields of one order: comments, buyer contact and delivery address or method. Only the given fields change. The buyer may receive the change. BaseLinker API: setOrderFields.
- `baselinker_update_inventory_stock`: Set catalog stock. Set the stock quantity of catalog products per warehouse. Quantities are absolute, not changes. Keys of products are product ids; keys of stocks are warehouse ids such as bl\_123 (from baselinker\_list\_warehouses). Warehouses that mirror other shops or wholesalers cannot be set. BaseLinker API: updateInventoryProductsStock.

### Your UsefulAPI plan (4)

- `baselinker_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `baselinker_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BaseLinker tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `baselinker_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BaseLinker (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `baselinker_cancel_subscription`: Cancel the paid plan. Cancel every paid BaseLinker subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run baselinker\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BaseLinker in Claude or ChatGPT?

Review orders confirmed today and their shipments. Check stock per warehouse across catalogs. Change the status of an order. Review invoices and payments of an order. Set stock levels after a stock count. See [what you can do](https://usefulapi.io/baselinker/#uses) for the details.

### Is this an official BaseLinker product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BaseLinker. The server calls the BaseLinker API with your own BaseLinker access, so it sees only the data that your account can see.

### How do I connect BaseLinker to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BaseLinker by UsefulAPI** and the URL `https://baselinker.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BaseLinker API token**. Then turn on **BaseLinker by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http baselinker https://baselinker.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/baselinker/#connect).

### How do I connect BaseLinker to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BaseLinker by UsefulAPI** and the URL `https://baselinker.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BaseLinker API token**. Then install **BaseLinker by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BaseLinker MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **BaseLinker API token**. See [Before you connect](https://usefulapi.io/baselinker/#setup) for where to find it.

### Do I put my BaseLinker key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BaseLinker API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BaseLinker credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BaseLinker API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BaseLinker.

### Can the AI change my BaseLinker data?

Yes, if you approve it. 3 of the 15 BaseLinker tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`baselinker_usage_status` is free). They do not change the limits of the BaseLinker API, which still apply. Each subscription covers this BaseLinker server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `baselinker_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `baselinker_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `baselinker_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BaseLinker tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `baselinker_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BaseLinker MCP server page](https://usefulapi.io/baselinker/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
