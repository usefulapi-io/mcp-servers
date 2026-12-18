# Zero Plus One MCP server

> Read invoices, quotes, contacts, financial reports and bank reconciliation in Zero Plus One. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zero Plus One).

- Server URL: https://zero-plus-one.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zero-plus-one/

## Connect Zero Plus One to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zero Plus One by UsefulAPI, URL https://zero-plus-one.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zero%20Plus%20One%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzero-plus-one.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zero-plus-one https://zero-plus-one.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zero-plus-one@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zero Plus One by UsefulAPI' https://zero-plus-one.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zero-plus-one --url https://zero-plus-one.usefulapi.io/mcp`, then `codex mcp login zero-plus-one`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zero Plus One by UsefulAPI, URL https://zero-plus-one.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zero Plus One by UsefulAPI, URL https://zero-plus-one.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zero-plus-one.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zero Plus One API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Zero Plus One → **Settings → Developer**. Tick only the scopes you need: View invoices, View customers & suppliers, View financial reports and View reconciliation suggestions. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me the profit and loss for the first quarter of 2026.
- Which invoices are still open, and what do customers owe us?
- List the bank lines that still need reconciling for our main account.
- What is the current balance sheet?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zero Plus One server only.

## Tools (28)

### Read only (24)

- `zeroplusone_list_invoices`: List invoices. List the invoices in the organization. Zero Plus One API: GET /invoices (scope: View invoices).
- `zeroplusone_get_invoice`: Get an invoice. Get one invoice by id.
- `zeroplusone_list_contacts`: List contacts. List customers and suppliers. Zero Plus One API: GET /contacts (scope: View customers & suppliers).
- `zeroplusone_get_contact`: Get a contact. Get one customer or supplier by id.
- `zeroplusone_list_credit_notes`: List credit notes. List credit notes.
- `zeroplusone_get_credit_note`: Get a credit note. Get one credit note by id.
- `zeroplusone_list_quotes`: List quotes. List quotes.
- `zeroplusone_get_quote`: Get a quote. Get one quote by id.
- `zeroplusone_list_recurring_invoices`: List recurring invoices. List recurring invoice templates.
- `zeroplusone_get_recurring_invoice`: Get a recurring invoice. Get one recurring invoice template by id.
- `zeroplusone_list_tax_rates`: List tax rates. List the tax rates set up in the organization.
- `zeroplusone_get_tax_rate`: Get a tax rate. Get one tax rate by id.
- `zeroplusone_get_profit_and_loss`: Profit and loss report. Profit and loss for a period. Zero Plus One API: GET /reports/profit-and-loss (scope: View financial reports).
- `zeroplusone_get_balance_sheet`: Balance sheet. Balance sheet as it stands now. Zero Plus One API: GET /reports/balance-sheet (scope: View financial reports).
- `zeroplusone_get_trial_balance`: Trial balance. Trial balance as it stands now. Zero Plus One API: GET /reports/trial-balance (scope: View financial reports).
- `zeroplusone_get_cash_flow`: Cash flow report. Cash flow for a period. Zero Plus One API: GET /reports/cash-flow (scope: View financial reports).
- `zeroplusone_get_vat_return`: VAT return (VAT 201). VAT 201 return figures for a period. Zero Plus One API: GET /reports/vat-201 (scope: View financial reports).
- `zeroplusone_get_kpi_summary`: KPI summary. Key figures for the organization. Zero Plus One API: GET /reports/kpi-summary (scope: View financial reports).
- `zeroplusone_get_aged_receivables`: Aged receivables. Money customers owe, by age. Zero Plus One API: GET /reports/aged-receivables (scope: View financial reports).
- `zeroplusone_get_aged_payables`: Aged payables. Money the organization owes suppliers, by age. Zero Plus One API: GET /reports/aged-payables (scope: View financial reports).
- `zeroplusone_get_open_invoices`: Open invoices report. Invoices that are not fully paid. Zero Plus One API: GET /reports/open-invoices (scope: View financial reports).
- `zeroplusone_get_reconciliation_summary`: Reconciliation summary. Reconciliation progress for one ledger account.
- `zeroplusone_list_reconciliation_lines`: List bank lines to reconcile. Bank statement lines for one ledger account.
- `zeroplusone_get_reconciliation_suggestions`: Reconciliation suggestions. Suggested matches between bank lines and the ledger for one account. Zero Plus One API: GET /reconciliation/accounts/{accountId}/suggestions (scope: View reconciliation suggestions).

### Your UsefulAPI plan (4)

- `zeroplusone_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zeroplusone_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zero Plus One tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zeroplusone_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zero Plus One (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zeroplusone_cancel_subscription`: Cancel the paid plan. Cancel every paid Zero Plus One subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zeroplusone\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zero Plus One in Claude or ChatGPT?

Chase invoices that are still open. Review profit, cash flow and the balance sheet. Check the VAT 201 figures against the tax rates. Find bank lines that still need reconciling. Look up a customer or supplier record. See [what you can do](https://usefulapi.io/zero-plus-one/#uses) for the details.

### Is this an official Zero Plus One product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zero Plus One. The server calls the Zero Plus One API with your own Zero Plus One access, so it sees only the data that your account can see.

### How do I connect Zero Plus One to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zero Plus One by UsefulAPI** and the URL `https://zero-plus-one.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zero Plus One API key**. Then turn on **Zero Plus One by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zero-plus-one https://zero-plus-one.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zero-plus-one/#connect).

### How do I connect Zero Plus One to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zero Plus One by UsefulAPI** and the URL `https://zero-plus-one.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zero Plus One API key**. Then install **Zero Plus One by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zero Plus One MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zero Plus One API key**. See [Before you connect](https://usefulapi.io/zero-plus-one/#setup) for where to find it.

### Do I put my Zero Plus One key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zero Plus One API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zero Plus One credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zero Plus One API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zero Plus One.

### Can the AI change my Zero Plus One data?

All 24 Zero Plus One tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zeroplusone_usage_status` is free). They do not change the limits of the Zero Plus One API, which still apply. Each subscription covers this Zero Plus One server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zeroplusone_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zeroplusone_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zeroplusone_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zero Plus One tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zeroplusone_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zero Plus One MCP server page](https://usefulapi.io/zero-plus-one/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
