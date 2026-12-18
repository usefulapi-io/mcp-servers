# PaySpace MCP server

> Read PaySpace employees, organization, payroll runs, payslips and leave records. Read-only. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PaySpace).

- Server URL: https://payspace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/payspace/

## Connect PaySpace to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PaySpace by UsefulAPI, URL https://payspace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PaySpace%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpayspace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http payspace https://payspace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install payspace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PaySpace by UsefulAPI' https://payspace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add payspace --url https://payspace.usefulapi.io/mcp`, then `codex mcp login payspace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PaySpace by UsefulAPI, URL https://payspace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PaySpace by UsefulAPI, URL https://payspace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://payspace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A company administrator creates them in PaySpace under **Config \> Basic Settings \> General Company \> Integrations \> API Credentials** (the secret is shown only once, copy it when you save). The values are used only to get short-lived access tokens and read from the PaySpace API on your behalf; they are never shown to anyone. Employee, payslip and leave records are personal data.

## Example requests

- Who are the active employees in our company, and which department is each in?
- Show the payslip lines for March 2026 and total the gross pay per employee.
- Which leave applications were submitted in October 2026?
- List the organization units and how many positions each has.
- Which employees were terminated this year?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this PaySpace server only.

## Tools (25)

### Read only (21)

- `payspace_list_companies`: List companies. List the companies (id, code, name, group) the API credentials can access. Company ids go into the company\_id argument of the other tools. From the token reply of POST /connect/token.
- `payspace_list_employees`: List employees. List active employees of a company with their biographical details (name, employee number, contact, dates). Personal data. GET /odata/v2.0/{company}/Employee. Use payspace\_list\_all\_employees to include terminated employees.
- `payspace_list_all_employees`: List all employees (incl. terminated). List all employees of a company including terminated ones. Personal data.
- `payspace_get_employee`: Get an employee. Get one employee's biographical record by EmployeeId (the numeric id from payspace\_list\_employees). Personal data. GET /odata/v2.0/{company}/Employee({id}).
- `payspace_list_employee_positions`: List employee positions. List employee position records (job, organization unit, grade, manager, effective dates).
- `payspace_list_employment_statuses`: List employment statuses. List employee employment status records (hire, termination, reason, dates).
- `payspace_list_suspensions`: List employee suspensions. List employee suspension records.
- `payspace_list_organization_units`: List organization units. List the organization hierarchy units (departments, divisions, cost centres) of a company.
- `payspace_list_organization_positions`: List organization positions. List the organization positions (position details) defined for a company.
- `payspace_list_jobs`: List jobs. List the jobs defined in job management for a company.
- `payspace_list_regions`: List regions. List the company's regions.
- `payspace_list_payroll_frequencies`: List payroll frequencies. List the payroll frequencies of a company (the CompanyFrequency lookup). A value goes into the frequency argument of payspace\_list\_payroll\_components, payspace\_list\_payroll\_runs and payspace\_list\_recurring\_components.
- `payspace_list_payroll_runs`: List payroll runs. List the payroll runs (periods) of a company for one frequency (the CompanyRun lookup). A value goes into the period argument of payspace\_list\_payroll\_components and payspace\_list\_recurring\_components.
- `payspace_list_payroll_components`: List payroll components. List the company's payroll components (earnings, deductions, contributions) with their codes, for one payroll frequency and run. Get frequency from payspace\_list\_payroll\_frequencies and period from payspace\_list\_payroll\_runs.
- `payspace_list_recurring_components`: List an employee's recurring components or loans. List the recurring payroll components (EmployeeComponent) or loans (EmployeeLoan) of ONE employee for a payroll frequency and run. Personal data (pay). Get frequency from payspace\_list\_payroll\_frequencies and period from payspace\_list\_payroll\_runs. GET /odata/v2.0/{company}/{entity}?frequency=&period=&$filter=EmployeeNumber eq '...'.
- `payspace_list_payslips`: List payslips for a month. List employee payslips (totals per employee) for a calendar year and month. Personal data (pay).
- `payspace_list_payslip_lines`: List payslip lines for a month. List the payslip lines (one per component per employee: code, description, amount) for a calendar year and month. Personal data (pay).
- `payspace_list_leave_applications`: List leave applications. List employee leave applications (type, dates, days, status). Give year and month together for the applications that affected that month's leave balance. For a date range, one call with a filter on LeaveStartDate / LeaveEndDate is cheaper than one call per month. Filter and order fields: EmployeeNumber, LeaveType, LeaveStatus, LeaveStartDate, LeaveEndDate, NoOfDays, LastModifiedDate. Personal data (absence).
- `payspace_list_leave_adjustments`: List leave adjustments. List employee leave adjustments (manual changes to leave balances). Personal data.
- `payspace_list_leave_entitlements`: List leave entitlements. List employee leave setup entitlements (leave type, days per cycle).
- `payspace_list_records`: List records of another entity. List records of another read-only entity set: CompanyEmploymentCategory, CompanyEmploymentSubCategory, CompanyLeaveReason, CompanyPositionFamily, CompanyPositionFunctionArea, CompanyTrainingCourse, CompanyQualification, CostingProjectActivity, OrganizationGrade, EmployeeAsset, EmployeeClaim, EmployeeDependant, EmployeeIncident, EmployeePayRate, EmployeeProject, EmployeeQualification, EmployeeSkill, EmployeeOutOfOffice. GET /odata/v2.0/{company}/{entity}. Employee-level entities contain personal data.

### Your UsefulAPI plan (4)

- `payspace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `payspace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PaySpace tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `payspace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PaySpace (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `payspace_cancel_subscription`: Cancel the paid plan. Cancel every paid PaySpace subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run payspace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PaySpace in Claude or ChatGPT?

List active employees with their positions and departments. Total the payslip lines per employee for a month. See the leave applications of a month. Find terminated employees. Review the organization structure. Check leave entitlements and manual adjustments. See [what you can do](https://usefulapi.io/payspace/#uses) for the details.

### Is this an official PaySpace product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PaySpace. The server calls the PaySpace API with your own PaySpace access, so it sees only the data that your account can see.

### How do I connect PaySpace to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PaySpace by UsefulAPI** and the URL `https://payspace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **PaySpace by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http payspace https://payspace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/payspace/#connect).

### How do I connect PaySpace to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PaySpace by UsefulAPI** and the URL `https://payspace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **PaySpace by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PaySpace MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/payspace/#setup) for where to find them.

### Do I put my PaySpace key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PaySpace credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PaySpace API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PaySpace.

### Can the AI change my PaySpace data?

All 21 PaySpace tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`payspace_usage_status` is free). They do not change the limits of the PaySpace API, which still apply. Each subscription covers this PaySpace server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `payspace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `payspace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `payspace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PaySpace tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `payspace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PaySpace MCP server page](https://usefulapi.io/payspace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
