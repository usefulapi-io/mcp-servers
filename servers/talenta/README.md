# Talenta MCP server

> Read employee, attendance, leave, payroll and recruitment data. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Talenta).

- Server URL: https://talenta.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/talenta/

## Connect Talenta to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Talenta by UsefulAPI, URL https://talenta.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Talenta%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftalenta.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http talenta https://talenta.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install talenta@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Talenta by UsefulAPI' https://talenta.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add talenta --url https://talenta.usefulapi.io/mcp`, then `codex mcp login talenta`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Talenta by UsefulAPI, URL https://talenta.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Talenta by UsefulAPI, URL https://talenta.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://talenta.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID (HMAC username)**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the [Mekari Developer Center](https://developers.mekari.com/) open the Talenta product, create an application and copy its **Client ID** and **Client Secret** (the company owner must request API access first: see the [Talenta HMAC guide](https://help-center.talenta.co/hc/en-us/articles/11617708664473-How-to-Set-Talenta-s-HMAC-API-Access)). When you create the application, tick the permission scopes of the data you want to use, including **Get All Employee v3**, which this login checks. Use a dedicated application with only the needed scopes; Payroll access can be unchecked and Talenta also offers field masking. Requested employee, payroll, bank, tax, family and recruitment data passes to your chosen AI client and its LLM provider; connect only where your company policy permits this disclosure. These tools only read data. Revoke or delete the HMAC application in Mekari Developer Center to stop access. Billing follows the verified company and environment; rotating credentials keeps that identity.

## Example requests

- Who joined the company this month, and in which branch?
- Which employees have not clocked in today?
- Show pending time off requests for next week.
- How many candidates are in each stage of our open jobs?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company and environment, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company and environment, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company and environment, 1,000,000 tool calls / month

Each paid plan covers this Talenta server only.

## Tools (34)

### Read only (30)

- `talenta_list_employees`: List employees. List the employees of the company (Talenta Data API v3) with name, employee id, email, branch, organization, job position, employment status, join/resign dates and more. Filter by user ids, email, branch, organization, job position, job level, employment status, or join/created/modified dates. `include` adds sub-objects (approval line, family, education, payroll info, custom fields); use it sparingly, it slows the call. Contains personal data.
- `talenta_get_employee`: Get employee. One employee by Talenta user id: personal data, employment, family, education, payroll info, custom fields and access role. Contains personal data.
- `talenta_get_employment_info`: Get employment info. Employment details of one employee (branch, class, grade, job, contract and probation dates, approval line). Give exactly one of user\_id, employee\_id or email.
- `talenta_list_family_info`: List employee family members. Family members of one employee (name, relationship, birth date, marital status, ID number). Contains personal data. Give exactly one of user\_id or employee\_id.
- `talenta_list_formal_education`: List employee formal education. Formal education history of one employee (degree, institution, major, years, score). Give exactly one of user\_id or employee\_id.
- `talenta_get_company_info`: Get company info. The company's profile: name, address, phone, email, BPJS and tax numbers.
- `talenta_list_branches`: List branches. List the company's branches with address, province and tax details. Use the ids to filter employees.
- `talenta_list_organizations`: List organizations. List the company's organizations (departments) with parent organization and branch.
- `talenta_list_job_positions`: List job positions. List the company's job positions with level, parent position, branch and status.
- `talenta_list_job_levels`: List job levels. List the company's job levels with code, status and employee count.
- `talenta_list_employment_statuses`: List employment statuses. List the company's employment statuses (permanent, contract, ...) with ids for employee filters. The company is selected by the HMAC credentials.
- `talenta_list_time_off_requests`: List time off requests. Time off (leave) requests of the company in a date range, optionally for one user or one status.
- `talenta_time_off_balance_history`: Time off balance history. Per-employee time off balances over a period: beginning balance, taken, adjustment, expired, carry forward, ending balance, per policy.
- `talenta_time_off_balance_log`: Time off balance log. The log of time off balance changes (requests, adjustments, expiries) per employee and policy.
- `talenta_attendance_summary`: Attendance summary for a day. The attendance summary of all employees for one day: schedule, shift, clock in/out, breaks, overtime, time off. Filter by branch, organization, job level/position, or clock-in/out status (early, late, none).
- `talenta_list_live_attendance`: List live attendance of an employee. Live attendance records (check-in/out time, location, schedule) of one employee in a date range.
- `talenta_list_schedules`: List employee schedules. The current work schedule (shift pattern) of each employee, filterable by schedule name, branch and organization.
- `talenta_list_overtime_requests`: List overtime requests. Overtime requests in a date range (at most one year), with employee, date, duration, compensation type and status.
- `talenta_list_timesheets`: List timesheets. Company timesheet entries (activity, duration, task, assignee) in a date range.
- `talenta_list_payroll_info`: List employee payroll info. Payroll setup of the company's employees: tax status (PTKP), NPWP, BPJS numbers, bank account. Sensitive payroll and bank data. Filter by status, branch, organization, job position, employment status, job level, user ids or modified date.
- `talenta_get_payroll_report`: Get monthly payroll report. Company-wide payroll summary (salary detail) for one month. Sensitive payroll data. Optional filters by payment method, branch, organization, job level.
- `talenta_list_reimbursements`: List reimbursement requests. Reimbursement requests of the company with employee, policy, amount and approval/disbursement status. Filter by employee, status, policy or request date.
- `talenta_list_reprimands`: List reprimands. Reprimand letters (SP 1/2/3 or custom) with the employee, dates and status.
- `talenta_list_employee_transfers`: List employee transfers. Employee transfer and promotion requests with employee, type, effective date and approval status.
- `talenta_list_delegations`: List delegations. Approval/admin/time-off delegations between employees with dates and type.
- `talenta_list_jobs`: List recruitment jobs. Job openings of the company, newest first. Filter by keyword, branch, job position, or only those live on the career page.
- `talenta_get_job`: Get recruitment job. One job opening in full, with its hiring stages and custom questions.
- `talenta_list_candidates`: List candidates. Candidate applications of the company, newest first. Search by name, filter by application date. Contains personal data.
- `talenta_get_candidate`: Get candidate application. One candidate application with personal data, education and work experience. Contains personal data (ID numbers, address, salary).
- `talenta_list_hiring_stages`: Hiring pipeline counts. For each job opening, how many candidates sit in each pipeline phase (screening, assessment, interview, job offer).

### Your UsefulAPI plan (4)

- `talenta_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `talenta_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Talenta tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `talenta_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Talenta (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `talenta_cancel_subscription`: Cancel the paid plan. Cancel every paid Talenta subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run talenta\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Talenta in Claude or ChatGPT?

Review new employees and their departments. Check attendance and leave. Inspect a payroll report. Review recruitment progress. See [what you can do](https://usefulapi.io/talenta/#uses) for the details.

### Is this an official Talenta product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Talenta. The server calls the Talenta API with your own Talenta access, so it sees only the data that your account can see.

### How do I connect Talenta to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Talenta by UsefulAPI** and the URL `https://talenta.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID (HMAC username)**, **Client secret** and **Environment**. Then turn on **Talenta by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http talenta https://talenta.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/talenta/#connect).

### How do I connect Talenta to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Talenta by UsefulAPI** and the URL `https://talenta.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID (HMAC username)**, **Client secret** and **Environment**. Then install **Talenta by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Talenta MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID (HMAC username)**, **Client secret** and **Environment**. See [Before you connect](https://usefulapi.io/talenta/#setup) for where to find them.

### Do I put my Talenta key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID (HMAC username)**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Talenta credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Talenta API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Talenta.

### Can the AI change my Talenta data?

All 30 Talenta tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`talenta_usage_status` is free). They do not change the limits of the Talenta API, which still apply. Each subscription covers this Talenta server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `talenta_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `talenta_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `talenta_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Talenta tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `talenta_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Talenta MCP server page](https://usefulapi.io/talenta/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
