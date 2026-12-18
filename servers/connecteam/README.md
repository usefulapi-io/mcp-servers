# Connecteam MCP server

> Read Connecteam users, shifts, time clock, jobs, time off, tasks and forms; create shifts and tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Connecteam).

- Server URL: https://connecteam.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/connecteam/

## Connect Connecteam to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Connecteam by UsefulAPI, URL https://connecteam.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Connecteam%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fconnecteam.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http connecteam https://connecteam.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install connecteam@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Connecteam by UsefulAPI' https://connecteam.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add connecteam --url https://connecteam.usefulapi.io/mcp`, then `codex mcp login connecteam`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Connecteam by UsefulAPI, URL https://connecteam.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Connecteam by UsefulAPI, URL https://connecteam.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://connecteam.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Connecteam API key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Connecteam → **Settings → API Keys** (an owner or admin can; the API needs the Expert plan or higher). Pick **Australia** only if you sign in at app-au.connecteam.com. Your key is used only to call the Connecteam API on your behalf; it is never shown to anyone.

## Example requests

- Who is scheduled to work tomorrow, and on which shifts?
- What are the total hours worked by each employee on the time clock this week?
- Who has requested time off in the next month?
- Create a shift for Jane Smith next Monday from 9am to 5pm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this Connecteam server only.

## Tools (32)

### Read only (17)

- `connecteam_get_account`: Get account. The Connecteam company this API key belongs to: company name and company id.
- `connecteam_list_users`: List users. List employees (users): name, email, phone, user type (user/manager/owner), archived state, smart groups, custom fields and last login. Use it to map the user ids in shifts, time activities, timesheets, time off and tasks to names. Kiosk codes and device ids are never returned.
- `connecteam_list_schedulers`: List schedulers. List the job schedulers (schedules) in the account with their id, name, time zone and archived state. The scheduler id is needed to list or create shifts.
- `connecteam_list_shifts`: List shifts. List shifts of one scheduler in a time window (one row per assigned user, as Connecteam's V1 endpoint returns them): title, start/end (Unix seconds), time zone, assigned user ids, open-shift spots, job, location, published state, statuses, breaks, notes and shift tasks. Filter by assigned users, job, open or published.
- `connecteam_get_shift`: Get shift. One shift of a scheduler by its id, with assignments, statuses, breaks, notes and tasks.
- `connecteam_list_time_clocks`: List time clocks. List the time clocks in the account (id, name, archived). The time clock id is needed for time activities and timesheets.
- `connecteam_list_time_activities`: List time activities. Clock-in/clock-out records of a time clock for a date range (at most 31 days per call), grouped by user: worked shifts (start/end, job, sub-job, notes, auto clock-out), manual breaks and time off. Filter by users, jobs or activity type. Connecteam returns every user for the range; offset skips the first users (use the \_continue\_with offset of a shortened reply).
- `connecteam_get_timesheet_totals`: Get timesheet totals. Payroll-ready timesheet totals of a time clock for a date range (at most 45 days, Connecteam's limit): per user and day, total/work/paid-break/unpaid-break hours (decimal), approved/submitted/locked flags and pay items by pay rule (with pay rates when defined). Filter by users, groups, jobs or approval state.
- `connecteam_list_jobs`: List jobs. List jobs (the work items shifts and time are tracked against): id, title, code, color, description, GPS/geofence, assigned users/groups, parent job and sub-jobs, and the schedulers/time clocks (instance ids) they belong to.
- `connecteam_get_job`: Get job. One job by id, with its sub-jobs, assignments and location.
- `connecteam_list_time_off_policy_types`: List time-off policy types. List time-off policy types (e.g. Vacation, Sick) and their policies with unit (hours/days) and accrual type. Needs the HR & Skills hub.
- `connecteam_list_time_off_requests`: List time-off requests. List time-off requests overlapping a date range (at most 365 days): user, policy type, dates/times, all-day flag, status (approved/pending/denied), notes, approving manager and, for approved requests, the amount deducted. Connecteam returns only approved requests unless statuses is given. Needs the HR & Skills hub.
- `connecteam_list_task_boards`: List task boards. List the quick-task boards in the account (id, name, archived). The board id is needed to list or create tasks.
- `connecteam_list_tasks`: List tasks. List tasks on a task board: title, assigned user ids, status (draft/published/completed), start and due time (Unix seconds), labels, sub-tasks and description. Filter by status, users, labels or task ids.
- `connecteam_list_task_labels`: List task labels. List the labels of a task board (id, name, color), for filtering tasks or labelling a new one.
- `connecteam_list_forms`: List forms. List forms (checklists, inspections, reports) with their questions. Filter by name or creation date.
- `connecteam_list_form_submissions`: List form submissions. List the submissions of one form: who submitted and when, the answers and the manager fields (status, owner, notes). Filter by submitting users and time window.

### Changes data (11)

- `connecteam_create_shift`: Create shift. WRITE: create ONE shift in a scheduler (one assignee or one open spot: the V1 endpoint does not create group or multi-spot shifts). By default it is created as an unpublished draft (employees see nothing). With is\_published=true it is published, and Connecteam notifies the assigned users unless notify\_users=false. Give a title or a job\_id (Connecteam requires one). For an open shift set is\_open\_shift=true and leave assigned\_user\_ids empty.
- `connecteam_create_task`: Create task. WRITE: create one quick task on a task board for the given users. status 'draft' keeps it hidden; 'published' sends it to the assignees' apps. Several user ids make one group task.
- `connecteam_create_user`: Create user. WRITE: add one employee (user type 'user') with a name and phone number, and an optional email. No activation SMS is sent, and no manager or owner can be created here. Ask the user before creating.
- `connecteam_create_time_off_request`: Create time-off request. WRITE: create a time-off request for one user under a policy type (ids: connecteam\_list\_time\_off\_policy\_types). Full day by default; for part of a day set is\_all\_day=false with start\_time and end\_time on the same date. Ask the user before creating, especially with status 'approved'.
- `connecteam_clock_in`: Clock in. WRITE: clock one user in on a time clock, now or at a past timestamp. The user must be assigned to the clock; job\_id is required when the clock enforces jobs. Ask the user before clocking anyone in.
- `connecteam_clock_out`: Clock out. WRITE: clock one user out of their open shift on a time clock, now or at a past timestamp (after the clock-in). Values already entered on the shift are kept. Send shift\_attachments for any attachment with no value yet (required or optional), or to replace a value. Connecteam rejects the clock-out while a required attachment has no value. Ask the user before clocking anyone out.
- `connecteam_create_job`: Create job. WRITE: create one job (a work item) on the given schedulers or time clocks (instance ids). Title is required. Ask the user before creating.
- `connecteam_update_shift`: Update shift. WRITE: change one shift in a scheduler, also to reassign it to another user (assigned\_user\_id; a past shift too). This does not move recorded clock-in/out time: use connecteam\_create\_time\_activity / connecteam\_update\_time\_activity for that. Only the given fields change; give at least one. Reads the shift back: result verified, unverified, unknown or unchanged; never repeat a call that did not return an error. Repeating shifts cannot be edited through the API. notify\_users applies to published shifts. Ask the user before changing a shift.
- `connecteam_create_time_activity`: Create time activity. WRITE: add one completed work shift (clock-in and clock-out) for one user on a time clock, at any past date: use it for a missing shift record (clock\_in/clock\_out reach only 12 hours back). Refused when it overlaps the user's shifts on this time clock unless allow\_overlap=true (the check may miss shifts on other clocks, a shift that started more than 72 hours earlier, and, for a shift still open, later shifts). Connecteam rejects locked or approved days and needs job\_id when the clock enforces jobs. An identical existing shift returns result unchanged (nothing added). Otherwise it reads the record back: result verified, unverified or unknown. Never repeat a call that did not return an error. Ask the user before adding.
- `connecteam_update_time_activity`: Update time activity. WRITE: change one recorded work shift (time activity) of a user, at any past date: clock-in/clock-out time, job, sub-job, manager note or employee note. Only the given fields change. Find the id and date with connecteam\_list\_time\_activities. New times must be in the past and must not overlap the user's other shifts on this time clock (the check may miss shifts on other clocks, a shift that started more than 72 hours earlier, and, for a shift still open, later shifts). Connecteam rejects locked or approved days. Reads the record back: result verified, unverified, unknown or unchanged. Ask the user before changing.
- `connecteam_send_private_message`: Send private chat message. WRITE: send one private chat message to one user. The sender is a custom publisher (a bot sender an admin creates in Connecteam Settings \> Feed settings; its id is sender\_id): the API cannot send as a person. A sent message cannot be taken back and is not retried. Connecteam's API cannot read chat messages or replies. Needs the Communications hub. Ask the user before sending.

### Your UsefulAPI plan (4)

- `connecteam_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `connecteam_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Connecteam tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `connecteam_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Connecteam (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `connecteam_cancel_subscription`: Cancel the paid plan. Cancel every paid Connecteam subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run connecteam\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Connecteam in Claude or ChatGPT?

See who is scheduled to work on a day. Total the hours worked this week. Check clock-in records and time off requests. Create a shift for an employee. Assign a quick task on a task board. See [what you can do](https://usefulapi.io/connecteam/#uses) for the details.

### Is this an official Connecteam product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Connecteam. The server calls the Connecteam API with your own Connecteam access, so it sees only the data that your account can see.

### How do I connect Connecteam to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Connecteam by UsefulAPI** and the URL `https://connecteam.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Connecteam API key** and **Data region**. Then turn on **Connecteam by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http connecteam https://connecteam.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/connecteam/#connect).

### How do I connect Connecteam to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Connecteam by UsefulAPI** and the URL `https://connecteam.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Connecteam API key** and **Data region**. Then install **Connecteam by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Connecteam MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Connecteam API key** and **Data region**. See [Before you connect](https://usefulapi.io/connecteam/#setup) for where to find them.

### Do I put my Connecteam key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Connecteam API key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Connecteam credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Connecteam API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Connecteam.

### Can the AI change my Connecteam data?

Yes, if you approve it. 11 of the 28 Connecteam tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`connecteam_usage_status` is free). They do not change the limits of the Connecteam API, which still apply. Each subscription covers this Connecteam server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `connecteam_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `connecteam_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `connecteam_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Connecteam tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `connecteam_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Connecteam MCP server page](https://usefulapi.io/connecteam/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
