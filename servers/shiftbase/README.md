# Shiftbase MCP server

> Read Shiftbase rosters, timesheets, absences and availability; schedule shifts and review absences. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shiftbase).

- Server URL: https://shiftbase.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shiftbase/

## Connect Shiftbase to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shiftbase by UsefulAPI, URL https://shiftbase.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shiftbase%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshiftbase.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shiftbase https://shiftbase.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shiftbase@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shiftbase by UsefulAPI' https://shiftbase.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shiftbase --url https://shiftbase.usefulapi.io/mcp`, then `codex mcp login shiftbase`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shiftbase by UsefulAPI, URL https://shiftbase.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shiftbase by UsefulAPI, URL https://shiftbase.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shiftbase.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shiftbase API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Shiftbase → **Settings → App center → Public API → Add**. The open API needs the **App Center Plus** add-on. Your key is used only to call the Shiftbase API on your behalf; it is never shown to anyone.

## Example requests

- Who is scheduled to work next week, by team?
- Which open shifts can employees still pick up this week?
- Who was absent last month and for how many days?
- What hours did each employee work last week according to timesheets?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Shiftbase server only.

## Tools (26)

### Read only (18)

- `shiftbase_get_account`: Get account. The Shiftbase account this API key belongs to: company, country, time zone, working-day start/end, plan facts.
- `shiftbase_list_users`: List employees. List employees (users) with their teams and departments, contact details, employee number, start/end dates and plus-min hours balance. Use it to map user ids in schedules, timesheets and absences to names. Identity, bank and birth data are never returned.
- `shiftbase_get_user`: Get employee. One employee by user id or email address, with teams and departments.
- `shiftbase_list_departments`: List departments. List departments (sites/branches that own teams, shifts and schedules) with address and timesheet/clocking settings.
- `shiftbase_list_teams`: List teams. List teams (the rows of the schedule within a department), optionally for one department.
- `shiftbase_list_locations`: List locations. List active locations (addresses that group departments).
- `shiftbase_list_shift_types`: List shift types. List shift types (the templates a scheduled shift uses: name, short name, default start/end time and break), optionally for one department. Their ids are the shift\_id for shiftbase\_create\_roster.
- `shiftbase_list_rosters`: List scheduled shifts. List the schedule (rosters = shifts assigned to employees) for a date range of at most 62 days: date, start/end time, break, employee, team, shift type, department, published state, hours and cost. Each item's occurrence\_id identifies it for shiftbase\_get\_roster and shiftbase\_update\_roster.
- `shiftbase_get_roster`: Get scheduled shift. One scheduled shift by its occurrence\_id, with the employee, shift type, team and who created/changed it.
- `shiftbase_list_open_shifts`: List open shifts. List open (unassigned) shifts that employees can pick up, for a date range of at most 62 days (default: today). Needs the Basic plan or higher.
- `shiftbase_get_availability`: Get employee availability. Employee availability (available / unavailable, all day or from a time) for a date range of at most 62 days, from Shiftbase's availability report. Needs the Basic plan and the "View reports" permission. POST /reports/availability (export json; reads only).
- `shiftbase_list_timesheets`: List timesheets. List timesheets (worked hours: clock in/out, breaks, total, status Approved/Declined/Pending, wage and surcharges) for a date range of at most 62 days.
- `shiftbase_get_timesheet`: Get timesheet. One timesheet by id, with its clocked breaks.
- `shiftbase_list_clocked_in`: List clocked-in employees. Who is clocked in right now: employee, since when, their scheduled shift, team, department and location.
- `shiftbase_list_absences`: List absences. List absences (leave, sick leave, other time off) overlapping a date range of at most 366 days: employee, absence type, start/end date, hours or days, status Approved/Declined/Pending and who reviewed it. Needs the Basic plan.
- `shiftbase_get_absence`: Get absence. One absence by id, with the per-day hours and who reviewed it.
- `shiftbase_list_absence_types`: List absence types. List absence types (e.g. Holiday, Sick, Unpaid leave): name, unit (hours or days), whether it costs leave hours, colour. Their ids are the absence\_type\_id for absences.
- `shiftbase_get_expected_absence_hours`: Get expected absence hours. How many hours an absence would cost for an employee, per day and in total (from the schedule or the contract, per the absence policy), for a period of at most 366 days. Changes nothing.

### Changes data (4)

- `shiftbase_create_roster`: Schedule a shift. WRITE: put one employee on the schedule for one date (a single, non-recurring shift) in a team, with a shift type, start/end time and break. The employee is notified only when notify is true.
- `shiftbase_update_roster`: Change a scheduled shift. WRITE: change a scheduled shift: move it to another date, time, employee, team or shift type, or change its break or note. Reads the shift first and sends it back with your changes. For a recurring shift, scope says what changes: "occurrence" (this date only), "sequence" (this date and all later ones) or "original" (the whole series; also the right scope for a non-recurring shift).
- `shiftbase_request_absence`: Request an absence. WRITE: add an absence (leave/time-off request) for an employee. By default it is a Pending request for a manager to review; status Approved books it directly (needs the approve-absence permission). The hours per day come from Shiftbase's own expected-hours calculation (the same as shiftbase\_get\_expected\_absence\_hours). Needs the Basic plan.
- `shiftbase_review_absence`: Approve or decline an absence. WRITE: approve or decline an absence request. Reads the absence first and sends it back unchanged except for the status (needs the approve-absence permission).

### Your UsefulAPI plan (4)

- `shiftbase_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shiftbase_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shiftbase tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shiftbase_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shiftbase (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shiftbase_cancel_subscription`: Cancel the paid plan. Cancel every paid Shiftbase subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shiftbase\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shiftbase in Claude or ChatGPT?

See who is scheduled to work, by team and date. Find open shifts and employee availability. Check worked hours and who is clocked in. Summarize absences for a period. Schedule a shift or change an existing one. Request an absence, or approve or decline one. See [what you can do](https://usefulapi.io/shiftbase/#uses) for the details.

### Is this an official Shiftbase product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shiftbase. The server calls the Shiftbase API with your own Shiftbase access, so it sees only the data that your account can see.

### How do I connect Shiftbase to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shiftbase by UsefulAPI** and the URL `https://shiftbase.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shiftbase API key**. Then turn on **Shiftbase by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shiftbase https://shiftbase.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shiftbase/#connect).

### How do I connect Shiftbase to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shiftbase by UsefulAPI** and the URL `https://shiftbase.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shiftbase API key**. Then install **Shiftbase by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shiftbase MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shiftbase API key**. See [Before you connect](https://usefulapi.io/shiftbase/#setup) for where to find it.

### Do I put my Shiftbase key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shiftbase API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shiftbase credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shiftbase API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shiftbase.

### Can the AI change my Shiftbase data?

Yes, if you approve it. 4 of the 22 Shiftbase tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shiftbase_usage_status` is free). They do not change the limits of the Shiftbase API, which still apply. Each subscription covers this Shiftbase server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shiftbase_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shiftbase_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shiftbase_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shiftbase tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shiftbase_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shiftbase MCP server page](https://usefulapi.io/shiftbase/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
