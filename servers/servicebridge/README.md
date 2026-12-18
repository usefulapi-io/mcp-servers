# ServiceBridge MCP server

> Read work orders, invoices and customers; add leads, tasks and notes in ServiceBridge. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ServiceBridge).

- Server URL: https://servicebridge.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/servicebridge/

## Connect ServiceBridge to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ServiceBridge by UsefulAPI, URL https://servicebridge.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ServiceBridge%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fservicebridge.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http servicebridge https://servicebridge.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install servicebridge@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ServiceBridge by UsefulAPI' https://servicebridge.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add servicebridge --url https://servicebridge.usefulapi.io/mcp`, then `codex mcp login servicebridge`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ServiceBridge by UsefulAPI, URL https://servicebridge.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ServiceBridge by UsefulAPI, URL https://servicebridge.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://servicebridge.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API User ID** and **API User password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API user in ServiceBridge → **Settings → Public API Settings → API Users** (Public API access must be on). The API user's access follows its Personnel role. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which work orders are scheduled for tomorrow, and which team is on each one?
- Find the customer named Smith and show their open estimates.
- List the invoices from last month that are still unpaid.
- Add an activity note to customer 4312 saying the gate code changed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ServiceBridge server only.

## Tools (31)

### Read only (22)

- `servicebridge_whoami`: Current API user. Show the API user and the account profile the connection uses.
- `servicebridge_list_customers`: List customers. List customers, with optional name or text search.
- `servicebridge_get_customer`: Get customer. Get one customer by id.
- `servicebridge_list_contacts`: List contacts. List customer contacts, optionally for one customer or location.
- `servicebridge_list_locations`: List locations. List service locations (job sites), optionally for one customer.
- `servicebridge_list_work_orders`: List work orders. List work orders, filtered by date range, customer, location or status.
- `servicebridge_get_work_order`: Get work order. Get one work order by id, with its visits and lines.
- `servicebridge_list_estimates`: List estimates. List estimates (quotes), filtered by date range, customer or status.
- `servicebridge_get_estimate`: Get estimate. Get one estimate by id, with its visits and lines.
- `servicebridge_list_invoices`: List invoices. List invoices, filtered by date range, customer or status.
- `servicebridge_get_invoice`: Get invoice. Get one invoice by id.
- `servicebridge_get_invoice_work_order_lines`: Get an invoice's work-order lines. Lines of the work orders linked to one invoice: item, SKU, description, quantity, rate, amount, tax. ServiceBridge's API has no invoice lines: these are WORK-ORDER lines, and edits made on the invoice itself (changed prices, added discount rows) are not in them. Reads up to 5 work orders (about 120 lines) per call; pass next\_job\_offset as job\_offset for the rest. matches\_invoice\_subtotal compares the subtotals only (when every work order was read in one call): false means the invoice differs from its work orders; true does not prove that each line matches.
- `servicebridge_list_payments`: List payments. List customer payments, filtered by date range or status.
- `servicebridge_list_tasks`: List tasks. List tasks, filtered by due date, branch, team, status or priority.
- `servicebridge_get_task`: Get task. Get one task by id.
- `servicebridge_list_leads`: List leads. List sales leads, filtered by text, status, source or date.
- `servicebridge_get_lead`: Get lead. Get one sales lead by id.
- `servicebridge_list_employees`: List employees. List employees (technicians and staff), filtered by branch, team or status.
- `servicebridge_list_activity_notes`: List activity notes. List activity notes, filtered by customer, job, invoice, payment or location.
- `servicebridge_list_teams`: List teams. List dispatch teams, optionally for one branch.
- `servicebridge_list_payment_methods`: List payment methods. List the payment methods set up in the account.
- `servicebridge_get_invoice_statistics`: Invoice statistics. Get invoice totals for a period, grouped by granularity.

### Changes data (5)

- `servicebridge_create_customer`: Create customer. Create a customer. ServiceBridge also creates the customer's service location (the billing location is a copy of it) and its primary contact from the first and last name. Writes to the account.
- `servicebridge_update_customer`: Update customer. Change a customer's name, company name, type or notes. Only the fields you pass change (sparse update). Reads the customer first for its current version, then writes. Writes to the account. ServiceBridge REST: GET then PUT /Customers/{id}.
- `servicebridge_create_lead`: Create lead. Create a sales lead. Writes to the account.
- `servicebridge_create_task`: Create task. Create a task, optionally for a customer. Writes to the account.
- `servicebridge_add_activity_note`: Add activity note. Add an activity note to a customer, job, invoice or location. Writes to the account.

### Your UsefulAPI plan (4)

- `servicebridge_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `servicebridge_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ServiceBridge tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `servicebridge_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ServiceBridge (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `servicebridge_cancel_subscription`: Cancel the paid plan. Cancel every paid ServiceBridge subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run servicebridge\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ServiceBridge in Claude or ChatGPT?

Plan the work orders for a date range. Find a customer and their open estimates. Review invoices and payments for a period. Log a follow-up note and task. Add a new lead or customer. See [what you can do](https://usefulapi.io/servicebridge/#uses) for the details.

### Is this an official ServiceBridge product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ServiceBridge. The server calls the ServiceBridge API with your own ServiceBridge access, so it sees only the data that your account can see.

### How do I connect ServiceBridge to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ServiceBridge by UsefulAPI** and the URL `https://servicebridge.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API User ID** and **API User password**. Then turn on **ServiceBridge by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http servicebridge https://servicebridge.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/servicebridge/#connect).

### How do I connect ServiceBridge to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ServiceBridge by UsefulAPI** and the URL `https://servicebridge.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API User ID** and **API User password**. Then install **ServiceBridge by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ServiceBridge MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API User ID** and **API User password**. See [Before you connect](https://usefulapi.io/servicebridge/#setup) for where to find them.

### Do I put my ServiceBridge key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API User ID** and **API User password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ServiceBridge credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ServiceBridge API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ServiceBridge.

### Can the AI change my ServiceBridge data?

Yes, if you approve it. 5 of the 27 ServiceBridge tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`servicebridge_usage_status` is free). They do not change the limits of the ServiceBridge API, which still apply. Each subscription covers this ServiceBridge server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `servicebridge_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `servicebridge_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `servicebridge_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ServiceBridge tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `servicebridge_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ServiceBridge MCP server page](https://usefulapi.io/servicebridge/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
