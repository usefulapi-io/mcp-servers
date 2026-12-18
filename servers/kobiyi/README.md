# Kobiyi MCP server

> Read receivables, payables and bank transactions; record collections and payments in Kobiyi. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kobiyi).

- Server URL: https://kobiyi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kobiyi/

## Connect Kobiyi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kobiyi by UsefulAPI, URL https://kobiyi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kobiyi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkobiyi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kobiyi https://kobiyi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kobiyi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kobiyi by UsefulAPI' https://kobiyi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kobiyi --url https://kobiyi.usefulapi.io/mcp`, then `codex mcp login kobiyi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kobiyi by UsefulAPI, URL https://kobiyi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kobiyi by UsefulAPI, URL https://kobiyi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kobiyi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kobiyi API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Kobiyi under **Settings → API / ERP Integration**. The key is shown only once. A key with write access creates real records; a test key (`ak_test_`) is read-only. Writes also need an active Kobiyi subscription, and API access must be on for your organization.

## Example requests

- Which customers owe us money, and which invoices are overdue?
- Show the risk status of contact ABC Ltd. against its credit limit.
- Record a 2500.25 TRY bank transfer collection against receivable rc\_123 dated today.
- List the bank transactions that are still unmatched this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kobiyi server only.

## Tools (24)

### Read only (15)

- `kobiyi_list_contacts`: List contacts. List contacts (cari) with optional search by name, tax number, your ERP externalId, or changes since a time.
- `kobiyi_get_contact`: Get a contact. Get one contact with its record counts and credit risk (limit, used, available, overdue, level: none, ok, warn, over).
- `kobiyi_list_receivables`: List receivables. List receivables (invoices owed to you) with status, contact, currency, due-date and invoice-date filters.
- `kobiyi_get_receivable`: Get a receivable. Get one receivable by id, with its status and amounts.
- `kobiyi_list_payables`: List payables. List payables (amounts you owe) with status, contact, currency, date and external-id filters.
- `kobiyi_get_payable`: Get a payable. Get one payable by id.
- `kobiyi_list_collections`: List collections. List collections (money received against receivables), filterable by receivable, date range and external id.
- `kobiyi_list_payment_transactions`: List payment transactions. List payment transactions (money paid against payables), filterable by payable and date range.
- `kobiyi_list_products`: List products. List income categories (products). These are categories, not stock items.
- `kobiyi_list_expenses`: List expense categories. List expense categories (gider kalemleri) with their main and sub category keys.
- `kobiyi_list_cash_accounts`: List cash and bank accounts. List cash, bank, POS and cheque accounts with currency and balance (balance can be null).
- `kobiyi_list_cheques`: List cheques. List received (RECEIVED) and given (GIVEN) cheques with status and due date.
- `kobiyi_list_bank_transactions`: List bank transactions. List bank statement and online bank transactions with their match status (MATCHED, UNMATCHED, ADVANCE and others).
- `kobiyi_list_cari_advances`: List contact advances. List contact advances (customer or supplier prepayments) with the amount still unused. Zero balances are hidden unless include\_zero is true.
- `kobiyi_list_exchange_rates`: List exchange rates. List the stored exchange rates (one current rate per currency pair, no history).

### Changes data (5)

- `kobiyi_create_contact`: Create a contact. Create a contact (cari) in Kobiyi. Only name is required. This writes a real record.
- `kobiyi_create_receivable`: Create a receivable. Create a receivable (an invoice owed to you) for a contact. contact\_id and amount are required. With external\_id, posting again returns the existing record. This writes a real record.
- `kobiyi_create_payable`: Create a payable. Create a payable (an amount you owe) for a contact. contact\_id, amount and date (the due date) are required. This writes a real record.
- `kobiyi_record_collection`: Record a collection. Record money received against a receivable. The receivable status updates; excess money becomes a contact advance. Pass a new idempotency\_key per payment. Kobiyi API: POST /collections (Idempotency-Key header).
- `kobiyi_record_payment_transaction`: Record a payment. Record money you paid against a payable. The payable status updates; excess money becomes a supplier advance. Pass a new idempotency\_key per payment. Kobiyi API: POST /payment-transactions (Idempotency-Key header).

### Your UsefulAPI plan (4)

- `kobiyi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kobiyi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kobiyi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kobiyi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kobiyi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kobiyi_cancel_subscription`: Cancel the paid plan. Cancel every paid Kobiyi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kobiyi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kobiyi in Claude or ChatGPT?

List overdue receivables by customer. Check unmatched bank transactions. Record a customer payment. Add a receivable with an installment plan. Review cheques by due date. See [what you can do](https://usefulapi.io/kobiyi/#uses) for the details.

### Is this an official Kobiyi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kobiyi. The server calls the Kobiyi API with your own Kobiyi access, so it sees only the data that your account can see.

### How do I connect Kobiyi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kobiyi by UsefulAPI** and the URL `https://kobiyi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kobiyi API key**. Then turn on **Kobiyi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kobiyi https://kobiyi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kobiyi/#connect).

### How do I connect Kobiyi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kobiyi by UsefulAPI** and the URL `https://kobiyi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kobiyi API key**. Then install **Kobiyi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kobiyi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kobiyi API key**. See [Before you connect](https://usefulapi.io/kobiyi/#setup) for where to find it.

### Do I put my Kobiyi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kobiyi API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kobiyi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kobiyi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kobiyi.

### Can the AI change my Kobiyi data?

Yes, if you approve it. 5 of the 20 Kobiyi tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kobiyi_usage_status` is free). They do not change the limits of the Kobiyi API, which still apply. Each subscription covers this Kobiyi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kobiyi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kobiyi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kobiyi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kobiyi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kobiyi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kobiyi MCP server page](https://usefulapi.io/kobiyi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
