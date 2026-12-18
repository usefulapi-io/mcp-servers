# PeopleForce MCP server

> Read employees, leave, timesheets and recruitment candidates in PeopleForce. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PeopleForce).

- Server URL: https://peopleforce.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/peopleforce/

## Connect PeopleForce to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PeopleForce by UsefulAPI, URL https://peopleforce.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PeopleForce%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpeopleforce.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http peopleforce https://peopleforce.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install peopleforce@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PeopleForce by UsefulAPI' https://peopleforce.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add peopleforce --url https://peopleforce.usefulapi.io/mcp`, then `codex mcp login peopleforce`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PeopleForce by UsefulAPI, URL https://peopleforce.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PeopleForce by UsefulAPI, URL https://peopleforce.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://peopleforce.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PeopleForce Company API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in PeopleForce → **Settings → API keys** (the API needs the Professional plan). Use a Company key, not a Career key. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who joined our company in the last 30 days, and in which departments?
- Which leave requests are waiting for approval right now?
- How many hours did each team log last month compared with the expected minutes?
- List the open vacancies in London and the candidates in the final interview stage.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PeopleForce server only.

## Tools (25)

### Read only (21)

- `peopleforce_list_employees`: List employees. List employees with status, job position, department, division, location, manager and hire date. Filter by status, ids, emails or employee numbers.
- `peopleforce_get_employee`: Get an employee. Get one employee by id with contact, job, department, division, location and manager fields.
- `peopleforce_list_terminated_employees`: List terminated employees. List employees who left, with termination date and comment.
- `peopleforce_list_employee_leave_balances`: List an employee's leave balances. List one employee's leave balances per leave type, with the effective date.
- `peopleforce_list_employee_tasks`: List an employee's tasks. List onboarding or HR tasks assigned to one employee.
- `peopleforce_list_departments`: List departments. List departments with parent, manager and level.
- `peopleforce_list_divisions`: List divisions. List divisions.
- `peopleforce_list_locations`: List locations. List office and work locations with time zone and country.
- `peopleforce_list_teams`: List teams. List teams with the team lead and team members.
- `peopleforce_list_positions`: List positions. List job positions (titles).
- `peopleforce_list_job_profiles`: List job profiles. List job profiles with job group and salary band limits.
- `peopleforce_list_leave_requests`: List leave requests. List leave requests with state, dates, amount, leave type and approvals. Filter by employee, state or date range.
- `peopleforce_list_pending_leave_requests`: List pending leave requests. List leave requests waiting for approval.
- `peopleforce_get_leave_request`: Get a leave request. Get one leave request by id with its entries and approvals.
- `peopleforce_list_leave_types`: List leave types. List leave types (for example vacation or sick leave) with unit and colour.
- `peopleforce_list_holidays`: List public holidays. List public holidays with their date and holiday policy.
- `peopleforce_list_timesheets`: List monthly timesheets. List monthly timesheet totals per employee: expected, worked, break and leave minutes.
- `peopleforce_list_timesheet_entries`: List timesheet entries. List clock-in and clock-out entries in a date range, with minutes and type. Filter by approval status.
- `peopleforce_list_recruitment_vacancies`: List vacancies. List open and closed job vacancies with title, pipeline, location and dates.
- `peopleforce_get_recruitment_vacancy`: Get a vacancy. Get one vacancy by id with its pipeline, hiring lead and description.
- `peopleforce_list_recruitment_candidates`: List candidates. List job candidates with contact fields, skills and their applications. Filter by email, vacancy or pipeline stage.

### Your UsefulAPI plan (4)

- `peopleforce_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `peopleforce_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PeopleForce tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `peopleforce_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PeopleForce (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `peopleforce_cancel_subscription`: Cancel the paid plan. Cancel every paid PeopleForce subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run peopleforce\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PeopleForce in Claude or ChatGPT?

Track new joiners and leavers. See the leave requests waiting for approval. Check an employee's leave balances. Compare logged hours with expected minutes. Review open vacancies and their candidates. Map departments, teams and locations. See [what you can do](https://usefulapi.io/peopleforce/#uses) for the details.

### Is this an official PeopleForce product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PeopleForce. The server calls the PeopleForce API with your own PeopleForce access, so it sees only the data that your account can see.

### How do I connect PeopleForce to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PeopleForce by UsefulAPI** and the URL `https://peopleforce.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PeopleForce Company API key**. Then turn on **PeopleForce by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http peopleforce https://peopleforce.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/peopleforce/#connect).

### How do I connect PeopleForce to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PeopleForce by UsefulAPI** and the URL `https://peopleforce.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PeopleForce Company API key**. Then install **PeopleForce by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PeopleForce MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PeopleForce Company API key**. See [Before you connect](https://usefulapi.io/peopleforce/#setup) for where to find it.

### Do I put my PeopleForce key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PeopleForce Company API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PeopleForce credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PeopleForce API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PeopleForce.

### Can the AI change my PeopleForce data?

All 21 PeopleForce tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`peopleforce_usage_status` is free). They do not change the limits of the PeopleForce API, which still apply. Each subscription covers this PeopleForce server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `peopleforce_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `peopleforce_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `peopleforce_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PeopleForce tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `peopleforce_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PeopleForce MCP server page](https://usefulapi.io/peopleforce/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
