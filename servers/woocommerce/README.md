# WooCommerce MCP server

> Read orders, products and sales reports; change prices, stock and order status in WooCommerce. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WooCommerce).

- Server URL: https://woocommerce.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/woocommerce/

## Connect WooCommerce to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WooCommerce by UsefulAPI, URL https://woocommerce.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WooCommerce%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwoocommerce.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http woocommerce https://woocommerce.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install woocommerce@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WooCommerce by UsefulAPI' https://woocommerce.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add woocommerce --url https://woocommerce.usefulapi.io/mcp`, then `codex mcp login woocommerce`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WooCommerce by UsefulAPI, URL https://woocommerce.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WooCommerce by UsefulAPI, URL https://woocommerce.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://woocommerce.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store address**, **Consumer key** and **Consumer secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the keys in WooCommerce → **Settings → Advanced → REST API → Add key**. Give Read permission for reads, or Read/Write to change products or orders. Your keys are used only to call your store on your behalf; they are never shown to anyone.

## Example requests

- Which orders are still on hold, and how old is the oldest one?
- What were my net sales and order count last month?
- Which products are out of stock or have 3 or fewer units left?
- Set the sale price of the spring jacket to 49.00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WooCommerce server only.

## Tools (19)

### Read only (11)

- `woocommerce_list_products`: List products. List products in the store with price, sale price, stock and status. Filter by search text, status, type, SKU, category id or stock status.
- `woocommerce_get_product`: Get a product. Get one product by id, with prices, stock, categories, images and variations ids.
- `woocommerce_list_orders`: List orders. List orders with status, totals, billing and line items. Filter by status, date range, customer id or search text. Newest first by default.
- `woocommerce_get_order`: Get an order. Get one order by id, with its billing and shipping address, line items, totals and status.
- `woocommerce_list_order_notes`: List order notes. List the internal and customer notes on one order.
- `woocommerce_list_customers`: List customers. List customers (registered shoppers) with their e-mail, name and role.
- `woocommerce_get_customer`: Get a customer. Get one customer by id, with contact details and addresses.
- `woocommerce_list_coupons`: List coupons. List discount coupons with type, amount, usage and expiry.
- `woocommerce_sales_report`: Sales report. Sales totals for a period (gross sales, net sales, orders, items, refunds, shipping, discounts) with per-interval totals.
- `woocommerce_top_sellers`: Top sellers. The best-selling products for a period, by quantity sold.
- `woocommerce_order_totals`: Order totals. Order counts per status for the whole store (for example processing, completed, on-hold).

### Changes data (4)

- `woocommerce_update_product_price`: Update product price. Change a product's regular price and, when given, its sale price. Pass sale\_price as an empty string to remove the sale. This changes the live price the shoppers see.
- `woocommerce_update_product_stock`: Update product stock. Turn on stock management for a product, or for one variation of a variable product, and set its stock quantity. This changes what the shoppers can buy. WooCommerce API: PUT /products/{id}, or PUT /products/{product\_id}/variations/{variation\_id} with variation\_id.
- `woocommerce_update_order_status`: Update order status. Set an order's status (pending, processing, on-hold, completed, cancelled or failed). WooCommerce may e-mail the customer the status e-mail for that status. Refunds are not part of this tool.
- `woocommerce_add_order_note`: Add an order note. Add an internal note to an order. The note is not sent to the customer.

### Your UsefulAPI plan (4)

- `woocommerce_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `woocommerce_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WooCommerce tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `woocommerce_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WooCommerce (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `woocommerce_cancel_subscription`: Cancel the paid plan. Cancel every paid WooCommerce subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run woocommerce\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WooCommerce in Claude or ChatGPT?

Review orders that are on hold. Check sales and top sellers for a period. Find products that are low on stock. Change a product price or its sale. Update an order status and add a note. See [what you can do](https://usefulapi.io/woocommerce/#uses) for the details.

### Is this an official WooCommerce product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WooCommerce. The server calls the WooCommerce API with your own WooCommerce access, so it sees only the data that your account can see.

### How do I connect WooCommerce to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WooCommerce by UsefulAPI** and the URL `https://woocommerce.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store address**, **Consumer key** and **Consumer secret**. Then turn on **WooCommerce by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http woocommerce https://woocommerce.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/woocommerce/#connect).

### How do I connect WooCommerce to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WooCommerce by UsefulAPI** and the URL `https://woocommerce.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store address**, **Consumer key** and **Consumer secret**. Then install **WooCommerce by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WooCommerce MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store address**, **Consumer key** and **Consumer secret**. See [Before you connect](https://usefulapi.io/woocommerce/#setup) for where to find them.

### Do I put my WooCommerce key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store address**, **Consumer key** and **Consumer secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WooCommerce credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WooCommerce API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WooCommerce.

### Can the AI change my WooCommerce data?

Yes, if you approve it. 4 of the 15 WooCommerce tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`woocommerce_usage_status` is free). They do not change the limits of the WooCommerce API, which still apply. Each subscription covers this WooCommerce server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `woocommerce_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `woocommerce_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `woocommerce_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WooCommerce tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `woocommerce_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WooCommerce MCP server page](https://usefulapi.io/woocommerce/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
