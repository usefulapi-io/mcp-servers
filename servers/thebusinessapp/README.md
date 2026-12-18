# TheBusinessApp MCP server

> Read customers, jobs, quotes, invoices and stock; create drafts and update jobs in TheBusinessApp. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TheBusinessApp).

- Server URL: https://thebusinessapp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/thebusinessapp/

## Connect TheBusinessApp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TheBusinessApp by UsefulAPI, URL https://thebusinessapp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TheBusinessApp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fthebusinessapp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http thebusinessapp https://thebusinessapp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install thebusinessapp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TheBusinessApp by UsefulAPI' https://thebusinessapp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add thebusinessapp --url https://thebusinessapp.usefulapi.io/mcp`, then `codex mcp login thebusinessapp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TheBusinessApp by UsefulAPI, URL https://thebusinessapp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TheBusinessApp by UsefulAPI, URL https://thebusinessapp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://thebusinessapp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TheBusinessApp API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An owner or admin creates it in TheBusinessApp → **Settings → Developers**. The key is shown once. It is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which jobs are scheduled for tomorrow, and who is assigned to each one?
- Show me all invoices that are still drafts and their totals.
- Create a draft quote for the Patel account with two boiler service lines.
- Which enquiries came in this week and have not been answered yet?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TheBusinessApp server only.

## Tools (34)

### Read only (20)

- `thebusinessapp_get_account`: Get the connected key and company. Show which company and which scopes the connected API key has. Use it first to check access.
- `thebusinessapp_list_customers`: List customers. List customers (people and businesses you work for), newest first. Filter by email or status.
- `thebusinessapp_get_customer`: Get a customer. Get one customer by id, with name, contact details, tags and payment terms.
- `thebusinessapp_list_contacts`: List contacts. List the contact people on customer accounts (name, role, email, phone). Filter by customer.
- `thebusinessapp_list_sites`: List sites. List sites and properties (addresses where work happens), optionally for one customer.
- `thebusinessapp_list_enquiries`: List enquiries. List enquiries (new leads in the pipeline), newest first. Filter by status or customer.
- `thebusinessapp_get_enquiry`: Get an enquiry. Get one enquiry by id, with the customer's request and its pipeline details.
- `thebusinessapp_list_quotes`: List quotes. List quotes, newest first. Filter by status or customer.
- `thebusinessapp_get_quote`: Get a quote. Get one quote by id, with its line items and totals.
- `thebusinessapp_list_jobs`: List jobs. List jobs (work orders), newest first. Filter by status, customer or assigned staff member.
- `thebusinessapp_get_job`: Get a job. Get one job by id, with its status, schedule, value and access notes.
- `thebusinessapp_list_visits`: List visits. List visits (scheduled site trips for a job), newest first. Filter by job or status.
- `thebusinessapp_list_invoices`: List invoices. List invoices, newest first. Filter by status, customer or job. Shows drafts as well as sent invoices.
- `thebusinessapp_get_invoice`: Get an invoice. Get one invoice by id, with its line items, totals and status.
- `thebusinessapp_list_payments`: List payments. List payments received against invoices (read only).
- `thebusinessapp_list_products`: List products. List the price list: services, labour, materials and equipment with unit prices.
- `thebusinessapp_list_staff`: List staff. List staff members with role and active flag. Pay rates are never returned.
- `thebusinessapp_list_timesheets`: List timesheets. List logged time entries, optionally for one staff member, job or approval state (read only).
- `thebusinessapp_list_stock_items`: List stock items. List stock levels per product and location (read only).
- `thebusinessapp_get_accounting_export`: Get an accounting export. Get one accounting export (sales, bills, contacts, bank, payments, products or credits) for Xero, QuickBooks, Sage 50, Sage Business Cloud or FreeAgent, as JSON with row counts. Needs the exports:read scope.

### Changes data (10)

- `thebusinessapp_create_customer`: Create a customer. Create a customer. Writes a record only.
- `thebusinessapp_update_customer`: Update a customer. Change the fields you send on one customer; other fields stay as they are.
- `thebusinessapp_create_enquiry`: Create an enquiry. Add a new enquiry (lead) to the pipeline. Its source is set to api.
- `thebusinessapp_create_quote`: Create a draft quote. Create a DRAFT quote for a customer. Totals are worked out for you. The quote is not sent; it stays in the app for a person to check and send.
- `thebusinessapp_create_job`: Create a job. Create a job (work order) for a customer, optionally scheduled.
- `thebusinessapp_update_job`: Update a job. Change the fields you send on one job, e.g. status to done. Other fields stay as they are.
- `thebusinessapp_add_job_visit`: Add a visit to a job. Schedule a visit (a site trip) on a job.
- `thebusinessapp_update_visit`: Update a visit. Change a visit's status, time or notes.
- `thebusinessapp_create_invoice`: Create a draft invoice. Create a DRAFT invoice for a customer. It is never sent and no payment is taken; a person sends it in the app.
- `thebusinessapp_create_product`: Create a product. Add an item to the price list.

### Your UsefulAPI plan (4)

- `thebusinessapp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `thebusinessapp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TheBusinessApp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `thebusinessapp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TheBusinessApp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `thebusinessapp_cancel_subscription`: Cancel the paid plan. Cancel every paid TheBusinessApp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run thebusinessapp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TheBusinessApp in Claude or ChatGPT?

Review jobs and their visits. Review unanswered enquiries. Create a draft quote. Schedule a visit on a job. See [what you can do](https://usefulapi.io/thebusinessapp/#uses) for the details.

### Is this an official TheBusinessApp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TheBusinessApp. The server calls the TheBusinessApp API with your own TheBusinessApp access, so it sees only the data that your account can see.

### How do I connect TheBusinessApp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TheBusinessApp by UsefulAPI** and the URL `https://thebusinessapp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TheBusinessApp API key**. Then turn on **TheBusinessApp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http thebusinessapp https://thebusinessapp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/thebusinessapp/#connect).

### How do I connect TheBusinessApp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TheBusinessApp by UsefulAPI** and the URL `https://thebusinessapp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TheBusinessApp API key**. Then install **TheBusinessApp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TheBusinessApp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TheBusinessApp API key**. See [Before you connect](https://usefulapi.io/thebusinessapp/#setup) for where to find it.

### Do I put my TheBusinessApp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TheBusinessApp API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TheBusinessApp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TheBusinessApp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TheBusinessApp.

### Can the AI change my TheBusinessApp data?

Yes, if you approve it. 10 of the 30 TheBusinessApp tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`thebusinessapp_usage_status` is free). They do not change the limits of the TheBusinessApp API, which still apply. Each subscription covers this TheBusinessApp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `thebusinessapp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `thebusinessapp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `thebusinessapp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TheBusinessApp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `thebusinessapp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TheBusinessApp MCP server page](https://usefulapi.io/thebusinessapp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
