# WorkflowMAX MCP server

> Read jobs, clients, quotes, timesheets and staff; add job notes in WorkflowMAX. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WorkflowMAX).

- Server URL: https://workflowmax.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/workflowmax/

## Connect WorkflowMAX to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WorkflowMAX by UsefulAPI, URL https://workflowmax.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WorkflowMAX%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fworkflowmax.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http workflowmax https://workflowmax.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install workflowmax@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WorkflowMAX by UsefulAPI' https://workflowmax.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add workflowmax --url https://workflowmax.usefulapi.io/mcp`, then `codex mcp login workflowmax`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WorkflowMAX by UsefulAPI, URL https://workflowmax.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WorkflowMAX by UsefulAPI, URL https://workflowmax.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://workflowmax.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your WorkflowMAX account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads jobs, clients, leads, quotes, timesheets, staff and tasks, and can add a note to a job when you ask it to. Your WorkflowMAX user needs the 'Authorize 3rd Party Full Access' privilege. You can revoke access any time in your WorkflowMAX settings.

## Example requests

- Which jobs are open for our biggest client, and what is left to bill on each?
- Show the timesheet entries logged on job X this week.
- Which quotes were sent but not won in the last 30 days?
- Add a note to job X saying the client approved the revised scope.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WorkflowMAX server only.

## Tools (24)

### Read only (19)

- `workflowmax_get_me`: Get the signed-in user. Return the signed-in WorkflowMAX user and the organisation context of this connection. Good first call to check the connection works.
- `workflowmax_list_accounts`: List account codes. List the organisation's account codes (income or expense), with their names and when they changed. Use to show accounts for costs and invoices.
- `workflowmax_list_clients`: List clients. List clients in the organisation, with optional name and status filters.
- `workflowmax_get_client`: Get a client. Get one client by UUID.
- `workflowmax_list_jobs`: List jobs. List jobs with optional filters for client, staff, status and created or changed dates.
- `workflowmax_get_job`: Get a job. Get one job by UUID.
- `workflowmax_list_job_costs`: List costs on a job. List the cost lines recorded on one job. Staff time is in the timesheet tools, not here.
- `workflowmax_list_job_notes`: List job notes. List notes on jobs, with optional filters for a job, a client or a job task.
- `workflowmax_list_job_tasks`: List job tasks. List tasks inside jobs, with optional filters for job, staff, due or start dates and completion.
- `workflowmax_list_leads`: List leads. List sales leads, with optional filters for client, category, status and created or won/lost dates.
- `workflowmax_get_lead`: Get a lead. Get one lead by UUID.
- `workflowmax_list_quotes`: List quotes. List quotes, with optional filters for client, status and created or changed dates.
- `workflowmax_get_quote`: Get a quote. Get one quote by UUID.
- `workflowmax_list_timesheets`: List timesheets. List timesheet entries, with optional filters for job, job task, staff and entry dates.
- `workflowmax_get_timesheet`: Get a timesheet entry. Get one timesheet entry by UUID.
- `workflowmax_list_staff`: List staff. List staff members in the organisation, with an optional status filter.
- `workflowmax_get_staff`: Get a staff member. Get one staff member by UUID.
- `workflowmax_list_tasks`: List task templates. List the organisation's task templates (the reusable tasks that jobs are built from), with optional name and status filters.
- `workflowmax_get_task`: Get a task template. Get one task template by UUID.

### Changes data (1)

- `workflowmax_add_job_note`: Add a note to a job. WRITES DATA: adds a new note with a title and text to a job, optionally on a job task. The note is created each time the tool runs; it does not edit or delete notes.

### Your UsefulAPI plan (4)

- `workflowmax_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `workflowmax_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WorkflowMAX tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `workflowmax_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WorkflowMAX (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `workflowmax_cancel_subscription`: Cancel the paid plan. Cancel every paid WorkflowMAX subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run workflowmax\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WorkflowMAX in Claude or ChatGPT?

Check the open jobs and costs of a client. Review the timesheet entries logged on a job. Find quotes that were sent but not won. Check the job tasks due this week for a team member. Add a note to a job after a client approves. See [what you can do](https://usefulapi.io/workflowmax/#uses) for the details.

### Is this an official WorkflowMAX product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WorkflowMAX. The server calls the WorkflowMAX API with your own WorkflowMAX access, so it sees only the data that your account can see.

### How do I connect WorkflowMAX to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WorkflowMAX by UsefulAPI** and the URL `https://workflowmax.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **WorkflowMAX** login page: sign in and approve the access. Then turn on **WorkflowMAX by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http workflowmax https://workflowmax.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/workflowmax/#connect).

### How do I connect WorkflowMAX to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WorkflowMAX by UsefulAPI** and the URL `https://workflowmax.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **WorkflowMAX** login page: sign in and approve the access. Then install **WorkflowMAX by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WorkflowMAX MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A WorkflowMAX account. You sign in to WorkflowMAX and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your WorkflowMAX account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WorkflowMAX credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WorkflowMAX API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in WorkflowMAX at any time.

### Can the AI change my WorkflowMAX data?

Yes, if you approve it. 1 of the 20 WorkflowMAX tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`workflowmax_usage_status` is free). They do not change the limits of the WorkflowMAX API, which still apply. Each subscription covers this WorkflowMAX server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `workflowmax_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `workflowmax_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `workflowmax_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WorkflowMAX tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `workflowmax_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WorkflowMAX MCP server page](https://usefulapi.io/workflowmax/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
