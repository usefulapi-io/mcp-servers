# Clientary MCP server

> Read clients, invoices, payments, estimates, contracts, projects and reports in Clientary. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clientary).

- Server URL: https://clientary.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clientary/

## Connect Clientary to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clientary by UsefulAPI, URL https://clientary.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clientary%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclientary.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clientary https://clientary.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clientary@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clientary by UsefulAPI' https://clientary.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clientary --url https://clientary.usefulapi.io/mcp`, then `codex mcp login clientary`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clientary by UsefulAPI, URL https://clientary.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clientary by UsefulAPI, URL https://clientary.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clientary.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clientary account subdomain** and **Clientary API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before `.clientary.com` in your address (for example `**yourcompany**.clientary.com`). Create the token in Clientary: open your **user profile** (upper right corner), then click **Generate API Token**. Each user has their own token. This server only reads data: it does not create, change or send invoices, estimates or contracts. Requested data passes to your chosen AI client and its provider. Your token is used only to call the Clientary API on your behalf; it is never shown to anyone. Billing follows the account subdomain, so a regenerated token keeps your plan. To stop access, regenerate or delete the token in Clientary.

## Example requests

- Which invoices are overdue, and for which clients?
- Show me the summary for last month: invoiced, paid and outstanding.
- Which open estimates have not been accepted yet, and when do they expire?
- List the open tasks assigned to our staff this week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clientary server only.

## Tools (24)

### Read only (20)

- `clientary_list_clients`: List clients. List clients (the companies or people you bill), sorted by name by default. Use q to search by name. Filter archived to see archived clients.
- `clientary_get_client`: Get a client. Get one client by id, with its address and details.
- `clientary_list_contacts`: List contacts. List contacts (the people at your clients, with their email and phone). Use q to search.
- `clientary_list_invoices`: List invoices. List invoices with their status, totals, balance and payments. Use status for draft, open (sent or viewed), overdue, paid, pending or cancelled.
- `clientary_get_invoice`: Get an invoice. Get one invoice by id, with its line items, taxes, payments and currency.
- `clientary_list_payments`: List payments. List payments received, newest first by the day received. Filter by date range.
- `clientary_get_reports_summary`: Get the summary report. Totals for a date range: invoiced, paid, current, overdue (by currency, with counts), estimates, and hours (total and billable). Defaults to the current month.
- `clientary_list_estimates`: List estimates. List estimates (price quotes) with their status and totals. Use filter for draft, open, accepted, declined, archived or expired.
- `clientary_list_proposals`: List proposals. List proposals (documents that pitch work with fee packages) with their status. Filter by status, project or date range.
- `clientary_get_proposal`: Get a proposal. Get one proposal by id: its sections (text and fee packages), status and links.
- `clientary_list_contracts`: List contracts. List contracts (documents a client reads and signs) with their status. Filter by status, project or date range.
- `clientary_get_contract`: Get a contract. Get one contract by id: its sections (text and fee packages), status and links.
- `clientary_list_projects`: List projects. List projects (hubs of work for a client). By default only active, billable projects are returned; use filter to include closed or overbudget ones.
- `clientary_get_project`: Get a project. Get one project by id, with its client and status.
- `clientary_list_project_hours`: List project hours. List the logged hours of one project, optionally only billed or only unbilled. Billed and unbilled views need a user who may see them.
- `clientary_list_expenses`: List expenses. List expenses (costs of the account, a client or a project). Defaults to the current fiscal year; set the date range to change it, or search with q. Clientary API: GET /api/v2/expenses.
- `clientary_list_leads`: List leads. List leads (prospective clients) with their contacts and estimates. Filter closed (won), lost or all; default is open leads.
- `clientary_list_tasks`: List tasks. List tasks, optionally for one staff user, or only open tasks.
- `clientary_list_staff`: List staff. List the staff users of the account (name, title, email and phone).
- `clientary_get_staff`: Get a staff user. Get one staff user by id.

### Your UsefulAPI plan (4)

- `clientary_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clientary_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clientary tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clientary_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clientary (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clientary_cancel_subscription`: Cancel the paid plan. Cancel every paid Clientary subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clientary\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clientary in Claude or ChatGPT?

Find overdue invoices and their payments. Review the billing summary for a month. Follow up on estimates and contracts. Check a project's hours before billing. Review open leads and staff tasks. See [what you can do](https://usefulapi.io/clientary/#uses) for the details.

### Is this an official Clientary product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clientary. The server calls the Clientary API with your own Clientary access, so it sees only the data that your account can see.

### How do I connect Clientary to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clientary by UsefulAPI** and the URL `https://clientary.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Clientary account subdomain** and **Clientary API token**. Then turn on **Clientary by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clientary https://clientary.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clientary/#connect).

### How do I connect Clientary to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clientary by UsefulAPI** and the URL `https://clientary.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Clientary account subdomain** and **Clientary API token**. Then install **Clientary by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clientary MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Clientary account subdomain** and **Clientary API token**. See [Before you connect](https://usefulapi.io/clientary/#setup) for where to find them.

### Do I put my Clientary key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clientary account subdomain** and **Clientary API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clientary credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clientary API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clientary.

### Can the AI change my Clientary data?

All 20 Clientary tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clientary_usage_status` is free). They do not change the limits of the Clientary API, which still apply. Each subscription covers this Clientary server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clientary_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clientary_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clientary_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clientary tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clientary_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clientary MCP server page](https://usefulapi.io/clientary/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
