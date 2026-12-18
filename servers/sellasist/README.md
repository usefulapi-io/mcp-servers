# Sellasist MCP server

> Read Sellasist orders, products, stock, customers, invoices, returns; add order notes, set status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sellasist).

- Server URL: https://sellasist.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sellasist/

## Connect Sellasist to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sellasist by UsefulAPI, URL https://sellasist.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sellasist%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsellasist.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sellasist https://sellasist.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sellasist@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sellasist by UsefulAPI' https://sellasist.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sellasist --url https://sellasist.usefulapi.io/mcp`, then `codex mcp login sellasist`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sellasist by UsefulAPI, URL https://sellasist.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sellasist by UsefulAPI, URL https://sellasist.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sellasist.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sellasist address** and **Sellasist API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Sellasist open **Integracje -\> Klucze API** and create a key. Your address is the one you log in at, for example **mycompany.sellasist.pl**. The key is used only to call your own Sellasist account on your behalf; it is never shown to anyone.

## Example requests

- Which orders from the last 7 days are still unpaid?
- Show me order 12345 with its items and tracking number.
- Which products have fewer than 5 units in stock?
- Add a note to order 12345: customer asked to deliver after 5 pm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Sellasist server only.

## Tools (31)

### Read only (25)

- `sellasist_list_orders`: List orders. List orders, newest first, with status, buyer billing address, payment, total, source (Allegro, eBay, Amazon, shop...) and comment. Filter by status, email, name, external id, payment, source or date. Use sellasist\_get\_order for line items and shipments.
- `sellasist_get_order`: Get order. One order by id: status, buyer and delivery address, payment, shipment method, line items (product ids, EAN, quantities, prices), notes, waybills with tracking numbers, payments and additional fields.
- `sellasist_search_orders`: Search orders by creation date and status. Find up to 100 orders created in a date range and/or in one status (id, date, status). Read-only: it uses POST only because the criteria go in the body.
- `sellasist_list_order_statuses`: List order statuses. The order statuses configured in the account. Use the ids to filter orders or to change a status.
- `sellasist_list_order_notes`: List order notes. Notes written on one order (author id, date, text, visibility).
- `sellasist_list_order_logs`: List order change log. The audit log of order actions (create, edit, status change, delete, merge, invoice and receipt actions) with date and user id. Filter by order ids, action type or date.
- `sellasist_list_waybills`: List waybills (shipping labels). Waybills (shipping labels) with order id, tracking number, creation and delivery date. Filter by order or date. Label files are not returned inline.
- `sellasist_list_products`: List products. List products with id, name, EAN, symbol, catalog number, location, price, promo price, stock quantity, reserved quantity and variants. Filter by category, manufacturer, EAN, symbol or catalog number.
- `sellasist_get_product`: Get product. One product by id: title, category, prices, VAT, stock, sold counts, EAN, symbol, location, weight, qualities, availability, manufacturer and more.
- `sellasist_get_stock`: Get stock levels. Stock quantity of one product, found by id, EAN, symbol or catalog number (the first one given in that order counts); with none of them, a page of stock levels for all products.
- `sellasist_list_bestsellers`: List bestselling products. Products ranked by units sold in the last month (sold\_last\_month), with stock and price.
- `sellasist_list_categories`: List categories. Product categories.
- `sellasist_get_category`: Get category. One category: names per language, parent category and status.
- `sellasist_list_warehouses`: List warehouses. Warehouses (id, title). Needs the warehouse-management feature, otherwise Sellasist answers HTTP 406.
- `sellasist_list_customers`: List customers. Registered customers (the account's buyers).
- `sellasist_get_customer`: Get customer. One customer: email, registration date, billing and delivery address.
- `sellasist_list_invoices`: List invoices. Invoices (id, number, date). Filter by order, document series or issue date.
- `sellasist_get_invoice`: Get invoice. One invoice: number, dates, seller, buyer, currency, line items (net, gross, VAT), total and paid amount.
- `sellasist_list_returns`: List returns. Return documents (RMZ): number, status, source, linked order, refund value and tracking number. Filter by date, order, status, source or return number.
- `sellasist_get_return`: Get return. One return document with status, refund and payment details, tracking, courier and the returned items.
- `sellasist_list_payment_methods`: List payment methods. Payment methods (id, title) for filtering orders.
- `sellasist_list_shipment_methods`: List delivery methods. Delivery methods (id, title) for filtering orders.
- `sellasist_list_order_sources`: List order sources. Order sources available in the account (id, name, type: Allegro, shop, marketplace...).
- `sellasist_list_integration_accounts`: List connected marketplace accounts. Accounts connected in external services (id, login, type). Only these three fields are returned.
- `sellasist_list_alerts`: List system alerts. Active alerts and system messages shown on the Sellasist dashboard (type, severity, title, message).

### Changes data (2)

- `sellasist_add_order_note`: Add order note. WRITE: add a new note to an order. Notes are visible to the account's staff; each call adds another note (nothing is overwritten).
- `sellasist_update_order_status`: Change order status. WRITE: change the status of one order (PUT /orders/{order\_id} with only the status). Sellasist may run the status's automations (emails, stock moves). By default the new status is NOT pushed to the marketplace; set send\_status\_to\_external to true to push it. Find status ids with sellasist\_list\_order\_statuses.

### Your UsefulAPI plan (4)

- `sellasist_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sellasist_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sellasist tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sellasist_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sellasist (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sellasist_cancel_subscription`: Cancel the paid plan. Cancel every paid Sellasist subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sellasist\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sellasist in Claude or ChatGPT?

Find orders that need attention. Check an order before shipping. Spot low stock and bestsellers. Change an order's status and add a note. Review returns and refunds. Look up invoices. See [what you can do](https://usefulapi.io/sellasist/#uses) for the details.

### Is this an official Sellasist product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sellasist. The server calls the Sellasist API with your own Sellasist access, so it sees only the data that your account can see.

### How do I connect Sellasist to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sellasist by UsefulAPI** and the URL `https://sellasist.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sellasist address** and **Sellasist API key**. Then turn on **Sellasist by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sellasist https://sellasist.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sellasist/#connect).

### How do I connect Sellasist to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sellasist by UsefulAPI** and the URL `https://sellasist.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sellasist address** and **Sellasist API key**. Then install **Sellasist by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sellasist MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sellasist address** and **Sellasist API key**. See [Before you connect](https://usefulapi.io/sellasist/#setup) for where to find them.

### Do I put my Sellasist key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sellasist address** and **Sellasist API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sellasist credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sellasist API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sellasist.

### Can the AI change my Sellasist data?

Yes, if you approve it. 2 of the 27 Sellasist tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sellasist_usage_status` is free). They do not change the limits of the Sellasist API, which still apply. Each subscription covers this Sellasist server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sellasist_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sellasist_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sellasist_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sellasist tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sellasist_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sellasist MCP server page](https://usefulapi.io/sellasist/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
