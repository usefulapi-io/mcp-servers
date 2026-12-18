# actiTIME MCP server

> Read time entries, leave and projects; log time, record leave and create projects in actiTIME. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by actiTIME).

- Server URL: https://actitime.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/actitime/

## Connect actiTIME to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name actiTIME by UsefulAPI, URL https://actitime.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=actiTIME%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Factitime.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http actitime https://actitime.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install actitime@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'actiTIME by UsefulAPI' https://actitime.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add actitime --url https://actitime.usefulapi.io/mcp`, then `codex mcp login actitime`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name actiTIME by UsefulAPI, URL https://actitime.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name actiTIME by UsefulAPI, URL https://actitime.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://actitime.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **actiTIME account**, **actiTIME username** and **actiTIME password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

actiTIME has no API key: its API takes a user's login and password (HTTP Basic). Create a **dedicated user** for this connection (actiTIME → Users) with only the permissions you want to give; it needs a **paid actiTIME Online plan** (the API is off on free and expired licenses). The account name is the part of your address after `online.actitime.com/`. Your login is stored encrypted and used only to call the actiTIME API on your behalf; it is never shown to anyone. Failed logins are limited by actiTIME: wait a minute before you retry.

## Example requests

- How many hours did I log this week, by project?
- Log 3 hours on task Website redesign for today.
- Who is on leave next week?
- Create a new project Mobile App for customer Acme.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this actiTIME server only.

## Tools (34)

### Read only (20)

- `actitime_get_info`: Get account settings. System settings of this actiTIME account: company name, custom names of the time-track levels (customer/project/task), currency and time format, which features are on (leave time, overtime, task workflow, types of work, departments, estimates) and the API limits. Call it first to learn how the account names things.
- `actitime_get_current_user`: Get current user. The actiTIME user this connection acts as: id, username, full name, email, department, hire date. Their permissions decide what every other tool can read or change.
- `actitime_list_users`: List users. List actiTIME users with id, username, full name, email, department, time zone group, hire and release dates and active state.
- `actitime_get_user`: Get user. One user by id: username, full name, email, department, time zone group, hire and release dates, active state.
- `actitime_get_user_schedule`: Get user schedule. A user's working schedule in minutes per day for a date range (default: the same day last month up to today). Needs the permission to see that user.
- `actitime_list_departments`: List departments. List user departments (groups) with id and name.
- `actitime_list_user_rates`: List cost of work rates. Cost of work rates per user: regular rate, overtime rate and leave rates by effective date. Sensitive cost data; needs the Manage Cost & Billing Data permission or similar.
- `actitime_list_customers`: List customers. List customers (the top level of the scope of work) with id, name, description, archived state and the actions this user may take.
- `actitime_get_customer`: Get customer. One customer by id.
- `actitime_list_projects`: List projects. List projects with id, name, customer, description and archived state.
- `actitime_get_project`: Get project. One project by id.
- `actitime_list_tasks`: List tasks. List tasks with id, name, customer, project, status (open/completed), workflow status, type of work, deadline and estimate (minutes).
- `actitime_get_task`: Get task. One task by id.
- `actitime_list_comments`: List comments. Comments left on a customer, a project or a task, with author and time.
- `actitime_list_types_of_work`: List types of work. List types of work (task categories) with id, name, billable flag and archived state.
- `actitime_list_workflow_statuses`: List workflow statuses. List task workflow statuses with id, name and group (open or completed).
- `actitime_list_leave_types`: List leave types. List leave types (vacation, sick day, ...) with id, name and archived state.
- `actitime_get_time_track`: Get time-track. Tracked working time per user and day for a date range, in minutes, with the task of each record. A user sees their own time, or the time of the users they may manage. When the reply has nextDateFrom, the page was cut: call again with date\_from = nextDateFrom.
- `actitime_get_time_track_entry`: Get one time-track entry. The time one user tracked for one task on one day (minutes) and its comment.
- `actitime_get_leave_time`: Get leave time. Leave time (vacation, sick days, ...) per user and day for a date range, in minutes. When the reply has nextDateFrom, call again with date\_from = nextDateFrom.

### Changes data (10)

- `actitime_set_time_track`: Set time-track entry. WRITE: set the time one user tracked for one task on one day to an exact number of minutes (replaces the old value), with an optional comment. time\_minutes = 0 DELETES the entry. Sent once, never retried. Needs permission to edit that user's time-track; locked or approved days are refused by actiTIME.
- `actitime_adjust_time_track`: Add or remove tracked time. WRITE: add or remove minutes on one time-track entry (one user, one task, one day) without knowing its current value. NOT idempotent: a repeat changes the time again. Sent once, never retried.
- `actitime_set_leave_time`: Set leave time. WRITE: set one user's leave time of one leave type on one day to an exact number of minutes (replaces the old value). leave\_minutes = 0 DELETES the record. Sent once, never retried.
- `actitime_adjust_leave_time`: Add or remove leave time. WRITE: add or remove minutes on one leave record (one user, one leave type, one day). NOT idempotent: a repeat changes the time again. Sent once, never retried.
- `actitime_create_customer`: Create customer. WRITE: create a customer. Not idempotent: a name that exists already is refused by actiTIME (HTTP 400). Sent once, never retried. Needs the Manage Scope of Work permission.
- `actitime_update_customer`: Update customer. WRITE: change a customer's name, description or archived state. Only the fields you pass change. Sent once, never retried.
- `actitime_create_project`: Create project. WRITE: create a project under a customer. Not idempotent. Sent once, never retried. Needs permission to create projects in that customer.
- `actitime_update_project`: Update project. WRITE: change a project's name, description or archived state, or move it to another customer (customer\_id). Only the fields you pass change. Sent once, never retried.
- `actitime_create_task`: Create task. WRITE: create a task in a project. Not idempotent. Sent once, never retried. Pass status OR workflow\_status\_id, not both. Needs permission to create tasks in that project.
- `actitime_update_task`: Update task. WRITE: change a task's name, description, status, workflow status, type of work, deadline or estimate, or move it to another project. Only the fields you pass change. Pass status OR workflow\_status\_id, not both. Sent once, never retried.

### Your UsefulAPI plan (4)

- `actitime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `actitime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the actiTIME tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `actitime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for actiTIME (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `actitime_cancel_subscription`: Cancel the paid plan. Cancel every paid actiTIME subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run actitime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with actiTIME in Claude or ChatGPT?

Summarize the hours logged for a period. Check who is on leave. Log or correct the time for a task. Create a project and a task for a customer. Review the team, departments and rates. See [what you can do](https://usefulapi.io/actitime/#uses) for the details.

### Is this an official actiTIME product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by actiTIME. The server calls the actiTIME API with your own actiTIME access, so it sees only the data that your account can see.

### How do I connect actiTIME to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **actiTIME by UsefulAPI** and the URL `https://actitime.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **actiTIME account**, **actiTIME username** and **actiTIME password**. Then turn on **actiTIME by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http actitime https://actitime.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/actitime/#connect).

### How do I connect actiTIME to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **actiTIME by UsefulAPI** and the URL `https://actitime.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **actiTIME account**, **actiTIME username** and **actiTIME password**. Then install **actiTIME by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted actiTIME MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **actiTIME account**, **actiTIME username** and **actiTIME password**. See [Before you connect](https://usefulapi.io/actitime/#setup) for where to find them.

### Do I put my actiTIME key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **actiTIME account**, **actiTIME username** and **actiTIME password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my actiTIME credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the actiTIME API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in actiTIME.

### Can the AI change my actiTIME data?

Yes, if you approve it. 10 of the 30 actiTIME tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`actitime_usage_status` is free). They do not change the limits of the actiTIME API, which still apply. Each subscription covers this actiTIME server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `actitime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `actitime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `actitime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a actiTIME tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `actitime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [actiTIME MCP server page](https://usefulapi.io/actitime/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
