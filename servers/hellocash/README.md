# helloCash MCP server

> List invoices, articles, customers and cashbook entries in helloCash A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by helloCash).

- Server URL: https://hellocash.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hellocash/

## Connect helloCash to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name helloCash by UsefulAPI, URL https://hellocash.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=helloCash%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhellocash.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hellocash https://hellocash.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hellocash@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'helloCash by UsefulAPI' https://hellocash.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hellocash --url https://hellocash.usefulapi.io/mcp`, then `codex mcp login hellocash`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name helloCash by UsefulAPI, URL https://hellocash.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name helloCash by UsefulAPI, URL https://hellocash.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hellocash.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **helloCash API JWT**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Cash Register → Settings → General → helloCash API. Include company:read and the resource:read scopes for the tools you plan to use. The API requires DEMO, PREMIUM or GASTRO mode. Your token is used only for requests to helloCash.

## Example requests

- Show me today's completed invoices and total amounts.
- Show me stock levels and current prices for our articles.
- Summarize helloCash revenue and tax for last month.
- Find a customer by name and show their recent invoices.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this helloCash server only.

## Tools (18)

### Read only (14)

- `hellocash_get_company`: Get company details. Get the connected cash register company name, address, contact details, VAT number and currency. Requires the company:read scope.
- `hellocash_list_invoices`: List invoices. List invoices, filter by status, test/live mode, date range or recipient name. A digits-only search matches the exact invoice number; name search spans at most 366 days.
- `hellocash_get_invoice`: Get an invoice. Get one invoice by id, including its line items and payment information.
- `hellocash_list_articles`: List articles. Browse the article catalog, with active status, text, category, supplier and manufacturer filters.
- `hellocash_get_article`: Get an article. Get one catalog article by id, including stock quantities, stock configuration and prices.
- `hellocash_list_customers`: List customers. Search the CRM customer records and filter by country or birth date. Deleted-record filters are available when the token permits them.
- `hellocash_get_customer`: Get a customer. Get one CRM customer by id.
- `hellocash_list_services`: List services. Browse services with active status, text and service category filters.
- `hellocash_list_employees`: List employees. Browse employees with an optional name search and pagination.
- `hellocash_list_cashbook_entries`: List cashbook entries. Inspect cashbook activity over a date range, optionally filtering by entry number and test/live mode. For a demo-mode register, pass mode=test to read demo entries; omitting mode returns 422. mode=default selects the live ledger.
- `hellocash_get_cashbook_balance`: Get cashbook balance. Get the cashbook balance for the current time or a specified date/time. Without mode, demo-mode registers are rejected by the vendor.
- `hellocash_list_daily_reports`: List daily closing reports. List finalized daily closing reports (Z-Bon), newest first, optionally bounded by dates. With only one date bound, helloCash applies an anchored 30-day window; provide both bounds for an exact range. This endpoint is unavailable in demo mode.
- `hellocash_list_monthly_reports`: List monthly reports. List vendor-generated monthly reports with turnover and sales counts, newest first. With only one date bound, helloCash applies an anchored 12-month window; provide both bounds for an exact range. This endpoint is unavailable in demo mode. Use YYYY-MM for the optional date bounds.
- `hellocash_get_revenue_report`: Get revenue statistics. Get helloCash's own revenue, tax and VAT summary for one inclusive date range of up to 366 days. This vendor endpoint is unavailable in demo mode; it is not a separately computed report.

### Your UsefulAPI plan (4)

- `hellocash_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hellocash_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the helloCash tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hellocash_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for helloCash (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hellocash_cancel_subscription`: Cancel the paid plan. Cancel every paid helloCash subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hellocash\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with helloCash in Claude or ChatGPT?

Review invoices for a date range. Check stock and prices for articles. Look up a customer and recent invoices. Review cashbook activity and balance. Summarize revenue and tax for a period. See [what you can do](https://usefulapi.io/hellocash/#uses) for the details.

### Is this an official helloCash product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by helloCash. The server calls the helloCash API with your own helloCash access, so it sees only the data that your account can see.

### How do I connect helloCash to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **helloCash by UsefulAPI** and the URL `https://hellocash.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **helloCash API JWT**. Then turn on **helloCash by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hellocash https://hellocash.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hellocash/#connect).

### How do I connect helloCash to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **helloCash by UsefulAPI** and the URL `https://hellocash.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **helloCash API JWT**. Then install **helloCash by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted helloCash MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **helloCash API JWT**. See [Before you connect](https://usefulapi.io/hellocash/#setup) for where to find it.

### Do I put my helloCash key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **helloCash API JWT**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my helloCash credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the helloCash API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in helloCash.

### Can the AI change my helloCash data?

All 14 helloCash tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hellocash_usage_status` is free). They do not change the limits of the helloCash API, which still apply. Each subscription covers this helloCash server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hellocash_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hellocash_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hellocash_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a helloCash tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hellocash_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [helloCash MCP server page](https://usefulapi.io/hellocash/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
