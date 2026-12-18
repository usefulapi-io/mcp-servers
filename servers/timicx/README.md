# Timicx MCP server

> Read, book, change and delete time entries and run live timers in Timicx. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Timicx).

- Server URL: https://timicx.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/timicx/

## Connect Timicx to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Timicx by UsefulAPI, URL https://timicx.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Timicx%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftimicx.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http timicx https://timicx.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install timicx@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Timicx by UsefulAPI' https://timicx.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add timicx --url https://timicx.usefulapi.io/mcp`, then `codex mcp login timicx`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Timicx by UsefulAPI, URL https://timicx.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Timicx by UsefulAPI, URL https://timicx.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://timicx.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Timicx subdomain**, **Timicx user name** and **Timicx password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before `.timicx.net` in the address of your Timicx system (for example `acme` for `https://**acme**.timicx.net`). Use the user name and password of the employee you sign in with in the Timicx web app. Timicx has no separate API key; the same login is used for the API. Your login is stored encrypted and used only to call the Timicx API on your behalf; it is never shown to anyone.

## Example requests

- Which projects did our team book time on this week, and how many hours each?
- Start a live timer on the Onboarding project for task Development.
- Who is currently running a timer, and on which project?
- Book 1.5 hours on the Website project for yesterday, with a comment.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Timicx server only.

## Tools (20)

### Read only (9)

- `timicx_list_time_entries`: List time entries. List time bookings (project\_time) with date, employee, project, task, duration in seconds, status and billable flag. Filter by date range, employee, project, task or status.
- `timicx_get_time_entry`: Get a time entry. Get one time booking by id, with employee, project, task, duration, begin and end.
- `timicx_list_running_timers`: List running timers. List the live timers that are running or paused right now.
- `timicx_list_employees`: List employees. List the employees of the Timicx system (user name, full name, employee number, enabled flag). Timicx API: GET /ws/2.0/employees.json. Some employee logins may not see the full list.
- `timicx_get_employee`: Get an employee. Get one employee by id, with groups, email, employee number and standard hourly rate.
- `timicx_list_projects`: List projects. List projects with name, description, active flag and parent. Use top\_level\_only for the projects at the top of the tree.
- `timicx_get_project`: Get a project. Get one project by id, with its parent, children, estimated time and estimated completion date.
- `timicx_list_tasks`: List tasks. List the tasks (activities) that time can be booked on, with billable flag and rate.
- `timicx_get_task`: Get a task. Get one task by id, with its billable flag, group restriction and external rate.

### Changes data (7)

- `timicx_create_time_entry`: Create a time entry. Book time: a finished time entry with date, task and duration in seconds (optional project, employee, begin, end, billable, comment). Writes a new booking.
- `timicx_update_time_entry`: Update a time entry. Change fields of a time entry. Only the given fields change: the tool reads the booking first and sends all writable fields back. At least one field is needed. Timicx API: GET then PUT /ws/2.0/project\_time/{id}.json.
- `timicx_start_timer`: Start a live timer. Start a live timer (like a stopwatch) for the logged-in employee. Optional project, task and comment.
- `timicx_pause_timer`: Pause a live timer. Pause a running live timer. Optional comment.
- `timicx_resume_timer`: Resume a live timer. Resume a paused live timer. Optional comment.
- `timicx_finish_timer`: Finish a live timer. Finish a live timer and keep its time as a booking. Optional comment.
- `timicx_delete_time_entry`: Delete a time entry. Delete a time booking. A running or paused live timer is cancelled the same way. This cannot be undone.

### Your UsefulAPI plan (4)

- `timicx_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `timicx_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Timicx tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `timicx_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Timicx (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `timicx_cancel_subscription`: Cancel the paid plan. Cancel every paid Timicx subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run timicx\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Timicx in Claude or ChatGPT?

Book finished time on a project. Run a live timer for a piece of work. Review the hours booked in a date range. See who runs a timer right now. Correct or delete a wrong booking. See [what you can do](https://usefulapi.io/timicx/#uses) for the details.

### Is this an official Timicx product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Timicx. The server calls the Timicx API with your own Timicx access, so it sees only the data that your account can see.

### How do I connect Timicx to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Timicx by UsefulAPI** and the URL `https://timicx.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Timicx subdomain**, **Timicx user name** and **Timicx password**. Then turn on **Timicx by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http timicx https://timicx.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/timicx/#connect).

### How do I connect Timicx to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Timicx by UsefulAPI** and the URL `https://timicx.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Timicx subdomain**, **Timicx user name** and **Timicx password**. Then install **Timicx by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Timicx MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Timicx subdomain**, **Timicx user name** and **Timicx password**. See [Before you connect](https://usefulapi.io/timicx/#setup) for where to find them.

### Do I put my Timicx key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Timicx subdomain**, **Timicx user name** and **Timicx password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Timicx credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Timicx API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Timicx.

### Can the AI change my Timicx data?

Yes, if you approve it. 7 of the 16 Timicx tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`timicx_usage_status` is free). They do not change the limits of the Timicx API, which still apply. Each subscription covers this Timicx server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `timicx_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `timicx_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `timicx_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Timicx tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `timicx_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Timicx MCP server page](https://usefulapi.io/timicx/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
