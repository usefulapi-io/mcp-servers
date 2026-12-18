# Clockify MCP server

> Track time in Clockify: time entries, projects, clients, tags and reports; start, stop and log time. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clockify).

- Server URL: https://clockify.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clockify/

## Connect Clockify to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clockify by UsefulAPI, URL https://clockify.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clockify%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclockify.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clockify https://clockify.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clockify@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clockify by UsefulAPI' https://clockify.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clockify --url https://clockify.usefulapi.io/mcp`, then `codex mcp login clockify`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clockify by UsefulAPI, URL https://clockify.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clockify by UsefulAPI, URL https://clockify.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clockify.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clockify API key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Clockify → **Profile settings → Advanced → Manage API keys → Generate new**. The key acts with your permissions in each workspace. The data region is shown in Workspace settings; most workspaces are **Global**. A workspace on its own subdomain (acme.clockify.me) needs a key generated while you are in that workspace. Your key is used only to call the Clockify API on your behalf; it is never shown to anyone.

## Example requests

- How many hours did I track last week, by project?
- Which client got the most tracked time this month?
- Do I have a timer running right now, and on which project?
- Log 2 hours on the Website Redesign project for yesterday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clockify server only.

## Tools (29)

### Read only (15)

- `clockify_get_current_user`: Get current user. The Clockify user this API key belongs to: id, name, email, status, active and default workspace ids, and profile settings (time zone, week start, date/time format).
- `clockify_list_workspaces`: List workspaces. List the Clockify workspaces you belong to: id, name, plan (featureSubscriptionType), subdomain, currencies and default hourly/cost rate. Use the id as workspace\_id in other tools.
- `clockify_list_users`: List workspace users. List the members of a workspace: id, name, email, status and settings. Filter by name, email, status or project access.
- `clockify_list_clients`: List clients. List the clients of a workspace (id, name, email, address, currency, archived).
- `clockify_list_projects`: List projects. List the projects of a workspace: id, name, client, billable, public, color, archived, duration tracked, estimate and rates. Filter by name, client, user, billable or archived.
- `clockify_get_project`: Get a project. One project by id: name, client, billable, color, note, estimate, duration tracked, rates and memberships.
- `clockify_list_tasks`: List project tasks. List the tasks of a project (id, name, status, assignees, estimate, duration tracked).
- `clockify_list_tags`: List tags. List the tags of a workspace (id, name, archived).
- `clockify_list_time_entries`: List time entries. List the time entries of one user (default: you), newest first: id, description, project, task, tags, billable and timeInterval (start, end, ISO 8601 duration). Filter by time range, project, task, tags or description. For totals across users use clockify\_summary\_report.
- `clockify_get_time_entry`: Get a time entry. One time entry by id: description, project, task, tags, billable, rates, custom fields and timeInterval.
- `clockify_get_running_timer`: Get running timer. The timer that is running right now for a user (default: you), or running: false.
- `clockify_summary_report`: Summary report. Totals of tracked time (seconds) and amounts for a date range across the workspace, grouped by up to 3 levels (default project → time entry), e.g. hours per user per project last month. Respects the filters. POST reports /v1/workspaces/{workspaceId}/reports/summary.
- `clockify_detailed_report`: Detailed report. Every time entry in a date range across the workspace (user, project, client, task, tags, description, start/end, duration in seconds, amount), with totals; newest first, paged. POST reports /v1/workspaces/{workspaceId}/reports/detailed.
- `clockify_list_time_off_policies`: List time-off policies. Time-off policies of a workspace (for example Holidays): id, name, archived, timeUnit (DAYS or HOURS). Use the id as policy\_id in the other time-off tools.
- `clockify_list_time_off_requests`: List time-off requests. Time-off requests of a workspace, newest first: id, user, policy, status (with who changed it), period, note and balance difference. Give start and end together, or neither. Visibility follows your role in the workspace.

### Changes data (10)

- `clockify_create_time_entry`: Log time or start a timer. WRITE: add a time entry for yourself. With end = a finished entry (log time); without end = a running timer that starts at start (default now). A workspace with required custom fields may refuse it.
- `clockify_stop_timer`: Stop running timer. WRITE: stop the running timer of a user (default: you) at end (default now). Clockify answers 404 if no timer is running.
- `clockify_update_time_entry`: Update a time entry. WRITE: change a time entry's start, end, description, project, task, tags or billable. Only the fields you pass change: the entry is read first and every other field (custom fields included) is sent back as it was. The entry is rewritten (PUT) from a fresh read, so an edit made to the same entry in between (e.g. in the Clockify app) can be lost. A new project without task\_id clears the task. GET then PUT /v1/workspaces/{workspaceId}/time-entries/{id}.
- `clockify_delete_time_entry`: Delete a time entry. WRITE (destructive): permanently delete one time entry. It cannot be undone.
- `clockify_create_project`: Create a project. WRITE: create a project in a workspace (needs an admin or project-manager role, depending on workspace settings).
- `clockify_create_task`: Create a task. WRITE: add a task to a project.
- `clockify_create_client`: Create a client. WRITE: add a client to a workspace.
- `clockify_create_tag`: Create a tag. WRITE: add a tag to a workspace.
- `clockify_create_time_off_request`: Request time off. WRITE: request whole days off for yourself under a policy. Refused when you already have a pending or approved request of that policy that overlaps the dates. Ask the user before sending it.
- `clockify_set_time_off_request_status`: Approve or reject a time-off request. WRITE: approve or reject a time-off request. Needs an approver role for the request's user. Ask the user before changing it.

### Your UsefulAPI plan (4)

- `clockify_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clockify_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clockify tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clockify_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clockify (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clockify_cancel_subscription`: Cancel the paid plan. Cancel every paid Clockify subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clockify\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clockify in Claude or ChatGPT?

Summarize tracked hours by project, user or client. List every time entry in a period. Check if a timer is running and on what. Review projects, clients, tasks and tags. Log time, start a timer or stop it. Correct or delete a time entry. See [what you can do](https://usefulapi.io/clockify/#uses) for the details.

### Is this an official Clockify product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clockify. The server calls the Clockify API with your own Clockify access, so it sees only the data that your account can see.

### How do I connect Clockify to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clockify by UsefulAPI** and the URL `https://clockify.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Clockify API key** and **Data region**. Then turn on **Clockify by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clockify https://clockify.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clockify/#connect).

### How do I connect Clockify to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clockify by UsefulAPI** and the URL `https://clockify.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Clockify API key** and **Data region**. Then install **Clockify by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clockify MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Clockify API key** and **Data region**. See [Before you connect](https://usefulapi.io/clockify/#setup) for where to find them.

### Do I put my Clockify key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clockify API key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clockify credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clockify API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clockify.

### Can the AI change my Clockify data?

Yes, if you approve it. 10 of the 25 Clockify tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clockify_usage_status` is free). They do not change the limits of the Clockify API, which still apply. Each subscription covers this Clockify server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clockify_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clockify_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clockify_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clockify tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clockify_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clockify MCP server page](https://usefulapi.io/clockify/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
