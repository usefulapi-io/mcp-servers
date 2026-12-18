# MOCO MCP server

> Read time entries, projects, invoices, offers and utilization reports in MOCO. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MOCO).

- Server URL: https://moco.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/moco/

## Connect MOCO to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MOCO by UsefulAPI, URL https://moco.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MOCO%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmoco.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http moco https://moco.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install moco@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MOCO by UsefulAPI' https://moco.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add moco --url https://moco.usefulapi.io/mcp`, then `codex mcp login moco`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MOCO by UsefulAPI, URL https://moco.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MOCO by UsefulAPI, URL https://moco.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://moco.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MOCO account subdomain** and **MOCO API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before **.mocoapp.com** in your MOCO address. Create the key under **Integrations** on your profile page (a personal key) or under **Settings → Extensions → API & Webhooks** (an account key). The key is used only to call the MOCO API on your behalf.

## Example requests

- Which projects are over budget this month?
- How many hours did each team member track last week?
- List all open invoices and their due amounts.
- Show the planned vs tracked hours for the Acme project.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MOCO server only.

## Tools (25)

### Read only (21)

- `moco_get_profile`: Get my profile. Return the profile of the user who owns the API key (id, full name, email, active flag, unit). Good first call to confirm the connection.
- `moco_list_users`: List users. List the users (team members) of the MOCO account, with pagination. Use to find user ids for time and planning filters.
- `moco_get_user`: Get a user. Return one user by id (name, email, roles, employment flags).
- `moco_list_companies`: List companies. List companies (customers, suppliers, organizations) with pagination. Use to find company ids for project and invoice filters.
- `moco_get_company`: Get a company. Return one company by id, including its address and default settings.
- `moco_list_contacts`: List contacts. List contact persons (people linked to companies) with pagination.
- `moco_list_projects`: List projects. List projects with pagination: name, customer, leader, budget and billing settings. Filter by company, leader, term or identifier.
- `moco_get_project`: Get a project. Return one project by id, including its budget, billing and team settings.
- `moco_get_project_report`: Get a project report. Return the key business figures of one project: budget totals and progress, tracked and billed amounts, and cost breakdowns.
- `moco_list_project_tasks`: List project tasks. List the tasks (work types) of one project, with pagination.
- `moco_list_project_expenses`: List project expenses. List the expenses booked on one project (amount, date, billable and billed flags), with pagination.
- `moco_list_activities`: List activities. List tracked time entries (activities) with pagination. Filter by date range, user, project, company, task, billable or billed flag.
- `moco_get_activity`: Get an activity. Return one tracked time entry by id (date, hours, user, project, task, billable and billed flags).
- `moco_get_utilization_report`: Get utilization report. Return the utilization report for a date range: per user and day, target hours, billable and unbillable hours and seconds (not paged).
- `moco_get_planned_vs_tracked_report`: Get planned vs tracked report. Return planned hours against tracked hours per user and project for a date range, with pagination.
- `moco_list_offers`: List offers. List offers (quotes) with pagination. Filter by status, date range, company, project or deal.
- `moco_list_deals`: List deals. List sales deals (leads and opportunities) with pagination. Filter by status, company, contact person or closing date.
- `moco_list_invoices`: List invoices. List invoices with pagination: number, date, status, amounts and customer. Filter by status, date range, company or project.
- `moco_get_invoice`: Get an invoice. Return one invoice by id: line items, totals, status, customer and dates.
- `moco_list_invoice_payments`: List invoice payments. List payments received against invoices, with pagination. Filter by invoice or payment date range.
- `moco_list_purchases`: List purchases. List purchase invoices (supplier bills) with pagination. Filter by status, supplier, user, date range or term.

### Your UsefulAPI plan (4)

- `moco_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `moco_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MOCO tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `moco_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MOCO (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `moco_cancel_subscription`: Cancel the paid plan. Cancel every paid MOCO subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run moco\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MOCO in Claude or ChatGPT?

Check utilization for a date range. Compare planned and tracked hours. Review invoices and payments. Review offers and deals in the pipeline. Check tasks and expenses on a project. See [what you can do](https://usefulapi.io/moco/#uses) for the details.

### Is this an official MOCO product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MOCO. The server calls the MOCO API with your own MOCO access, so it sees only the data that your account can see.

### How do I connect MOCO to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MOCO by UsefulAPI** and the URL `https://moco.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MOCO account subdomain** and **MOCO API key**. Then turn on **MOCO by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http moco https://moco.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/moco/#connect).

### How do I connect MOCO to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MOCO by UsefulAPI** and the URL `https://moco.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MOCO account subdomain** and **MOCO API key**. Then install **MOCO by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MOCO MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MOCO account subdomain** and **MOCO API key**. See [Before you connect](https://usefulapi.io/moco/#setup) for where to find them.

### Do I put my MOCO key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MOCO account subdomain** and **MOCO API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MOCO credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MOCO API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MOCO.

### Can the AI change my MOCO data?

All 21 MOCO tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`moco_usage_status` is free). They do not change the limits of the MOCO API, which still apply. Each subscription covers this MOCO server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `moco_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `moco_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `moco_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MOCO tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `moco_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MOCO MCP server page](https://usefulapi.io/moco/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
