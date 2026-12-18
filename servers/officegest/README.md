# OfficeGest MCP server

> Read customers, stock, sales documents and debt reports; create customers in OfficeGest. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OfficeGest).

- Server URL: https://officegest.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/officegest/

## Connect OfficeGest to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OfficeGest by UsefulAPI, URL https://officegest.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OfficeGest%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fofficegest.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http officegest https://officegest.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install officegest@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OfficeGest by UsefulAPI' https://officegest.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add officegest --url https://officegest.usefulapi.io/mcp`, then `codex mcp login officegest`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OfficeGest by UsefulAPI, URL https://officegest.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OfficeGest by UsefulAPI, URL https://officegest.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://officegest.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OfficeGest web address**, **Employee username** and **Employee password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a dedicated employee account, not a personal one, and give it only the privileges this server needs. The Webservices module must be active for your company. The password is kept with this connection so the server can sign in again; it is never shown to anyone.

## Example requests

- Which customers owe us the most, and how much?
- Show the sales summary for this month and last month.
- Which supplier invoices are due in the next two weeks?
- Find the article with barcode 5601234567890 and show its stock by warehouse.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this OfficeGest server only.

## Tools (20)

### Read only (15)

- `officegest_list_customers`: List customers. List customers with tax id, contacts and status. Filter by name, tax id, email, active flag or type. Pass meta.next as cursor for the next page. Uses GET /entities/customers.
- `officegest_get_customer`: Get a customer. Get one customer by id: name, tax id, address, contacts, type and status. Uses GET /entities/customers/{customer}.
- `officegest_get_customer_balance`: Get a customer balance. Get the current balance of one customer: what the customer owes the company. Uses GET /entities/customers/{customer}/balance.
- `officegest_list_suppliers`: List suppliers. List suppliers with tax id, contacts and status. Filter by search text, name, tax id, e-mail or active flag. Uses GET /entities/suppliers.
- `officegest_get_supplier`: Get a supplier. Get one supplier by id: name, tax id, address and contacts. Uses GET /entities/suppliers/{supplier}.
- `officegest_search_articles`: Search articles. Search articles (products and services) by text, barcode, family or warehouse. Uses GET /stocks/articles/search.
- `officegest_get_article`: Get an article. Get one article by id: description, prices, measurement unit, VAT and stock totals. Uses GET /stocks/articles/{article}.
- `officegest_list_stock_quantities`: List stock quantities. List stock quantities per article and warehouse. Zero-stock rows are left out unless include\_zero\_stock is true. Uses GET /stocks/quantities.
- `officegest_list_sale_document_types`: List sale document types. List the sale document types of the company, with their codes. Use a code with officegest\_list\_sale\_documents. Uses GET /sales/documents.
- `officegest_list_sale_documents`: List sale documents. List sale documents of one type (for example invoices), with number, customer, date, due date and state. Pass meta.next as cursor for the next page. Uses GET /sales/documents/{type}.
- `officegest_get_sale_document`: Get a sale document. Get one sale document by type and id: header, customer, lines and totals. Uses GET /sales/documents/{type}/{id}.
- `officegest_get_sales_summary`: Get the sales summary. Get the sales summary: the current month, the previous month, the monthly average and the current year. Uses GET /sales/reports/sales-summary.
- `officegest_list_customer_invoices_due`: List customer invoices due. List customer invoices that are not yet fully paid, with the amount pending. Uses GET /sales/reports/customer-invoices-due.
- `officegest_list_top_debtors`: List top debtors. List the customers who owe the most, with their balance. Uses GET /sales/reports/top-debtors.
- `officegest_list_supplier_invoices_due`: List supplier invoices due. List supplier invoices that are not yet fully settled, with the amount pending. Uses GET /purchases/reports/supplier-invoices-due.

### Changes data (1)

- `officegest_create_customer`: Create a customer. Create a customer record. Creates data in OfficeGest; it does not merge with an existing customer, so search first. Uses POST /entities/customers.

### Your UsefulAPI plan (4)

- `officegest_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `officegest_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OfficeGest tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `officegest_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OfficeGest (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `officegest_cancel_subscription`: Cancel the paid plan. Cancel every paid OfficeGest subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run officegest\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OfficeGest in Claude or ChatGPT?

Find customers who owe money. Check a customer record. Review the sales summary and documents. Check stock for an article. Find supplier invoices due soon. Add a customer record. See [what you can do](https://usefulapi.io/officegest/#uses) for the details.

### Is this an official OfficeGest product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OfficeGest. The server calls the OfficeGest API with your own OfficeGest access, so it sees only the data that your account can see.

### How do I connect OfficeGest to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OfficeGest by UsefulAPI** and the URL `https://officegest.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **OfficeGest web address**, **Employee username** and **Employee password**. Then turn on **OfficeGest by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http officegest https://officegest.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/officegest/#connect).

### How do I connect OfficeGest to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OfficeGest by UsefulAPI** and the URL `https://officegest.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **OfficeGest web address**, **Employee username** and **Employee password**. Then install **OfficeGest by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OfficeGest MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **OfficeGest web address**, **Employee username** and **Employee password**. See [Before you connect](https://usefulapi.io/officegest/#setup) for where to find them.

### Do I put my OfficeGest key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OfficeGest web address**, **Employee username** and **Employee password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OfficeGest credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OfficeGest API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OfficeGest.

### Can the AI change my OfficeGest data?

Yes, if you approve it. 1 of the 16 OfficeGest tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`officegest_usage_status` is free). They do not change the limits of the OfficeGest API, which still apply. Each subscription covers this OfficeGest server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `officegest_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `officegest_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `officegest_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OfficeGest tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `officegest_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OfficeGest MCP server page](https://usefulapi.io/officegest/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
