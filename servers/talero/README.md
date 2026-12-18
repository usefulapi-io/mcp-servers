# Talero MCP server

> Read invoices, customers, expenses and reports; create customers and invoice drafts in Talero. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Talero).

- Server URL: https://talero.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/talero/

## Connect Talero to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Talero by UsefulAPI, URL https://talero.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Talero%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftalero.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http talero https://talero.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install talero@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Talero by UsefulAPI' https://talero.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add talero --url https://talero.usefulapi.io/mcp`, then `codex mcp login talero`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Talero by UsefulAPI, URL https://talero.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Talero by UsefulAPI, URL https://talero.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://talero.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Talero API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Talero under **Indstillinger → API-nøgler** (Settings → API keys). Choose only the scopes you need. A **tlr_test_** key works against a sandbox company. Your key is used only to call the Talero API on your behalf; it is never shown to anyone.

## Example requests

- Which invoices are overdue, and who owes us the most?
- Create a draft invoice for customer Nordlys ApS for 12 hours of consulting at 950 DKK.
- Show me the profit and loss report for this year so far.
- Find the customer with CVR 12345678 and show their payment terms.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Talero server only.

## Tools (24)

### Read only (17)

- `talero_get_company`: Get the connected company. Get the company the API key is bound to: name, CVR, VAT registration status, and whether the key is a sandbox (test) key.
- `talero_list_customers`: List customers. List customers, filterable by date range and free text, sortable by name, created\_at or email.
- `talero_get_customer`: Get a customer. Get one customer by id, with contact, CVR and payment-terms fields.
- `talero_lookup_customer`: Look up a customer. Find customers by exact CVR number, email or phone. Give at least one.
- `talero_list_invoices`: List invoices. List sales invoices, filterable by status (draft, approved, sent, paid, overdue, cancelled, credit\_note), date range and free text.
- `talero_get_invoice`: Get an invoice. Get one invoice by id, with its lines, totals, status and invoice number.
- `talero_list_expenses`: List expenses. List expenses (purchase costs), filterable by status (pending, approved, paid), date range and free text.
- `talero_get_expense`: Get an expense. Get one expense by id, with amount, VAT, date, supplier and voucher link.
- `talero_list_products`: List products. List products and services with unit prices and VAT rates, sortable by name, created\_at or unit\_price.
- `talero_get_product`: Get a product. Get one product by id, with price, unit, SKU and VAT rate.
- `talero_list_suppliers`: List suppliers. List suppliers (creditors), filterable by date range and free text, sortable by name or created\_at.
- `talero_get_supplier`: Get a supplier. Get one supplier by id, with contact and CVR fields.
- `talero_list_accounts`: List accounts. List accounts of the chart of accounts (account number, name, type, VAT code), sortable by account\_number, name or created\_at.
- `talero_list_transactions`: List ledger transactions. List ledger transactions (journal entries) by date range, newest first by default.
- `talero_get_voucher`: Get voucher metadata. Get voucher (bilag) metadata by id: file name, type, date and linked entries. The document file itself is not returned.
- `talero_get_balance_sheet`: Get balance sheet. Get the balance sheet for a period.
- `talero_get_profit_loss`: Get profit and loss report. Get the profit and loss report for a period.

### Changes data (3)

- `talero_create_invoice_draft`: Create an invoice draft. Create a DRAFT sales invoice. The draft gets no invoice number and is not posted to the ledger; approve and send it in Talero. Lines need description, quantity and unit\_price; vat\_rate defaults to 25. Talero API: POST /v1/invoices without auto\_approve.
- `talero_create_customer`: Create a customer. Create a customer. Only name is required.
- `talero_update_customer`: Update a customer. Update a customer. Fields you omit keep their current value: the server reads the record first, merges your changes, then saves it. Talero API: GET then PUT /v1/customers/{id}.

### Your UsefulAPI plan (4)

- `talero_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `talero_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Talero tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `talero_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Talero (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `talero_cancel_subscription`: Cancel the paid plan. Cancel every paid Talero subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run talero\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Talero in Claude or ChatGPT?

See which invoices are overdue. Find a customer by CVR number, email or phone. Draft a sales invoice for a customer. Review profit, loss and the balance sheet. Track purchase costs and their suppliers. Create or update a customer record. See [what you can do](https://usefulapi.io/talero/#uses) for the details.

### Is this an official Talero product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Talero. The server calls the Talero API with your own Talero access, so it sees only the data that your account can see.

### How do I connect Talero to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Talero by UsefulAPI** and the URL `https://talero.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Talero API key**. Then turn on **Talero by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http talero https://talero.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/talero/#connect).

### How do I connect Talero to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Talero by UsefulAPI** and the URL `https://talero.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Talero API key**. Then install **Talero by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Talero MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Talero API key**. See [Before you connect](https://usefulapi.io/talero/#setup) for where to find it.

### Do I put my Talero key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Talero API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Talero credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Talero API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Talero.

### Can the AI change my Talero data?

Yes, if you approve it. 3 of the 20 Talero tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`talero_usage_status` is free). They do not change the limits of the Talero API, which still apply. Each subscription covers this Talero server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `talero_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `talero_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `talero_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Talero tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `talero_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Talero MCP server page](https://usefulapi.io/talero/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
