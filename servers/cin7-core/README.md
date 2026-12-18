# Cin7 Core MCP server

> Read Cin7 Core products, stock by location, sales, purchases, customers, suppliers and transfers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cin7 Core).

- Server URL: https://cin7-core.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cin7-core/

## Connect Cin7 Core to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cin7 Core by UsefulAPI, URL https://cin7-core.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cin7%20Core%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcin7-core.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cin7-core https://cin7-core.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cin7-core@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cin7 Core by UsefulAPI' https://cin7-core.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cin7-core --url https://cin7-core.usefulapi.io/mcp`, then `codex mcp login cin7-core`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cin7 Core by UsefulAPI, URL https://cin7-core.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cin7 Core by UsefulAPI, URL https://cin7-core.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cin7-core.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account ID** and **API Application key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Cin7 Core (formerly DEAR Inventory) go to **Integrations → API** (inventory.dearsystems.com/ExternalAPI), add an API Application if you have none, and copy the Account ID and the Key. Each company has its own Account ID. The API allows 60 calls per minute per application. Your credentials are used only to call the Cin7 Core API on your behalf; they are never shown to anyone.

## Example requests

- How much stock do we have of each product at each location?
- Which sales orders are still open for Acme Ltd?
- Which purchase orders are still waiting to be received from suppliers?
- Which stock transfers between our warehouses are still in transit?
- Which sales orders are late to ship, and where does each one stop?
- Draft a production order for 50 units of SKU BREAD-01, required by next Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Cin7 account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Cin7 account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Cin7 account, 1,000,000 tool calls / month

Each paid plan covers this Cin7 Core server only.

## Tools (31)

### Read only (22)

- `cin7core_get_company`: Get company. The Cin7 Core company these credentials belong to: company name, base currency, time zone, default weight/dimension units, lock date and tax calculation method. Good first call.
- `cin7core_list_locations`: List locations. List stock locations (warehouses) with their id, name, default flag, address, bins and pick zones. Location names are what the stock-availability and sale/purchase tools use.
- `cin7core_list_products`: List products. List products (active by default): id, SKU, name, category, brand, type (Stock/Service), costing method, unit of measure, barcode, price tiers, average cost, reorder settings, status and description. Filter by name or SKU (contains) or by modification date.
- `cin7core_get_product`: Get product. One product by id (including deprecated ones) with its full detail; optionally its bill of materials, suppliers, stock movements, attachments, reorder levels and customer-specific prices.
- `cin7core_get_stock_availability`: Get stock availability. Stock levels per product, location, bin and batch: on hand, allocated, available, on order, in transit, stock on hand value and next delivery date. Filter by product id, name (starts with), exact SKU, location name, batch/serial number or category.
- `cin7core_list_customers`: List customers. List customers (active by default): id, name, display name, currency, payment term, tax rule, price tier, sales rep, location, credit limit and hold, status, addresses and contacts. Filter by name (starts with), contact name/email, or modification date.
- `cin7core_get_customer`: Get customer. One customer by id (including deprecated ones), optionally with its customer-specific product prices.
- `cin7core_list_suppliers`: List suppliers. List suppliers (active by default): id, name, currency, payment term, tax rule, discount, status, addresses and contacts. Filter by name (starts with) or modification date.
- `cin7core_get_supplier`: Get supplier. One supplier by id (including deprecated ones).
- `cin7core_list_sales`: List sales. List sales (sale orders) with order number, status, customer, order/invoice dates, invoice and paid amounts, currencies, and the quote/order/pick/pack/ship/invoice/payment statuses. Search by order number, customer, invoice number or customer reference; filter by dates and statuses.
- `cin7core_get_sale`: Get sale. One sale by id with everything on it: customer, contact, addresses, terms, location, notes, quote, order lines, fulfilments (pick/pack/ship and tracking), invoices, credit notes, payments, attachments and inventory movements.
- `cin7core_shipping_backlog_report`: Shipping backlog report. Sales orders that had to ship by a date (default today, UTC) and still wait for their shipment, computed here in ONE call from the pages of the sale list: per sale (default, most days late first), per customer (most days late first), or per stage (not picked, picking, packing, packed not shipped, partially shipped), with totals by stage and the number of late orders. Totals cover every backlog sale read (after the filters), also the rows past limit (rows\_left\_out). Cin7 Core selects sales with a Ship By date on or before the date and a shipment that is not authorised; this report then leaves out voided sales, drafts and quotes, fulfilled or closed orders, service sales, shipped sales (unless the order is partially fulfilled) and sales without a Ship By date, and counts each in left\_out. The stage comes from the combined pick, pack and shipping statuses of all fulfilments; partially shipped comes first; otherwise a step that is still partly open (e.g. partially picked) wins over a later one. days\_late counts whole days from the Ship By date to today (UTC); negative = due later. No order values: the sale list carries invoice amounts only. Reads at most 20 pages of 1000 sales with a short pause between pages (Cin7 Core allows 60 calls per minute); complete is false when a paging check fails (more pages, fewer distinct sales than Cin7 Core's total, or a total that changed between pages); then totals cover only the sales read. Sales can change while the pages are read. due\_by can be at most 366 days ahead. Open one order with cin7core\_get\_sale for its lines. GET /saleList?ShipBy=… Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `cin7core_list_purchases`: List purchases. List purchases (purchase orders) with order number, status, supplier, order/invoice/required-by dates, invoice and paid amounts, currencies, type (simple/advanced/service) and the order/receiving/invoice/payment statuses.
- `cin7core_get_purchase`: Get purchase. One purchase by id (simple, advanced or service purchase): supplier, contact, addresses, terms, location, required-by date, note, order lines, stock received, put away, invoices, credit notes, payments and attachments. GET /advanced-purchase?ID=… (the vendor endpoint that serves every purchase type).
- `cin7core_list_stock_adjustments`: List stock adjustments. List stock adjustments: task id, number, effective date, status, expense account, reference and comment.
- `cin7core_get_stock_adjustment`: Get stock adjustment. One stock adjustment by task id with its lines (product, location, batch, quantity, unit cost) and transactions.
- `cin7core_list_stock_transfers`: List stock transfers. List stock transfers between locations: task id, number, from/to location, status, departure and completion dates, reference.
- `cin7core_get_stock_transfer`: Get stock transfer. One stock transfer by task id with its lines (product, quantity, from/to bin, batch) and status.
- `cin7core_list_production_orders`: List production orders. List production orders (manufacturing orders) and their runs: order number, product, location, quantity, status, start, release, required-by and completion dates. Type O = the order, R = a run of that order (same ProductionOrderID), so count only type O as orders.
- `cin7core_get_production_order`: Get production order. One production order by id: product, location, quantity, dates, status, BOM version and its operations with components, resources and finished products.
- `cin7core_list_tax_rules`: List tax rules. List tax rules: id, name, account, percent, inclusive or exclusive, active flag, and whether the rule applies to sales or purchases. Use a name as the tax\_rule of a sale, purchase or customer.
- `cin7core_list_payment_terms`: List payment terms. List payment terms: id, name, duration in days, method, and whether the term is active or the default. Use a name as the payment\_terms of a sale or customer.

### Changes data (5)

- `cin7core_create_production_order`: Create a production order. Create one production order as a DRAFT: product, location, quantity and a start or required-by date. It does not authorise or release the order and moves no stock. Call it without `confirm` first: that previews the product, location, production BOM and equal orders and writes nothing. After the user approves, call again with confirm true. The product needs a production BOM in Cin7 Core. An equal order (same product, location, quantity and date) stops the write.
- `cin7core_create_sale_draft`: Create a sale draft. WRITE: create one sale with its order lines as a DRAFT order. Call without `confirm` first: it shows the preview, the tax, possible duplicates and a preview\_token, and writes nothing. After the user approves, call again with the same values, confirm true and the preview\_token. Ask the user before confirming. Line tax comes from the tax rule. POST /sale, then POST /sale/order.
- `cin7core_create_purchase_draft`: Create a purchase draft. WRITE: create one purchase with its order lines as a DRAFT purchase order. Call without `confirm` first: it shows the preview, the tax, possible duplicates and a preview\_token, and writes nothing. After the user approves, call again with the same values, confirm true and the preview\_token. Ask the user before confirming. Line tax comes from the tax rule. POST /advanced-purchase, then POST /purchase/order.
- `cin7core_create_customer`: Create a customer. WRITE: create one active customer. Call without `confirm` first: it shows the record, possible similar customers and a preview\_token, and stops on an equal name; it writes nothing. After the user approves, call again with the same values, confirm true and the preview\_token. Ask the user before confirming. The account codes come from the user's chart of accounts.
- `cin7core_create_stock_transfer_draft`: Create a stock transfer draft. WRITE: create one stock transfer between two locations as a DRAFT. Call without `confirm` first: it shows the route, lines, possible duplicates and a preview\_token, and writes nothing. After the user approves, call again with the same values, confirm true and the preview\_token. Ask the user before confirming. A draft moves no stock. POST /stockTransfer with Status DRAFT.

### Your UsefulAPI plan (4)

- `cin7core_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cin7core_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cin7 Core tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cin7core_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cin7 Core (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cin7core_cancel_subscription`: Cancel the paid plan. Cancel every paid Cin7 Core subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cin7core\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cin7 Core in Claude or ChatGPT?

Check stock levels by product and location. Find open sales orders for a customer. Check purchase orders waiting to be received. Track stock transfers between locations. Review stock adjustments. Look up a product with its suppliers and prices. See [what you can do](https://usefulapi.io/cin7-core/#uses) for the details.

### Is this an official Cin7 Core product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cin7 Core. The server calls the Cin7 Core API with your own Cin7 Core access, so it sees only the data that your account can see.

### How do I connect Cin7 Core to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cin7 Core by UsefulAPI** and the URL `https://cin7-core.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account ID** and **API Application key**. Then turn on **Cin7 Core by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cin7-core https://cin7-core.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cin7-core/#connect).

### How do I connect Cin7 Core to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cin7 Core by UsefulAPI** and the URL `https://cin7-core.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account ID** and **API Application key**. Then install **Cin7 Core by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cin7 Core MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account ID** and **API Application key**. See [Before you connect](https://usefulapi.io/cin7-core/#setup) for where to find them.

### Do I put my Cin7 Core key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account ID** and **API Application key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cin7 Core credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cin7 Core API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cin7 Core.

### Can the AI change my Cin7 Core data?

Yes, if you approve it. 5 of the 27 Cin7 Core tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cin7core_usage_status` is free). They do not change the limits of the Cin7 Core API, which still apply. Each subscription covers this Cin7 Core server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cin7core_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cin7core_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cin7core_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cin7 Core tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cin7core_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cin7 Core MCP server page](https://usefulapi.io/cin7-core/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
