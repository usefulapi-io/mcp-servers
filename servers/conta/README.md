# Conta MCP server

> Read customers, invoices, payments, ledgers and reports; create customers in Conta. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Conta).

- Server URL: https://conta.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/conta/

## Connect Conta to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Conta by UsefulAPI, URL https://conta.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Conta%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fconta.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http conta https://conta.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install conta@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Conta by UsefulAPI' https://conta.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add conta --url https://conta.usefulapi.io/mcp`, then `codex mcp login conta`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Conta by UsefulAPI, URL https://conta.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Conta by UsefulAPI, URL https://conta.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://conta.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Conta environment** and **Conta API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Conta under **User → Data & Access → Create new API key**. It carries your user's access. Your key is used only to call the Conta API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customers still owe us money, and how much?
- Show the profit and loss report for this year so far.
- List the invoices from last month that are still unpaid.
- Create a customer for Fjord Bygg AS in Oslo.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Conta server only.

## Tools (20)

### Read only (15)

- `conta_list_organizations`: List organizations. List the organizations (businesses) the API key's user can access, with their ids. Call this first to get the organizationId every other tool needs.
- `conta_search_customers`: Search customers. Search customers of an organization by free text (name, number, e-mail), or list them, with optional modified-date range.
- `conta_get_customer`: Get a customer. Read one customer by id, including address, e-mail and invoice delivery settings.
- `conta_search_invoices`: Search invoices. Search invoices of an organization with extra information. Filter by date range, customer, type or invoice number. Read only.
- `conta_get_invoice`: Get an invoice. Read one invoice by id, with its lines, totals and payment status. Read only.
- `conta_get_unpaid_invoices`: Get unpaid invoices. Return the three latest unpaid invoices with the key figures: total unpaid and overdue sums. Read only.
- `conta_search_invoice_payments`: Search invoice payments. Search payments recorded against invoices in an organization, with an optional date range. Read only.
- `conta_search_invoice_drafts`: Search invoice drafts. List and search invoice drafts (not yet issued) in an organization. Read only.
- `conta_search_products`: Search products. Search products and services of an organization by free text, or list them. Read only.
- `conta_list_bank_accounts`: List bank accounts. List the bank accounts of an organization (IBAN, account number, name, invoicing use). Read only.
- `conta_get_open_receivables`: Get open receivables. Open accounts receivable for one customer or all customers, as of an optional period. Read only.
- `conta_get_trial_balance`: Get trial balance. Trial balance (saldobalanse) for an organization over a period, optionally limited to an account range. Read only.
- `conta_get_profit_and_loss`: Get profit and loss report. Profit and loss report (resultatregnskap) for an organization over a period. Read only.
- `conta_search_suppliers`: Search suppliers. Search suppliers (leverandører) of an organization by free text, or list them. Read only.
- `conta_list_transactions`: List transactions. List ledger transactions and their lines (bilag) for an organization over a period. Read only.

### Changes data (1)

- `conta_create_customer`: Create a customer. Create a customer in an organization. Writes live accounting data. Required: name, customerType (the code Conta expects), and the customer's street, postcode and city.

### Your UsefulAPI plan (4)

- `conta_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `conta_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Conta tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `conta_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Conta (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `conta_cancel_subscription`: Cancel the paid plan. Cancel every paid Conta subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run conta\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Conta in Claude or ChatGPT?

Find unpaid invoices. Check the profit and loss. See open receivables per customer. Create a customer. See [what you can do](https://usefulapi.io/conta/#uses) for the details.

### Is this an official Conta product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Conta. The server calls the Conta API with your own Conta access, so it sees only the data that your account can see.

### How do I connect Conta to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Conta by UsefulAPI** and the URL `https://conta.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Conta environment** and **Conta API key**. Then turn on **Conta by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http conta https://conta.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/conta/#connect).

### How do I connect Conta to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Conta by UsefulAPI** and the URL `https://conta.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Conta environment** and **Conta API key**. Then install **Conta by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Conta MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Conta environment** and **Conta API key**. See [Before you connect](https://usefulapi.io/conta/#setup) for where to find them.

### Do I put my Conta key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Conta environment** and **Conta API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Conta credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Conta API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Conta.

### Can the AI change my Conta data?

Yes, if you approve it. 1 of the 16 Conta tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`conta_usage_status` is free). They do not change the limits of the Conta API, which still apply. Each subscription covers this Conta server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `conta_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `conta_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `conta_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Conta tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `conta_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Conta MCP server page](https://usefulapi.io/conta/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
