# TeamGantt MCP server

> Read projects, schedules, tasks, timesheets and workload; create tasks and comments in TeamGantt. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TeamGantt).

- Server URL: https://teamgantt.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teamgantt/

## Connect TeamGantt to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TeamGantt by UsefulAPI, URL https://teamgantt.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TeamGantt%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteamgantt.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teamgantt https://teamgantt.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teamgantt@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TeamGantt by UsefulAPI' https://teamgantt.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teamgantt --url https://teamgantt.usefulapi.io/mcp`, then `codex mcp login teamgantt`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TeamGantt by UsefulAPI, URL https://teamgantt.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TeamGantt by UsefulAPI, URL https://teamgantt.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teamgantt.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TeamGantt app client id**, **TeamGantt app client secret** and **TeamGantt refresh token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

TeamGantt has no API key. Make a refresh token once: (1) in TeamGantt open **Configure API Access** (app.teamgantt.com/admin/app-clients) and create an app to get a client id and secret; (2) run the password grant described at support.teamgantt.com/article/153-authenticating-with-teamgantt on your own computer; (3) paste the client id, the client secret and the `refresh_token` from the answer here. Your password stays with you. The token is used only to call the TeamGantt API on your behalf.

## Example requests

- Which tasks in my active projects are overdue this week?
- Show the schedule of the Website Relaunch project with start and end dates.
- How loaded is each person on my team next month?
- Add a task 'Final review' to the Launch project, due next Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TeamGantt server only.

## Tools (18)

### Read only (12)

- `teamgantt_get_current_user`: Get the current user. Get the signed-in TeamGantt user: name, email, time zone, today's date and the companies (accounts) the user belongs to. Call this first to find company ids.
- `teamgantt_list_projects`: List projects. List the projects the user can see, pre-sorted starred first then by name. Default is Active projects, 100 per page.
- `teamgantt_get_project`: Get a project. Get one project: dates, status, chart days, permission, members (accesses) and teams.
- `teamgantt_get_project_schedule`: Get the groups and tasks of a project. Get the full schedule of a project: groups, subgroups and tasks (with dates, percent complete, assignments). Use is\_flat\_list for one flat array.
- `teamgantt_list_groups`: List groups of projects. List the groups and subgroups of one or more projects (useful to find a parent\_group\_id for a new task).
- `teamgantt_list_tasks`: List or search tasks. List tasks across projects, with filters: project, name search, date range, overdue, unassigned, resource. Active projects by default. To see one person's tasks for a day, pass user\_resource\_ids and the same start\_date and end\_date.
- `teamgantt_get_task`: Get a task. Get one task or milestone: dates, days, percent complete, estimated hours, assigned resources, dependencies and comment counts.
- `teamgantt_list_comments`: List comments and notes. List the comments and notes on a project, a group or a task.
- `teamgantt_list_company_users`: List company users. List the users of a company (account): names, emails, roles. Needs account holder or manager access.
- `teamgantt_list_resources`: List resources. List all resources of a company, split by type (company resources, project resources, users). Resources are the labels used to schedule tasks.
- `teamgantt_get_timesheets`: Get timesheets. Get the signed-in user's timesheet: tasks with tracked and estimated hours per day in a date range.
- `teamgantt_get_workload`: Get workload. See how busy people or resources are: scheduled work grouped by day, week, month or year.

### Changes data (2)

- `teamgantt_create_task`: Create a task. WRITE: create a new task or milestone in a project. It changes the customer's schedule and is not repeated automatically. Without parent\_group\_id the task goes in the last group.
- `teamgantt_create_comment`: Add a comment. WRITE: add a comment or a note to a project, group or task. People who are @mentioned may get an email. It is not repeated automatically.

### Your UsefulAPI plan (4)

- `teamgantt_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teamgantt_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TeamGantt tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teamgantt_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TeamGantt (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teamgantt_cancel_subscription`: Cancel the paid plan. Cancel every paid TeamGantt subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teamgantt\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TeamGantt in Claude or ChatGPT?

Get the schedule of a project. Find tasks by name. Check the workload of the team. Add a task to a project. Leave a comment on a task. See [what you can do](https://usefulapi.io/teamgantt/#uses) for the details.

### Is this an official TeamGantt product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TeamGantt. The server calls the TeamGantt API with your own TeamGantt access, so it sees only the data that your account can see.

### How do I connect TeamGantt to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TeamGantt by UsefulAPI** and the URL `https://teamgantt.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TeamGantt app client id**, **TeamGantt app client secret** and **TeamGantt refresh token**. Then turn on **TeamGantt by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teamgantt https://teamgantt.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teamgantt/#connect).

### How do I connect TeamGantt to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TeamGantt by UsefulAPI** and the URL `https://teamgantt.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TeamGantt app client id**, **TeamGantt app client secret** and **TeamGantt refresh token**. Then install **TeamGantt by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TeamGantt MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TeamGantt app client id**, **TeamGantt app client secret** and **TeamGantt refresh token**. See [Before you connect](https://usefulapi.io/teamgantt/#setup) for where to find them.

### Do I put my TeamGantt key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TeamGantt app client id**, **TeamGantt app client secret** and **TeamGantt refresh token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TeamGantt credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TeamGantt API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TeamGantt.

### Can the AI change my TeamGantt data?

Yes, if you approve it. 2 of the 14 TeamGantt tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teamgantt_usage_status` is free). They do not change the limits of the TeamGantt API, which still apply. Each subscription covers this TeamGantt server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teamgantt_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teamgantt_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teamgantt_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TeamGantt tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teamgantt_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TeamGantt MCP server page](https://usefulapi.io/teamgantt/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
