# Run my Accounts MCP server

> Read customers, invoices, vendor bills, trial balance and ledger transactions in Run my Accounts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Run my Accounts).

- Server URL: https://run-my-accounts.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/run-my-accounts/

## Connect Run my Accounts to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Run my Accounts by UsefulAPI, URL https://run-my-accounts.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Run%20my%20Accounts%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frun-my-accounts.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http run-my-accounts https://run-my-accounts.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install run-my-accounts@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Run my Accounts by UsefulAPI' https://run-my-accounts.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add run-my-accounts --url https://run-my-accounts.usefulapi.io/mcp`, then `codex mcp login run-my-accounts`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Run my Accounts by UsefulAPI, URL https://run-my-accounts.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Run my Accounts by UsefulAPI, URL https://run-my-accounts.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://run-my-accounts.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client name** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API key in Run my Accounts (API key page). The client name is your client (Mandant) name. The server only reads data. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which customer invoices are overdue, and what is the total per customer?
- Show the trial balance for the income statement from January to now.
- List all open vendor invoices and who we still need to pay.
- What were the transactions in account 1020 last month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Run my Accounts server only.

## Tools (20)

### Read only (16)

- `runmyaccounts_list_customers`: List customers. List all customers (debtors) with number, name, address, contact and bank data.
- `runmyaccounts_get_customer`: Get customer. Get one customer by customer number.
- `runmyaccounts_list_invoices`: List invoices. List customer invoices. Filter by status (OPEN, PAID, OVERDUE), date range and customer number.
- `runmyaccounts_get_invoice`: Get invoice. Get one customer invoice with its customer and line items.
- `runmyaccounts_list_invoice_payments`: List payments of an invoice. List the payments booked against one customer invoice.
- `runmyaccounts_list_payments_since`: List incoming payments not processed since a time. List incoming invoice payments that were not marked as processed after a time stamp. This tool only reads: it never marks a payment as processed.
- `runmyaccounts_list_parts`: List parts. List parts (articles) with number, description, unit, price and account numbers.
- `runmyaccounts_list_vendors`: List vendors. List vendors (creditors). Sort by id, name, vendornumber or score (add asc or desc) and search by name.
- `runmyaccounts_list_vendor_invoices`: List vendor invoices. List vendor invoices (payables) with status, amounts, paid amount and vendor.
- `runmyaccounts_get_vendor_invoice`: Get vendor invoice. Get one vendor invoice by invoice number.
- `runmyaccounts_list_vendor_invoice_payments`: List payments of a vendor invoice. List the payments booked against one vendor invoice.
- `runmyaccounts_list_charts`: List chart of accounts. List the chart of accounts. Optionally filter by account type.
- `runmyaccounts_trial_balance`: Trial balance. Get account balances (trial balance, version 2). Use x as a wildcard in accno (15xx = 1500 to 1599). Income statement accounts need from and to.
- `runmyaccounts_list_account_transactions`: List transactions in an account. List ledger transactions of one account or a wildcard pattern (x matches any digit, use x for all accounts).
- `runmyaccounts_list_departments`: List cost and profit centers. List departments (cost and profit centers).
- `runmyaccounts_list_projects`: List projects. List projects.

### Your UsefulAPI plan (4)

- `runmyaccounts_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `runmyaccounts_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Run my Accounts tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `runmyaccounts_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Run my Accounts (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `runmyaccounts_cancel_subscription`: Cancel the paid plan. Cancel every paid Run my Accounts subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run runmyaccounts\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Run my Accounts in Claude or ChatGPT?

Find overdue customer invoices. List the open vendor bills. Read the trial balance for a period. Review the transactions of one account. Match incoming payments to invoices. See [what you can do](https://usefulapi.io/run-my-accounts/#uses) for the details.

### Is this an official Run my Accounts product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Run my Accounts. The server calls the Run my Accounts API with your own Run my Accounts access, so it sees only the data that your account can see.

### How do I connect Run my Accounts to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Run my Accounts by UsefulAPI** and the URL `https://run-my-accounts.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client name** and **API key**. Then turn on **Run my Accounts by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http run-my-accounts https://run-my-accounts.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/run-my-accounts/#connect).

### How do I connect Run my Accounts to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Run my Accounts by UsefulAPI** and the URL `https://run-my-accounts.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client name** and **API key**. Then install **Run my Accounts by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Run my Accounts MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client name** and **API key**. See [Before you connect](https://usefulapi.io/run-my-accounts/#setup) for where to find them.

### Do I put my Run my Accounts key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client name** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Run my Accounts credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Run my Accounts API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Run my Accounts.

### Can the AI change my Run my Accounts data?

All 16 Run my Accounts tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`runmyaccounts_usage_status` is free). They do not change the limits of the Run my Accounts API, which still apply. Each subscription covers this Run my Accounts server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `runmyaccounts_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `runmyaccounts_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `runmyaccounts_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Run my Accounts tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `runmyaccounts_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Run my Accounts MCP server page](https://usefulapi.io/run-my-accounts/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
