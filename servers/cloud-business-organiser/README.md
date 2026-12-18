# CBO MCP server

> Read invoices, orders, suppliers and payments; create and update clients and products in CBO. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CBO).

- Server URL: https://cloud-business-organiser.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cloud-business-organiser/

## Connect CBO to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CBO by UsefulAPI, URL https://cloud-business-organiser.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CBO%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcloud-business-organiser.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cloud-business-organiser https://cloud-business-organiser.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cloud-business-organiser@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CBO by UsefulAPI' https://cloud-business-organiser.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cloud-business-organiser --url https://cloud-business-organiser.usefulapi.io/mcp`, then `codex mcp login cloud-business-organiser`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CBO by UsefulAPI, URL https://cloud-business-organiser.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CBO by UsefulAPI, URL https://cloud-business-organiser.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cloud-business-organiser.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CBO API token** and **Company ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token on your CBO **Profile page** (app.cbo.gr). The company ID is the id of the company the token acts for. Both are used only to call the CBO API on your behalf.

## Example requests

- Which invoices are still unpaid, and which clients owe them?
- Show me all sales orders from last week.
- List our supplier invoices issued in October.
- Add a new client: ACME SA, VAT 123456789, Athens.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CBO server only.

## Tools (34)

### Read only (26)

- `cbo_list_clients`: List clients. List the company's clients (customers).
- `cbo_get_client`: Get a client. Get one client by id.
- `cbo_list_suppliers`: List suppliers. List the company's suppliers (vendors).
- `cbo_get_supplier`: Get a supplier. Get one supplier by id.
- `cbo_list_invoices`: List invoices. List the company's sales invoices, with optional status, date and client filters.
- `cbo_get_invoice`: Get an invoice. Get one sales invoice by id, with its lines and totals.
- `cbo_list_supplier_invoices`: List supplier invoices. List purchase (supplier) invoices, with optional status, date and supplier filters.
- `cbo_get_supplier_invoice`: Get a supplier invoice. Get one supplier invoice by id.
- `cbo_list_orders`: List orders. List sales orders and offers, with optional client and date filters.
- `cbo_get_order`: Get an order. Get one sales order or offer by id, with its items.
- `cbo_list_client_receipts`: List client receipts. List money collected from clients (cash receipts and returns).
- `cbo_list_supplier_payments`: List supplier payments. List money paid to suppliers (cash payments and returns).
- `cbo_list_products`: List products. List parent products (master groups) with their variant counts and price range.
- `cbo_get_product`: Get a product. Get one parent product by id, including its variants (children).
- `cbo_list_product_children`: List product variants. List product variants (children) with SKU, barcode and visibility.
- `cbo_list_product_groups`: List product groups. List product groups (categories), optionally under one parent group.
- `cbo_list_bank_accounts`: List bank accounts. List the company's own bank accounts (IBAN, SWIFT).
- `cbo_list_payment_links`: List payment links. List payment links the company created for customers.
- `cbo_get_payment_link`: Get a payment link. Get one payment link by id.
- `cbo_list_invoice_series`: List invoice series. List invoice numbering series.
- `cbo_list_invoice_types`: List invoice types. List the company's invoice (document) types.
- `cbo_list_taxes`: List taxes. List tax rates (VAT and others) available to the company.
- `cbo_list_expense_categories`: List expense categories. List expense categories.
- `cbo_list_measurement_units`: List measurement units. List measurement units (pieces, kg, hours, …).
- `cbo_list_countries`: List countries. List countries with their codes.
- `cbo_list_tax_offices`: List tax offices. List Greek tax offices (ΔΟΥ) with their codes.

### Changes data (4)

- `cbo_create_client`: Create a client. Create a client in the company. client\_type 1 = person, 2 = company. Creates a record: not idempotent.
- `cbo_update_client`: Update a client. Change the given fields of one client; other fields stay as they are.
- `cbo_create_product`: Create a product. Create a parent product (master group) in the company. Creates a record: not idempotent.
- `cbo_update_product`: Update a product. Change the given fields of one parent product; other fields stay as they are.

### Your UsefulAPI plan (4)

- `cbo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cbo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CBO tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cbo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CBO (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cbo_cancel_subscription`: Cancel the paid plan. Cancel every paid CBO subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cbo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CBO in Claude or ChatGPT?

Find unpaid sales invoices. Review open sales orders and offers. Check supplier invoices and payments. Add a new client. Update a product. See [what you can do](https://usefulapi.io/cloud-business-organiser/#uses) for the details.

### Is this an official CBO product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CBO. The server calls the CBO API with your own CBO access, so it sees only the data that your account can see.

### How do I connect CBO to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CBO by UsefulAPI** and the URL `https://cloud-business-organiser.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CBO API token** and **Company ID**. Then turn on **CBO by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cloud-business-organiser https://cloud-business-organiser.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cloud-business-organiser/#connect).

### How do I connect CBO to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CBO by UsefulAPI** and the URL `https://cloud-business-organiser.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CBO API token** and **Company ID**. Then install **CBO by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CBO MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CBO API token** and **Company ID**. See [Before you connect](https://usefulapi.io/cloud-business-organiser/#setup) for where to find them.

### Do I put my CBO key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CBO API token** and **Company ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CBO credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CBO API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CBO.

### Can the AI change my CBO data?

Yes, if you approve it. 4 of the 30 CBO tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cbo_usage_status` is free). They do not change the limits of the CBO API, which still apply. Each subscription covers this CBO server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cbo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cbo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cbo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CBO tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cbo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CBO MCP server page](https://usefulapi.io/cloud-business-organiser/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
