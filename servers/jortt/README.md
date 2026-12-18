# Jortt MCP server

> Read invoices, estimates, expenses, receipts, bank transactions and reports in Jortt. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Jortt).

- Server URL: https://jortt.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jortt/

## Connect Jortt to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Jortt by UsefulAPI, URL https://jortt.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jortt%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjortt.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jortt https://jortt.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jortt@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Jortt by UsefulAPI' https://jortt.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jortt --url https://jortt.usefulapi.io/mcp`, then `codex mcp login jortt`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Jortt by UsefulAPI, URL https://jortt.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Jortt by UsefulAPI, URL https://jortt.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jortt.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Jortt, register an application for the API (OAuth applications) and allow the scopes you want this server to use: at least **organizations:read**, plus the read scopes for invoices, estimates, expenses, receipts, financing, reports or customers. Copy its **client ID** and **client secret**. Your credentials are used only to call the Jortt API on your behalf and to derive a private administration id; they are never shown to anyone.

## Example requests

- Which invoices are late, and how much is still unpaid?
- Show the draft invoices and their totals.
- List the uploaded receipts that are not booked yet.
- What does the profit and loss report show for this year so far?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Jortt server only.

## Tools (22)

### Read only (18)

- `jortt_list_organizations`: List organizations. List the Jortt administrations (organizations) this application may act on, with company name, address and tax numbers. Use to check the connection.
- `jortt_list_invoices`: List invoices. List sales invoices, newest first, 100 per page. Filter by status (draft, sent, unpaid, late, paid) or search text (at least 3 characters).
- `jortt_get_invoice`: Get invoice. Get one sales invoice with its line items, customer, totals and possible actions.
- `jortt_list_invoice_payment_sources`: List invoice payment sources. List the payment sources (bank transactions or payments) that can settle one invoice.
- `jortt_list_estimates`: List estimates. List estimates (quotes), 100 per page. Filter by search text, estimate status or acceptance status (values as Jortt reports them).
- `jortt_get_estimate`: Get estimate. Get one estimate (quote) with its line items, customer and totals.
- `jortt_get_estimate_pdf_url`: Get estimate PDF link. Get a temporary download link for an estimate PDF. The link is returned as the vendor gives it; it is not fetched.
- `jortt_list_expenses`: List expenses. List expenses, 100 per page. Filter by VAT date or delivery date range and by type (cost, income or balance).
- `jortt_get_expense`: Get expense. Get one expense with its amounts, VAT, ledger account and attached receipts.
- `jortt_list_cost_ledger_accounts`: List cost ledger accounts. List the ledger accounts an expense of type cost can be booked on. Use the ids when you read expenses.
- `jortt_list_receipts`: List receipts. List uploaded receipts, 100 per page. Scope 'in\_inbox' shows only receipts not yet booked; 'all' shows every receipt.
- `jortt_get_receipt`: Get receipt. Get one receipt with its extracted fields and status.
- `jortt_get_receipt_download_url`: Get receipt download link. Get a temporary download link for a receipt file. The link is returned as the vendor gives it; it is not fetched.
- `jortt_list_bank_accounts`: List bank accounts. List the bank accounts connected to the administration, with their balances.
- `jortt_list_bank_transactions`: List bank transactions. List the transactions of one bank account, 100 per page. Use the bank account id from jortt\_list\_bank\_accounts.
- `jortt_profit_and_loss_report`: Profit and loss report. Get the profit and loss report for a year, optionally narrowed to a quarter or a month.
- `jortt_balance_report`: Balance report. Get the balance sheet report for a year, optionally narrowed to a quarter or a month.
- `jortt_list_customer_vat_percentages`: List customer VAT percentages. List the VAT percentages that apply to one customer on today's date.

### Your UsefulAPI plan (4)

- `jortt_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jortt_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jortt tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jortt_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jortt (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jortt_cancel_subscription`: Cancel the paid plan. Cancel every paid Jortt subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jortt\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Jortt in Claude or ChatGPT?

Find late invoices and unpaid amounts. Review draft invoices and estimates. Find receipts that are not booked yet. Review expenses and cost ledger accounts. Check bank balances and transactions. Read the profit and loss and balance reports. See [what you can do](https://usefulapi.io/jortt/#uses) for the details.

### Is this an official Jortt product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Jortt. The server calls the Jortt API with your own Jortt access, so it sees only the data that your account can see.

### How do I connect Jortt to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Jortt by UsefulAPI** and the URL `https://jortt.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **Jortt by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jortt https://jortt.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jortt/#connect).

### How do I connect Jortt to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Jortt by UsefulAPI** and the URL `https://jortt.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **Jortt by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Jortt MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/jortt/#setup) for where to find them.

### Do I put my Jortt key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Jortt credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Jortt API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Jortt.

### Can the AI change my Jortt data?

All 18 Jortt tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jortt_usage_status` is free). They do not change the limits of the Jortt API, which still apply. Each subscription covers this Jortt server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jortt_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jortt_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jortt_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Jortt tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jortt_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Jortt MCP server page](https://usefulapi.io/jortt/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
