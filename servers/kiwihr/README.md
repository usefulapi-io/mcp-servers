# kiwiHR MCP server

> Read kiwiHR employees, time off, timesheets, projects; create and update employees, timesheets. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by kiwiHR).

- Server URL: https://kiwihr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kiwihr/

## Connect kiwiHR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name kiwiHR by UsefulAPI, URL https://kiwihr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=kiwiHR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkiwihr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kiwihr https://kiwihr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kiwihr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'kiwiHR by UsefulAPI' https://kiwihr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kiwihr --url https://kiwihr.usefulapi.io/mcp`, then `codex mcp login kiwihr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name kiwiHR by UsefulAPI, URL https://kiwihr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name kiwiHR by UsefulAPI, URL https://kiwihr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kiwihr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **kiwiHR API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the Tellent HR (kiwiHR) web app under **Company Settings** (API key). The key acts as the first Administrator of your company, so it can read and change everything an admin can: share it only if you are happy for your AI assistant to have that access. It is used only to call the kiwiHR API on your behalf and is never shown to anyone.

## Example requests

- Who is off next week, and what time off do they have left?
- List the active employees in the Sales team with their managers.
- Show Anna Novak's timesheets for last week and add a missing 09:00-17:00 entry for Monday.
- Start an onboarding journey for our new hire from the standard template.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this kiwiHR server only.

## Tools (34)

### Read only (20)

- `kiwihr_list_users`: List employees. List or search employees (kiwiHR 'users') with name, work email, active flag, employee number, employment dates, position, team, location and manager. Filter by active state, team, location, position, e-mail or name. Payroll, bank, tax and insurance data are never included. GraphQL query users.
- `kiwihr_get_user`: Get employee. One employee by id: the list fields plus probation end, about-me, language, invitation status, work phones, all teams, work schedule and custom field values. With include\_personal=true it also returns birth date, private e-mail and phone, nationality, gender, pronouns, home address, emergency contact and custom fields of the personal sections. Payroll, bank (IBAN/BIC), tax and insurance data are never returned. GraphQL query user.
- `kiwihr_list_teams`: List teams. List teams and departments (id, name, kind GROUP or DEPARTMENT). Use the ids to filter employees. GraphQL query teams.
- `kiwihr_list_locations`: List locations. List office locations (id, name). Use the ids to filter employees. GraphQL query locations.
- `kiwihr_list_positions`: List positions. List job positions (id, name). Use the ids to filter employees. GraphQL query positions.
- `kiwihr_list_custom_fields`: List custom fields. List the company's custom employee profile fields (id, name, section, data type, choice options). Payroll and bank sections are listed by name only; their values are never returned by any tool. GraphQL query customFields.
- `kiwihr_list_time_off_types`: List time off types. List time off (absence) types such as vacation or sick leave: id, name, colour, visibility to team members. Use the ids with kiwihr\_get\_time\_off\_usage and kiwihr\_list\_time\_off\_balances. GraphQL query timeOffTypes.
- `kiwihr_list_time_off_balances`: List time off balances. Time off balances of all employees: per employee and time off rule the allowance, accrued, used, requested, planned and available days, carry-over and the accrual/usage periods. Filter by time off type, active state and usage period. The API has no per-employee filter or paging for this query; read the result per user. GraphQL query timeOffBalances.
- `kiwihr_get_time_off_usage`: Get time off usage. Who took (or requested) how much time off in a date range: per employee the request count and used days for each time off rule of the chosen time off types. Use it for absence reports ('who was off in March?'). Optional employee filters as in kiwihr\_list\_users. GraphQL query timeOffRequestUsageStatements.
- `kiwihr_list_timesheets`: List timesheets. Daily timesheets of one employee (or the key's admin user when user\_id is omitted) in a date range: expected, tracked, time off, holiday and break time in SECONDS, approval flag, time offs, holidays, entries (start/end, type, note, project) and break-rule violations. GraphQL query timesheets.
- `kiwihr_get_timesheet`: Get timesheet. The timesheet of ONE employee for ONE day (user\_id omitted = the admin user the key acts as), with all entries and their ids (needed to update or delete an entry). Times in seconds. GraphQL query timesheet.
- `kiwihr_get_attendance_statement`: Get attendance statement. Attendance summary of ONE employee over a date range: expected, tracked, total, time off and holiday time (seconds) and days, balance, overtime, meal vouchers, and tracked time per project. GraphQL query attendanceStatement.
- `kiwihr_list_attendance_statements`: List attendance statements. Attendance summaries of ALL employees over a date range (expected vs tracked time, time off, holidays, balance, overtime, tracked time per project). Optionally only employees with time tracked on a project, or with uncategorized time; inactive employees can be included. GraphQL query attendanceStatements.
- `kiwihr_list_overtime_balances`: List overtime balances. Current overtime balance (seconds) per employee. GraphQL query overtimeBalanceStatements.
- `kiwihr_list_projects`: List projects. List time-tracking projects (id, name, status ACTIVE or INACTIVE). GraphQL query projects.
- `kiwihr_get_project`: Get project. One time-tracking project by id (name, status). GraphQL query project.
- `kiwihr_list_journeys`: List journeys. List onboarding/offboarding journeys (id, name, status DRAFT/ONGOING/COMPLETED/CANCELLED, assignee, journey type, custom date). Filter by status, assignee, type or team. GraphQL query journeys.
- `kiwihr_get_journey`: Get journey. One journey by id with its steps (name, description, fixed start and due dates). With include\_personal=true it also returns the private e-mail address stored on the journey. GraphQL query journey.
- `kiwihr_list_journey_templates`: List journey templates. List journey templates (id, name, description, type). Use a template id with kiwihr\_create\_journey. GraphQL query journeyTemplates.
- `kiwihr_list_journey_types`: List journey types. List journey types such as pre-onboarding, onboarding or offboarding (id, name, key, archived date). GraphQL query journeyTypes.

### Changes data (10)

- `kiwihr_create_timesheet_entry`: Create timesheet entry. WRITE: add a time entry to the timesheet of one employee on one day (user\_id omitted = the admin user the key acts as). type MANUAL = worked time (give start\_at and end\_at as HH:mm:ss, or a part\_of\_day), BREAK = a break. Optional project and note. Creates a new entry each call (not idempotent). Returns the updated day. GraphQL mutation createTimesheetEntry.
- `kiwihr_update_timesheet_entry`: Update timesheet entry. WRITE: change an existing timesheet entry (get its id from kiwihr\_get\_timesheet): times, part of day, project or note. Only the fields you pass are changed. Setting the same values again gives the same result. Returns the updated day. GraphQL mutation updateTimesheetEntry.
- `kiwihr_delete_timesheet_entry`: Delete timesheet entry. WRITE, DESTRUCTIVE: permanently delete one timesheet entry by id (get it from kiwihr\_get\_timesheet). This cannot be undone. Returns true when deleted. GraphQL mutation deleteTimesheetEntry.
- `kiwihr_create_project`: Create project. WRITE: create a time-tracking project (name, status ACTIVE or INACTIVE; default ACTIVE). Creates a new project each call (not idempotent). GraphQL mutation createProject.
- `kiwihr_update_project`: Update project. WRITE: rename a project or switch it ACTIVE/INACTIVE (INACTIVE projects can no longer be used for time tracking). Only the fields you pass are changed. GraphQL mutation updateProject.
- `kiwihr_create_user`: Create employee. WRITE: add a new employee record (first name, last name and work e-mail are required; optional start date, manager, teams, position, location and phones). Creates a new employee each call (not idempotent). No invitation is sent by this tool. Payroll and bank data cannot be set. GraphQL mutation createUser.
- `kiwihr_update_user`: Update employee. WRITE: change an employee's work profile: name, start date, about-me, work phones, position, team(s), location, manager. Only the fields you pass are changed (team\_ids replaces the whole team list). Private, payroll and bank data cannot be changed with this tool. GraphQL mutation updateUser.
- `kiwihr_deactivate_user`: Deactivate employee. WRITE, ACCESS-CHANGING: deactivate an active employee (typically after they leave): they lose access to kiwiHR and drop out of active lists. Reversible with kiwihr\_activate\_user. GraphQL mutation deactivateUser.
- `kiwihr_activate_user`: Activate employee. WRITE: re-activate a deactivated employee so they appear in active lists and can use kiwiHR again. GraphQL mutation activateUser.
- `kiwihr_create_journey`: Create journey. WRITE: create an onboarding/offboarding journey for an employee from a journey type and optionally a template (ids from kiwihr\_list\_journey\_types / kiwihr\_list\_journey\_templates). Creates a new journey each call (not idempotent). It does not publish it; check the status in the reply. GraphQL mutation createJourney.

### Your UsefulAPI plan (4)

- `kiwihr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kiwihr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the kiwiHR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kiwihr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for kiwiHR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kiwihr_cancel_subscription`: Cancel the paid plan. Cancel every paid kiwiHR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kiwihr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with kiwiHR in Claude or ChatGPT?

See who is off and what time off is left. List the employees of a team with managers. Compare expected and tracked time. Review a timesheet and add or update an entry. Add a new employee and an onboarding journey. Deactivate or reactivate an employee. See [what you can do](https://usefulapi.io/kiwihr/#uses) for the details.

### Is this an official kiwiHR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by kiwiHR. The server calls the kiwiHR API with your own kiwiHR access, so it sees only the data that your account can see.

### How do I connect kiwiHR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **kiwiHR by UsefulAPI** and the URL `https://kiwihr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **kiwiHR API key**. Then turn on **kiwiHR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kiwihr https://kiwihr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kiwihr/#connect).

### How do I connect kiwiHR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **kiwiHR by UsefulAPI** and the URL `https://kiwihr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **kiwiHR API key**. Then install **kiwiHR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted kiwiHR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **kiwiHR API key**. See [Before you connect](https://usefulapi.io/kiwihr/#setup) for where to find it.

### Do I put my kiwiHR key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **kiwiHR API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my kiwiHR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the kiwiHR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in kiwiHR.

### Can the AI change my kiwiHR data?

Yes, if you approve it. 10 of the 30 kiwiHR tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kiwihr_usage_status` is free). They do not change the limits of the kiwiHR API, which still apply. Each subscription covers this kiwiHR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kiwihr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kiwihr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kiwihr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a kiwiHR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kiwihr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [kiwiHR MCP server page](https://usefulapi.io/kiwihr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
