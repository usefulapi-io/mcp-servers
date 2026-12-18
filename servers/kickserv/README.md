# Kickserv MCP server

> Look up Kickserv customers, jobs, notes and time entries, and create jobs, tasks and charges. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kickserv).

- Server URL: https://kickserv.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kickserv/

## Connect Kickserv to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kickserv by UsefulAPI, URL https://kickserv.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kickserv%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkickserv.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kickserv https://kickserv.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kickserv@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kickserv by UsefulAPI' https://kickserv.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kickserv --url https://kickserv.usefulapi.io/mcp`, then `codex mcp login kickserv`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kickserv by UsefulAPI, URL https://kickserv.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kickserv by UsefulAPI, URL https://kickserv.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kickserv.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kickserv account slug** and **Employee API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The **account slug** is the name right after `app.kickserv.com/` in your browser's address bar (on the old `<name>.kickservapp.com` address, it is that `<name>`). The **API token** is per employee: find it in Kickserv under **My Account** / employee settings (employee management) → **API token**. Changing that employee's password also changes the token. API access needs Kickserv's **Premium** plan. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which jobs are scheduled for this week and for which customers?
- Show me all the jobs for Jane Smith and their statuses.
- Which of my employees are currently active in the system?
- Show the notes on the first job scheduled for this week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kickserv server only.

## Tools (24)

### Read only (11)

- `kickserv_list_customers`: List customers. List or search customers, 30 per page. Every filter is an exact match on that field. Use `only` to keep the response small.
- `kickserv_get_customer`: Get a customer. Fetch one customer by customer number, optionally with related contacts, jobs, tasks and notes. The result's `id` is what job/task create calls need as `customer_id`.
- `kickserv_list_customer_jobs`: List a customer's jobs. List the jobs for one customer, 30 per page.
- `kickserv_list_jobs`: List jobs. List jobs (work orders, estimates, invoices), 30 per page, filterable by schedule window, status, assigned employee, category (job type) or job status.
- `kickserv_get_job`: Get a job. Fetch one job by job number, optionally with its customer, assigned employees, job charges (line items), time entries and notes.
- `kickserv_list_customer_notes`: List a customer's notes. List the notes on one customer.
- `kickserv_list_job_notes`: List a job's notes. List the notes on one job.
- `kickserv_list_job_time_entries`: List a job's time entries. List the time entries (hours logged by technicians) on one job.
- `kickserv_get_task`: Get a task. Fetch one task (appointment / to-do attached to a job) by id.
- `kickserv_list_employees`: List employees. List all employees (technicians and office staff), active and inactive. Use their `id` for job/task assignment and time entries, and `employee_number` to filter jobs.
- `kickserv_list_items`: List items. List products/services (the price list used for job charges), 30 per page. Active items only by default.

### Changes data (9)

- `kickserv_create_customer`: Create a customer. WRITE: create a new customer. Kickserv assigns the customer number.
- `kickserv_update_customer`: Update a customer. WRITE: update fields on an existing customer. Only the fields you pass change. Balances, credit limit and custom fields are not settable here.
- `kickserv_add_customer_note`: Add a note to a customer. WRITE: add a note to a customer. Set `public` to true to make it visible to the customer.
- `kickserv_create_job`: Create a job. WRITE: create a job (work order) for a customer. `customer_id` is the customer's internal `id` (from kickserv\_get\_customer), not the customer number; `job_type_id` is the job category. Set `estimate` to create it as an estimate.
- `kickserv_update_job`: Update a job. WRITE: update an existing job — reschedule it, rename it, change its description, category or custom job status, or reassign employees (employee\_ids replaces the assignment). Totals, tax and payment fields are not settable here.
- `kickserv_add_job_note`: Add a note to a job. WRITE: add a note to a job. Set `public` to true to make it visible to the customer.
- `kickserv_create_task`: Create a task. WRITE: create a task (appointment / to-do) on a job and optionally assign employees. `job_id` is the job's internal `id` (from kickserv\_get\_job), not the job number.
- `kickserv_log_time_entry`: Log time on a job. WRITE: log hours worked by an employee on a job. `employee_id` is the employee's `id` from kickserv\_list\_employees.
- `kickserv_add_job_charge`: Add a charge to a job. WRITE: add a charge (line item — a product, service or part) to a job. This changes the job's estimate/invoice total; it does NOT charge the customer's card. Pick `item_id` from kickserv\_list\_items.

### Your UsefulAPI plan (4)

- `kickserv_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kickserv_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kickserv tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kickserv_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kickserv (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kickserv_cancel_subscription`: Cancel the paid plan. Cancel every paid Kickserv subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kickserv\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kickserv in Claude or ChatGPT?

See which jobs are scheduled for a period. Look up a customer and their jobs. Check employees and time logged on a job. Create a job or estimate for a customer. Update a job or add a note. Log hours worked on a job. See [what you can do](https://usefulapi.io/kickserv/#uses) for the details.

### Is this an official Kickserv product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kickserv. The server calls the Kickserv API with your own Kickserv access, so it sees only the data that your account can see.

### How do I connect Kickserv to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kickserv by UsefulAPI** and the URL `https://kickserv.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kickserv account slug** and **Employee API token**. Then turn on **Kickserv by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kickserv https://kickserv.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kickserv/#connect).

### How do I connect Kickserv to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kickserv by UsefulAPI** and the URL `https://kickserv.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kickserv account slug** and **Employee API token**. Then install **Kickserv by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kickserv MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kickserv account slug** and **Employee API token**. See [Before you connect](https://usefulapi.io/kickserv/#setup) for where to find them.

### Do I put my Kickserv key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kickserv account slug** and **Employee API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kickserv credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kickserv API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kickserv.

### Can the AI change my Kickserv data?

Yes, if you approve it. 9 of the 20 Kickserv tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kickserv_usage_status` is free). They do not change the limits of the Kickserv API, which still apply. Each subscription covers this Kickserv server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kickserv_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kickserv_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kickserv_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kickserv tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kickserv_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kickserv MCP server page](https://usefulapi.io/kickserv/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
