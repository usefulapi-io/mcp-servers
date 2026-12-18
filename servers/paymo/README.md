# Paymo MCP server

> Browse Paymo projects, tasks, timesheets and invoices, and create tasks, log time or run timers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Paymo).

- Server URL: https://paymo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/paymo/

## Connect Paymo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Paymo by UsefulAPI, URL https://paymo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Paymo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpaymo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http paymo https://paymo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install paymo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Paymo by UsefulAPI' https://paymo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add paymo --url https://paymo.usefulapi.io/mcp`, then `codex mcp login paymo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Paymo by UsefulAPI, URL https://paymo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Paymo by UsefulAPI, URL https://paymo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://paymo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paymo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Paymo, open **My account → API keys** and click **Generate new API key**. The key acts as you (your projects and permissions). It is used only to call the Paymo API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many hours did my team log last week across all projects?
- Which tasks are overdue, and who are they assigned to?
- Which invoices are still unpaid and for which clients?
- Log 2 hours on the website redesign task for today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Paymo server only.

## Tools (26)

### Read only (13)

- `paymo_get_me`: Get the current user. Fetch the Paymo user the API key belongs to (id, name, type, timezone). Use the id as user\_id for 'my' time entries and timers. A cheap way to confirm the key works.
- `paymo_get_company`: Get company info. Fetch the company (account) info and settings: name, default currency, timezone, working days, invoice numbering.
- `paymo_list_users`: List users. List users in the company (id, name, email, type, hourly rate, assigned/managed projects).
- `paymo_list_clients`: List clients. List clients (id, name, contact details, active flag).
- `paymo_list_projects`: List projects. List projects (id, name, code, client\_id, active, billable, budget\_hours, users, managers), optionally filtered.
- `paymo_get_project`: Get a project. Fetch one project, optionally with related objects inline, e.g. include=tasklists.tasks for the whole task tree or include=client.
- `paymo_list_tasklists`: List task lists. List task lists (id, name, project\_id, milestone\_id), e.g. to pick a tasklist\_id when creating a task.
- `paymo_list_tasks`: List tasks. List tasks (id, name, code, project\_id, tasklist\_id, complete, due\_date, users, priority), filtered by project, task list, assignee or completion. my\_tasks=true returns the caller's 'My Tasks'.
- `paymo_get_task`: Get a task. Fetch one task, optionally with related objects: include=thread.comments for its comments, subtasks, entries (time logged), files, project.
- `paymo_list_time_entries`: List time entries. List time entries (id, task\_id, user\_id, project\_id, start\_time/end\_time or date, duration in seconds, description, billed). At least one filter is required. from/to filter by the entry's time interval; running\_only=true returns running timers.
- `paymo_list_invoices`: List invoices. List invoices (id, number, client\_id, status, currency, date, due\_date, subtotal, total).
- `paymo_get_invoice`: Get an invoice. Fetch one invoice with totals, and (by default) its line items and payments. Paymo: GET /api/invoices/{id}?include=invoiceitems,invoicepayments.
- `paymo_list_expenses`: List expenses. List expenses (id, client\_id, project\_id, user\_id, amount, currency, date, notes, invoiced, tags).

### Changes data (9)

- `paymo_create_client`: Create a client. Create one client with its account name and optional contact details. Check for an existing client first.
- `paymo_create_project`: Create a project. Create a project. Note: if client\_id is omitted Paymo auto-creates a 'Sample Client'. Free plans have an active-projects limit (403).
- `paymo_create_task`: Create a task. Create a task in a task list (tasklist\_id) or a project (project\_id — goes to its 'Default Task List').
- `paymo_update_task`: Update a task. Update a task — rename, re-describe, reassign (users replaces the whole list), set due date or priority, mark complete/incomplete, move to another task list or workflow status. Only the fields given are changed.
- `paymo_create_time_entry`: Log time. Log a completed time entry on a task, EITHER as date + duration\_seconds OR as start\_time + end\_time (min 1 minute). To start a live timer use paymo\_start\_timer.
- `paymo_update_time_entry`: Update a time entry. Edit a time entry: description, task, or its length. duration\_seconds only applies to date+duration entries; for start/end entries change end\_time instead.
- `paymo_start_timer`: Start a timer. Start a running timer on a task (a time entry with a start\_time and no end\_time). A user can have only one running timer; if one is running Paymo returns 409.
- `paymo_stop_timer`: Stop a timer. Stop a running timer by setting its end\_time (default: now). The final duration must be at least 1 minute. Find running timers with paymo\_list\_time\_entries running\_only=true.
- `paymo_add_task_comment`: Comment on a task. Add a comment to a task's discussion thread (content may contain basic HTML). Read existing comments with paymo\_get\_task include=thread.comments.

### Your UsefulAPI plan (4)

- `paymo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `paymo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Paymo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `paymo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Paymo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `paymo_cancel_subscription`: Cancel the paid plan. Cancel every paid Paymo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run paymo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Paymo in Claude or ChatGPT?

Add up hours logged by your team. Find overdue tasks and who has them. Check unpaid invoices by client. Log or edit time, or start and stop a timer. Create or update a task and add a comment. Set up a new project for a client. See [what you can do](https://usefulapi.io/paymo/#uses) for the details.

### Is this an official Paymo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Paymo. The server calls the Paymo API with your own Paymo access, so it sees only the data that your account can see.

### How do I connect Paymo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Paymo by UsefulAPI** and the URL `https://paymo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Paymo API key**. Then turn on **Paymo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http paymo https://paymo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/paymo/#connect).

### How do I connect Paymo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Paymo by UsefulAPI** and the URL `https://paymo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Paymo API key**. Then install **Paymo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Paymo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Paymo API key**. See [Before you connect](https://usefulapi.io/paymo/#setup) for where to find it.

### Do I put my Paymo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paymo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Paymo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Paymo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Paymo.

### Can the AI change my Paymo data?

Yes, if you approve it. 9 of the 22 Paymo tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`paymo_usage_status` is free). They do not change the limits of the Paymo API, which still apply. Each subscription covers this Paymo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `paymo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `paymo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `paymo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Paymo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `paymo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Paymo MCP server page](https://usefulapi.io/paymo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
