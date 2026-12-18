# Just-In MCP server

> Read employees, attendance, leave, shifts and timesheets; create leave and draft shifts in Just-In. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Just-In).

- Server URL: https://just-in.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/just-in/

## Connect Just-In to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Just-In by UsefulAPI, URL https://just-in.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Just-In%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjust-in.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http just-in https://just-in.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install just-in@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Just-In by UsefulAPI' https://just-in.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add just-in --url https://just-in.usefulapi.io/mcp`, then `codex mcp login just-in`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Just-In by UsefulAPI, URL https://just-in.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Just-In by UsefulAPI, URL https://just-in.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://just-in.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Just-In API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Just-In → **Company Settings → API Tokens**. Choose only the abilities you need. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who is on the shift roster for next Tuesday, and which shifts are still open?
- List the leave requests waiting for approval this month.
- Show each employee's computed hours for last month.
- Create a draft evening shift at the main site for two employees.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Just-In server only.

## Tools (20)

### Read only (13)

- `justin_get_account`: Check the API token. Confirm the API token works. Returns the company it belongs to, its abilities, expiry, whether an IP allowlist is active, and the client IP as Just-In sees it. No business data.
- `justin_list_employees`: List employees. List employees of the company, with department and branch. Supports incremental sync with updated\_since.
- `justin_get_employee`: Get an employee. Get one employee by Just-In id.
- `justin_list_attendance`: List attendance records. List attendance records (one working day per employee) between two dates, with optional employee, department, branch and status filters.
- `justin_get_attendance_record`: Get an attendance record. Get one attendance record by id.
- `justin_list_leave_requests`: List leave requests. List leave and absence requests for one month. approval\_status: open, signed\_by\_employee or approved.
- `justin_get_leave_request`: Get a leave request. Get one leave or absence request by id.
- `justin_list_schedule_shifts`: List scheduled shifts. List the shift roster between two dates (default: today to today + 28 days, max 93 days). Includes drafts; check the published flag. Needs the Work Scheduling plan feature.
- `justin_get_schedule_shift`: Get a scheduled shift. Get one scheduled shift by id, with its assignees.
- `justin_list_sites`: List sites. List the company's work sites, used for shift locations.
- `justin_list_departments`: List departments. List the company's departments.
- `justin_list_branches`: List branches. List the company's branches.
- `justin_get_timesheets`: Get monthly timesheets. Get computed monthly hours per employee (100%, 125%, 150%, 200%, night shifts), absence days and the report's approval status. No pay amounts. Pull a month once its status is approved.

### Changes data (3)

- `justin_create_leave_request`: Create a leave request. Create a leave or absence request for an employee. It stays pending for a manager to approve in Just-In; it is never auto-approved by this tool. Needs the leave:write ability.
- `justin_resolve_leave_requests`: Approve or reject leave requests. Approve or reject up to 100 leave requests in one call. Approved leave becomes an absence day in the timesheet. Needs the leave:write ability.
- `justin_create_schedule_shift`: Create a draft shift. Create a one-off shift as a draft. Staff do not see a draft until someone publishes it in Just-In; this tool never publishes. Needs the schedule:write ability and the Work Scheduling feature.

### Your UsefulAPI plan (4)

- `justin_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `justin_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Just-In tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `justin_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Just-In (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `justin_cancel_subscription`: Cancel the paid plan. Cancel every paid Just-In subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run justin\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Just-In in Claude or ChatGPT?

Check the shift roster for the coming weeks. Review leave requests for one month. Approve or reject a batch of leave requests. Check computed monthly hours per employee. Review attendance for one department. Draft an evening shift at a site. See [what you can do](https://usefulapi.io/just-in/#uses) for the details.

### Is this an official Just-In product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Just-In. The server calls the Just-In API with your own Just-In access, so it sees only the data that your account can see.

### How do I connect Just-In to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Just-In by UsefulAPI** and the URL `https://just-in.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Just-In API token**. Then turn on **Just-In by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http just-in https://just-in.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/just-in/#connect).

### How do I connect Just-In to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Just-In by UsefulAPI** and the URL `https://just-in.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Just-In API token**. Then install **Just-In by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Just-In MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Just-In API token**. See [Before you connect](https://usefulapi.io/just-in/#setup) for where to find it.

### Do I put my Just-In key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Just-In API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Just-In credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Just-In API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Just-In.

### Can the AI change my Just-In data?

Yes, if you approve it. 3 of the 16 Just-In tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`justin_usage_status` is free). They do not change the limits of the Just-In API, which still apply. Each subscription covers this Just-In server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `justin_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `justin_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `justin_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Just-In tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `justin_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Just-In MCP server page](https://usefulapi.io/just-in/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
