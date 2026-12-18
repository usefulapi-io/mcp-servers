# Paystack MCP server

> Read transactions; manage customers, checkouts, payment requests and subscriptions in Paystack. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Paystack).

- Server URL: https://paystack.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/paystack/

## Connect Paystack to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Paystack by UsefulAPI, URL https://paystack.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Paystack%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpaystack.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http paystack https://paystack.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install paystack@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Paystack by UsefulAPI' https://paystack.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add paystack --url https://paystack.usefulapi.io/mcp`, then `codex mcp login paystack`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Paystack by UsefulAPI, URL https://paystack.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Paystack by UsefulAPI, URL https://paystack.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://paystack.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paystack secret or restricted key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Paystack dashboard on the **Developers overview** page. A restricted key only works for the endpoints its scopes allow, and a restricted key without the balance scope still connects. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How much did we collect through Paystack this month, and how does it compare with last month?
- List failed transactions from the last 7 days with their customers.
- Create a payment request for 50,000 NGN for jane@example.com due on the 15th.
- Which disputes are waiting for our evidence, and when are they due?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Paystack server only.

## Tools (31)

### Read only (23)

- `paystack_list_transactions`: List transactions. List payment transactions with status, amount, currency, channel, customer and timestamps. Filter by date range, status or customer code.
- `paystack_fetch_transaction`: Get a transaction. Get one transaction by its numeric id, including customer, authorization, fees and log.
- `paystack_verify_transaction`: Verify a transaction by reference. Check the status of a transaction by its merchant reference, the way a checkout confirms payment.
- `paystack_transaction_timeline`: Get a transaction timeline. Get the event timeline of one transaction: each step the customer took and the result.
- `paystack_transaction_totals`: Get transaction totals. Get the total count and volume of transactions in a date range. Good first call for revenue overviews.
- `paystack_list_customers`: List customers. List customers of the account with their email, name, phone and customer code.
- `paystack_fetch_customer`: Get a customer. Get one customer by email or customer code (CUS\_...), including saved authorizations and risk action.
- `paystack_list_subscriptions`: List subscriptions. List subscriptions with status, plan, customer and next payment date.
- `paystack_fetch_subscription`: Get a subscription. Get one subscription by code (SUB\_...) or id, including its plan, customer and status.
- `paystack_list_plans`: List plans. List subscription plans with name, amount, interval and currency.
- `paystack_fetch_plan`: Get a plan. Get one subscription plan by code (PLN\_...), including amount, interval and invoice limit.
- `paystack_list_payment_requests`: List payment requests. List invoices and payment requests with status, amount, customer and due date.
- `paystack_fetch_payment_request`: Get a payment request. Get one payment request (invoice) by id or code, including line items, status and payment link.
- `paystack_list_products`: List products. List products on the account with name, price, currency, stock and active state.
- `paystack_list_refunds`: List refunds. List refunds with amount, status, transaction and creation date.
- `paystack_fetch_refund`: Get a refund. Get one refund by id, including amount, status and the transaction it refunds.
- `paystack_list_disputes`: List disputes. List chargeback disputes with status, amount, reason and due date for evidence.
- `paystack_fetch_dispute`: Get a dispute. Get one dispute by id, including reason, status, evidence and due date.
- `paystack_fetch_balance`: Get the balance. Get the available and pending balance per currency. Also the cheapest authenticated call to confirm a key works.
- `paystack_balance_ledger`: Get the balance ledger. List balance ledger entries (credits and debits) in a date range.
- `paystack_list_settlements`: List settlements. List settlements (payouts of collected funds to the bank) with amount, status and date.
- `paystack_list_settlement_transactions`: List transactions in a settlement. List the transactions that make up one settlement.
- `paystack_list_banks`: List banks. List banks and bank codes for a country and currency. Use the code when you need a bank id.

### Changes data (4)

- `paystack_create_customer`: Create a customer. Create a customer record with an email and optional name and phone. Writes a new record to the account.
- `paystack_disable_subscription`: Disable a subscription. Disable a subscription on the integration, so it stops billing. Needs the subscription code and its email token.
- `paystack_create_payment_request`: Create a payment request. Create an invoice or payment request for a customer with one amount and an optional due date. Creates a record; emails the customer only if send\_notification is true.
- `paystack_initialize_transaction`: Initialize a payment. Start a checkout for a customer and return the authorization\_url the customer pays at. Creates a pending transaction; no money moves until the customer pays.

### Your UsefulAPI plan (4)

- `paystack_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `paystack_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Paystack tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `paystack_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Paystack (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `paystack_cancel_subscription`: Cancel the paid plan. Cancel every paid Paystack subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run paystack\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Paystack in Claude or ChatGPT?

Review revenue and failed payments for a period. Check what happened to one payment. Look up a customer and their subscriptions. Send a payment request to a customer. Track disputes and settlements. See [what you can do](https://usefulapi.io/paystack/#uses) for the details.

### Is this an official Paystack product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Paystack. The server calls the Paystack API with your own Paystack access, so it sees only the data that your account can see.

### How do I connect Paystack to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Paystack by UsefulAPI** and the URL `https://paystack.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Paystack secret or restricted key**. Then turn on **Paystack by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http paystack https://paystack.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/paystack/#connect).

### How do I connect Paystack to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Paystack by UsefulAPI** and the URL `https://paystack.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Paystack secret or restricted key**. Then install **Paystack by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Paystack MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Paystack secret or restricted key**. See [Before you connect](https://usefulapi.io/paystack/#setup) for where to find it.

### Do I put my Paystack key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paystack secret or restricted key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Paystack credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Paystack API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Paystack.

### Can the AI change my Paystack data?

Yes, if you approve it. 4 of the 27 Paystack tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`paystack_usage_status` is free). They do not change the limits of the Paystack API, which still apply. Each subscription covers this Paystack server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `paystack_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `paystack_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `paystack_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Paystack tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `paystack_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Paystack MCP server page](https://usefulapi.io/paystack/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
