# Granatum MCP server

> Read accounts, transactions, charges and reports; create and update transactions in Granatum. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Granatum).

- Server URL: https://granatum.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/granatum/

## Connect Granatum to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Granatum by UsefulAPI, URL https://granatum.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Granatum%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgranatum.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http granatum https://granatum.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install granatum@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Granatum by UsefulAPI' https://granatum.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add granatum --url https://granatum.usefulapi.io/mcp`, then `codex mcp login granatum`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Granatum by UsefulAPI, URL https://granatum.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Granatum by UsefulAPI, URL https://granatum.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://granatum.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Granatum access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Granatum → **Configurações → Minha Empresa → API**. Only a Super admin can see that screen. The token is used only to call the Granatum API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which bills are due this week, and which are still unpaid?
- Show me the cash flow report for last quarter.
- List the income transactions for customer Acme in October.
- Create an expense of 120.50 for office supplies, due on 2026-12-05.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Granatum server only.

## Tools (20)

### Read only (14)

- `granatum_list_bank_accounts`: List bank accounts. List the company's bank accounts with their balances (saldo). Good first call to get account ids for other tools.
- `granatum_get_bank_account`: Get a bank account. Get one bank account by id.
- `granatum_list_transactions`: List transactions. List income and expense transactions (lançamentos) with filters. Send date\_from and date\_to together. Use type P (to pay), R (to receive), LP (paid), LR (received), PA/RA (overdue).
- `granatum_get_transaction`: Get a transaction. Get one transaction (lançamento) by id, with its amount, dates, category and payment status.
- `granatum_list_charges`: List charges. List customer charges (cobranças) created with Granatum Pagamentos, by account, customer, due date or status.
- `granatum_get_charge`: Get a charge. Get one customer charge (cobrança) by id, with its status and amount.
- `granatum_list_categories`: List categories. List income and expense categories. Set children\_only to get only the leaf categories of the hierarchy.
- `granatum_list_customers`: List customers. List customers (clientes), with optional search by name, e-mail, address or phone.
- `granatum_list_suppliers`: List suppliers. List suppliers (fornecedores), with optional search by name, e-mail, address or phone.
- `granatum_list_cost_centers`: List cost centers. List cost and profit centers (centros de custo e lucro).
- `granatum_list_payment_methods`: List payment methods. List payment methods (formas de pagamento).
- `granatum_list_tags`: List tags. List the company's tags.
- `granatum_cash_flow_report`: Cash flow report. Cash flow report (fluxo de caixa) for a date range.
- `granatum_profit_loss_report`: Profit and loss report. Profit and loss report (DRE) for a date range.

### Changes data (2)

- `granatum_create_transaction`: Create a transaction. Create an income or expense transaction (lançamento). A negative amount is an expense, a positive amount is income. This writes financial data: it is not undone by a second call.
- `granatum_update_transaction`: Update a transaction. Change fields of an existing transaction (lançamento). Send only the fields to change. Set propagate\_to\_installments to apply the change to later installments.

### Your UsefulAPI plan (4)

- `granatum_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `granatum_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Granatum tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `granatum_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Granatum (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `granatum_cancel_subscription`: Cancel the paid plan. Cancel every paid Granatum subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run granatum\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Granatum in Claude or ChatGPT?

See which bills are due and still unpaid. Check the balances of the bank accounts. Review cash flow and profit and loss. Track customer charges and their status. Record a new income or expense. Correct an existing transaction. See [what you can do](https://usefulapi.io/granatum/#uses) for the details.

### Is this an official Granatum product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Granatum. The server calls the Granatum API with your own Granatum access, so it sees only the data that your account can see.

### How do I connect Granatum to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Granatum by UsefulAPI** and the URL `https://granatum.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Granatum access token**. Then turn on **Granatum by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http granatum https://granatum.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/granatum/#connect).

### How do I connect Granatum to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Granatum by UsefulAPI** and the URL `https://granatum.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Granatum access token**. Then install **Granatum by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Granatum MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Granatum access token**. See [Before you connect](https://usefulapi.io/granatum/#setup) for where to find it.

### Do I put my Granatum key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Granatum access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Granatum credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Granatum API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Granatum.

### Can the AI change my Granatum data?

Yes, if you approve it. 2 of the 16 Granatum tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`granatum_usage_status` is free). They do not change the limits of the Granatum API, which still apply. Each subscription covers this Granatum server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `granatum_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `granatum_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `granatum_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Granatum tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `granatum_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Granatum MCP server page](https://usefulapi.io/granatum/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
