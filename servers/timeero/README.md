# Timeero MCP server

> Read timesheets, schedules and jobs; clock users in or out and approve timesheets in Timeero. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Timeero).

- Server URL: https://timeero.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/timeero/

## Connect Timeero to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Timeero by UsefulAPI, URL https://timeero.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Timeero%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftimeero.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http timeero https://timeero.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install timeero@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Timeero by UsefulAPI' https://timeero.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add timeero --url https://timeero.usefulapi.io/mcp`, then `codex mcp login timeero`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Timeero by UsefulAPI, URL https://timeero.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Timeero by UsefulAPI, URL https://timeero.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://timeero.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Timeero Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Timeero → **Integrations → Public API → Configuration**. The key has **administrator** access to your company data: revoke it there if you stop using this server. It is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Who is clocked in right now, and to which job?
- List last week's timesheets for the Riverside job and show the total hours per employee.
- Which timesheets from yesterday are still unapproved?
- Show next week's published schedule for the Maintenance group.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Timeero server only.

## Tools (22)

### Read only (14)

- `timeero_list_users`: List users. List employees (users) with role, active status, pay settings and custom fields. Filter by search text, role (1 Admin, 2 Manager, 3 Employee), group or active status.
- `timeero_get_user`: Get a user. Get one user by id, including role, active status and custom fields.
- `timeero_list_groups`: List groups. List the groups (teams) of the company, optionally filtered by name.
- `timeero_list_jobs`: List jobs. List jobs (projects or sites) with their status. Filter by name or active status.
- `timeero_get_job`: Get a job. Get one job by id, including its geofence settings and custom fields.
- `timeero_list_tasks`: List tasks. List tasks, optionally for one job. Filter by name or active status.
- `timeero_list_timesheets`: List timesheets. List timesheet entries (clock-in to clock-out records). Filter by user, group, job, approval status or a date range.
- `timeero_get_timesheet`: Get a timesheet. Get one timesheet entry by id, with clock times, breaks, mileage and approval state.
- `timeero_get_timesheet_locations`: Get timesheet GPS locations. Get the GPS points recorded for one timesheet.
- `timeero_list_working_users`: List users working now. List the users who are clocked in right now, with their job and location.
- `timeero_list_breaks`: List breaks. List timesheet breaks, optionally only the given break ids.
- `timeero_list_time_offs`: List time off. List time-off entries that start within a date range, optionally for one user.
- `timeero_list_schedules`: List schedules. List planned shifts (schedules) in a date range, optionally for one job, employee or status (draft or published).
- `timeero_get_schedule`: Get a schedule. Get one schedule (planned shift) by id.

### Changes data (4)

- `timeero_clock_in`: Clock a user in. WRITE: start a timesheet for a user now or at a given time. Creates a live time record that payroll can use. Some companies require job\_id.
- `timeero_clock_out`: Clock a user out. WRITE: end the user's open timesheet at a given time. The clock-out time must be later than the clock-in time.
- `timeero_approve_timesheets`: Approve timesheets. WRITE: approve one or more timesheets by id. Approved time is locked for payroll. Reversible with timeero\_unapprove\_timesheets.
- `timeero_unapprove_timesheets`: Unapprove timesheets. WRITE: remove the approval from one or more timesheets by id, so they can be edited again.

### Your UsefulAPI plan (4)

- `timeero_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `timeero_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Timeero tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `timeero_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Timeero (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `timeero_cancel_subscription`: Cancel the paid plan. Cancel every paid Timeero subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run timeero\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Timeero in Claude or ChatGPT?

See who is working now. Review timesheets and breaks. Check GPS points of a timesheet. Read the planned schedule. Clock users in or out. Approve or unapprove timesheets. See [what you can do](https://usefulapi.io/timeero/#uses) for the details.

### Is this an official Timeero product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Timeero. The server calls the Timeero API with your own Timeero access, so it sees only the data that your account can see.

### How do I connect Timeero to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Timeero by UsefulAPI** and the URL `https://timeero.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Timeero Public API key**. Then turn on **Timeero by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http timeero https://timeero.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/timeero/#connect).

### How do I connect Timeero to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Timeero by UsefulAPI** and the URL `https://timeero.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Timeero Public API key**. Then install **Timeero by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Timeero MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Timeero Public API key**. See [Before you connect](https://usefulapi.io/timeero/#setup) for where to find it.

### Do I put my Timeero key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Timeero Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Timeero credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Timeero API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Timeero.

### Can the AI change my Timeero data?

Yes, if you approve it. 4 of the 18 Timeero tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`timeero_usage_status` is free). They do not change the limits of the Timeero API, which still apply. Each subscription covers this Timeero server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `timeero_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `timeero_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `timeero_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Timeero tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `timeero_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Timeero MCP server page](https://usefulapi.io/timeero/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
