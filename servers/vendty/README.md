# Vendty MCP server

> Read sales, products, customers, purchases and restaurant tables in Vendty. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vendty).

- Server URL: https://vendty.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vendty/

## Connect Vendty to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vendty by UsefulAPI, URL https://vendty.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vendty%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvendty.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vendty https://vendty.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vendty@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vendty by UsefulAPI' https://vendty.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vendty --url https://vendty.usefulapi.io/mcp`, then `codex mcp login vendty`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vendty by UsefulAPI, URL https://vendty.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vendty by UsefulAPI, URL https://vendty.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vendty.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vendty API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Vendty issues the token: ask your Vendty representative for one. It is shown only once. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What were our sales yesterday, and which payment methods were used?
- Which products are low on stock at our main warehouse?
- Show the open orders on the restaurant tables right now.
- List the suppliers and the support documents from last month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vendty server only.

## Tools (32)

### Read only (28)

- `vendty_get_client_info`: Get API client info. Show the Vendty API client behind this token: name, rate tier, the scopes the token has, and allowed origins. Use it to see which data tools work.
- `vendty_list_products`: List products. List products of the business: code, name, price, category and active flag. Use updated\_since for incremental sync. Use include=stock with warehouse\_id for stock levels. Vendty API: GET /v1/products. Scope products:read. Offset pagination.
- `vendty_get_product`: Get a product. Get one product by its public ID, with its details. Vendty API: GET /v1/products/{id}. Scope products:read.
- `vendty_list_categories`: List categories. List the product categories of the business. Vendty API: GET /v1/categories. Scope products:read. Offset pagination.
- `vendty_list_customers`: List customers. List the business's customers (third parties) with tax ID, contact data and group. Use identification for an exact tax ID match. Vendty API: GET /v1/customers. Scope customers:read. Offset pagination.
- `vendty_get_customer`: Get a customer. Get one customer by its public ID. Vendty API: GET /v1/customers/{id}. Scope customers:read.
- `vendty_list_customer_groups`: List customer groups. List the customer groups (price or discount groups) of the business. Vendty API: GET /v1/customer-groups. Scope customers:read. Offset pagination.
- `vendty_list_customer_sales`: List a customer's sales. List the sales of one customer, newest first. Pass meta.next\_cursor as cursor for the next page. Vendty API: GET /v1/customers/{id}/sales. Scopes customers:read and sales:read.
- `vendty_list_sales`: List sales. List sales of the business with customer, seller, warehouse and totals. Cursor pagination: pass meta.next\_cursor as cursor. date\_from to date\_to can span at most 90 days. Vendty API: GET /v1/sales. Scope sales:read.
- `vendty_get_sale`: Get a sale. Get one sale by its public ID, with its lines and payments. Vendty API: GET /v1/sales/{id}. Scope sales:read.
- `vendty_list_payment_methods`: List payment methods. List the payment methods the business accepts (cash, card, and others). Vendty API: GET /v1/payment-methods. Scope sales:read. Offset pagination.
- `vendty_list_sale_credit_notes`: List a sale's credit notes. List the credit notes (notas crédito) issued against one sale. Vendty API: GET /v1/sales/{id}/credit-notes. Scope credit-notes:read.
- `vendty_list_restaurant_sections`: List restaurant sections. List the floors and sections of the restaurant. Vendty API: GET /v1/restaurant/sections. Scope restaurant:read. Restaurant businesses only.
- `vendty_list_restaurant_tables`: List restaurant tables. List the restaurant tables with their live state (occupied or free). Vendty API: GET /v1/restaurant/tables. Scope restaurant:read. Restaurant businesses only.
- `vendty_get_restaurant_table_order`: Get a table's active order. Get the open order of one restaurant table, with its items, additions and kitchen state. Vendty API: GET /v1/restaurant/tables/{id}/order. Scope restaurant:read.
- `vendty_list_quick_service_orders`: List Quick Service orders. List the open Quick Service orders (zone -1), grouped by virtual table. Vendty API: GET /v1/quick-service/orders. Scope restaurant:read.
- `vendty_list_warehouses`: List warehouses. List the warehouses (almacenes, bodegas) of the business. Vendty API: GET /v1/warehouses. Scope catalogs:read. Offset pagination.
- `vendty_list_taxes`: List taxes. List the taxes (impuestos) configured for the business. Vendty API: GET /v1/taxes. Scope catalogs:read.
- `vendty_list_sellers`: List sellers. List the sellers (vendedores, commission agents) of the business. Vendty API: GET /v1/sellers. Scope catalogs:read.
- `vendty_list_users`: List users. List the human users of the business (not API clients). Vendty API: GET /v1/users. Scope catalogs:read.
- `vendty_list_price_lists`: List price lists. List the price lists (listas de precio) of the business. Vendty API: GET /v1/price-lists. Scope catalogs:read.
- `vendty_list_suppliers`: List suppliers. List the suppliers (proveedores) of the business. Vendty API: GET /v1/suppliers. Scope purchases:read. Offset pagination.
- `vendty_list_purchase_orders`: List purchase invoices. List purchase invoices (facturas de compra) with supplier and totals. Cursor pagination: pass meta.next\_cursor as cursor. Vendty API: GET /v1/purchase-orders. Scope purchases:read.
- `vendty_get_purchase_order`: Get a purchase invoice. Get one purchase invoice by its public ID, with its lines and payments. Vendty API: GET /v1/purchase-orders/{id}. Scope purchases:read.
- `vendty_list_support_documents`: List support documents. List DIAN support documents (documentos soporte) for purchases from suppliers. Cursor pagination: pass meta.next\_cursor as cursor. Vendty API: GET /v1/support-documents. Scope purchases:read.
- `vendty_get_support_document`: Get a support document. Get one support document by its public ID. Vendty API: GET /v1/support-documents/{id}. Scope purchases:read.
- `vendty_list_reports`: List report jobs. List the asynchronous report jobs generated for the business, with their status. Cursor pagination: pass meta.next\_cursor as cursor. Vendty API: GET /v1/reports. Scope reports:read.
- `vendty_get_report`: Get a report job. Get one report job by its public ID: status and, when ready, where to download the file. Vendty API: GET /v1/reports/{id}. Scope reports:read.

### Your UsefulAPI plan (4)

- `vendty_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vendty_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vendty tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vendty_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vendty (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vendty_cancel_subscription`: Cancel the paid plan. Cancel every paid Vendty subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vendty\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vendty in Claude or ChatGPT?

Review the sales of a period and the payment methods used. Find a customer by tax ID and review its sales. Check the open orders on restaurant tables. Review products and purchase invoices from suppliers. Check the warehouses, taxes and price lists setup. See [what you can do](https://usefulapi.io/vendty/#uses) for the details.

### Is this an official Vendty product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vendty. The server calls the Vendty API with your own Vendty access, so it sees only the data that your account can see.

### How do I connect Vendty to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vendty by UsefulAPI** and the URL `https://vendty.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vendty API token**. Then turn on **Vendty by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vendty https://vendty.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vendty/#connect).

### How do I connect Vendty to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vendty by UsefulAPI** and the URL `https://vendty.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vendty API token**. Then install **Vendty by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vendty MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vendty API token**. See [Before you connect](https://usefulapi.io/vendty/#setup) for where to find it.

### Do I put my Vendty key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vendty API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vendty credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vendty API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vendty.

### Can the AI change my Vendty data?

All 28 Vendty tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vendty_usage_status` is free). They do not change the limits of the Vendty API, which still apply. Each subscription covers this Vendty server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vendty_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vendty_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vendty_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vendty tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vendty_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vendty MCP server page](https://usefulapi.io/vendty/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
