# RotaCloud MCP server

> Read RotaCloud shifts, attendance, leave, availability and payroll; create shifts and handle leave. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RotaCloud).

- Server URL: https://rotacloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rotacloud/

## Connect RotaCloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RotaCloud by UsefulAPI, URL https://rotacloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RotaCloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frotacloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rotacloud https://rotacloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rotacloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RotaCloud by UsefulAPI' https://rotacloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rotacloud --url https://rotacloud.usefulapi.io/mcp`, then `codex mcp login rotacloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RotaCloud by UsefulAPI, URL https://rotacloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RotaCloud by UsefulAPI, URL https://rotacloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rotacloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RotaCloud API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in RotaCloud → **Settings → Integrations → API** (an account admin can do this; available on all plans). Calls run with admin permissions. Your key is used only to call the RotaCloud API on your behalf; it is never shown to anyone.

## Example requests

- Who is working tomorrow and at which location?
- Who is clocked in right now and is anyone late?
- Which leave requests are waiting for my decision?
- Create a draft shift for Jane Smith at our Main site next Tuesday, 9am to 5pm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this RotaCloud server only.

## Tools (38)

### Read only (22)

- `rotacloud_list_accounts`: List accounts. The RotaCloud account(s) this API key belongs to: name, plan, time zone, employee count.
- `rotacloud_list_users`: List users. List employees (users) with their level, roles, locations, contact details and pay settings. Use it to map user ids in shifts, leave and attendance to names.
- `rotacloud_get_user`: Get user. One employee by id.
- `rotacloud_list_locations`: List locations. List locations (sites/branches) with address, time zone and managers.
- `rotacloud_list_roles`: List roles. List job roles (positions) with colour, default break and pay rate.
- `rotacloud_list_shifts`: List shifts. List rota shifts in a time range: start/end times (Unix seconds), break, assigned user (null = open shift), location, role, notes, published and acknowledged state. Filter by users, locations, roles, open or published.
- `rotacloud_get_shift`: Get shift. One shift by id.
- `rotacloud_list_swap_requests`: List shift swap requests. List shift swap requests with their status, the shifts and the users involved.
- `rotacloud_list_day_notes`: List day notes. List day notes (notices pinned to rota dates, e.g. events or deliveries), optionally for one location.
- `rotacloud_list_attendance`: List attendance records. List time & attendance records (clock-in/out times, breaks, minutes late, hours, approval state) in a time range.
- `rotacloud_list_clocked_in`: List clocked-in users. Who is clocked in right now: user, location, role, clock-in time, minutes late and break state.
- `rotacloud_list_leave`: List leave. List booked leave (holiday, sickness, etc.) with type, user, dates, hours and status. Filter by date range or leave year, users and leave types; pending/denied/expired requests are excluded unless asked for.
- `rotacloud_list_leave_requests`: List leave requests. List leave requests awaiting a decision (and past ones): user, leave type, dates, half days, the employee's message.
- `rotacloud_get_leave_request`: Get leave request. One leave request by id, with the per-day breakdown.
- `rotacloud_list_leave_types`: List leave types. List leave types (Holiday, Sickness, Unpaid, ...) with id, short name and whether employees can request them.
- `rotacloud_list_holiday_allowances`: List holiday allowances. Every employee's holiday allowance for a leave year (default and custom allowance, unit, carried over).
- `rotacloud_get_availability`: Get availability. Employees' availability per date in a range (available / unavailable times).
- `rotacloud_list_days_off`: List days off. Employees' scheduled days off per date in a range.
- `rotacloud_list_pay_periods`: List pay periods. List pay periods overlapping a date range (id, name, start/end date, locked).
- `rotacloud_get_payroll`: Get payroll for a pay period. Payroll for one pay period, per employee: pay settings, attendance worked, paid/unpaid leave, overtime and pay totals. Contains pay data. Pages of employees: pass the reply's next\_offset as offset for the next page. For every attendance record of one employee use rotacloud\_list\_attendance.
- `rotacloud_find_shifts`: Find shifts. Find shifts in a time range by open/assigned state, published state, location, role and ELAPSED duration (end − start; the break is not subtracted). It reads page after page, so it is the way to select shifts for a bulk change such as rotacloud\_delete\_shifts: e.g. open shifts shorter than 3 hours = open: true, shorter\_than\_minutes: 180 (a shift of exactly 180 minutes does not match). Deleted shifts never match. Returns up to max\_results matches (shift\_ids plus a summary each: UTC times, elapsed\_minutes, user, location, role, published). complete: true = the whole range was read. Otherwise pass next\_offset as offset to continue — but after deleting or changing shifts, search again from offset 0, because the list positions move.
- `rotacloud_labor_report`: Labor report: scheduled vs worked hours. Scheduled hours (published rota shifts minus the unpaid break) against worked hours (attendance records: RotaCloud's paid hours) for a date range of at most 62 days (both ends included), computed here in ONE call: per employee (default), location or role — difference, weekly overtime (employee rows only; locations and roles show it in the total: hours above overtime\_weekly\_hours in a Monday-Sunday week, counting the paid hours of each record in the week of its clock-in date, only records whose clock-in date is inside the range and at the locations asked for), late clock-ins (RotaCloud's minutes\_late above late\_after\_minutes), missed shifts (a published assigned shift that has ended with no attendance record naming it and none of that employee overlapping it; a record still clocked in covers at most 24 hours; attendance is read from 2 days before the range; missed\_shifts is null when the attendance read was not complete), open shifts, unpublished shifts and unapproved records. Employees are sorted by overtime, then by the gap between worked and scheduled; locations and roles by worked hours. Shifts and records count on the local date (time\_zone) they start; deleted ones never count; a record without a clock-out and without paid hours counts apart (clocked\_in\_now when its clock-in is in the last 24 hours, else missing\_clock\_out). No pay or cost (RotaCloud's payroll is rotacloud\_get\_payroll). Reads pages of 500, at most 20 pages per list; complete is false when a list was cut or moved during the read. RotaCloud: GET /users, /locations, /roles, /shifts, /attendance. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (12)

- `rotacloud_create_shift`: Create shift. WRITE: create a shift on the rota. Leave user\_id out for an open shift. Unpublished by default (employees see it once published).
- `rotacloud_update_shift`: Update shift. WRITE: change a shift's times, assignee, location, role, break, notes or published state. Only the fields you pass change.
- `rotacloud_publish_shifts`: Publish shifts. WRITE: publish shifts so the assigned employees see them (and get notified).
- `rotacloud_delete_shifts`: Delete shifts. WRITE — deletes shifts from the rota (assigned employees lose the shift). Delete 1-100 shifts by id; select them first with rotacloud\_find\_shifts. Without confirm it only previews: it reads each shift and deletes nothing. Show the preview to the user, then call again with confirm: true. Guards re-check each shift right before its delete and skip it if it no longer qualifies: require\_open (skip assigned shifts), require\_shorter\_than\_minutes (skip shifts whose elapsed duration is not strictly less). After each delete the shift is read again to verify it is gone.
- `rotacloud_create_leave_request`: Request leave. WRITE: submit a leave request on behalf of an employee (sent as that user, for a manager to approve). POST /leave\_requests with the User header.
- `rotacloud_approve_leave_request`: Approve leave request. WRITE: approve a pending leave request (it becomes booked leave and the employee is notified).
- `rotacloud_deny_leave_request`: Deny leave request. WRITE: deny a pending leave request (the employee is notified).
- `rotacloud_create_location`: Create location. WRITE: create a location (site). Ask the user before.
- `rotacloud_create_role`: Create role. WRITE: create a job role (position). Ask the user before.
- `rotacloud_update_user`: Update an employee profile. Change the name or start date on one existing employee profile. Confirm the employee ID and the new values before calling.
- `rotacloud_create_user`: Create user. WRITE: create an employee. Ask the user before. send\_invite emails them an invite: set it and confirm\_invite true only when the user agrees.
- `rotacloud_assign_user`: Assign user to locations and roles. WRITE: add locations and/or roles to an employee. It sends the full lists with the ones already assigned, and never asks RotaCloud to remove one. Reads the user, then writes. default\_role\_id must be one of the user's roles after the change. Run one call per user at a time. Ask the user before. GET and POST /users/{id}.

### Your UsefulAPI plan (4)

- `rotacloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rotacloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RotaCloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rotacloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RotaCloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rotacloud_cancel_subscription`: Cancel the paid plan. Cancel every paid RotaCloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rotacloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RotaCloud in Claude or ChatGPT?

See who works when and where. Check who is clocked in and who is late. Handle leave requests. Create and publish shifts. Clean up short open shifts. Review payroll for a pay period. See [what you can do](https://usefulapi.io/rotacloud/#uses) for the details.

### Is this an official RotaCloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RotaCloud. The server calls the RotaCloud API with your own RotaCloud access, so it sees only the data that your account can see.

### How do I connect RotaCloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RotaCloud by UsefulAPI** and the URL `https://rotacloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **RotaCloud API key**. Then turn on **RotaCloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rotacloud https://rotacloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rotacloud/#connect).

### How do I connect RotaCloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RotaCloud by UsefulAPI** and the URL `https://rotacloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **RotaCloud API key**. Then install **RotaCloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RotaCloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **RotaCloud API key**. See [Before you connect](https://usefulapi.io/rotacloud/#setup) for where to find it.

### Do I put my RotaCloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RotaCloud API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my RotaCloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the RotaCloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in RotaCloud.

### Can the AI change my RotaCloud data?

Yes, if you approve it. 12 of the 34 RotaCloud tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rotacloud_usage_status` is free). They do not change the limits of the RotaCloud API, which still apply. Each subscription covers this RotaCloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rotacloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rotacloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rotacloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RotaCloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rotacloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RotaCloud MCP server page](https://usefulapi.io/rotacloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
