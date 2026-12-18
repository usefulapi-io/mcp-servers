# ExpenseIn MCP server

> Read expenses, invoices, receipts and card transactions, and add expenses or notes in ExpenseIn. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ExpenseIn).

- Server URL: https://expensein.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/expensein/

## Connect ExpenseIn to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ExpenseIn by UsefulAPI, URL https://expensein.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ExpenseIn%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fexpensein.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http expensein https://expensein.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install expensein@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ExpenseIn by UsefulAPI' https://expensein.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add expensein --url https://expensein.usefulapi.io/mcp`, then `codex mcp login expensein`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ExpenseIn by UsefulAPI, URL https://expensein.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ExpenseIn by UsefulAPI, URL https://expensein.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://expensein.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ExpenseIn API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in ExpenseIn → **Admin → Integration → ExpenseIn API → New API Key**. Tick the permissions the tools need. Leave **Allowed IP Addresses** empty, because our servers do not have fixed IP addresses. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which expenses are waiting for approval, and who is the approver?
- Show me the card transactions from last month for cardholder 8.
- List the expense categories and the tax rate each one defaults to.
- Create a mileage expense for user 42 for today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ExpenseIn server only.

## Tools (25)

### Read only (19)

- `expensein_list_expenses`: List expenses. List expenses with optional filters by user, type, status, and Unix-second date ranges (expense, submitted, approved). Returns the full filtered set.
- `expensein_get_expense`: Get an expense. Get one expense by id.
- `expensein_list_expenses_for_approval`: List expenses for approval. List expenses awaiting, approved or rejected by approval. 'from' and 'to' (Unix seconds) filter approved or rejected expenses only.
- `expensein_list_invoices`: List invoices. List supplier invoices and credit notes, with filters by status, supplier, approver and date. Returns the full filtered set.
- `expensein_get_invoice`: Get an invoice. Get one invoice by id.
- `expensein_list_receipts`: List receipts. List receipts with optional filters by user, expense, date range and whether they are attached to an expense.
- `expensein_get_receipt`: Get a receipt. Get one receipt by id.
- `expensein_list_users`: List users. List standard users, with filters by reference, e-mail, or a search term.
- `expensein_get_user`: Get a user. Get one standard user by id.
- `expensein_list_categories`: List categories. List expense categories and what each applies to (purchase, mileage, time, invoicing), with visibility and default tax rate. ExpenseIn API: GET /1.0/categories. Also the cheapest call to test an API key.
- `expensein_list_projects`: List projects. List projects.
- `expensein_list_departments`: List departments. List departments.
- `expensein_list_suppliers`: List suppliers. List suppliers.
- `expensein_list_merchants`: List merchants. List merchants.
- `expensein_list_tax_rates`: List tax rates. List tax rates.
- `expensein_list_policies`: List expense policies. List the expense policies on the account.
- `expensein_list_card_transactions`: List card transactions. List expense-card transactions, filtered by Unix-second date range, cardholder id or a search term. Returns the full filtered set.
- `expensein_list_purchase_requests`: List purchase requests. List purchase requests, filtered by owner user id and status.
- `expensein_get_server_change_counter`: Get the server change counter. Get the current server change counter. Save it after a sync, then pass it as last\_server\_change\_counter next time to read only changes.

### Changes data (2)

- `expensein_add_invoice_note`: Add a note to an invoice. Add a free-text note to an invoice. This adds a new note each time, so do not repeat the call.
- `expensein_create_expense`: Create an expense. Create a new expense for a user. Each call creates another expense, so do not repeat it.

### Your UsefulAPI plan (4)

- `expensein_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `expensein_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ExpenseIn tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `expensein_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ExpenseIn (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `expensein_cancel_subscription`: Cancel the paid plan. Cancel every paid ExpenseIn subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run expensein\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ExpenseIn in Claude or ChatGPT?

Find expenses waiting for approval. Review card transactions for a cardholder. Check expense categories and tax rates. Create an expense for a user. Add a note to a supplier invoice. See [what you can do](https://usefulapi.io/expensein/#uses) for the details.

### Is this an official ExpenseIn product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ExpenseIn. The server calls the ExpenseIn API with your own ExpenseIn access, so it sees only the data that your account can see.

### How do I connect ExpenseIn to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ExpenseIn by UsefulAPI** and the URL `https://expensein.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ExpenseIn API key**. Then turn on **ExpenseIn by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http expensein https://expensein.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/expensein/#connect).

### How do I connect ExpenseIn to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ExpenseIn by UsefulAPI** and the URL `https://expensein.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ExpenseIn API key**. Then install **ExpenseIn by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ExpenseIn MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ExpenseIn API key**. See [Before you connect](https://usefulapi.io/expensein/#setup) for where to find it.

### Do I put my ExpenseIn key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ExpenseIn API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ExpenseIn credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ExpenseIn API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ExpenseIn.

### Can the AI change my ExpenseIn data?

Yes, if you approve it. 2 of the 21 ExpenseIn tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`expensein_usage_status` is free). They do not change the limits of the ExpenseIn API, which still apply. Each subscription covers this ExpenseIn server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `expensein_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `expensein_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `expensein_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ExpenseIn tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `expensein_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ExpenseIn MCP server page](https://usefulapi.io/expensein/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
