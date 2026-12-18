# Deputy MCP server

> See rosters, timesheets, leave and staff in Deputy, and create shifts, leave and memos. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Deputy).

- Server URL: https://deputy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/deputy/

## Connect Deputy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Deputy by UsefulAPI, URL https://deputy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Deputy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdeputy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http deputy https://deputy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install deputy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Deputy by UsefulAPI' https://deputy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add deputy --url https://deputy.usefulapi.io/mcp`, then `codex mcp login deputy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Deputy by UsefulAPI, URL https://deputy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Deputy by UsefulAPI, URL https://deputy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://deputy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Deputy install host** and **Permanent access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Deputy → **Integrations → API** (developer portal): in your install open `/exec/devapp/oauth_clients`, choose **New OAuth Client**, then **Get an Access Token**. The token acts with its owner's Deputy permissions — supervisor tools (timesheet approval, publishing shifts) need a manager-level user. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Who is rostered to work this Saturday, and in which area?
- Which timesheets are still waiting for approval this week?
- Which leave requests are waiting for a decision?
- Add a draft shift for Jane Smith next Tuesday from 9am to 5pm in the Kitchen.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Deputy server only.

## Tools (25)

### Read only (13)

- `deputy_whoami`: Who am I. Return the Deputy user the token belongs to — name, employee id, company and permissions. A cheap way to confirm DEPUTY\_INSTALL and the token are right.
- `deputy_list_locations`: List locations. List the install's locations (workplaces). Deputy calls a location a Company; its Id is what other tools take as location\_id.
- `deputy_list_areas`: List areas. List areas (Deputy OperationalUnits — the rosterable sections of a location, e.g. Kitchen, Front of house). Shifts and timesheets belong to an area. Optionally only one location's areas. Deputy: GET /api/v1/resource/OperationalUnit, or POST .../OperationalUnit/QUERY when filtered.
- `deputy_list_employees`: List employees. Search employees by name, location or active status. Returns Id, DisplayName, Company (main location), Active, StartDate, Role and more.
- `deputy_get_employee`: Get one employee. Fetch one employee's details as a supervisor sees them — contact, locations, role and employment.
- `deputy_list_shifts`: List shifts. Search the roster (scheduled shifts) by time window, employee, area, and published/open state. Each record has StartTime/EndTime (unix), StartTimeLocalized, Employee (0 or null when open), OperationalUnit (area), Published, Open, Cost and \_DPMetaData with names.
- `deputy_get_shift`: Get one shift. Fetch one shift (Roster record) by id.
- `deputy_list_timesheets`: List timesheets. Search timesheets (actual worked time) by time window, employee, area and approval state. Each record has StartTime/EndTime (unix; EndTime null while in progress), TotalTime (hours), Cost, TimeApproved, PayRuleApproved, IsInProgress, IsLeave, Roster (linked shift) and Exported.
- `deputy_get_timesheet`: Get one timesheet. Fetch one timesheet's full details, including breaks and approval state.
- `deputy_list_leave`: List leave requests. Search leave requests by employee, location, status and time window. Status: 0 awaiting approval, 1 approved, 2 declined, 3 cancelled, 4 date approved without pay, 5 pay approved without date. Start/End are unix; LeaveRule is the leave type id.
- `deputy_get_employee_unavailability`: Get an employee's unavailability. List the times one employee has marked themselves (or been marked) unavailable to work — check before rostering them.
- `deputy_query_resource`: Query any Deputy resource. Run a Resource API search on any business object (leave types, pay rules, public holidays, memos, events, shift templates, pay lines, availability, sales data, …). `search` is Deputy's clause map, e.g. {"s1":{"field":"Employee","data":12,"type":"eq"}}; operators: eq ne gt lt ge le is 'is not' in 'not in' starts contains. Use deputy\_describe\_resource to see an object's fields and joins. Read-only.
- `deputy_describe_resource`: Describe a Deputy resource. Return a Resource API object's field list, field types and joinable associations — what deputy\_query\_resource can filter, sort and join on.

### Changes data (8)

- `deputy_create_shift`: Create a shift. Add a shift to the roster, assigned to an employee or left open. Created as a DRAFT unless publish is true (publishing can notify the employee). Deputy returns an empty 200 on success — use deputy\_list\_shifts to find the new shift's id.
- `deputy_update_shift`: Update a shift. Change an existing shift's times, area, employee, break or comment. Send the full intended shift (same fields as create) — Deputy's update is the add call with the shift id. Deputy: POST /api/v1/supervise/roster with intRosterId.
- `deputy_publish_shifts`: Publish shifts. Publish draft shifts so employees see them, choosing how they are notified: 1 SMS and email, 2 SMS, 3 email, 4 no notification, 5 confirmation required. Only the listed shift ids are published.
- `deputy_create_leave_request`: Create a leave request. Add a leave request for an employee. By default it waits for manager approval (status 0); pass status 1 only when your system is the source of truth and the leave is already approved. Deputy tracks leave in hours, so give exact start and end times. Find leave type ids with deputy\_query\_resource on LeaveRules.
- `deputy_add_unavailability`: Add unavailability for an employee. Record a time an employee cannot work (one-off, or recurring with an RFC 5545-style rule such as FREQ WEEKLY, INTERVAL 1, BYDAY MO). Auto-scheduling then skips them.
- `deputy_create_memo`: Post a memo. Post a memo to a location's news feed, optionally requiring staff to confirm they read it, or targeted to specific locations or users. Visible to staff immediately.
- `deputy_update_timesheet`: Update a timesheet. Correct an existing timesheet's start/end time, area, meal break or supervisor comment. Times cannot be in the future.
- `deputy_approve_timesheet`: Approve a timesheet. Approve one timesheet's times as a supervisor. Approved timesheets flow toward payroll export, so check it first with deputy\_get\_timesheet.

### Your UsefulAPI plan (4)

- `deputy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `deputy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Deputy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `deputy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Deputy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `deputy_cancel_subscription`: Cancel the paid plan. Cancel every paid Deputy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run deputy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Deputy in Claude or ChatGPT?

See who is rostered and in which area. Find timesheets that wait for approval. Check leave requests, or record leave and unavailability. Check availability, then create and publish shifts. Correct and approve a timesheet. Post a memo to a location's news feed. See [what you can do](https://usefulapi.io/deputy/#uses) for the details.

### Is this an official Deputy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Deputy. The server calls the Deputy API with your own Deputy access, so it sees only the data that your account can see.

### How do I connect Deputy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Deputy by UsefulAPI** and the URL `https://deputy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Deputy install host** and **Permanent access token**. Then turn on **Deputy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http deputy https://deputy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/deputy/#connect).

### How do I connect Deputy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Deputy by UsefulAPI** and the URL `https://deputy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Deputy install host** and **Permanent access token**. Then install **Deputy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Deputy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Deputy install host** and **Permanent access token**. See [Before you connect](https://usefulapi.io/deputy/#setup) for where to find them.

### Do I put my Deputy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Deputy install host** and **Permanent access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Deputy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Deputy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Deputy.

### Can the AI change my Deputy data?

Yes, if you approve it. 8 of the 21 Deputy tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`deputy_usage_status` is free). They do not change the limits of the Deputy API, which still apply. Each subscription covers this Deputy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `deputy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `deputy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `deputy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Deputy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `deputy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Deputy MCP server page](https://usefulapi.io/deputy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
