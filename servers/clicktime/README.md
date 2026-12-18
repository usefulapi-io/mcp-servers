# ClickTime MCP server

> Read jobs, timesheets and reports; log time, update entries and submit timesheets in ClickTime. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ClickTime).

- Server URL: https://clicktime.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clicktime/

## Connect ClickTime to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ClickTime by UsefulAPI, URL https://clicktime.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ClickTime%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclicktime.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clicktime https://clicktime.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clicktime@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ClickTime by UsefulAPI' https://clicktime.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clicktime --url https://clicktime.usefulapi.io/mcp`, then `codex mcp login clicktime`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ClickTime by UsefulAPI, URL https://clicktime.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ClickTime by UsefulAPI, URL https://clicktime.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clicktime.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ClickTime API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in ClickTime: sign in, open **My Preferences**, then the **Authentication Token** tab. The token acts with your own permissions (a Manager or Admin token also unlocks company reports and users). Your token is used only to call the ClickTime API on your behalf; it is never shown to anyone.

## Example requests

- How many hours did I log last week, and on which jobs?
- Log 2 hours on the Website Redesign job for today with the comment 'client call'.
- Which timesheets of mine are still open or rejected?
- Show total hours and billings per job for October (manager or admin token).

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ClickTime server only.

## Tools (32)

### Read only (21)

- `clicktime_get_me`: Get my user. The ClickTime user this API token belongs to: id, name, email, security level (Standard, Manager, Admin), division, default task, approvers and timesheet preferences. The API token itself is never returned.
- `clicktime_get_company`: Get company settings. Company configuration: name, currency, week start, timesheet model, how the company names jobs/clients/tasks, restriction methods, and which optional modules are on (Expenses, TimeOffAccruals, SubJob phases). Call this first before using expense, time-off-request or phase tools.
- `clicktime_list_jobs`: List jobs (projects). List the jobs (projects) the token's user can log time to, by name, with job number, client, dates and active state. Use the ids to log time or filter entries.
- `clicktime_get_job`: Get job. One job (project) by id: name, number, client, start/end dates, active state.
- `clicktime_list_clients`: List clients. List the clients the token's user can see, with client number, short name and active state.
- `clicktime_list_tasks`: List tasks. List the tasks (work categories) the token's user can log time against, with task code and active state. When the company restricts tasks per job, use clicktime\_list\_job\_task\_controls instead.
- `clicktime_list_job_task_controls`: List valid job and task pairs. The (job, task) combinations the user may log time on. Only valid when the company's TaskRestrictionMethod is 'byjob' (see clicktime\_get\_company); otherwise ClickTime answers 403. Active rows only unless filtered.
- `clicktime_list_job_phases`: List job phases. The phases (sub-jobs, level 1) defined on a job. Needs the company's SubJob/phases module (see clicktime\_get\_company). Use the phase id when logging time on a phased job.
- `clicktime_list_time_entries`: List my time entries. List the token user's time entries, newest first: date, hours, job, task, comment, start/end time. Filter by one day (entry\_date), a date range (start\_date + end\_date), job or task. Only days with logged time appear. Add verbose to get job/client names and the billable flag.
- `clicktime_get_time_entry`: Get time entry. One of the user's time entries by id, with hours, comment, date, job, task, phase and custom fields.
- `clicktime_list_timesheets`: List my timesheets. List the user's timesheets (pay periods), newest first, with period dates, status (Open, Waiting, Approved, Rejected, Locked...), total hours and who submitted or approved.
- `clicktime_get_timesheet_by_date`: Get timesheet covering a date. The user's timesheet whose period contains a given day: period dates, status, day totals and the general actions (Submit, UndoSubmit...).
- `clicktime_list_timesheet_actions`: List actions available on my timesheet. The status actions the user can take right now on the timesheet covering a date (Submit, UndoSubmit...). Check this before clicktime\_submit\_timesheet.
- `clicktime_list_time_off_types`: List time off types and balances. The time off types the user can take (vacation, sick...) with CurrentBalance, accrual and whether approval is required. Use for balance questions.
- `clicktime_list_time_off`: List my time off. Time off the user has taken or booked, newest first: date, hours, type, notes. Not requests or balances.
- `clicktime_list_time_off_requests`: List my time off requests. The user's time off requests with status and dates. Needs the company's TimeOffAccruals module (see clicktime\_get\_company).
- `clicktime_list_expense_sheets`: List my expense sheets. The user's expense sheets with status, total and reimbursable amount, paid flag. Needs the company's Expenses module (see clicktime\_get\_company).
- `clicktime_list_expense_items`: List my expense items. The user's expense items: date, type, amount, description, job, billable flag, sheet. Receipt images are not fetched. Needs the Expenses module.
- `clicktime_list_users`: List users. List people in the company with name, email, security level, division, approvers and active state. Needs a Manager or Admin token (others get 403). Cost and billing rates are included for Admins.
- `clicktime_time_report`: Time report (company-wide). Company-wide time entries (what the Time report shows): date, user, job, client, task, hours, billable flag, rates. Filter by date range, user, job, client, task, division or billable. Needs an Admin, or a Manager allowed to run company reports. Up to 2500 rows per page.
- `clicktime_time_summary`: Time summary (grouped). Hours, billable hours, billings and cost totals grouped by Job, Task, User, Month, Date or WorkType (several groupings combine, for example Job + User). Needs a Manager or Admin token. ClickTime requires at least one of job\_id, user\_id or task\_id as a filter.

### Changes data (7)

- `clicktime_create_time_entry`: Log time. WRITE: log a time entry on the token user's own timesheet. Needs job\_id and hours; task\_id falls back to the user's default task; date defaults to today. Creates a NEW entry each call (not idempotent) and fails on a locked or submitted timesheet. Confirm date, hours, job, task and comment with the user first.
- `clicktime_update_time_entry`: Update time entry. WRITE: change one of the user's own time entries (hours, comment, job, task, start/end time, break). Only the fields you pass change; the date cannot be changed. Overwrites the previous values; a locked timesheet rejects it. Show the current and new values to the user first.
- `clicktime_submit_timesheet`: Submit or recall my timesheet. WRITE: submit the user's timesheet covering a date for approval (action Submit), or recall it (UndoSubmit). Submitting locks the entries and notifies the approver; confirm with the user first. Check the available actions with clicktime\_list\_timesheet\_actions first.
- `clicktime_create_client`: Create client. WRITE: create a client. Needs an Admin, or a Manager allowed to add clients. Creates a NEW client each call (not idempotent); check clicktime\_list\_clients first to avoid duplicates.
- `clicktime_create_job`: Create job. WRITE: create a job (project) under a client. Needs an Admin, or a Manager allowed to add jobs. Creates a NEW job each call (not idempotent); check clicktime\_list\_jobs first to avoid duplicates.
- `clicktime_create_time_off`: Log time off. WRITE: book time off for the token user (vacation, sick...) on one day. The type must be active and must not need approval; the tool checks this first (GET /Me/TimeOffTypes/{id}) and refuses other types. Creates a NEW entry each call (not idempotent); check clicktime\_list\_time\_off for that day first. Confirm the type, date, hours and notes with the user first.
- `clicktime_create_time_off_for_user`: Log time off for a user. WRITE: book time off for ANOTHER user on one day (not the token user; use clicktime\_create\_time\_off for your own). Needs an Admin, or a Manager with the Override timesheets permission. The type must be active and must not need approval. Creates a NEW entry each call (not idempotent); check that user's time off in ClickTime first. Ask the user before calling it.

### Your UsefulAPI plan (4)

- `clicktime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clicktime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ClickTime tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clicktime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ClickTime (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clicktime_cancel_subscription`: Cancel the paid plan. Cancel every paid ClickTime subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clicktime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ClickTime in Claude or ChatGPT?

Review last week's logged hours. Log time on a job. Correct a time entry. Submit a timesheet for approval. Summarize company hours per job. Check time off balances. See [what you can do](https://usefulapi.io/clicktime/#uses) for the details.

### Is this an official ClickTime product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ClickTime. The server calls the ClickTime API with your own ClickTime access, so it sees only the data that your account can see.

### How do I connect ClickTime to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ClickTime by UsefulAPI** and the URL `https://clicktime.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ClickTime API token**. Then turn on **ClickTime by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clicktime https://clicktime.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clicktime/#connect).

### How do I connect ClickTime to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ClickTime by UsefulAPI** and the URL `https://clicktime.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ClickTime API token**. Then install **ClickTime by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ClickTime MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ClickTime API token**. See [Before you connect](https://usefulapi.io/clicktime/#setup) for where to find it.

### Do I put my ClickTime key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ClickTime API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ClickTime credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ClickTime API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ClickTime.

### Can the AI change my ClickTime data?

Yes, if you approve it. 7 of the 28 ClickTime tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clicktime_usage_status` is free). They do not change the limits of the ClickTime API, which still apply. Each subscription covers this ClickTime server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clicktime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clicktime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clicktime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ClickTime tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clicktime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ClickTime MCP server page](https://usefulapi.io/clicktime/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
