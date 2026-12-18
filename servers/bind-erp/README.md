# Bind ERP MCP server

> Read Bind ERP clients, products, inventory, invoices, orders; create prospects, clients, orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bind ERP).

- Server URL: https://bind-erp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bind-erp/

## Connect Bind ERP to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bind ERP by UsefulAPI, URL https://bind-erp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bind%20ERP%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbind-erp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bind-erp https://bind-erp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bind-erp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bind ERP by UsefulAPI' https://bind-erp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bind-erp --url https://bind-erp.usefulapi.io/mcp`, then `codex mcp login bind-erp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bind ERP by UsefulAPI, URL https://bind-erp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bind ERP by UsefulAPI, URL https://bind-erp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bind-erp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bind ERP API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Bind ERP click your **user name** (top right) -\> **Perfil** -\> tab **Integraciones**, enter your password and click **Generar API Key**. The key acts with that user's permissions and is subject to Bind's API limits (150 requests per 5 minutes). Your key is used only to call the Bind ERP API on your behalf; it is never shown to anyone.

## Example requests

- Which invoices are overdue and how much is still unpaid per client?
- Which products in my main warehouse have fewer than 5 units left?
- Show last month's sales orders for the client Acme.
- Add a prospect: Maria Lopez from Acme, maria@acme.mx.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bind ERP server only.

## Tools (30)

### Read only (22)

- `binderp_get_account`: Get account. The Bind ERP user and company this API key belongs to: user name, email, roles, branches (locations), company name, RFC (tax id), legal/commercial name, fiscal type and address.
- `binderp_list_catalog`: List catalog (branches, warehouses, price lists, currencies, bank accounts, users, categories). List one of the reference catalogs whose ids other tools need: locations (branches), warehouses, price\_lists, currencies, bank\_accounts (with balances), users (employees) or categories.
- `binderp_list_clients`: List clients. List customers: id, number, name, legal name, RFC, email, phone, next contact date and branch. Filter with OData, e.g. substringof('acme', ClientName).
- `binderp_get_client`: Get client. One customer with credit terms (days and limit), payment method, price list, branch, sales and credit contacts, discount, account number and addresses.
- `binderp_get_client_addresses`: Get client addresses. The addresses of a customer, with the ids that an order needs as address\_id.
- `binderp_list_prospects`: List prospects. List sales prospects (leads): id, name, company, email, phone and salesperson.
- `binderp_get_prospect`: Get prospect. One prospect: name, company, email, phone, comments, creation date and owner.
- `binderp_list_providers`: List providers (suppliers). List suppliers: id, number, name, legal name, RFC, email, phone and city.
- `binderp_list_products`: List products. List products: id, code, title, SKU, cost, current inventory, VAT flag, unit, currency and categories. Filter with OData, e.g. substringof('tornillo', Title).
- `binderp_get_product`: Get product. One product with prices per price list, inventory per warehouse, categories and alternative units.
- `binderp_list_products_with_price_and_stock`: List products with price and stock. Products with the price (from one price list) and stock (in one warehouse), VAT/IEPS, min/max and volume prices: the view a point-of-sale or quote needs. Get the ids from binderp\_list\_catalog.
- `binderp_get_inventory`: Get inventory by warehouse. Stock of every product in one warehouse: current inventory, balance, quantity on client orders and on purchase orders, value and SKU. Filter with OData, e.g. CurrentInventory lt 5 for low stock.
- `binderp_list_invoices`: List invoices (sales). List sales invoices, with series, number, date, client, RFC, subtotal, discount, taxes, total, payments received, credit notes, expiration date and status. Open balance = Total - Payments - CreditNotes (filter Total gt Payments, then subtract CreditNotes from the rows).
- `binderp_get_invoice`: Get invoice. One sale with client, status, payment terms, branch, warehouse, currency, totals, payments, credit notes and its product and service lines. Takes the invoice GUID or its number.
- `binderp_list_invoice_payments`: List invoice payments. The payments registered against one invoice: date, account, amount, status and who registered them.
- `binderp_list_orders`: List sales orders. List customer orders (pedidos): number, date, client, branch, warehouse, salesperson, currency, subtotals, taxes, total and status.
- `binderp_get_order`: Get order. One customer order with address, status, totals and its product and service lines.
- `binderp_list_quotes`: List quotes. List quotes (cotizaciones): number, date, client, branch, comments, total, currency and status.
- `binderp_get_quote`: Get quote. One quote with client or prospect, totals and its line items.
- `binderp_list_purchase_orders`: List purchase orders. List purchase orders to suppliers: number, warehouse, provider, date, status, quantity ordered and still missing, total and currency.
- `binderp_get_purchase_order`: Get purchase order. One purchase order with its product lines, quantities received and totals.
- `binderp_list_activities`: List activities. List CRM activities (calls, meetings, tasks): title, start and end, owner, done flag, type and the client or prospect they belong to.

### Changes data (4)

- `binderp_create_prospect`: Create prospect. Create a sales prospect (lead) in Bind ERP. Writes a new record visible to the whole team; it is not deduplicated, so check binderp\_list\_prospects first. No message is sent to the prospect.
- `binderp_create_client`: Create client. Create a customer in Bind ERP. Writes a new customer record (with credit terms) and is not deduplicated: check binderp\_list\_clients for the RFC first. The RFC must be valid for the tax authority (use XAXX010101000 for a generic public customer). No message is sent. Get price\_list\_id and location\_id from binderp\_list\_catalog.
- `binderp_add_comment`: Add comment. Add a comment to a Bind ERP record (client, prospect, order, ...) identified by its GUID. The comment becomes part of that record's history and cannot be removed through this API.
- `binderp_create_order`: Create sales order. Create a customer order (pedido, not an invoice: nothing is stamped or invoiced and no email is sent) with product and/or service lines. It reserves stock and shows up in the sales pipeline, so confirm client, prices and quantities first. Get ids from binderp\_list\_clients, binderp\_get\_client\_addresses, binderp\_list\_catalog and binderp\_list\_products.

### Your UsefulAPI plan (4)

- `binderp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `binderp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bind ERP tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `binderp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bind ERP (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `binderp_cancel_subscription`: Cancel the paid plan. Cancel every paid Bind ERP subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run binderp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bind ERP in Claude or ChatGPT?

Find overdue invoices and unpaid amounts. Find products that are low in stock. Review orders and quotes of a client. Check purchase orders to suppliers. Add a prospect and keep a comment. Add a client. See [what you can do](https://usefulapi.io/bind-erp/#uses) for the details.

### Is this an official Bind ERP product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bind ERP. The server calls the Bind ERP API with your own Bind ERP access, so it sees only the data that your account can see.

### How do I connect Bind ERP to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bind ERP by UsefulAPI** and the URL `https://bind-erp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bind ERP API key**. Then turn on **Bind ERP by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bind-erp https://bind-erp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bind-erp/#connect).

### How do I connect Bind ERP to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bind ERP by UsefulAPI** and the URL `https://bind-erp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bind ERP API key**. Then install **Bind ERP by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bind ERP MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bind ERP API key**. See [Before you connect](https://usefulapi.io/bind-erp/#setup) for where to find it.

### Do I put my Bind ERP key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bind ERP API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bind ERP credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bind ERP API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bind ERP.

### Can the AI change my Bind ERP data?

Yes, if you approve it. 4 of the 26 Bind ERP tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`binderp_usage_status` is free). They do not change the limits of the Bind ERP API, which still apply. Each subscription covers this Bind ERP server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `binderp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `binderp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `binderp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bind ERP tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `binderp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bind ERP MCP server page](https://usefulapi.io/bind-erp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
