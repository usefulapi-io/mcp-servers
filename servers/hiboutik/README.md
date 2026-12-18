# Hiboutik MCP server

> Read Hiboutik products, stock, customers, sales and turnover; edit customers and sale comments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hiboutik).

- Server URL: https://hiboutik.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hiboutik/

## Connect Hiboutik to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hiboutik by UsefulAPI, URL https://hiboutik.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hiboutik%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhiboutik.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hiboutik https://hiboutik.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hiboutik@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hiboutik by UsefulAPI' https://hiboutik.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hiboutik --url https://hiboutik.usefulapi.io/mcp`, then `codex mcp login hiboutik`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hiboutik by UsefulAPI, URL https://hiboutik.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hiboutik by UsefulAPI, URL https://hiboutik.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hiboutik.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hiboutik account**, **Hiboutik user email** and **Hiboutik API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The account name is the first part of your back-office address (youraccount.hiboutik.com). The API key is in Hiboutik under **Settings \> API**, for the user whose email you enter; it acts with that user's rights. Your key is used only to call the Hiboutik API on your behalf; it is never shown to anyone. The shop's Hiboutik API allowance (10,000 calls a month) is shared with your other apps.

## Example requests

- What was the turnover of my shop yesterday, and how many sales were closed?
- Which products are low on stock in my main warehouse?
- Find the customer with email marie@example.com and list her latest sales.
- Which products sold best in my store last month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Hiboutik server only.

## Tools (35)

### Read only (28)

- `hiboutik_list_stores`: List stores. List the shops (stores) of the account: id, name, warehouse id, currency, time zone, address. Use store ids for sales, payment types and reports.
- `hiboutik_list_warehouses`: List warehouses. List warehouses (stock locations) with id and name. Use the ids for stock levels.
- `hiboutik_list_users`: List users (vendors). List the Hiboutik users (staff, sales vendors): id, name, email, access level. The id is the vendor\_id of a sale. Passwords and keys are never returned.
- `hiboutik_list_taxes`: List taxes. List the tax (VAT) rates with id, name, value and default flag.
- `hiboutik_list_payment_types`: List payment types. List the payment types enabled in a store (cash, card, cheque...) with currency and flags.
- `hiboutik_list_categories`: List categories. List product categories (newest id first) with parent id and flags.
- `hiboutik_list_brands`: List brands. List product brands (newest id first).
- `hiboutik_list_suppliers`: List suppliers. List the suppliers with id, name and contact details.
- `hiboutik_list_size_types`: List variant types. List the variant (size) types, such as clothing sizes or colours. Use an id with hiboutik\_list\_sizes.
- `hiboutik_list_sizes`: List variants of a type. List the variants (sizes) of one variant type: size\_id and name. The size\_id identifies a variant of a product in stock and sales.
- `hiboutik_list_products`: List products. List products (default newest id first) with model, barcode, price, supply price, brand, category, supplier and stock management flag. 250 per page.
- `hiboutik_get_product`: Get product. One product with its full details.
- `hiboutik_search_products_by_name`: Search products by name. Find products whose model (name) matches the text.
- `hiboutik_find_product_by_barcode`: Find product by barcode. Find the product (and variant) with this barcode. When no product has it, the reply is found: false (not an error).
- `hiboutik_search_products`: Search products by filters. Search products by model, category, brand, supplier, archived state, supplier or external reference.
- `hiboutik_stock_all_warehouses`: Stock in all warehouses. Available stock per product and variant across warehouses, optionally filtered by category, brand, supplier or archived state.
- `hiboutik_stock_by_warehouse`: Stock in one warehouse. Available stock per product and variant in one warehouse, optionally filtered.
- `hiboutik_stock_by_product`: Stock of one product. Available stock of one product per variant and warehouse, with the inventory alert level.
- `hiboutik_list_stock_orders`: List stock orders (inventory inputs). List the stock orders / goods receipts.
- `hiboutik_list_customers`: List customers. List customers (newest id first) with name, email, phone, country, loyalty points and store credit. Personal data of the shop's customers.
- `hiboutik_search_customers`: Search customers. Search customers by last name, first name, email, phone, VAT number, country, customer code or external reference (each text value needs at least 3 characters). Dates: yyyy-mm-dd, or prefix with \> \< \>= \<= to compare.
- `hiboutik_get_customer`: Get customer. One customer with full details.
- `hiboutik_list_customer_sales`: List sales of a customer. List the sales made to one customer (newest first).
- `hiboutik_get_sale`: Get sale. One sale with its header, totals, payment and line items.
- `hiboutik_list_open_sales`: List open sales. List the sales not yet closed in a store (newest first).
- `hiboutik_list_closed_sales`: List closed sales. List the closed (completed) sales of a store for one day, or for a whole month when day is omitted.
- `hiboutik_report_turnover`: Turnover report. Sales total (turnover) of a store for one day, or per day for a whole month when day is omitted.
- `hiboutik_report_products_sold`: Products sold report. Products sold in a store during one month: quantities and revenue per product.

### Changes data (3)

- `hiboutik_create_customer`: Create customer. WRITE: create a customer in Hiboutik. Needs at least a last name, first name, company or email. Returns the new customer id.
- `hiboutik_update_customer`: Update a customer attribute. WRITE: change ONE attribute of a customer (it overwrites the current value). Attributes: gender (0 unknown, 1 male, 2 female), last\_name, first\_name, email, company, phone, vat, country, date\_of\_birth, customers\_code, comments, validity, customers\_ref\_ext, customers\_misc.
- `hiboutik_set_sale_comment`: Set sale comment. WRITE: add or replace the comment of a sale (it overwrites any existing comment).

### Your UsefulAPI plan (4)

- `hiboutik_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hiboutik_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hiboutik tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hiboutik_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hiboutik (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hiboutik_cancel_subscription`: Cancel the paid plan. Cancel every paid Hiboutik subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hiboutik\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hiboutik in Claude or ChatGPT?

Check a day's turnover and closed sales. Find products that are low on stock. See which products sold best in a month. Look up a customer and their latest sales. Find a product by name or barcode. Add or edit a customer, or add a comment to a sale. See [what you can do](https://usefulapi.io/hiboutik/#uses) for the details.

### Is this an official Hiboutik product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hiboutik. The server calls the Hiboutik API with your own Hiboutik access, so it sees only the data that your account can see.

### How do I connect Hiboutik to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hiboutik by UsefulAPI** and the URL `https://hiboutik.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hiboutik account**, **Hiboutik user email** and **Hiboutik API key**. Then turn on **Hiboutik by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hiboutik https://hiboutik.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hiboutik/#connect).

### How do I connect Hiboutik to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hiboutik by UsefulAPI** and the URL `https://hiboutik.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hiboutik account**, **Hiboutik user email** and **Hiboutik API key**. Then install **Hiboutik by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hiboutik MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hiboutik account**, **Hiboutik user email** and **Hiboutik API key**. See [Before you connect](https://usefulapi.io/hiboutik/#setup) for where to find them.

### Do I put my Hiboutik key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hiboutik account**, **Hiboutik user email** and **Hiboutik API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hiboutik credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hiboutik API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hiboutik.

### Can the AI change my Hiboutik data?

Yes, if you approve it. 3 of the 31 Hiboutik tools can create or change data. The other 28 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hiboutik_usage_status` is free). They do not change the limits of the Hiboutik API, which still apply. Each subscription covers this Hiboutik server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hiboutik_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hiboutik_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hiboutik_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hiboutik tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hiboutik_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hiboutik MCP server page](https://usefulapi.io/hiboutik/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
