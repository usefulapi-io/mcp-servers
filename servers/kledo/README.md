# Kledo MCP server

> Read invoices, bills, contacts, bank balances and financial reports in Kledo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kledo).

- Server URL: https://kledo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kledo/

## Connect Kledo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kledo by UsefulAPI, URL https://kledo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kledo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkledo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kledo https://kledo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kledo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kledo by UsefulAPI' https://kledo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kledo --url https://kledo.usefulapi.io/mcp`, then `codex mcp login kledo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kledo by UsefulAPI, URL https://kledo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kledo by UsefulAPI, URL https://kledo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kledo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kledo subdomain** and **Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the first part of your Kledo address (company.app.kledo.com). Create the token in Kledo → **Pengaturan → Integrasi → API Key** → Tambah; Kledo shows it once. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which sales invoices are overdue, and how much does each customer owe?
- Show the profit and loss report for this year, month by month.
- What is the balance of each of our bank accounts?
- List the vendor bills due in the next 14 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kledo server only.

## Tools (25)

### Read only (21)

- `kledo_list_invoices`: List sales invoices. List sales invoices with contact, dates, amounts and status. Supports due-date and amount filters.
- `kledo_get_invoice`: Get a sales invoice. Get one sales invoice with its line items, payments and contact.
- `kledo_list_quotes`: List sales quotes. List sales quotes (penawaran).
- `kledo_list_sales_orders`: List sales orders. List sales orders.
- `kledo_list_purchase_invoices`: List purchase invoices. List purchase invoices (vendor bills) with amounts and status.
- `kledo_get_purchase_invoice`: Get a purchase invoice. Get one purchase invoice with its line items.
- `kledo_list_expenses`: List expenses. List recorded expenses (biaya).
- `kledo_list_contacts`: List contacts. List customers, vendors and other contacts with receivable/payable totals when requested.
- `kledo_get_contact`: Get a contact. Get one contact with address, phone, email and (optionally) stats.
- `kledo_list_products`: List products. List products and services with prices; optionally with stock per warehouse.
- `kledo_get_product`: Get a product. Get one product or service with prices and settings.
- `kledo_list_accounts`: List chart of accounts. List accounts of the chart of accounts, optionally with balances.
- `kledo_get_bank_balances`: Get bank balances. Get the balance of every cash and bank account.
- `kledo_list_bank_transactions`: List bank transactions. List bank transactions (money in, money out, transfers).
- `kledo_report_profit_loss`: Profit and loss report. Profit and loss (laba rugi) for a period.
- `kledo_report_balance_sheet`: Balance sheet report. Balance sheet (neraca) as of a date.
- `kledo_report_trial_balance`: Trial balance report. Trial balance for a period.
- `kledo_report_cash_flow`: Cash flow report. Cash flow statement for a period (direct or indirect method).
- `kledo_report_aged_receivable`: Aged receivable report. Unpaid customer invoices grouped by age.
- `kledo_report_aged_payable`: Aged payable report. Unpaid vendor bills grouped by age.
- `kledo_report_executive_summary`: Executive summary report. Executive summary (revenue, cost, cash, receivables) for a month.

### Your UsefulAPI plan (4)

- `kledo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kledo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kledo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kledo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kledo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kledo_cancel_subscription`: Cancel the paid plan. Cancel every paid Kledo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kledo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kledo in Claude or ChatGPT?

See which invoices are overdue. Plan the vendor bills due soon. Review profit and loss by month. Check cash and bank balances. Prepare a month-end closing review. See [what you can do](https://usefulapi.io/kledo/#uses) for the details.

### Is this an official Kledo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kledo. The server calls the Kledo API with your own Kledo access, so it sees only the data that your account can see.

### How do I connect Kledo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kledo by UsefulAPI** and the URL `https://kledo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kledo subdomain** and **Personal Access Token**. Then turn on **Kledo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kledo https://kledo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kledo/#connect).

### How do I connect Kledo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kledo by UsefulAPI** and the URL `https://kledo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kledo subdomain** and **Personal Access Token**. Then install **Kledo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kledo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kledo subdomain** and **Personal Access Token**. See [Before you connect](https://usefulapi.io/kledo/#setup) for where to find them.

### Do I put my Kledo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kledo subdomain** and **Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kledo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kledo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kledo.

### Can the AI change my Kledo data?

All 21 Kledo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kledo_usage_status` is free). They do not change the limits of the Kledo API, which still apply. Each subscription covers this Kledo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kledo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kledo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kledo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kledo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kledo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kledo MCP server page](https://usefulapi.io/kledo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
