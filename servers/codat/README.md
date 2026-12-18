# Codat MCP server

> Companies, connections, invoices, bills and financial statements. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Codat).

- Server URL: https://codat.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/codat/

## Connect Codat to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Codat by UsefulAPI, URL https://codat.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Codat%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcodat.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http codat https://codat.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install codat@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Codat by UsefulAPI' https://codat.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add codat --url https://codat.usefulapi.io/mcp`, then `codex mcp login codat`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Codat by UsefulAPI, URL https://codat.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Codat by UsefulAPI, URL https://codat.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://codat.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Codat API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Codat → **app.codat.io → Developers → API keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the profit and loss for Acme Ltd for the last 6 months.
- Which customer invoices from Acme Ltd are still unpaid?
- How fresh is the accounting data we have for Acme Ltd?
- Show me the supplier bills Acme Ltd owes right now.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Codat server only.

## Tools (32)

### Read only (24)

- `codat_get_profile`: Get account profile. Fetch the authenticated Codat account's profile (organization name, redirect URLs, features) — a quick way to verify the API key works.
- `codat_list_companies`: List companies. List the companies in your Codat account. A company represents one of your customers' businesses and holds its data connections. Codat API: GET /companies. Returns the paged envelope { results, pageNumber, pageSize, totalResults, \_links }.
- `codat_get_company`: Get a company. Fetch a single company by id (name, platform, dataConnections, created/lastSync).
- `codat_list_connections`: List data connections. List a company's data connections (each links the company to one source platform, e.g. QuickBooks, Xero). Codat API: GET /companies/{companyId}/connections. Returns the paged envelope.
- `codat_get_connection`: Get a data connection. Fetch a single data connection by id (platformKey, status, sourceType, lastSync).
- `codat_get_data_status`: Get data status. Get the freshness/status of each accounting data type for a company (lastSuccessfulSync, currentStatus, dataType). Use this to check whether a dataset has been pulled before reading it.
- `codat_get_data_info`: Get accounting metadata. Get a company's accounting metadata (base currency, supported data types, etc.).
- `codat_list_integrations`: List integrations. List the accounting/commerce/banking platforms (integrations) Codat supports, with their platformKey. Codat API: GET /integrations. Returns the paged envelope.
- `codat_list_accounts`: List chart of accounts. List a company's chart of accounts (id, name, nominalCode, type, status, currency, currentBalance). Codat API: GET /companies/{companyId}/data/accounts. Returns the paged envelope.
- `codat_list_invoices`: List invoices. List a company's accounts-receivable invoices (id, invoiceNumber, customerRef, issueDate, dueDate, currency, totalAmount, amountDue, status, lineItems). Codat API: GET /companies/{companyId}/data/invoices. Returns the paged envelope. Tip: filter with query, e.g. "status=Submitted&&amountDue\>0".
- `codat_get_invoice`: Get an invoice. Fetch a single AR invoice by id (full object incl. lineItems, paymentAllocations).
- `codat_list_bills`: List bills. List a company's accounts-payable bills (id, reference, supplierRef, issueDate, dueDate, currency, totalAmount, amountDue, status, lineItems). Codat API: GET /companies/{companyId}/data/bills. Returns the paged envelope.
- `codat_list_bill_payments`: List bill payments. List a company's bill payments (money paid out to suppliers) — id, supplierRef, date, currency, totalAmount, lines. Codat API: GET /companies/{companyId}/data/billPayments. Returns the paged envelope.
- `codat_list_credit_notes`: List credit notes. List a company's credit notes (id, creditNoteNumber, customerRef, issueDate, currency, totalAmount, remainingCredit, status). Codat API: GET /companies/{companyId}/data/creditNotes. Returns the paged envelope.
- `codat_list_customers`: List customers. List a company's customers (id, customerName, contactName, emailAddress, addresses, status, defaultCurrency). Codat API: GET /companies/{companyId}/data/customers. Returns the paged envelope.
- `codat_list_suppliers`: List suppliers. List a company's suppliers/vendors (id, supplierName, contactName, emailAddress, addresses, status, defaultCurrency). Codat API: GET /companies/{companyId}/data/suppliers. Returns the paged envelope.
- `codat_list_payments`: List payments. List a company's payments received (money in against invoices) — id, customerRef, date, currency, totalAmount, lines/allocations. Codat API: GET /companies/{companyId}/data/payments. Returns the paged envelope.
- `codat_list_journal_entries`: List journal entries. List a company's journal entries (id, postedOn, createdOn, journalLines with accountRef/netAmount/currency). Codat API: GET /companies/{companyId}/data/journalEntries. Returns the paged envelope.
- `codat_get_balance_sheet`: Get balance sheet. Get a company's balance sheet, broken into periods. periodLength (months per period) and periodsToCompare are BOTH required by Codat.
- `codat_get_profit_and_loss`: Get profit & loss. Get a company's profit and loss (income statement), broken into periods. periodLength and periodsToCompare are BOTH required by Codat.
- `codat_get_cash_flow_statement`: Get cash flow statement. Get a company's cash flow statement, broken into periods. periodLength and periodsToCompare are BOTH required by Codat.
- `codat_list_direct_costs`: List direct costs. List a company's direct costs (point-of-sale purchases: card/cash spend, refunds) for a data connection. NOTE: this endpoint is CONNECTION-scoped. Codat API: GET /companies/{companyId}/connections/{connectionId}/data/directCosts. Returns the paged envelope.
- `codat_list_account_transactions`: List account transactions. List a company's account transactions (bank/GL transactions) for a data connection. NOTE: this endpoint is CONNECTION-scoped. Codat API: GET /companies/{companyId}/connections/{connectionId}/data/accountTransactions. Returns the paged envelope.
- `codat_request`: Raw read request. Power-user escape hatch: GET any Codat API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Path starts with a slash (e.g. "/companies/{id}/data/taxRates", "/companies/{id}/reports/agedDebtor"). Codat API: GET {path}.

### Changes data (4)

- `codat_create_company`: Create a company. MUTATES Codat data — create a new company (a container for a customer's data connections). Provide a name; optionally a description, tags, or other attributes via `fields`. Codat API: POST /companies. Returns the created company (incl. its id).
- `codat_create_connection`: Create a data connection. MUTATES Codat data — create a new data connection on a company for a given source platform. Provide the platformKey (from codat\_list\_integrations, e.g. "gbol" for QuickBooks Online sandbox). The connection is created in a PendingAuth state; the customer completes authorization via the returned linkUrl. Codat API: POST /companies/{companyId}/connections. Returns the created connection.
- `codat_refresh_all_data`: Queue a full data refresh. MUTATES Codat state — queue a refresh of ALL data types for a company (Codat re-pulls from the connected source platforms). Asynchronous: it enqueues pulls, it does not return the data. Use codat\_get\_data\_status to track progress.
- `codat_refresh_data_type`: Queue a single dataset refresh. MUTATES Codat state — queue a refresh of ONE data type for a company (e.g. "invoices", "bills", "chartOfAccounts", "balanceSheet"). Asynchronous: it enqueues a pull, it does not return the data.

### Your UsefulAPI plan (4)

- `codat_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `codat_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Codat tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `codat_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Codat (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `codat_cancel_subscription`: Cancel the paid plan. Cancel every paid Codat subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run codat\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Codat in Claude or ChatGPT?

Read profit and loss, balance sheet or cash flow by period. Find unpaid customer invoices and supplier bills. Check how fresh a company's data is. Review payments, credit notes and journal entries. Add a company and connect it, or refresh its data. See [what you can do](https://usefulapi.io/codat/#uses) for the details.

### Is this an official Codat product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Codat. The server calls the Codat API with your own Codat access, so it sees only the data that your account can see.

### How do I connect Codat to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Codat by UsefulAPI** and the URL `https://codat.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Codat API key**. Then turn on **Codat by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http codat https://codat.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/codat/#connect).

### How do I connect Codat to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Codat by UsefulAPI** and the URL `https://codat.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Codat API key**. Then install **Codat by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Codat MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Codat API key**. See [Before you connect](https://usefulapi.io/codat/#setup) for where to find it.

### Do I put my Codat key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Codat API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Codat credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Codat API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Codat.

### Can the AI change my Codat data?

Yes, if you approve it. 4 of the 28 Codat tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`codat_usage_status` is free). They do not change the limits of the Codat API, which still apply. Each subscription covers this Codat server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `codat_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `codat_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `codat_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Codat tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `codat_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Codat MCP server page](https://usefulapi.io/codat/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
