# Mercury MCP server

> Read accounts, transactions and invoices; request payments that wait for approval in Mercury. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mercury).

- Server URL: https://mercury.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mercury/

## Connect Mercury to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mercury by UsefulAPI, URL https://mercury.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mercury%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmercury.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mercury https://mercury.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mercury@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mercury by UsefulAPI' https://mercury.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mercury --url https://mercury.usefulapi.io/mcp`, then `codex mcp login mercury`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mercury by UsefulAPI, URL https://mercury.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mercury by UsefulAPI, URL https://mercury.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mercury.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mercury API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Mercury → **Settings → Tokens**. Paste the whole token, including its `secret-token:` prefix. A read-only token is enough for reading; the payment-request tool needs a custom token with the RequestSendMoney scope. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What is the current balance of each of our Mercury accounts?
- Show me all transactions over $1,000 from the last 30 days.
- Which send-money requests are still waiting for approval?
- List our unpaid invoices and the customers who owe them.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mercury server only.

## Tools (23)

### Read only (18)

- `mercury_get_organization`: Get organization. Get the organization that the token belongs to: legal business name, DBAs and EIN.
- `mercury_list_accounts`: List accounts. List the bank accounts of the organization with balances (current and available), type, status and nickname. Start here to get account ids.
- `mercury_list_account_statements`: List account statements. List monthly statements for one depository account, with period dates and balances.
- `mercury_list_treasury_accounts`: List treasury accounts. List the Mercury Treasury accounts of the organization.
- `mercury_list_transactions`: List transactions. List transactions across all accounts, filterable by date range, account and text search. Use mercury\_list\_account\_transactions for one account and a status filter.
- `mercury_list_account_transactions`: List account transactions. List the transactions of one account, filterable by date range, status, text search, category and offset paging.
- `mercury_get_transaction`: Get a transaction. Get one transaction of an account by id: amount, counterparty, status, dates, note and category.
- `mercury_list_categories`: List categories. List the custom expense categories of the organization (used to tag transactions).
- `mercury_list_recipients`: List recipients. List the payment recipients (saved payees) of the organization. Bank details are masked by Mercury.
- `mercury_get_recipient`: Get a recipient. Get one recipient by id.
- `mercury_list_send_money_requests`: List send-money requests. List payment requests waiting for, or finished with, admin approval. Filter by account and status.
- `mercury_get_send_money_request`: Get a send-money request. Get one send-money approval request by id: amount, recipient, approvals required and status.
- `mercury_list_transfer_requests`: List transfer requests. List internal transfer approval requests between two accounts of the organization, with status.
- `mercury_list_customers`: List invoice customers. List the customers saved for invoicing (accounts receivable).
- `mercury_list_invoices`: List invoices. List the invoices the organization issued (accounts receivable): status, amounts, due dates and customers.
- `mercury_get_invoice`: Get an invoice. Get one issued invoice by id, with line items, payments and status.
- `mercury_list_reimbursements`: List reimbursements. List expense reimbursements of the organization, oldest first by default, with review and payment status.
- `mercury_get_reimbursement`: Get a reimbursement. Get one reimbursement by id: submitter, amount, review and payment status, and comments.

### Changes data (1)

- `mercury_request_send_money`: Request a payment (needs approval). Create a payment REQUEST from an account to a saved recipient. Mercury does not send the money now: the request waits for admin approval under the organization's approval policy. Only ACH, check and real-time payment are supported. Needs a Custom token with the RequestSendMoney scope. Reuse the same idempotency\_key only to retry the same request.

### Your UsefulAPI plan (4)

- `mercury_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mercury_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mercury tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mercury_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mercury (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mercury_cancel_subscription`: Cancel the paid plan. Cancel every paid Mercury subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mercury\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mercury in Claude or ChatGPT?

Check balances across accounts. Review transactions for a period. Chase unpaid customer invoices. Track payments waiting for approval. Request a payment for approval. See [what you can do](https://usefulapi.io/mercury/#uses) for the details.

### Is this an official Mercury product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mercury. The server calls the Mercury API with your own Mercury access, so it sees only the data that your account can see.

### How do I connect Mercury to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mercury by UsefulAPI** and the URL `https://mercury.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mercury API token**. Then turn on **Mercury by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mercury https://mercury.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mercury/#connect).

### How do I connect Mercury to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mercury by UsefulAPI** and the URL `https://mercury.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mercury API token**. Then install **Mercury by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mercury MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mercury API token**. See [Before you connect](https://usefulapi.io/mercury/#setup) for where to find it.

### Do I put my Mercury key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mercury API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mercury credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mercury API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mercury.

### Can the AI change my Mercury data?

Yes, if you approve it. 1 of the 19 Mercury tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mercury_usage_status` is free). They do not change the limits of the Mercury API, which still apply. Each subscription covers this Mercury server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mercury_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mercury_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mercury_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mercury tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mercury_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mercury MCP server page](https://usefulapi.io/mercury/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
