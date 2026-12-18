# Mekari Jurnal MCP server

> Company accounting, sales, purchases and customer/vendor creation. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mekari Jurnal).

- Server URL: https://jurnal.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jurnal/

## Connect Mekari Jurnal to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mekari Jurnal by UsefulAPI, URL https://jurnal.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mekari%20Jurnal%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjurnal.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jurnal https://jurnal.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jurnal@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mekari Jurnal by UsefulAPI' https://jurnal.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jurnal --url https://jurnal.usefulapi.io/mcp`, then `codex mcp login jurnal`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mekari Jurnal by UsefulAPI, URL https://jurnal.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mekari Jurnal by UsefulAPI, URL https://jurnal.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jurnal.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the credentials in the Mekari Developer dashboard ([developers.mekari.com](https://developers.mekari.com/dashboard/applications)): **Create Application**, pick your company and the Jurnal scopes you want to allow, then copy the Client ID and Client Secret. If your dashboard is empty, ask Jurnal support to enable Mekari Developer access. Credentials belong to one company. Include the Get Current Active Company permission for login and only the other scopes you need. Requested customer, vendor, invoice, expense and financial-report data passes to your chosen AI client and its LLM provider. Two write tools create customer or vendor records; no accounting transaction, payment or refund is posted. Revoke or delete this application in Mekari Developer to stop vendor access. Billing follows the verified active company ID and stays stable when a company-scoped credential is rotated. Your Jurnal plan, monthly API quota and rate limit still apply.

## Example requests

- Show me the profit and loss for this month.
- Which sales invoices are still unpaid, largest balance first?
- List my vendors and what I owe each of them.
- Create a new customer called PT Maju Jaya with email finance@majujaya.example.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per active company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per active company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per active company, 1,000,000 tool calls / month

Each paid plan covers this Mekari Jurnal server only.

## Tools (42)

### Read only (36)

- `jurnal_get_current_user`: Get the current user. The Jurnal user the credential acts as: id, name, email, status, owner flag and roles.
- `jurnal_list_companies`: List companies. The Jurnal company (or companies) the credential belongs to: id, name, industry, address, tax number, currency settings and feature flags.
- `jurnal_list_customers`: List customers. Customers with display name, addresses, email, phone, tax number and receivable balance. Paged.
- `jurnal_get_customer`: Get a customer. One customer by id (from jurnal\_list\_customers).
- `jurnal_list_vendors`: List vendors. Vendors (suppliers) with display name, addresses, email, phone, tax number and payable balance. Paged.
- `jurnal_get_vendor`: Get a vendor. One vendor by id (from jurnal\_list\_vendors).
- `jurnal_list_products`: List products. Products and services: code, name, buy and sell prices, stock quantity, category, units, active flag. Paged.
- `jurnal_get_product`: Get a product. One product by id (from jurnal\_list\_products).
- `jurnal_list_accounts`: List chart of accounts. The chart of accounts: id, number, name, category, currency and balance. Not paged. Use the ids as account\_id in jurnal\_get\_general\_ledger.
- `jurnal_get_account`: Get an account. One chart-of-accounts entry by id.
- `jurnal_list_sales_invoices`: List sales invoices. Sales invoices: number, customer, dates, status, total (original\_amount) and balance due (remaining). Sort by transaction\_date or remaining to find recent or unpaid ones. Paged.
- `jurnal_get_sales_invoice`: Get a sales invoice. One sales invoice with its lines, taxes and payments.
- `jurnal_list_sales_orders`: List sales orders. Sales orders with customer, dates, status and totals. Paged.
- `jurnal_list_sales_quotes`: List sales quotes. Sales quotes (offers) with customer, dates, status and totals. Paged.
- `jurnal_list_receive_payments`: List received payments. Customer payments received against sales invoices. Paged.
- `jurnal_list_purchase_invoices`: List purchase invoices. Purchase invoices (bills from vendors): number, vendor, dates, status, total and balance due. Paged.
- `jurnal_get_purchase_invoice`: Get a purchase invoice. One purchase invoice with its lines, taxes and payments.
- `jurnal_list_purchase_orders`: List purchase orders. Purchase orders with vendor, dates, status and totals. Paged.
- `jurnal_list_purchase_payments`: List purchase payments. Payments made to vendors against purchase invoices. Paged.
- `jurnal_list_expenses`: List expenses. Expenses: number, date, beneficiary, status, total and balance due. Paged.
- `jurnal_get_expense`: Get an expense. One expense with its lines.
- `jurnal_list_journal_entries`: List journal entries. Manual journal entries (general journal). Paged.
- `jurnal_get_journal_entry`: Get a journal entry. One journal entry with its debit and credit lines.
- `jurnal_list_taxes`: List taxes. The company's tax rates (PPN, PPh and so on). Paged.
- `jurnal_list_tags`: List transaction tags. Transaction tags. Not paged.
- `jurnal_list_payment_methods`: List payment methods. Payment methods (cash, transfer and so on). Not paged.
- `jurnal_list_warehouses`: List warehouses. Warehouses (needs a Jurnal plan with inventory). Paged.
- `jurnal_list_product_categories`: List product categories. Product categories. Not paged.
- `jurnal_get_profit_and_loss`: Get the profit and loss report. Profit and loss (income statement) for a period: revenue, cost of sales, expenses and net profit by account. Dates are yyyy-mm-dd.
- `jurnal_get_balance_sheet`: Get the balance sheet. Balance sheet as of end\_date (yyyy-mm-dd, default today): assets, liabilities and equity by account.
- `jurnal_get_trial_balance`: Get the trial balance. Trial balance for a period: opening, movement and closing balance of every account.
- `jurnal_get_cash_flow`: Get the cash flow report. Cash flow statement for a period (operating, investing, financing).
- `jurnal_get_general_ledger`: Get the general ledger. General ledger for a period, optionally limited to some accounts (ids from jurnal\_list\_accounts).
- `jurnal_get_aged_receivables`: Get aged receivables. Aged receivables: what customers owe, bucketed by how overdue it is.
- `jurnal_get_aged_payables`: Get aged payables. Aged payables: what is owed to vendors, bucketed by how overdue it is.
- `jurnal_get_executive_summary`: Get the executive summary. Executive summary: key figures (cash, revenue, profit, receivables, payables) for the company.

### Changes data (2)

- `jurnal_create_customer`: Create a customer. Create a new customer contact in Jurnal. This writes to the user's books (a customer can be archived or deleted later in Jurnal). Only display\_name is required.
- `jurnal_create_vendor`: Create a vendor. Create a new vendor (supplier) contact in Jurnal. This writes to the user's books (a vendor can be archived or deleted later in Jurnal). Only display\_name is required.

### Your UsefulAPI plan (4)

- `jurnal_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jurnal_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jurnal tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jurnal_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jurnal (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jurnal_cancel_subscription`: Cancel the paid plan. Cancel every paid Jurnal subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jurnal\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mekari Jurnal in Claude or ChatGPT?

Review receivables and customer invoices. Check financial reports. Review supplier bills. Create a customer or vendor. See [what you can do](https://usefulapi.io/jurnal/#uses) for the details.

### Is this an official Mekari Jurnal product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mekari Jurnal. The server calls the Mekari Jurnal API with your own Mekari Jurnal access, so it sees only the data that your account can see.

### How do I connect Mekari Jurnal to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mekari Jurnal by UsefulAPI** and the URL `https://jurnal.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client Secret**. Then turn on **Mekari Jurnal by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jurnal https://jurnal.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jurnal/#connect).

### How do I connect Mekari Jurnal to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mekari Jurnal by UsefulAPI** and the URL `https://jurnal.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client Secret**. Then install **Mekari Jurnal by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mekari Jurnal MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/jurnal/#setup) for where to find them.

### Do I put my Mekari Jurnal key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mekari Jurnal credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mekari Jurnal API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mekari Jurnal.

### Can the AI change my Mekari Jurnal data?

Yes, if you approve it. 2 of the 38 Mekari Jurnal tools can create or change data. The other 36 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jurnal_usage_status` is free). They do not change the limits of the Mekari Jurnal API, which still apply. Each subscription covers this Mekari Jurnal server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jurnal_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jurnal_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jurnal_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mekari Jurnal tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jurnal_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mekari Jurnal MCP server page](https://usefulapi.io/jurnal/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
