# Homebase MCP server

> Read Homebase locations, employees, shifts, timecards, labor costs and time clock status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Homebase).

- Server URL: https://homebase.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/homebase/

## Connect Homebase to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Homebase by UsefulAPI, URL https://homebase.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Homebase%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhomebase.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http homebase https://homebase.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install homebase@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Homebase by UsefulAPI' https://homebase.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add homebase --url https://homebase.usefulapi.io/mcp`, then `codex mcp login homebase`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Homebase by UsefulAPI, URL https://homebase.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Homebase by UsefulAPI, URL https://homebase.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://homebase.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Homebase API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Request a key in Homebase → **Settings → API** (app.joinhomebase.com/settings/api). Homebase must approve the request before the key shows on that page. The key is read only. Your key is used only to call the Homebase API on your behalf; it is never shown to anyone.

## Example requests

- Who is scheduled to work at my main location this week?
- What was my total labor cost last week at my main location, by day?
- Who is clocked in right now at my store?
- Show total hours worked by each employee last week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Homebase server only.

## Tools (20)

### Read only (16)

- `homebase_get_company`: Get company. The Homebase company this API key belongs to: name, owner (id, name, email, phone) and created/updated times.
- `homebase_list_locations`: List locations. List the locations (stores or sites) of the account with uuid, name, address, phone, website and time zone. The uuid is the id every other Homebase tool needs.
- `homebase_get_location`: Get location. One location by uuid: name, address, phone, website, time zone and POS merchant id.
- `homebase_get_location_plan`: Get location plan. The Homebase subscription plan of a location: plan number, price, last update and trial state.
- `homebase_list_employees`: List employees. List the employees of a location with contact details and their job: level, default role, additional roles, wage type and rate, payroll id and archive date. The time-clock PIN is never returned.
- `homebase_get_employee`: Get employee. One employee of a location by user id, with contact details and job (role, wage type and rate, payroll id). The id is the job's user id from homebase\_list\_employees.
- `homebase_list_shifts`: List shifts. List the scheduled shifts of a location in a date range: employee, role, department, start and end, published/open state, wage rate and scheduled labor hours (regular, overtime). Filter open shifts only.
- `homebase_get_shift`: Get shift. One shift of a location by id, with its labor data and optional note.
- `homebase_list_deleted_shifts`: List deleted shifts. The ids of shifts deleted in a date range at a location, with their start, end and deletion time. Use it to keep a copy of the schedule in sync.
- `homebase_list_timecards`: List timecards. List the timecards (worked time) of a location in a date range: employee, role, clock in and out, breaks, hours, labor cost, tips and approval state. Time-off hours are always 0 on timecards; use homebase\_get\_labor\_by\_employee for totals with time off.
- `homebase_get_timecard`: Get timecard. One timecard of a location by id: clock in and out, breaks, labor hours and cost, tips, approval state.
- `homebase_list_deleted_timecards`: List deleted timecards. The ids of timecards deleted in a date range at a location, with clock in, clock out and deletion time. Use it to keep a copy of the timecards in sync.
- `homebase_get_labor`: Get labor report. Aggregate labor for a location in a date range, grouped by day or by hour: regular, overtime and paid hours, labor cost, tips, breaks and time off.
- `homebase_get_labor_by_role`: Get labor report by role. Aggregate labor (hours, cost, tips, overtime) for a location in a date range, grouped by role.
- `homebase_get_labor_by_employee`: Get labor report by employee. Aggregate labor (hours, cost, wage rate, tips, overtime, time off) for a location in a date range, grouped by employee. Use it for payroll totals.
- `homebase_get_timeclock_status`: Get time clock status. The current time-clock state of one job (employee at a location): clocked\_in, on\_break or clocked\_out, the current shift, the shifts that can be clocked into and the breaks that can be started. The job id is the `job.id` of an employee from homebase\_list\_employees.

### Your UsefulAPI plan (4)

- `homebase_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `homebase_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Homebase tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `homebase_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Homebase (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `homebase_cancel_subscription`: Cancel the paid plan. Cancel every paid Homebase subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run homebase\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Homebase in Claude or ChatGPT?

See who is scheduled to work. Check labor cost by day, role or employee. Review timecards before payroll. Check if an employee is clocked in. Look up employees, roles and wage rates. Find shifts and timecards that were deleted. See [what you can do](https://usefulapi.io/homebase/#uses) for the details.

### Is this an official Homebase product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Homebase. The server calls the Homebase API with your own Homebase access, so it sees only the data that your account can see.

### How do I connect Homebase to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Homebase by UsefulAPI** and the URL `https://homebase.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Homebase API key**. Then turn on **Homebase by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http homebase https://homebase.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/homebase/#connect).

### How do I connect Homebase to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Homebase by UsefulAPI** and the URL `https://homebase.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Homebase API key**. Then install **Homebase by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Homebase MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Homebase API key**. See [Before you connect](https://usefulapi.io/homebase/#setup) for where to find it.

### Do I put my Homebase key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Homebase API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Homebase credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Homebase API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Homebase.

### Can the AI change my Homebase data?

All 16 Homebase tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`homebase_usage_status` is free). They do not change the limits of the Homebase API, which still apply. Each subscription covers this Homebase server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `homebase_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `homebase_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `homebase_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Homebase tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `homebase_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Homebase MCP server page](https://usefulapi.io/homebase/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
