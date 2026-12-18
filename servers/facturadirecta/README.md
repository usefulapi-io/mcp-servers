# FacturaDirecta MCP server

> Read invoices, bills, contacts and reports; create contacts and draft invoices in FacturaDirecta. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FacturaDirecta).

- Server URL: https://facturadirecta.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/facturadirecta/

## Connect FacturaDirecta to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FacturaDirecta by UsefulAPI, URL https://facturadirecta.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FacturaDirecta%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffacturadirecta.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http facturadirecta https://facturadirecta.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install facturadirecta@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FacturaDirecta by UsefulAPI' https://facturadirecta.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add facturadirecta --url https://facturadirecta.usefulapi.io/mcp`, then `codex mcp login facturadirecta`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FacturaDirecta by UsefulAPI, URL https://facturadirecta.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FacturaDirecta by UsefulAPI, URL https://facturadirecta.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://facturadirecta.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company ID** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in FacturaDirecta → **Settings → Integrations → API**. Create a key with only the scopes you need. The key is used only to call the API for your company.

## Example requests

- Which of our sales invoices are overdue, and what do they add up to?
- Show the profit and loss for this quarter, month by month.
- Draft an invoice for Acme for 3 hours of consulting at 60 EUR per hour.
- Find the supplier bills from the last 90 days that are still unpaid.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FacturaDirecta server only.

## Tools (28)

### Read only (22)

- `facturadirecta_api_key_info`: Show the API key scopes. Show the scopes this API key holds (for example invoices:read). Use it first to see what the key can do.
- `facturadirecta_get_company`: Get company settings. Get the company profile and how it works: name, fiscal id, currency, default series and tax settings.
- `facturadirecta_list_series`: List numbering series. List the numbering series of one document type (invoice, estimate, deliveryNote, clientOrder or purchaseOrder). Use a series code when you create a document.
- `facturadirecta_list_sales_taxes`: List sales taxes. List the sales tax codes (VAT, IGIC and others) that a document line can use, with their rates. Use the id in a line's tax list.
- `facturadirecta_list_contacts`: List contacts. List contacts (customers, suppliers, employees) with paging. Filter by search text, client or provider role, or fiscal id.
- `facturadirecta_get_contact`: Get a contact. Get one contact by id, with its name, tax id, addresses and accounts.
- `facturadirecta_list_products`: List products. List reusable products and services (catalogue items) with paging. Filter by search text, sales or purchase use, or SKU.
- `facturadirecta_get_product`: Get a product. Get one product by id, with its title, price, tax and description.
- `facturadirecta_list_invoices`: List sales invoices. List sales invoices with paging. Filter by date range, customer, state (draft, pending, overdue, paid, overpaid, voided) or text. Set totals=true to get the sums across all matches.
- `facturadirecta_get_invoice`: Get a sales invoice. Get one sales invoice by id: lines, totals, customer, dates and state. Pass related as a list, e.g. \['balance'\], for the open amount.
- `facturadirecta_list_estimates`: List estimates. List estimates (quotes) with paging. Filter by date range, customer or text.
- `facturadirecta_get_estimate`: Get an estimate. Get one estimate (quote) by id, with its lines, totals and customer.
- `facturadirecta_list_bills`: List purchase invoices. List purchase invoices and receipts (expenses from suppliers) with paging. Filter by date range, supplier or state.
- `facturadirecta_get_bill`: Get a purchase invoice. Get one purchase invoice or receipt by id, with its lines, totals, supplier and dates.
- `facturadirecta_list_banks`: List bank accounts. List the company's treasury accounts (bank accounts, card accounts and cash boxes).
- `facturadirecta_list_bank_statements`: List bank statement lines. List bank statement movements with paging. Filter by bank, date range, amount or reconciliation state (pending, reconciled, ignored).
- `facturadirecta_list_payment_methods`: List payment methods. List the payment methods the company uses (bank transfer, card, direct debit and others).
- `facturadirecta_profit_and_loss`: Profit and loss report. Get the profit and loss report for a period, with optional comparison to the previous period or year and a monthly, quarterly or yearly breakdown.
- `facturadirecta_balance_sheet`: Balance sheet report. Get the balance sheet at a date, with optional comparison to the previous period or year.
- `facturadirecta_list_tax_declarations`: List tax declarations. List the tax returns (modelos, for example 303 VAT) the company saved in FacturaDirecta, with paging. Filter by fiscal year, form or status.
- `facturadirecta_get_tax_declaration`: Get a tax declaration. Get one saved tax return by id, with its form, period and figures.
- `facturadirecta_search`: Search documents. Search across the company's documents and contacts with one text query. Limit the result types and the count per type.

### Changes data (2)

- `facturadirecta_create_contact`: Create a contact. Create a customer or supplier contact. Set the role accounts (for example client '430000' or provider '400000'). This creates a record only. It does not send anything.
- `facturadirecta_create_draft_invoice`: Create a draft sales invoice. Create a DRAFT sales invoice (provisional: it gets no number and no accounting entries). It is never issued by this tool. Issue or send it in the FacturaDirecta app. Lines take a sales tax id from facturadirecta\_list\_sales\_taxes. FacturaDirecta: POST /{companyId}/invoices with content.main.draft = true.

### Your UsefulAPI plan (4)

- `facturadirecta_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `facturadirecta_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FacturaDirecta tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `facturadirecta_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FacturaDirecta (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `facturadirecta_cancel_subscription`: Cancel the paid plan. Cancel every paid FacturaDirecta subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run facturadirecta\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FacturaDirecta in Claude or ChatGPT?

Find overdue sales invoices and their total. Review profit and loss by month. Look up supplier bills by supplier or state. Check pending bank statement lines. Draft a sales invoice for a client. See [what you can do](https://usefulapi.io/facturadirecta/#uses) for the details.

### Is this an official FacturaDirecta product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FacturaDirecta. The server calls the FacturaDirecta API with your own FacturaDirecta access, so it sees only the data that your account can see.

### How do I connect FacturaDirecta to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FacturaDirecta by UsefulAPI** and the URL `https://facturadirecta.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Company ID** and **API key**. Then turn on **FacturaDirecta by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http facturadirecta https://facturadirecta.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/facturadirecta/#connect).

### How do I connect FacturaDirecta to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FacturaDirecta by UsefulAPI** and the URL `https://facturadirecta.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Company ID** and **API key**. Then install **FacturaDirecta by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FacturaDirecta MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Company ID** and **API key**. See [Before you connect](https://usefulapi.io/facturadirecta/#setup) for where to find them.

### Do I put my FacturaDirecta key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company ID** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FacturaDirecta credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FacturaDirecta API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FacturaDirecta.

### Can the AI change my FacturaDirecta data?

Yes, if you approve it. 2 of the 24 FacturaDirecta tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`facturadirecta_usage_status` is free). They do not change the limits of the FacturaDirecta API, which still apply. Each subscription covers this FacturaDirecta server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `facturadirecta_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `facturadirecta_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `facturadirecta_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FacturaDirecta tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `facturadirecta_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FacturaDirecta MCP server page](https://usefulapi.io/facturadirecta/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
