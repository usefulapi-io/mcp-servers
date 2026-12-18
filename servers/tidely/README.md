# Tidely MCP server

> Read cash flow forecasts, invoices and bank transactions; add invoices and bank entries in Tidely. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tidely).

- Server URL: https://tidely.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tidely/

## Connect Tidely to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tidely by UsefulAPI, URL https://tidely.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tidely%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftidely.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tidely https://tidely.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tidely@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tidely by UsefulAPI' https://tidely.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tidely --url https://tidely.usefulapi.io/mcp`, then `codex mcp login tidely`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tidely by UsefulAPI, URL https://tidely.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tidely by UsefulAPI, URL https://tidely.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tidely.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tidely API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the Tidely app under **Settings → API Keys**. Pick the company and the permissions. Copy the key when it is created; Tidely shows it once.

## Example requests

- What does my cash flow forecast look like for the next six months?
- List the open sales invoices and their due dates.
- Show the transactions of my main bank account from last month.
- Mark invoice 1042 as paid today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tidely server only.

## Tools (22)

### Read only (14)

- `tidely_list_companies`: List companies. List the companies this API key can see, one page at a time.
- `tidely_get_company`: Get company. Get one company by id.
- `tidely_list_scenarios`: List scenarios. List the planning scenarios of the company, with the base case flag.
- `tidely_get_scenario`: Get scenario. Get one planning scenario by id.
- `tidely_get_cashflow`: Get cash flow. Get the cash flow forecast of a scenario, in buckets of month, week or day. Without from and to, the range is the default one.
- `tidely_list_invoices`: List invoices. List sales or purchase invoices, with optional filters (status, source, number, contact, category, external id).
- `tidely_get_invoice`: Get invoice. Get one invoice by id. The invoice type filter must match the invoice (SALE or PURCHASE).
- `tidely_list_categories`: List categories. List the cash flow categories of the company, optionally by name.
- `tidely_get_category`: Get category. Get one category by id.
- `tidely_list_bank_accounts`: List bank accounts. List the bank accounts of the company.
- `tidely_get_bank_account`: Get bank account. Get one bank account by id.
- `tidely_get_bank_account_balances`: Get bank account balances. List the balance history of one bank account, one page at a time.
- `tidely_list_bank_account_transactions`: List bank account transactions. List the transactions of one bank account, one page at a time. Money out is negative.
- `tidely_get_bank_account_transaction`: Get bank account transaction. Get one bank account transaction by id.

### Changes data (4)

- `tidely_create_category`: Create category. Create one cash flow category.
- `tidely_create_invoice`: Create invoice. Create one invoice record in Tidely (it is not sent to the customer). Amounts are gross. Down payment invoices cannot be created here.
- `tidely_update_invoice`: Update invoice. Change fields of one invoice, for example its status (mark it PAID) or its category. Send only the fields to change. Invoices that came from an ERP integration are read-only and cannot be changed.
- `tidely_create_bank_account_transaction`: Create bank account transaction. Add one transaction to a bank account that is managed through the API. Online (bank-synced) accounts reject it, and a manual (OFFLINE) account must be converted to API first. Money out is negative.

### Your UsefulAPI plan (4)

- `tidely_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tidely_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tidely tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tidely_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tidely (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tidely_cancel_subscription`: Cancel the paid plan. Cancel every paid Tidely subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tidely\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tidely in Claude or ChatGPT?

Review the cash flow forecast of a scenario. Review sales invoices and their status. Check bank balances and recent transactions. Mark an invoice as paid. Add an invoice or a bank transaction. See [what you can do](https://usefulapi.io/tidely/#uses) for the details.

### Is this an official Tidely product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tidely. The server calls the Tidely API with your own Tidely access, so it sees only the data that your account can see.

### How do I connect Tidely to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tidely by UsefulAPI** and the URL `https://tidely.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tidely API key**. Then turn on **Tidely by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tidely https://tidely.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tidely/#connect).

### How do I connect Tidely to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tidely by UsefulAPI** and the URL `https://tidely.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tidely API key**. Then install **Tidely by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tidely MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tidely API key**. See [Before you connect](https://usefulapi.io/tidely/#setup) for where to find it.

### Do I put my Tidely key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tidely API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tidely credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tidely API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tidely.

### Can the AI change my Tidely data?

Yes, if you approve it. 4 of the 18 Tidely tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tidely_usage_status` is free). They do not change the limits of the Tidely API, which still apply. Each subscription covers this Tidely server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tidely_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tidely_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tidely_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tidely tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tidely_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tidely MCP server page](https://usefulapi.io/tidely/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
