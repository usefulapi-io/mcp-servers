# ExakTime / Arcoro MCP server

> Workforce data, jobs, cost codes and locations. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ExakTime / Arcoro).

- Server URL: https://exaktime.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/exaktime/

## Connect ExakTime / Arcoro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ExakTime / Arcoro by UsefulAPI, URL https://exaktime.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ExakTime%20%2F%20Arcoro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fexaktime.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http exaktime https://exaktime.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install exaktime@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ExakTime / Arcoro by UsefulAPI' https://exaktime.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add exaktime --url https://exaktime.usefulapi.io/mcp`, then `codex mcp login exaktime`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ExakTime / Arcoro by UsefulAPI, URL https://exaktime.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ExakTime / Arcoro by UsefulAPI, URL https://exaktime.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://exaktime.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Arcoro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the **Arcoro API Portal** (my.arcoro.com/api/portal; ask Arcoro support for access if you do not see it). A **read-only** key is enough for reports; a read-write key also lets the assistant create and update jobs, cost codes and locations. Use a dedicated key with only the permissions and licensed modules you need. Requested workforce, time, HR and OData benefits data passes to your chosen AI client and its LLM provider; it can include birth dates and masked tax identifiers. The six write tools create or update jobs, cost codes and locations. Revoke the key in Arcoro to stop access. Billing follows the Arcoro tenant when OData identifies it; keys without OData access use a key-based identity that changes on rotation.

## Example requests

- Who worked on the Main Street job last week and how many overtime hours did they log?
- Which employees have not signed off the current pay period?
- Show pending time off requests for this month.
- Create a job called Riverside Phase 2 with identifier RS-2 and close the old job RS-1.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per verified tenant (API key when tenant is unavailable), 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per verified tenant (API key when tenant is unavailable), 100,000 tool calls / month
- Max: $95/mo · $950/yr per verified tenant (API key when tenant is unavailable), 1,000,000 tool calls / month

Each paid plan covers this ExakTime / Arcoro server only.

## Tools (36)

### Read only (26)

- `exaktime_list_employees`: List employees. List employees (Person records of type Employee) with name, job title, department, employee id, active/inactive status and which Arcoro modules they use. Use personId with exaktime\_get\_employee.
- `exaktime_list_persons`: Search persons. List or search Person records (employees and API users) by first name, last name, employee identifier or work email. Returns personId, names, work email, employee id, username and whether the person is a contractor or deleted.
- `exaktime_get_person`: Get person. One Person record: names, contact details, address, login username and security groups. Government identifiers are not available through this server.
- `exaktime_get_employee`: Get employee. Employment details for a person: hire/termination date, status, employment and pay type, pay rates, job code, manager, location, department, pay schedule and union.
- `exaktime_list_locations`: List locations. List locations (job sites and offices) with address, coordinates, active flag and whether they are used for time and attendance.
- `exaktime_get_location`: Get location. One location by id.
- `exaktime_list_jobs`: List jobs. List jobs (projects) with identifier, name, active flag, dates, department, parent job and assigned locations.
- `exaktime_get_job`: Get job. One job by id.
- `exaktime_list_cost_codes`: List cost codes. List cost codes (phases and work activities that time is booked against) with identifier, name, active flag and cost type.
- `exaktime_get_cost_code`: Get cost code. One cost code by id.
- `exaktime_list_cost_types`: List cost types. List cost types (groupings of cost codes, e.g. labor, equipment) with identifier, name and active flag.
- `exaktime_list_departments`: List departments. List departments with identifier, name and active flag.
- `exaktime_list_job_codes`: List job codes. List job codes (positions / trades) with name, description and active flag.
- `exaktime_list_pay_schedules`: List pay schedules. List pay schedules with frequency, first pay date, pay periods per year and the default flag.
- `exaktime_list_labor_classes`: List labor classes. List labor classes with identifier, name and active flag.
- `exaktime_list_rate_codes`: List rate codes. List payroll rate codes with identifier, name, description and whether it is the base rate.
- `exaktime_list_time_records`: List time records. List time records (timecard entries: who worked, when, on which cost code and location, regular/overtime hours). Filter by work date range, person, location or cost code identifier; newest first. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_list_time_punches`: List time punches. List raw clock punches (punch time, device type, location, network time difference). Filter by date range (UTC days), person or location; newest first. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_list_shifts`: List scheduled shifts. List scheduled shifts (employee, start/end, title, cost code, location, notes). Filter by start date range (UTC days), person or location; newest first. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_list_pay_periods`: List pay periods. List pay periods (id, start and end date, closed or open, type), newest first. Use the id to find approvals. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_list_time_off_requests`: List time off requests. List time off requests (employee, plan, start/end date, hours, status, comments, manager). Filter by status, person or start-date range. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_list_time_off_balances`: List time off balances. List time off balances per employee and plan (balance hours, maximum balance, manager). Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_list_timecard_approvals`: List daily timecard approvals. List daily timecard approvals (work date, approval type, who approved and when, the employee). Filter by work date range or employee. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_list_pay_period_approvals`: List pay period approvals. List pay period (timesheet) approvals and sign-offs: pay period, approval type, approver, time, employee, comment. Use it to see who has not yet signed off. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_list_meal_break_violations`: List meal break violations. List meal break compliance violations (type, date, expected vs actual value) linked to a time record id. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.
- `exaktime_query_odata`: Query any OData entity set. Read-only OData query over any Arcoro data warehouse entity set, for questions the other tools do not cover (equipment, expenses, users, time records by hour group, learning, performance, recruiting, benefits...). Entity sets start with Dw, e.g. DwUsers, DwEquipments, DwExpenses, DwCostCodes, DwLocations, DwTimeRecordByHourGroups, DwEmploymentStatusHistories. Full list: https://my.arcoro.com/api/odata ; schema: https://api.arcoro.com/odata/$metadata. $filter uses OData v4 syntax, e.g. startswith(LastName,'Sm') and IsActive eq true. Source: the read-only OData data warehouse, refreshed nightly, so today's entries may not show until tomorrow. Page with skip/next\_skip.

### Changes data (6)

- `exaktime_create_job`: Create job. WRITE: create a job (project) that employees can book time to. Identifier must be unique. The job appears in Arcoro right away; it can be deactivated again with exaktime\_update\_job (there is no delete).
- `exaktime_update_job`: Update job. WRITE: change fields of an existing job (rename it, set dates, assign locations, or set is\_active=false to close it). Only the fields you pass change (null clears a nullable field); the tool reads the job first and sends the full object, because Arcoro replaces the job on PUT. Two edits to the same job at the same moment can overwrite each other: run them one after the other.
- `exaktime_create_cost_code`: Create cost code. WRITE: create a cost code (phase or work activity) that time can be booked against. The name must be unique. It can be deactivated again with exaktime\_update\_cost\_code (there is no delete).
- `exaktime_update_cost_code`: Update cost code. WRITE: change fields of an existing cost code (rename it, change its cost type, or set is\_active=false to retire it). Only the fields you pass change; the tool reads the cost code first and sends the full object.
- `exaktime_create_location`: Create location. WRITE: create a location (job site or office). Add the address and/or latitude and longitude so geofencing and maps work. It can be deactivated again with exaktime\_update\_location (there is no delete).
- `exaktime_update_location`: Update location. WRITE: change fields of an existing location (rename, move, new address, or set is\_active=false to retire it). Only the fields you pass change; the tool reads the location first and sends the full object.

### Your UsefulAPI plan (4)

- `exaktime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `exaktime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ExakTime (Arcoro Time) tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `exaktime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ExakTime (Arcoro Time) (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `exaktime_cancel_subscription`: Cancel the paid plan. Cancel every paid ExakTime (Arcoro Time) subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run exaktime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ExakTime / Arcoro in Claude or ChatGPT?

Review recorded time. Find workforce details. Review time off. Maintain job and cost-code records. See [what you can do](https://usefulapi.io/exaktime/#uses) for the details.

### Is this an official ExakTime / Arcoro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ExakTime / Arcoro. The server calls the ExakTime / Arcoro API with your own ExakTime / Arcoro access, so it sees only the data that your account can see.

### How do I connect ExakTime / Arcoro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ExakTime / Arcoro by UsefulAPI** and the URL `https://exaktime.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Arcoro API key**. Then turn on **ExakTime / Arcoro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http exaktime https://exaktime.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/exaktime/#connect).

### How do I connect ExakTime / Arcoro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ExakTime / Arcoro by UsefulAPI** and the URL `https://exaktime.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Arcoro API key**. Then install **ExakTime / Arcoro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ExakTime / Arcoro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Arcoro API key**. See [Before you connect](https://usefulapi.io/exaktime/#setup) for where to find it.

### Do I put my ExakTime / Arcoro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Arcoro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ExakTime / Arcoro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ExakTime / Arcoro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ExakTime / Arcoro.

### Can the AI change my ExakTime / Arcoro data?

Yes, if you approve it. 6 of the 32 ExakTime / Arcoro tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`exaktime_usage_status` is free). They do not change the limits of the ExakTime / Arcoro API, which still apply. Each subscription covers this ExakTime / Arcoro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `exaktime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `exaktime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `exaktime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ExakTime / Arcoro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `exaktime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ExakTime / Arcoro MCP server page](https://usefulapi.io/exaktime/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
