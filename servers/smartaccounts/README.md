# SmartAccounts MCP server

> Read SmartAccounts clients, vendors, invoices, payments, ledger, accounts; create and book records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SmartAccounts).

- Server URL: https://smartaccounts.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smartaccounts/

## Connect SmartAccounts to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SmartAccounts by UsefulAPI, URL https://smartaccounts.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SmartAccounts%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmartaccounts.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smartaccounts https://smartaccounts.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smartaccounts@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SmartAccounts by UsefulAPI' https://smartaccounts.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smartaccounts --url https://smartaccounts.usefulapi.io/mcp`, then `codex mcp login smartaccounts`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SmartAccounts by UsefulAPI, URL https://smartaccounts.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SmartAccounts by UsefulAPI, URL https://smartaccounts.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smartaccounts.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartAccounts public key** and **SmartAccounts secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate both keys in SmartAccounts under **Settings → Connected services → API**. The API user group has access to every function by default: narrow it under **Settings → User groups** to what you need. Your keys are used only to sign and send SmartAccounts API requests on your behalf; they are never shown to anyone.

## Example requests

- How much does client Acme OU currently owe us?
- Show the sales invoices we issued last month.
- Which vendor invoices from this quarter are still unpaid?
- Which products and services do we sell, with their prices and VAT codes?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this SmartAccounts server only.

## Tools (22)

### Read only (14)

- `smartaccounts_list_clients`: List or search clients. Customers of the company (purchasesales/clients:get): id, name, regCode, vatNumber, bank account, due days, discount, VAT code. Filter by name or registry code, by id, or by modification time. Paged (100 per page). The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_get_client_balance`: Get a client's outstanding balance. The outstanding balance of one client (purchasesales/clients:getbalance), optionally on a past date and with the open documents. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_vendors`: List or search vendors. Suppliers of the company (purchasesales/vendors:get): id, name, regCode, vatNumber, bank account, VAT code. Filter by name or registry code, by id, or by modification time. Paged (100 per page). The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_get_vendor_balance`: Get a vendor's outstanding balance. The outstanding balance owed to one vendor (purchasesales/vendors:getbalance), optionally on a past date and with the open documents. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_articles`: List or search articles. Products, services and warehouse items (purchasesales/articles:get): code, description, type, unit, VAT code, sales and purchase prices, accounts. Search by code or name, or by modification time. Paged (100 per page). The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_sales_invoices`: List sales invoices. Sales (client) invoices (purchasesales/clientinvoices:get): number, client, dates, amounts, VAT, outstanding amount, optionally the rows. Filter by date, client, number or payment status (unpaid, overdue). Paged (100 per page). The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_purchase_invoices`: List purchase invoices. Purchase (vendor) invoices (purchasesales/vendorinvoices:get): number, vendor, dates, amounts, VAT, outstanding amount, optionally the rows. Filter by date, vendor, number or payment status (unpaid, overdue). Paged (100 per page). The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_payments`: List payments. Bank and cash payments from clients and to vendors (purchasesales/payments:get): date, partner, account, currency, amount, optionally the rows (which invoices were paid). Give date\_from or id: SmartAccounts refuses the call without one. Paged (100 per page). The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_ledger_entries`: List general ledger entries. General ledger entries of every type (general/entries:get): manual entries, invoices, payments, VAT returns, depreciation. Filter by date, type, text or payment status. Paged (100 per page). The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_accounts`: List the chart of accounts. The chart of accounts: code, type (ASSET, LIABILITY, INCOME, EXPENSE), Estonian and English description. Use the codes in ledger entries. (settings/accounts:get). Not paged. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_vat_rates`: List VAT rates. VAT codes: vatPc code, percentage, descriptions, whether active for sales or purchases, accounts. Use vatPc in client and invoice rows. (settings/vatpcs:get). Not paged. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_bank_accounts`: List bank accounts. The company's bank accounts: name (used as accountName in payments), ledger account, currency, IBAN, SWIFT. (settings/bankaccounts:get). Not paged. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_cash_accounts`: List cash accounts. The company's cash registers: name (used as accountName in payments), ledger account, currency. (settings/cashaccounts:get). Not paged. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_list_payment_methods`: List payment methods. Payment methods: name, ledger account, whether cash. (settings/paymentmethods:get). Not paged. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.

### Changes data (4)

- `smartaccounts_create_client`: Create a client. Add a new client (purchasesales/clients:add). Search first with smartaccounts\_list\_clients so a client is not created twice. Returns clientId and the generated referenceNumber. This creates a real accounting record in the company's books. This server cannot edit or delete it; correct it in SmartAccounts. It never retries: if a reply is unclear, look in SmartAccounts before calling again. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_create_sales_invoice`: Create a sales invoice. Post a new sales (client) invoice (purchasesales/clientinvoices:add). The invoice number is generated by SmartAccounts, totals and VAT are calculated from the rows, and the invoice is booked to the ledger at once (it is not a draft). The client must exist (smartaccounts\_list\_clients); each row's code must be an article code (smartaccounts\_list\_articles) and vat\_pc a VAT code (smartaccounts\_list\_vat\_rates). Fails if the period is locked. Returns invoiceId, number and the totals. This creates a real accounting record in the company's books. This server cannot edit or delete it; correct it in SmartAccounts. It never retries: if a reply is unclear, look in SmartAccounts before calling again. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_create_payment`: Create a payment. Record a bank or cash payment against one or more invoices (purchasesales/payments:add): a client paying a sales invoice, or a payment to a vendor for a purchase invoice. Use smartaccounts\_list\_bank\_accounts or \_list\_cash\_accounts for account\_name, and the invoice ids from the invoice lists. The currency must match the account's currency. Returns paymentId, number and amount. This creates a real accounting record in the company's books. This server cannot edit or delete it; correct it in SmartAccounts. It never retries: if a reply is unclear, look in SmartAccounts before calling again. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.
- `smartaccounts_create_ledger_entry`: Create a manual ledger entry. Post a manual general ledger entry (journal entry, general/entries:add) in EUR. Debits must equal credits. Account codes come from smartaccounts\_list\_accounts. Fails if the period is locked. Returns id, number and amount. This creates a real accounting record in the company's books. This server cannot edit or delete it; correct it in SmartAccounts. It never retries: if a reply is unclear, look in SmartAccounts before calling again. The vendor limit is 60 requests per minute and 1000 per 24 hours; every call here is one request.

### Your UsefulAPI plan (4)

- `smartaccounts_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smartaccounts_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SmartAccounts tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smartaccounts_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SmartAccounts (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smartaccounts_cancel_subscription`: Cancel the paid plan. Cancel every paid SmartAccounts subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smartaccounts\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SmartAccounts in Claude or ChatGPT?

Check what a client owes or what you owe a vendor. List sales invoices and find the unpaid ones. List vendor invoices that are still unpaid. Review payments and general ledger entries. Check your products, VAT codes and accounts. Create a client and book a sales invoice. See [what you can do](https://usefulapi.io/smartaccounts/#uses) for the details.

### Is this an official SmartAccounts product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SmartAccounts. The server calls the SmartAccounts API with your own SmartAccounts access, so it sees only the data that your account can see.

### How do I connect SmartAccounts to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SmartAccounts by UsefulAPI** and the URL `https://smartaccounts.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SmartAccounts public key** and **SmartAccounts secret key**. Then turn on **SmartAccounts by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smartaccounts https://smartaccounts.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smartaccounts/#connect).

### How do I connect SmartAccounts to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SmartAccounts by UsefulAPI** and the URL `https://smartaccounts.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SmartAccounts public key** and **SmartAccounts secret key**. Then install **SmartAccounts by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SmartAccounts MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SmartAccounts public key** and **SmartAccounts secret key**. See [Before you connect](https://usefulapi.io/smartaccounts/#setup) for where to find them.

### Do I put my SmartAccounts key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartAccounts public key** and **SmartAccounts secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SmartAccounts credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SmartAccounts API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SmartAccounts.

### Can the AI change my SmartAccounts data?

Yes, if you approve it. 4 of the 18 SmartAccounts tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smartaccounts_usage_status` is free). They do not change the limits of the SmartAccounts API, which still apply. Each subscription covers this SmartAccounts server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smartaccounts_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smartaccounts_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smartaccounts_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SmartAccounts tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smartaccounts_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SmartAccounts MCP server page](https://usefulapi.io/smartaccounts/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
