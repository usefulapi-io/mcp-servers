# Merit Aktiva MCP server

> Read Merit Aktiva invoices, customers, vendors, items, payments and reports; create a customer. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Merit Aktiva).

- Server URL: https://merit-aktiva.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/merit-aktiva/

## Connect Merit Aktiva to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Merit Aktiva by UsefulAPI, URL https://merit-aktiva.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Merit%20Aktiva%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmerit-aktiva.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http merit-aktiva https://merit-aktiva.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install merit-aktiva@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Merit Aktiva by UsefulAPI' https://merit-aktiva.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add merit-aktiva --url https://merit-aktiva.usefulapi.io/mcp`, then `codex mcp login merit-aktiva`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Merit Aktiva by UsefulAPI, URL https://merit-aktiva.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Merit Aktiva by UsefulAPI, URL https://merit-aktiva.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://merit-aktiva.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API ID**, **API key** and **Country**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An admin creates the pair in Merit Aktiva under **Settings → API Settings**. The API needs the **Pro or Premium** licence. Pick the country your company is hosted in. Requests are signed with your key (HMAC-SHA256), so the key itself is never sent to Merit; it is stored only to sign your requests and is never shown to anyone.

## Example requests

- Which customers still owe us money, and how much does each owe?
- Show the sales invoices we issued in September this year.
- What was our profit and loss for the last financial quarter?
- Which vendor bills from last month have not been paid yet?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this Merit Aktiva server only.

## Tools (30)

### Read only (25)

- `merit_list_sales_invoices`: List sales invoices. List sales invoices (header level: number, customer, dates, totals, paid flag) of a period. The period may span at most 3 months (Merit limit); for longer spans make several calls. Use merit\_get\_sales\_invoice for the lines.
- `merit_search_sales_invoices`: Find sales invoices by number or customer. Find sales invoices by invoice number, customer name or customer id (give at least one).
- `merit_get_sales_invoice`: Get a sales invoice. One sales invoice in full: header, lines (items, quantities, VAT, accounts), payments and dimension allocations. The PDF attachment is never requested.
- `merit_list_purchase_invoices`: List purchase invoices. List purchase invoices (vendor bills) of a period: bill number, vendor, dates, totals, paid flag. The period may span at most 3 months (Merit limit); for longer spans make several calls.
- `merit_get_purchase_invoice`: Get a purchase invoice. One purchase invoice in full: header, lines, payments. The attachment is never requested.
- `merit_list_customers`: Search customers. Search customers by name (partial match), registry number or VAT number (exact), id, or changed since a date. At least one filter is required: Merit cannot return the whole customer list in one reply.
- `merit_list_vendors`: Search vendors. Search vendors (suppliers) by name (partial match), registry number or VAT number (exact), id, or changed since a date. At least one filter is required: Merit cannot return the whole vendor list in one reply.
- `merit_list_items`: List items (articles). List items, services and stock articles with price, unit, VAT and accounts. Optional filters: code or description (partial), type, id. With location\_code the reply adds stock quantity and cost of that warehouse.
- `merit_list_accounts`: List the chart of accounts. The general ledger chart of accounts (code, names, VAT, parent flag, active flag).
- `merit_list_taxes`: List VAT rates. All VAT rates of the company (TaxId, code, name, percent, active flag). The TaxId is what invoice rows refer to.
- `merit_list_departments`: List departments. Departments (code, name, active flag).
- `merit_list_banks`: List bank accounts. The company's bank and cash accounts (BankId, name, IBAN, currency, ledger account). BankId feeds the payment tools.
- `merit_list_financial_years`: List financial years. Accounting periods (financial years) with start, end and active flag.
- `merit_list_dimensions`: List dimensions. Accounting dimensions and their values (DimId, name, value code, expiry). all\_values = true also lists expired values.
- `merit_list_payment_types`: List payment types. Payment methods and sources (cash, banks, reporting entities, ledger accounts) usable for purchases, expense reports or sales.
- `merit_list_payments`: List payments. List payments (customer and vendor receipts and payouts) of a period, with the documents they paid. The period may span at most 3 months (Merit limit); for longer spans make several calls.
- `merit_list_bank_payments`: List income or expense payments of a bank account. List the income payments (money received) or expense payments (money paid out) booked on one bank account for a document-date period, with the documents each paid. The period may span at most 3 months (Merit limit); for longer spans make several calls.
- `merit_list_gl_batches`: List general ledger transactions. List general ledger batches (journal entries, also those created from invoices and payments) of a period: batch code, number, date, total. The period may span at most 3 months (Merit limit); for longer spans make several calls.
- `merit_get_gl_batch`: Get a general ledger transaction. One general ledger batch with all its debit and credit lines (account, memo, department, tax, amounts). The attachment is never requested.
- `merit_customer_debts_report`: Customer debts report. Open customer receivables: for each unpaid document the customer, date, due date, total, paid and unpaid amount. Give a customer name (empty string = all customers) or a customer id; over\_due\_days keeps only documents overdue by at least that many days.
- `merit_customer_payments_report`: Customer payments report. Customer invoices with their unpaid amount and overdue flag for a period, for one customer (name or id). Only the FIRST page is returned: if has\_more is true, narrow the period or the customer (the continuation endpoint is not supported).
- `merit_income_statement`: Income statement (profit and loss). The profit and loss report: one row per report line, with balances for per\_count months counting back from end\_date (newest first). Optional department filter.
- `merit_balance_sheet`: Balance sheet. The balance sheet: one row per report line (assets, liabilities, equity) with balances for per\_count months counting back from end\_date.
- `merit_sales_report`: Sales report. Sales totals for a period, grouped by invoice, customer, item or country.
- `merit_purchase_report`: Purchase report. Purchase totals for a period, grouped by invoice, vendor, item or fixed asset.

### Changes data (1)

- `merit_create_customer`: Create a customer. WRITE: creates ONE new customer record in the Merit company (name must be unique; an existing customer is never overwritten, Merit answers with an error). Nothing is invoiced, sent or paid. In Estonia not\_td\_customer must be true for private persons and foreign companies; city is required in Estonia for a non-EE country. Returns the new customer id.

### Your UsefulAPI plan (4)

- `merit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `merit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Merit Aktiva tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `merit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Merit Aktiva (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `merit_cancel_subscription`: Cancel the paid plan. Cancel every paid Merit Aktiva subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run merit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Merit Aktiva in Claude or ChatGPT?

Find which customers still owe money. List the sales invoices of a period. Check vendor bills and whether they are paid. Read the profit and loss and the balance sheet. Review payments and bank account movements. Look up a customer or add a new one. See [what you can do](https://usefulapi.io/merit-aktiva/#uses) for the details.

### Is this an official Merit Aktiva product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Merit Aktiva. The server calls the Merit Aktiva API with your own Merit Aktiva access, so it sees only the data that your account can see.

### How do I connect Merit Aktiva to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Merit Aktiva by UsefulAPI** and the URL `https://merit-aktiva.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API ID**, **API key** and **Country**. Then turn on **Merit Aktiva by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http merit-aktiva https://merit-aktiva.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/merit-aktiva/#connect).

### How do I connect Merit Aktiva to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Merit Aktiva by UsefulAPI** and the URL `https://merit-aktiva.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API ID**, **API key** and **Country**. Then install **Merit Aktiva by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Merit Aktiva MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API ID**, **API key** and **Country**. See [Before you connect](https://usefulapi.io/merit-aktiva/#setup) for where to find them.

### Do I put my Merit Aktiva key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API ID**, **API key** and **Country**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Merit Aktiva credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Merit Aktiva API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Merit Aktiva.

### Can the AI change my Merit Aktiva data?

Yes, if you approve it. 1 of the 26 Merit Aktiva tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`merit_usage_status` is free). They do not change the limits of the Merit Aktiva API, which still apply. Each subscription covers this Merit Aktiva server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `merit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `merit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `merit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Merit Aktiva tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `merit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Merit Aktiva MCP server page](https://usefulapi.io/merit-aktiva/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
