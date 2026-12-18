# Dotypos MCP server

> Read orders, sales reports, stock and reservations; add customers, update products in Dotypos. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dotypos).

- Server URL: https://dotypos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dotypos/

## Connect Dotypos to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dotypos by UsefulAPI, URL https://dotypos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dotypos%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdotypos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dotypos https://dotypos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dotypos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dotypos by UsefulAPI' https://dotypos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dotypos --url https://dotypos.usefulapi.io/mcp`, then `codex mcp login dotypos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dotypos by UsefulAPI, URL https://dotypos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dotypos by UsefulAPI, URL https://dotypos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dotypos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Dotypos account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Dotypos opens its connector page: sign in with your Dotypos account, choose the cloud and allow access. Dotypos then gives this server a token for that one cloud. It is stored encrypted, used only to call the Dotypos API on your behalf, and never sent to your AI client.

## Example requests

- What were yesterday's sales per payment type in my main branch?
- Which products in the main warehouse are down to 5 or fewer units?
- List all unpaid invoices from this month.
- Show the reservations for this Saturday evening.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dotypos server only.

## Tools (27)

### Read only (20)

- `dotypos_list_branches`: List branches. List the branches (shops / points of sale) of the connected Dotypos cloud. Use the ids to filter orders, reservations and reports.
- `dotypos_get_branch`: Get branch. One branch by id.
- `dotypos_list_categories`: List categories. List product categories (name, VAT, colour, sort order).
- `dotypos_get_category`: Get category. One product category by id.
- `dotypos_list_products`: List products. List or search the product catalog: name, prices with and without VAT, VAT, category, EAN/PLU codes, unit, tags, stock-deduction setting. Filter by name text, category, EAN or PLU code, tag or visibility.
- `dotypos_get_product`: Get product. One product by id with all its fields (prices, VAT, codes, allergens, packaging, notes).
- `dotypos_list_customers`: List customers. List or search customers (name, company, email, phone, address, points, tags). All given filters must match. Contains personal data.
- `dotypos_get_customer`: Get customer. One customer by id. Contains personal data.
- `dotypos_list_orders`: List orders. List orders and receipts (documents): number, type, status, totals, customer, employee, table, branch, paid flag, created/completed dates. Filter by time, status, type, branch, customer, employee or paid state; newest first by default. Line items are in dotypos\_list\_order\_items.
- `dotypos_get_order`: Get order. One order / receipt by id: status, totals, document number, customer, employee, table, notes, tags.
- `dotypos_list_order_items`: List order items. List sold line items: product, name, quantity, unit prices before and after discount, VAT, category, employee, order. Give order\_id for one order's lines, or a time range for sales analysis.
- `dotypos_get_sales_report`: Get sales report. The base sales report of one branch for a time range of at most 26 hours (one business day; Dotypos limits a report to 26 hours, so ask for one day at a time): sales and cancel counts and values, revenue with VAT and payment-type breakdown, discounts, cash in/out, sales by category, product, tag, employee and customer, tips and write-offs. For longer periods use dotypos\_list\_order\_items with a time range.
- `dotypos_list_employees`: List employees. List employees (name, e-mail, phone, enabled flag, access levels). Login barcodes and PINs are never returned.
- `dotypos_list_tables`: List tables. List restaurant tables: name, location, seats, branch, enabled flag.
- `dotypos_list_reservations`: List reservations. List table reservations: customer, table, branch, start and end time, seats, status, note. Filter by start time window, branch or customer; each reservation carries its status (NEW, CONFIRMED, CANCELLED).
- `dotypos_list_warehouses`: List warehouses. List warehouses (stock locations). Use the ids with dotypos\_list\_stock.
- `dotypos_list_stock`: List stock levels. Stock status of the products in one warehouse: each product with its quantity on hand (stockQuantityStatus), last stock change and purchase price. Filter by name or by maximum quantity to find low stock.
- `dotypos_list_suppliers`: List suppliers. List suppliers (name, company ids, contact and address).
- `dotypos_list_delivery_notes`: List delivery notes. List imported supplier delivery notes: document number, supplier, branch, dates, status, download URL.
- `dotypos_list_tags`: List tags. List tags used on products, customers and orders.

### Changes data (3)

- `dotypos_create_customer`: Create customer. WRITE: create a customer record. At least one of first\_name, last\_name or company\_name is required. Creates a new record every time (not idempotent).
- `dotypos_update_customer`: Update customer. WRITE: change fields of one customer; only the fields you pass are changed. The record is read first and updated with its ETag, so a concurrent change makes the update fail instead of overwriting it.
- `dotypos_update_product`: Update product. WRITE: change the name, net price, description or visibility of one product; only the fields you pass are changed. The price with VAT is derived by Dotypos from the net price and the product's VAT. The record is read first and updated with its ETag, so a concurrent change makes the update fail.

### Your UsefulAPI plan (4)

- `dotypos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dotypos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dotypos tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dotypos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dotypos (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dotypos_cancel_subscription`: Cancel the paid plan. Cancel every paid Dotypos subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dotypos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dotypos in Claude or ChatGPT?

Review the sales of one business day. Find products running low on stock. Check unpaid orders for a period. Check the reservations for an evening. Look up a product and what sold. Add a customer or correct a product. See [what you can do](https://usefulapi.io/dotypos/#uses) for the details.

### Is this an official Dotypos product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dotypos. The server calls the Dotypos API with your own Dotypos access, so it sees only the data that your account can see.

### How do I connect Dotypos to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dotypos by UsefulAPI** and the URL `https://dotypos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Dotypos** login page: sign in and approve the access. Then turn on **Dotypos by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dotypos https://dotypos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dotypos/#connect).

### How do I connect Dotypos to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dotypos by UsefulAPI** and the URL `https://dotypos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Dotypos** login page: sign in and approve the access. Then install **Dotypos by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dotypos MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Dotypos account. You sign in to Dotypos and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Dotypos account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dotypos credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dotypos API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Dotypos at any time.

### Can the AI change my Dotypos data?

Yes, if you approve it. 3 of the 23 Dotypos tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dotypos_usage_status` is free). They do not change the limits of the Dotypos API, which still apply. Each subscription covers this Dotypos server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dotypos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dotypos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dotypos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dotypos tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dotypos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dotypos MCP server page](https://usefulapi.io/dotypos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
