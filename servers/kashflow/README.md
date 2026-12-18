# KashFlow MCP server

> Read KashFlow invoices, customers, suppliers, banking and reports; add customers, notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by KashFlow).

- Server URL: https://kashflow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kashflow/

## Connect KashFlow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name KashFlow by UsefulAPI, URL https://kashflow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=KashFlow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkashflow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kashflow https://kashflow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kashflow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'KashFlow by UsefulAPI' https://kashflow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kashflow --url https://kashflow.usefulapi.io/mcp`, then `codex mcp login kashflow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name KashFlow by UsefulAPI, URL https://kashflow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name KashFlow by UsefulAPI, URL https://kashflow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kashflow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **KashFlow username** and **KashFlow password (or API password)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

KashFlow's API is available on the Business package. In KashFlow open **Apps → API Settings**, tick **Enable API**, untick **Restrict Access** (this server has no fixed IP address) and, if you like, choose **Separate API password** and use that password here instead of your main one ([KashFlow explains it](https://www.kashflow.com/support/kb/enabling-the-api/)). Your login is used only to call the KashFlow API on your behalf and is never shown to anyone. KashFlow locks an account after repeated wrong passwords, so check them before you try again.

## Example requests

- Which sales invoices are overdue, and how much is outstanding in total?
- Show my profit and loss for the last tax year.
- What does Acme Ltd owe me, and which invoices are still unpaid?
- Add a new customer called Acme Ltd with the email billing@acme-example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this KashFlow server only.

## Tools (42)

### Read only (35)

- `kashflow_get_company_details`: Get company details. The KashFlow company: name, address, contact, VAT registration, currency, payment terms and business type. SOAP GetCompanyDetails.
- `kashflow_list_customers`: List customers. All customers (name, code, contact, email, phone, address, VAT number, payment terms, notes), paged here: the reply says total and next\_offset. SOAP GetCustomers.
- `kashflow_get_customer`: Get customer by code. One customer by its KashFlow customer code (the short code shown in the customer list, e.g. ACME01). SOAP GetCustomer.
- `kashflow_get_customer_by_id`: Get customer by id. One customer by its numeric CustomerID (as returned in other replies). SOAP GetCustomerByID.
- `kashflow_find_customer_by_email`: Find customer by email. The customer whose e-mail address matches. SOAP GetCustomerByEmail.
- `kashflow_get_customer_balance`: Get customer balance. What one customer owes: the total invoiced value and the outstanding balance. SOAP GetCustomerBalance.
- `kashflow_list_suppliers`: List suppliers. All suppliers (name, code, contact, email, phone, address, VAT number, payment terms), paged here: the reply says total and next\_offset. SOAP GetSuppliers.
- `kashflow_get_supplier`: Get supplier by code. One supplier by its KashFlow supplier code. SOAP GetSupplier.
- `kashflow_get_invoice`: Get invoice by number. One sales invoice by its invoice number: customer, dates, lines (description, quantity, rate, VAT), net, VAT, amount paid and a link. SOAP GetInvoice.
- `kashflow_list_invoices`: List invoices by date range. Sales invoices dated within a range (inclusive; a bare end date means the end of that day), paged here. Dates are yyyy-mm-dd. SOAP GetInvoicesByDateRange.
- `kashflow_list_customer_invoices`: List a customer's invoices. All sales invoices of one customer, by numeric CustomerID (see kashflow\_get\_customer for the id), paged here. SOAP GetInvoicesForCustomer.
- `kashflow_list_unpaid_invoices`: List unpaid invoices. All sales invoices not yet paid in full, paged here. SOAP GetInvoices\_Unpaid.
- `kashflow_list_overdue_invoices`: List overdue invoices. All sales invoices past their due date and not paid in full, paged here. SOAP GetInvoices\_Overdue.
- `kashflow_list_recent_invoices`: List recent invoices. The most recently created sales invoices. SOAP GetInvoices\_Recent.
- `kashflow_list_invoice_payments`: List payments of an invoice. The payments recorded against one sales invoice (date, amount, method, bank account, note), by invoice number. SOAP GetInvoicePayment.
- `kashflow_list_payments_by_date`: List invoice payments by date range. Customer payments received within a date range (date, amount, invoice, method, bank account). KashFlow returns them a page at a time: set page\_number 1, 2, ... until a page comes back empty. Dates are yyyy-mm-dd. SOAP GetInvoicePaymentsByDateRange.
- `kashflow_get_invoice_notes`: Get invoice notes. The notes attached to one sales invoice, by its InvoiceDBID (the numeric id in invoice replies, not the invoice number). SOAP GetInvoiceNotes.
- `kashflow_list_quotes`: List quotes. All sales quotes (same shape as invoices), paged here. SOAP GetQuotes.
- `kashflow_get_receipt`: Get purchase by number. One purchase (supplier invoice / receipt) by its receipt number: supplier, dates, lines, net, VAT, amount paid. SOAP GetReceipt.
- `kashflow_list_recent_receipts`: List recent purchases. The most recently created purchases (supplier invoices / receipts). SOAP GetReceipts\_Recent.
- `kashflow_list_supplier_receipts`: List a supplier's purchases. All purchases (supplier invoices / receipts) of one supplier, by numeric SupplierID (see kashflow\_get\_supplier), paged here. SOAP GetReceiptsForSupplier.
- `kashflow_list_products`: List products. The product catalogue (name, code, description, price, stock level), paged here. SOAP GetProducts.
- `kashflow_list_bank_accounts`: List bank accounts. The bank accounts (AccountID, name, nominal code). SOAP GetBankAccounts.
- `kashflow_list_bank_transactions`: List bank transactions. The transactions of one bank account (date, money in/out, VAT, type, comment, customer/supplier), by AccountID from kashflow\_list\_bank\_accounts, paged here. SOAP GetBankTransactions.
- `kashflow_get_bank_balance`: Get bank balance. The balance of one bank account on a date (default today). SOAP GetBankBalance.
- `kashflow_list_nominal_codes`: List nominal codes. The chart of accounts: nominal codes with their names. SOAP GetNominalCodes.
- `kashflow_list_vat_rates`: List VAT rates. The VAT rates set up in the account. SOAP GetVATRates.
- `kashflow_list_projects`: List projects. The projects defined in the account (id, name). SOAP GetProjects.
- `kashflow_get_profit_and_loss`: Get profit and loss. The profit and loss report for a date range: turnover, cost of sales, gross profit, expenses and net profit, with the lines of each section. SOAP GetProfitAndLoss.
- `kashflow_get_balance_sheet`: Get balance sheet. The balance sheet at a date (default today): fixed assets, current assets, current liabilities, capital and reserves with the lines of each. SOAP GetBalanceSheet.
- `kashflow_get_trial_balance`: Get trial balance. The trial balance for a date range: every nominal code with debit, credit and balance. SOAP GetTrialBalance.
- `kashflow_get_aged_debtors`: Get aged debtors. Who owes you money at a date (default today), aged into current, three periods and older, per customer. SOAP GetAgedDebtors.
- `kashflow_get_aged_creditors`: Get aged creditors. Who you owe money to at a date (default today), aged into current, three periods and older, per supplier. SOAP GetAgedCreditors.
- `kashflow_get_vat_report`: Get VAT report. The VAT return figures (boxes 1 to 9) for a period, and whether it was submitted to HMRC. SOAP GetVATReport.
- `kashflow_get_kpis`: Get KPIs. Key figures for a date range (income, expenses, profit and similar, as name/value pairs). SOAP GetKPIs.

### Changes data (3)

- `kashflow_create_customer`: Create customer. WRITE: create a new customer. The code must be unique (KashFlow refuses a code that exists) and nothing existing is changed. Returns the new CustomerID. SOAP InsertCustomer.
- `kashflow_create_supplier`: Create supplier. WRITE: create a new supplier. The code must be unique (KashFlow refuses a code that exists) and nothing existing is changed. Returns the new SupplierID. SOAP InsertSupplier.
- `kashflow_add_invoice_note`: Add invoice note. WRITE: add a note to a sales invoice, by its InvoiceDBID (the numeric id in invoice replies). Existing notes and the invoice are not changed. SOAP InsertInvoiceNote.

### Your UsefulAPI plan (4)

- `kashflow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kashflow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the KashFlow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kashflow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for KashFlow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kashflow_cancel_subscription`: Cancel the paid plan. Cancel every paid KashFlow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kashflow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with KashFlow in Claude or ChatGPT?

Find who owes you money. Review financial statements and key figures. Prepare your VAT return figures. Check bank balances and transactions. Add a customer or a supplier. Read or add a note on an invoice. See [what you can do](https://usefulapi.io/kashflow/#uses) for the details.

### Is this an official KashFlow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by KashFlow. The server calls the KashFlow API with your own KashFlow access, so it sees only the data that your account can see.

### How do I connect KashFlow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **KashFlow by UsefulAPI** and the URL `https://kashflow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **KashFlow username** and **KashFlow password (or API password)**. Then turn on **KashFlow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kashflow https://kashflow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kashflow/#connect).

### How do I connect KashFlow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **KashFlow by UsefulAPI** and the URL `https://kashflow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **KashFlow username** and **KashFlow password (or API password)**. Then install **KashFlow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted KashFlow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **KashFlow username** and **KashFlow password (or API password)**. See [Before you connect](https://usefulapi.io/kashflow/#setup) for where to find them.

### Do I put my KashFlow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **KashFlow username** and **KashFlow password (or API password)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my KashFlow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the KashFlow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in KashFlow.

### Can the AI change my KashFlow data?

Yes, if you approve it. 3 of the 38 KashFlow tools can create or change data. The other 35 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kashflow_usage_status` is free). They do not change the limits of the KashFlow API, which still apply. Each subscription covers this KashFlow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kashflow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kashflow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kashflow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a KashFlow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kashflow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [KashFlow MCP server page](https://usefulapi.io/kashflow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
