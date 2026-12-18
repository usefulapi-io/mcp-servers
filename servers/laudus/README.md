# Laudus MCP server

> Read Laudus ERP customers, sales, purchases, stock and accounting reports; create customers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Laudus).

- Server URL: https://laudus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/laudus/

## Connect Laudus to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Laudus by UsefulAPI, URL https://laudus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Laudus%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flaudus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http laudus https://laudus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install laudus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Laudus by UsefulAPI' https://laudus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add laudus --url https://laudus.usefulapi.io/mcp`, then `codex mcp login laudus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Laudus by UsefulAPI, URL https://laudus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Laudus by UsefulAPI, URL https://laudus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://laudus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company RUT**, **Laudus user name** and **Laudus user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Laudus has no API key: in Laudus enable API access under **Herramientas \> Opciones**, then create a user for it under **Herramientas \> Seguridad \> Usuarios** (see [laudus.cl/ayuda/api](https://laudus.cl/ayuda/api/)). A dedicated user lets you limit what this connection can see and do. The company must use Laudus in the cloud. Your login is used only to call the Laudus API on your behalf; it is never shown to anyone.

## Example requests

- Which customers have unpaid invoices, and how much do they owe?
- Show last month's sales grouped by salesperson.
- How much stock of product 1042 do we have in each warehouse?
- Give me the profit and loss statement for this year.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Laudus server only.

## Tools (42)

### Read only (37)

- `laudus_list_customers`: List customers. List customers with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example customerId, name, legalName, VATId, email, phone1, city, county, creditLimit, blocked, customerCategory.name, salesman.name. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_sales_invoices`: List sales invoices. List sales invoices and electronic tax documents (facturas, notas de credito) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example salesInvoiceId, docType.name, docNumber, issuedDate, dueDate, customer.name, customer.VATId, totals.net, totals.total, items.product.sku, items.quantity. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_sales_orders`: List sales orders. List sales orders (pedidos de venta) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example salesOrderId, issuedDate, dueDate, customer.name, items.product.sku, items.quantity. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_sales_quotes`: List sales quotes. List sales quotes (cotizaciones) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example salesQuoteId, issuedDate, customer.name, items.product.sku, items.quantity. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_sales_receipts`: List sales receipts. List customer payments received (cobros) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example receiptId, receiptType, issuedDate, dueDate. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_products`: List products. List products and services (the item master) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example productId, sku, description, productCategory.name, unitOfMeasure, unitPrice, stockable, discontinued. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_product_categories`: List product categories. List product categories with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example productCategoryId, name, fullPath. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_warehouses`: List warehouses. List warehouses (bodegas) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example warehouseId, name, city. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_salesmen`: List salespeople. List salespeople (vendedores) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example salesmanId, name. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_suppliers`: List suppliers. List suppliers (proveedores) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example supplierId, name, legalName, VATId, email, phone, city. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_purchase_invoices`: List purchase invoices. List purchase invoices (facturas de compra) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example purchaseInvoiceId, docNumber, issuedDate, dueDate, supplier.name, totals.total. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_purchase_orders`: List purchase orders. List purchase orders (ordenes de compra) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example purchaseOrderId, issuedDate, supplier.name, status, items.product.sku, items.quantity. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_accounts`: List accounting accounts. List the chart of accounts (plan de cuentas) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example accountId, accountNumber, name. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_journal_entries`: List journal entries. List accounting journal entries (comprobantes) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example journalEntryId, journalEntryNumber, date, lines.account.accountNumber, lines.debit, lines.credit. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_list_cost_centers`: List cost centers. List cost centers (centros de costo) with filters, sorting, field selection and paging (rows 25 by default, at most 200). Field names follow the Laudus data model, for example costCenterId, name, code. When a page is full, ask for the next one with offset = offset + limit.
- `laudus_get_customer`: Get a customer. Get a customer (addresses, contact data, credit limit, category, salesman, price list) by id.
- `laudus_get_sales_invoice`: Get a sales invoice. Get a sales invoice with its lines, taxes and totals by id.
- `laudus_get_sales_order`: Get a sales order. Get a sales order with its lines by id.
- `laudus_get_sales_quote`: Get a sales quote. Get a sales quote with its lines by id.
- `laudus_get_product`: Get a product. Get a product (SKU, description, category, units, prices) by id.
- `laudus_get_supplier`: Get a supplier. Get a supplier by id.
- `laudus_get_purchase_invoice`: Get a purchase invoice. Get a purchase invoice with its lines by id.
- `laudus_get_purchase_order`: Get a purchase order. Get a purchase order with its lines by id.
- `laudus_get_journal_entry`: Get a journal entry. Get an accounting journal entry (comprobante) with its lines by id.
- `laudus_customer_pending_invoices`: Customer pending invoices. Unpaid sales invoices (accounts receivable). Give customer\_id for one customer, or leave it out for all customers.
- `laudus_customer_credit_limit`: Customer credit limit. A customer's credit limit and how much of it is used.
- `laudus_list_customer_contacts`: List customer contacts. The contact people of a customer.
- `laudus_sales_invoice_receipts`: Sales invoice receipts. The customer payments (cobros) applied to one sales invoice.
- `laudus_pending_sales_orders`: Pending sales orders. The ids of sales orders not yet delivered, optionally for one customer or a due-date range.
- `laudus_sales_report`: Sales report. Invoiced sales totals grouped by day of week, day of month, month, year, salesman, customer, customer category, product, product category, county, state or branch, for a date range and optional filters.
- `laudus_get_product_stock`: Get product stock. Stock of one product, optionally as of a date, in one warehouse or lot; with by\_warehouse true, the stock in each warehouse.
- `laudus_list_stock`: List stock of all products. Stock of every product, optionally as of a date, for one warehouse or one product category. Can be large: filter by warehouse or category.
- `laudus_product_kardex`: Product kardex. The stock movements (kardex) of one product, optionally to a date and for one warehouse.
- `laudus_balance_sheet`: Balance sheet. The balance sheet (balance general) as of a date, either the standard layout or the totals layout.
- `laudus_profit_and_loss`: Profit and loss. The profit and loss statement (estado de resultados) for a date range.
- `laudus_general_ledger`: General ledger. The general ledger (libro mayor) movements of an account or a range of account numbers, for a date range.
- `laudus_purchase_ledger`: Purchase ledger. The purchases ledger (libro de compras) for a year and month.

### Changes data (1)

- `laudus_create_customer`: Create a customer. WRITE: creates a new customer in Laudus (the customer id is assigned by Laudus; the customer record is not an invoice and sends nothing). Check laudus\_list\_customers for the RUT first to avoid duplicates. Laudus may require more fields than given and answers with its validation message.

### Your UsefulAPI plan (4)

- `laudus_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `laudus_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Laudus tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `laudus_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Laudus (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `laudus_cancel_subscription`: Cancel the paid plan. Cancel every paid Laudus subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run laudus\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Laudus in Claude or ChatGPT?

Review unpaid invoices and credit limits. Break down sales by salesperson or product. Check stock and stock movements. Read financial statements and the ledger. Review undelivered sales orders. Add a new customer. See [what you can do](https://usefulapi.io/laudus/#uses) for the details.

### Is this an official Laudus product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Laudus. The server calls the Laudus API with your own Laudus access, so it sees only the data that your account can see.

### How do I connect Laudus to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Laudus by UsefulAPI** and the URL `https://laudus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Company RUT**, **Laudus user name** and **Laudus user password**. Then turn on **Laudus by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http laudus https://laudus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/laudus/#connect).

### How do I connect Laudus to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Laudus by UsefulAPI** and the URL `https://laudus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Company RUT**, **Laudus user name** and **Laudus user password**. Then install **Laudus by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Laudus MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Company RUT**, **Laudus user name** and **Laudus user password**. See [Before you connect](https://usefulapi.io/laudus/#setup) for where to find them.

### Do I put my Laudus key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company RUT**, **Laudus user name** and **Laudus user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Laudus credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Laudus API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Laudus.

### Can the AI change my Laudus data?

Yes, if you approve it. 1 of the 38 Laudus tools can create or change data. The other 37 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`laudus_usage_status` is free). They do not change the limits of the Laudus API, which still apply. Each subscription covers this Laudus server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `laudus_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `laudus_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `laudus_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Laudus tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `laudus_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Laudus MCP server page](https://usefulapi.io/laudus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
