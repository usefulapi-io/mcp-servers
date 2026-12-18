# WebClock MCP server

> Read employees, time clock, timesheets, time off, schedules and payroll data in WebClock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WebClock).

- Server URL: https://webclock.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/webclock/

## Connect WebClock to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WebClock by UsefulAPI, URL https://webclock.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WebClock%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwebclock.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http webclock https://webclock.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install webclock@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WebClock by UsefulAPI' https://webclock.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add webclock --url https://webclock.usefulapi.io/mcp`, then `codex mcp login webclock`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WebClock by UsefulAPI, URL https://webclock.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WebClock by UsefulAPI, URL https://webclock.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://webclock.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WebClock Client ID**, **WebClock API username** and **WebClock API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Ask WebClock Support for API access with an active WebClock account. Your credentials are used only to call the WebClock API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Who is clocked in right now, and who is out?
- Show the timesheet data for the pay period from 11/01/2026 to 11/14/2026.
- Which punches were dropped with an open-shift error this week?
- List the employees whose accrual balance is below 8 hours.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WebClock server only.

## Tools (20)

### Read only (16)

- `webclock_list_employees`: List employees. List all employees defined in WebClock, active and terminated, with pay group, department, pay type and hire/term dates.
- `webclock_get_time_clock`: Get time-clock records. Return time-clock records (punch times, rounded times, hours, approvals) for a date range. Dates are MM/DD/YYYY.
- `webclock_get_timesheets`: Get timesheet data. Return timesheet records for a date range: hours by pay code, client, task and shift, with lock and approval status. Dates are MM/DD/YYYY.
- `webclock_get_time_off_requests`: Get time-off requests. Return time-off requests in a date range, optionally filtered by status or employee ID. Dates are MM/DD/YYYY.
- `webclock_get_time_off_requests_admin`: Get time-off requests (admin fields). Return all time-off records in a date range, including administrative fields such as create date and last updated by. Dates end with a time: MM/DD/YYYY HH:MM:SS AM/PM.
- `webclock_whos_in_out`: Who is in or out. Return the current in/out status of employees: last in, last out, current status (1 in, 2 out), activity and time-off flag.
- `webclock_get_license`: Get license usage. Return the license count and the number of active users for the WebClock client.
- `webclock_get_time_summary`: Get time totals. Return summed time totals across a date range, optionally per week or month and grouped by department. The end date ends with a time.
- `webclock_get_schedules`: Get schedules. Return employee schedule records for a date range, with optional filters by employee, pay group or department. Dates are YYYY-MM-DD.
- `webclock_get_anomalies`: Get shift anomalies. Return shift anomalies such as missing punches for a date range. The end date ends with a time.
- `webclock_get_hr_certifications`: Get HR certifications. Return HR certifications and class history for employees: class, institution, credits, completion date and cost.
- `webclock_get_accrual_balances`: Get accrual balances. Return the current accrual balances by employee and accrual type.
- `webclock_get_payroll_data`: Get payroll data. Return payroll-ready records for one pay group over a date range: units, rates, pay codes and PTO balance. Dates are MM/DD/YYYY.
- `webclock_list_locations`: List work locations. Return the configured work-location list for the client, with sub-locations and descriptions.
- `webclock_list_tasks`: List tasks. Return the configured task list for the client, with sub-tasks and effective dates.
- `webclock_list_job_functions`: List job functions. Return the HR job-function definitions for the client.

### Your UsefulAPI plan (4)

- `webclock_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `webclock_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WebClock tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `webclock_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WebClock (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `webclock_cancel_subscription`: Cancel the paid plan. Cancel every paid WebClock subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run webclock\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WebClock in Claude or ChatGPT?

See who is in and who is out now. Review timesheets for a pay period. Find shifts with missing punches. Check accrual balances and time-off requests. Prepare payroll-ready data for one pay group. See [what you can do](https://usefulapi.io/webclock/#uses) for the details.

### Is this an official WebClock product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WebClock. The server calls the WebClock API with your own WebClock access, so it sees only the data that your account can see.

### How do I connect WebClock to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WebClock by UsefulAPI** and the URL `https://webclock.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **WebClock Client ID**, **WebClock API username** and **WebClock API password**. Then turn on **WebClock by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http webclock https://webclock.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/webclock/#connect).

### How do I connect WebClock to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WebClock by UsefulAPI** and the URL `https://webclock.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **WebClock Client ID**, **WebClock API username** and **WebClock API password**. Then install **WebClock by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WebClock MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **WebClock Client ID**, **WebClock API username** and **WebClock API password**. See [Before you connect](https://usefulapi.io/webclock/#setup) for where to find them.

### Do I put my WebClock key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WebClock Client ID**, **WebClock API username** and **WebClock API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WebClock credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WebClock API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WebClock.

### Can the AI change my WebClock data?

All 16 WebClock tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`webclock_usage_status` is free). They do not change the limits of the WebClock API, which still apply. Each subscription covers this WebClock server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `webclock_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `webclock_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `webclock_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WebClock tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `webclock_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WebClock MCP server page](https://usefulapi.io/webclock/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
