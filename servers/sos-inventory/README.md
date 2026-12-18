# SOS Inventory MCP server

> Read SOS Inventory stock and orders; create customers, items and purchase or sales orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SOS Inventory).

- Server URL: https://sos-inventory.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sos-inventory/

## Connect SOS Inventory to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SOS Inventory by UsefulAPI, URL https://sos-inventory.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SOS%20Inventory%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsos-inventory.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sos-inventory https://sos-inventory.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sos-inventory@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SOS Inventory by UsefulAPI' https://sos-inventory.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sos-inventory --url https://sos-inventory.usefulapi.io/mcp`, then `codex mcp login sos-inventory`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SOS Inventory by UsefulAPI, URL https://sos-inventory.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SOS Inventory by UsefulAPI, URL https://sos-inventory.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sos-inventory.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your SOS Inventory account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your items, customers, vendors, sales orders, purchase orders and other transactions, and can create customers, vendors, items, sales orders and purchase orders when you ask it to. It never edits or deletes existing records. SOS Inventory gives it the permissions of the user who signs in: to limit access, sign in with a SOS user that only has the permissions you want to grant. The connecting user must be able to read the company user list for account identification.

## Example requests

- Which items are below their reorder point right now?
- Show me the open sales orders for this month.
- What is on hand and available for SKU 4878932?
- Which purchase orders are still waiting to be received?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this SOS Inventory server only.

## Tools (24)

### Read only (15)

- `sosinventory_list_items`: List items. List or search inventory items (products, assemblies, services...) with SKU, type, quantities (onhand, available, on sales/purchase orders) and prices. Filter by free text, SKU, category, type, tags, ids or update time; pass location to see quantities at one location. Full records (summary false) of a company with many bins list only the bins that hold the item.
- `sosinventory_get_item`: Get item. One item by id with all fields: quantities, prices, accounts, vendor, category, units of measure, price tiers, custom fields, stock per bin (in a company with many bins, only the bins that hold the item).
- `sosinventory_get_item_bom`: Get item bill of materials. The bill of materials of an Assembly or Kit item: component items, quantities and costs. Only items of type Assembly or Kit have one (check the item's type with sosinventory\_get\_item or filter sosinventory\_list\_items by type); for other items SOS answers 404.
- `sosinventory_list_customers`: List customers. List or search customers with contact details, billing/shipping addresses, terms, sales rep and credit-hold flag. Filter by name/notes text, name, email or update time.
- `sosinventory_get_customer`: Get customer. One customer by id with all fields (addresses, contact, terms, price tier, custom fields).
- `sosinventory_list_vendors`: List vendors. List or search vendors (suppliers) by name or notes, with contact details, address, terms and account number.
- `sosinventory_get_vendor`: Get vendor. One vendor by id with all fields.
- `sosinventory_list_sales_orders`: List sales orders. List or search sales orders with customer, dates, totals, order stage, channel and (with summary=false) line items with shipped/invoiced quantities.
- `sosinventory_get_sales_order`: Get sales order. One sales order by id with all fields and line items.
- `sosinventory_list_purchase_orders`: List purchase orders. List or search purchase orders with vendor, dates, expected receipt date, totals and (with summary=false) line items with received quantities.
- `sosinventory_get_purchase_order`: Get purchase order. One purchase order by id with all fields and line items.
- `sosinventory_list_transactions`: List other transactions. List any SOS transaction type: invoices, estimates, sales receipts, item receipts, shipments, pick tickets, work orders, builds, adjustments, transfers, RMAs, returns, returns to vendor, rentals, rental returns and processes. Filters: query, date range, updated\_since; status (open/closed; invoices voided/notvoided; estimates accepted/pending/closed/rejected; not available for transfers, shipments, builds, returns, item receipts, processes); location (transfers, rentals and rental returns take from\_location/to\_location instead).
- `sosinventory_get_transaction`: Get transaction. One transaction of any type by id, with all fields and line items.
- `sosinventory_sales_report`: Sales by item report. Units, revenue, cost, profit and margin % for a date range (at most 366 days), computed here in ONE call from the lines of every invoice (not voided) and sales receipt: per item (default, most revenue first), per customer, per month, or per item and month, with totals. Cost is the cost SOS stores on each line; lines without a cost count in revenue and units only (lines\_without\_cost), and profit is null when no line has a cost. Amounts are not converted between currencies. Reads at most 20 pages of 100 transactions per type (SOS allows one request per 500 ms, so a large range takes some seconds); complete is false when there were more. GET /api/v2/invoice and /api/v2/salesreceipt (full records). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `sosinventory_list_reference_data`: List reference data. List a configuration or reference table: locations, channels, classes, departments, payment terms, tax codes, sales reps, ship methods, payment methods, priorities, order stages, price tiers, units of measure, users (id, name, email), accounts, custom fields, warranties, bins, workers, work centers, jobs, lots or serial numbers. Use it to find the ids and names that the create tools reference.

### Changes data (5)

- `sosinventory_create_customer`: Create customer. WRITE: creates a new customer record in SOS Inventory. Only name is required. Check sosinventory\_list\_customers first so you do not create a duplicate.
- `sosinventory_create_vendor`: Create vendor. WRITE: creates a new vendor (supplier) record in SOS Inventory. Only name is required. Check sosinventory\_list\_vendors first to avoid a duplicate.
- `sosinventory_create_item`: Create item. WRITE: creates a new inventory item. Optionally books initial stock: SOS then creates an inventory adjustment for the quantity at the given location. Item names must be unique within their category: check sosinventory\_list\_items first. If the SOS company syncs with QuickBooks, SOS refuses an item without an income or expense account, and an Inventory Item or Assembly also needs an asset account: pass the accounts (ids and names from sosinventory\_list\_reference\_data type=account).
- `sosinventory_create_sales_order`: Create sales order. WRITE: creates a new sales order for an EXISTING customer with line items for existing items (a customer or item cannot be created inside an order: use the create tools first). The order date is required (today's date at T00:00:00 unless the user names another). The order number is assigned automatically (SOS auto-numbering) unless you pass one. Confirm the customer, items, quantities and prices with the user before calling.
- `sosinventory_create_purchase_order`: Create purchase order. WRITE: creates a new purchase order to an EXISTING vendor with line items for existing items. The order date is required (today's date at T00:00:00 unless the user names another). The PO number is assigned automatically unless you pass one. Confirm the vendor, items, quantities and costs with the user before calling.

### Your UsefulAPI plan (4)

- `sosinventory_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sosinventory_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SOS Inventory tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sosinventory_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SOS Inventory (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sosinventory_cancel_subscription`: Cancel the paid plan. Cancel every paid SOS Inventory subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sosinventory\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SOS Inventory in Claude or ChatGPT?

Check stock availability. Review outstanding orders. Prepare a purchase order. See [what you can do](https://usefulapi.io/sos-inventory/#uses) for the details.

### Is this an official SOS Inventory product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SOS Inventory. The server calls the SOS Inventory API with your own SOS Inventory access, so it sees only the data that your account can see.

### How do I connect SOS Inventory to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SOS Inventory by UsefulAPI** and the URL `https://sos-inventory.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **SOS Inventory** login page: sign in and approve the access. Then turn on **SOS Inventory by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sos-inventory https://sos-inventory.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sos-inventory/#connect).

### How do I connect SOS Inventory to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SOS Inventory by UsefulAPI** and the URL `https://sos-inventory.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **SOS Inventory** login page: sign in and approve the access. Then install **SOS Inventory by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SOS Inventory MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A SOS Inventory account. You sign in to SOS Inventory and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your SOS Inventory account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SOS Inventory credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SOS Inventory API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in SOS Inventory at any time.

### Can the AI change my SOS Inventory data?

Yes, if you approve it. 5 of the 20 SOS Inventory tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sosinventory_usage_status` is free). They do not change the limits of the SOS Inventory API, which still apply. Each subscription covers this SOS Inventory server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sosinventory_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sosinventory_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sosinventory_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SOS Inventory tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sosinventory_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SOS Inventory MCP server page](https://usefulapi.io/sos-inventory/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
