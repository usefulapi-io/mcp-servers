# Orderspace MCP server

> Read orders, customers, stock and invoices; create orders, dispatches and customers in Orderspace. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Orderspace).

- Server URL: https://orderspace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/orderspace/

## Connect Orderspace to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Orderspace by UsefulAPI, URL https://orderspace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Orderspace%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Forderspace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http orderspace https://orderspace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install orderspace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Orderspace by UsefulAPI' https://orderspace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add orderspace --url https://orderspace.usefulapi.io/mcp`, then `codex mcp login orderspace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Orderspace by UsefulAPI, URL https://orderspace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Orderspace by UsefulAPI, URL https://orderspace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://orderspace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Orderspace Client ID** and **Orderspace Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In your Orderspace admin open **Integrations**, add a **Custom Integration** and copy its Client ID and Client Secret. They are exchanged for a short-lived access token with Orderspace and are used only to call the Orderspace API on your behalf; they are never shown to anyone.

## Example requests

- Which orders are still new and need to be dispatched this week?
- Which SKUs have fewer than 10 units available?
- Show unpaid invoices that are past their due date, by customer.
- Dispatch order 1204 in full with the tracking note 'Royal Mail 48, tracking AB123'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Orderspace server only.

## Tools (28)

### Read only (19)

- `orderspace_list_customers`: List customers. List customers (the wholesale buyers' companies), newest first, with buyers, addresses, payment terms, customer group, price list and last order date. Filter by company name, buyer email, status, reference, payment terms, group or price list. GET /customers. Pass next\_starting\_after as starting\_after for the next page.
- `orderspace_get_customer`: Get customer. One customer by id (cu\_...).
- `orderspace_list_orders`: List orders. List orders, newest first, with customer, addresses, order lines (sku, quantity, price, tax, invoiced/paid/dispatched counts), currency and totals. Filter by status, customer, order number, reference, creation or delivery date. GET /orders. Pass next\_starting\_after as starting\_after for the next page.
- `orderspace_get_order`: Get order. One order by id (or\_...) with its order lines, addresses and totals.
- `orderspace_list_dispatches`: List dispatches. List dispatches (shipments of order lines), newest first, with the dispatched lines and shipping address. Filter by order or date. GET /dispatches. Pass next\_starting\_after as starting\_after for the next page.
- `orderspace_get_dispatch`: Get dispatch. One dispatch by id (di\_...).
- `orderspace_list_products`: List products. List products with their variants (sku, barcode, wholesale price, RRP, price list prices, backorder, minimums), categories and images. Filter by code, name, active flag, category or update time. GET /products. Pass next\_starting\_after as starting\_after for the next page.
- `orderspace_get_product`: Get product. One product by id (pr\_...) with all its variants.
- `orderspace_list_inventory_levels`: List inventory levels. Stock per SKU: on\_hand (physically in stock) and available (open to order, after allocations). Filter by SKU, product or update time. Sorted by SKU. GET /inventory\_levels. Pass next\_starting\_after (a SKU) as starting\_after for the next page.
- `orderspace_list_invoices`: List invoices. List invoices, newest first (number, date, due date, customer, orders, payment terms, paid, proforma, deposit, totals). Filter by customer, paid, proforma, number, invoice or due dates. GET /invoices. Pass next\_starting\_after as starting\_after for the next page.
- `orderspace_get_invoice`: Get invoice. One invoice by id (iv\_...) with its lines.
- `orderspace_list_categories`: List categories. List product categories in website order, with parent and the products in each. Filter by name or parent.
- `orderspace_get_category`: Get category. One category by id (ca\_...).
- `orderspace_list_customer_groups`: List customer groups. List customer groups (id, name). Not paged.
- `orderspace_list_price_lists`: List price lists. List price lists (id, name, currency, conversion rate). Not paged.
- `orderspace_list_payment_terms`: List payment terms. List payment terms (id, name, days due, deposit). Not paged.
- `orderspace_list_tax_rates`: List tax rates. List tax rates. Not paged.
- `orderspace_list_preorder_windows`: List preorder windows. List preorder windows (id, name, deadline, due date, categories). Not paged.
- `orderspace_get_price_list`: Get price list. One price list by id.

### Changes data (5)

- `orderspace_create_customer`: Create customer. WRITE: create a new customer (wholesale buyer company). company\_name is required. Look up payment terms, group and price list ids with the list tools first.
- `orderspace_update_customer`: Update customer. WRITE: update fields of an existing customer; fields not passed stay unchanged. buyers and addresses, when passed, replace the whole list (read the customer first). status: new, active or closed.
- `orderspace_create_order`: Create order. WRITE: create an order for an existing customer. Lines are identified by sku (stock items) or by name with unit\_price (custom item); name + shipping:true + unit\_price adds a shipping charge. Without shipping\_address/billing\_address the customer's defaults are used. The order number is assigned automatically. Orderspace may send notifications according to the account's settings.
- `orderspace_create_dispatch`: Create dispatch. WRITE: dispatch (ship) items of an order. Marks the lines dispatched, REDUCES stock on hand, sets the order to fulfilled once everything is dispatched, and emails a dispatch confirmation to the customer if that setting is on. comments appear on the delivery note and the email (courier, tracking).
- `orderspace_update_inventory_levels`: Update inventory levels. WRITE: set stock for up to 200 SKUs in one call. Per SKU pass EITHER on\_hand OR available, not both (the other is recalculated). Overwrites current stock numbers.

### Your UsefulAPI plan (4)

- `orderspace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `orderspace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Orderspace tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `orderspace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Orderspace (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `orderspace_cancel_subscription`: Cancel the paid plan. Cancel every paid Orderspace subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run orderspace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Orderspace in Claude or ChatGPT?

Find the new orders that still need dispatching. Check which SKUs have little stock. Review unpaid invoices that are past due. Open a new order for a wholesale customer. Dispatch an order with courier and tracking. See [what you can do](https://usefulapi.io/orderspace/#uses) for the details.

### Is this an official Orderspace product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Orderspace. The server calls the Orderspace API with your own Orderspace access, so it sees only the data that your account can see.

### How do I connect Orderspace to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Orderspace by UsefulAPI** and the URL `https://orderspace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Orderspace Client ID** and **Orderspace Client Secret**. Then turn on **Orderspace by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http orderspace https://orderspace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/orderspace/#connect).

### How do I connect Orderspace to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Orderspace by UsefulAPI** and the URL `https://orderspace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Orderspace Client ID** and **Orderspace Client Secret**. Then install **Orderspace by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Orderspace MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Orderspace Client ID** and **Orderspace Client Secret**. See [Before you connect](https://usefulapi.io/orderspace/#setup) for where to find them.

### Do I put my Orderspace key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Orderspace Client ID** and **Orderspace Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Orderspace credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Orderspace API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Orderspace.

### Can the AI change my Orderspace data?

Yes, if you approve it. 5 of the 24 Orderspace tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`orderspace_usage_status` is free). They do not change the limits of the Orderspace API, which still apply. Each subscription covers this Orderspace server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `orderspace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `orderspace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `orderspace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Orderspace tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `orderspace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Orderspace MCP server page](https://usefulapi.io/orderspace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
