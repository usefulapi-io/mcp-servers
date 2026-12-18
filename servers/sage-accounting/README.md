# Sage Accounting MCP server

> Read contacts, invoices, bills, ledger and bank accounts; create contacts in Sage Accounting. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sage Accounting).

- Server URL: https://sage-accounting.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sage-accounting/

## Connect Sage Accounting to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sage Accounting by UsefulAPI, URL https://sage-accounting.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sage%20Accounting%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsage-accounting.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sage-accounting https://sage-accounting.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sage-accounting@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sage Accounting by UsefulAPI' https://sage-accounting.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sage-accounting --url https://sage-accounting.usefulapi.io/mcp`, then `codex mcp login sage-accounting`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sage Accounting by UsefulAPI, URL https://sage-accounting.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sage Accounting by UsefulAPI, URL https://sage-accounting.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sage-accounting.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Sage Accounting account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your contacts, invoices, bills, ledger accounts, bank accounts, products, services and tax rates. It can create a contact when you ask it to. It cannot create or send invoices, record payments or delete anything. It can do only what your Sage user is allowed to do. You can revoke access any time from your Sage account.

## Example requests

- Which sales invoices are overdue, and who owes me the most?
- Find the contact for Acme Ltd and show their details.
- List my ledger accounts for the expense categories.
- Create a customer contact named Joe Bloggs.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sage Accounting server only.

## Tools (20)

### Read only (15)

- `sageaccounting_list_businesses`: List businesses. List the Sage businesses this login can reach, with their ids. Pass an id as business\_id on other tools to work in that business.
- `sageaccounting_get_lead_business`: Get the lead business. Fetch the lead business: the first business the user created, and the default for every other tool.
- `sageaccounting_list_contacts`: List contacts. List customers and suppliers (contacts) in the business. Filter by search text or contact\_type\_id.
- `sageaccounting_get_contact`: Get a contact. Fetch one contact by id.
- `sageaccounting_list_sales_invoices`: List sales invoices. List sales invoices, with status, dates and totals. Filter by search text, status\_id or a date range.
- `sageaccounting_get_sales_invoice`: Get a sales invoice. Fetch one sales invoice by id, with its lines and totals.
- `sageaccounting_list_purchase_invoices`: List purchase invoices. List purchase invoices (bills from suppliers), with status, dates and totals.
- `sageaccounting_get_purchase_invoice`: Get a purchase invoice. Fetch one purchase invoice by id, with its lines and totals.
- `sageaccounting_list_ledger_accounts`: List ledger accounts. List the chart of accounts (ledger accounts) with their ids, names and types.
- `sageaccounting_list_bank_accounts`: List bank accounts. List the bank accounts in the business, with their names and balances.
- `sageaccounting_list_products`: List products. List the products in the product catalogue.
- `sageaccounting_list_services`: List services. List the services in the service catalogue.
- `sageaccounting_list_tax_rates`: List tax rates. List the tax rates (VAT and others) the business can use.
- `sageaccounting_list_contact_types`: List contact types. List the contact types (for example CUSTOMER and VENDOR) with their ids.
- `sageaccounting_get_financial_settings`: Get financial settings. Fetch the business financial settings: financial year dates, accounting basis and base currency.

### Changes data (1)

- `sageaccounting_create_contact`: Create a contact. Create a customer or supplier contact. Nothing is sent to the contact. Sage: POST /v3.1/contacts with body {"contact": {...}}.

### Your UsefulAPI plan (4)

- `sageaccounting_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sageaccounting_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sage Accounting tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sageaccounting_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sage Accounting (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sageaccounting_cancel_subscription`: Cancel the paid plan. Cancel every paid Sage Accounting subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sageaccounting\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sage Accounting in Claude or ChatGPT?

Review sales invoices by status and date. Find a contact and read its details. Review supplier bills. Look up ledger accounts and tax rates. Check bank accounts and financial settings. Create a customer or supplier contact. See [what you can do](https://usefulapi.io/sage-accounting/#uses) for the details.

### Is this an official Sage Accounting product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sage Accounting. The server calls the Sage Accounting API with your own Sage Accounting access, so it sees only the data that your account can see.

### How do I connect Sage Accounting to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sage Accounting by UsefulAPI** and the URL `https://sage-accounting.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Sage Accounting** login page: sign in and approve the access. Then turn on **Sage Accounting by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sage-accounting https://sage-accounting.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sage-accounting/#connect).

### How do I connect Sage Accounting to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sage Accounting by UsefulAPI** and the URL `https://sage-accounting.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Sage Accounting** login page: sign in and approve the access. Then install **Sage Accounting by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sage Accounting MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Sage Accounting account. You sign in to Sage Accounting and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Sage Accounting account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sage Accounting credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sage Accounting API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Sage Accounting at any time.

### Can the AI change my Sage Accounting data?

Yes, if you approve it. 1 of the 16 Sage Accounting tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sageaccounting_usage_status` is free). They do not change the limits of the Sage Accounting API, which still apply. Each subscription covers this Sage Accounting server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sageaccounting_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sageaccounting_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sageaccounting_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sage Accounting tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sageaccounting_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sage Accounting MCP server page](https://usefulapi.io/sage-accounting/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
