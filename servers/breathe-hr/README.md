# Breathe HR MCP server

> Read Breathe HR employees, absences, sickness and leave; create and review leave requests. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Breathe HR).

- Server URL: https://breathe-hr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/breathe-hr/

## Connect Breathe HR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Breathe HR by UsefulAPI, URL https://breathe-hr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Breathe%20HR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbreathe-hr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http breathe-hr https://breathe-hr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install breathe-hr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Breathe HR by UsefulAPI' https://breathe-hr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add breathe-hr --url https://breathe-hr.usefulapi.io/mcp`, then `codex mcp login breathe-hr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Breathe HR by UsefulAPI, URL https://breathe-hr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Breathe HR by UsefulAPI, URL https://breathe-hr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://breathe-hr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Breathe HR API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Breathe, an account administrator enables the API and copies the key from **Configure → Settings → API setup**. Production keys start with `prod`; a `sandbox-` key connects to the Breathe sandbox instead. Your key is used only to call the Breathe HR API on your behalf; it is never shown to anyone.

## Example requests

- Who is off on holiday next week, and for how many days each?
- How many holiday days has Jane Smith used and how many are left?
- Show leave requests starting next week with their approval status.
- How many sickness absences did we have last month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Breathe HR server only.

## Tools (29)

### Read only (22)

- `breathehr_get_account`: Get account. The Breathe HR account (company) this API key belongs to: id, name, domain and enabled modules.
- `breathehr_list_departments`: List departments. List the company's departments (id, name). Use the ids to filter absences, leave, sickness and pay.
- `breathehr_list_divisions`: List divisions. List the company's divisions (id, name). All of them are returned in one reply.
- `breathehr_list_locations`: List locations. List the company's work locations (id, name). All of them are returned in one reply.
- `breathehr_list_working_patterns`: List working patterns. List the working patterns (hours per weekday, total weekly hours, default flag). All of them are returned in one reply.
- `breathehr_list_holiday_allowances`: List holiday allowances. List the holiday allowance schemes (id, default flag, year\_1 to year\_10 = the allowance for each year of service, created\_at, updated\_at). All of them are returned in one reply.
- `breathehr_list_other_leave_reasons`: List other leave reasons. List the reasons for non-holiday leave (e.g. compassionate, jury service). Use the ids to filter absences. All of them are returned in one reply.
- `breathehr_list_employees`: List employees. List employees with job title, department, division, location, line manager, holiday approver, working pattern, join/leaving dates and status. Bank details and National Insurance numbers are never returned.
- `breathehr_get_employee`: Get employee. One employee's record by id (personal and job details, contacts, manager, working pattern). Bank details and NI number are never returned.
- `breathehr_get_holiday_years`: Get holiday years (allowance balance). An employee's holiday years: start/end, allowance, days or hours taken, booked and remaining. Pass for\_date to get only the year that contains that date.
- `breathehr_list_absences`: List absences. List approved absences (holiday and other leave) with employee, dates, half days, days deducted and cancelled flag. Filter by employee, department, type, other-leave reason and dates.
- `breathehr_list_leave_requests`: List leave requests. List leave requests (pending, approved, rejected and cancelling requests) with employee, dates, half days, type, status and notes. Filter by employee, department and start-date range.
- `breathehr_get_leave_request`: Get leave request. One leave request by id, with its status.
- `breathehr_list_sicknesses`: List sickness records. List sickness absence records (health data): employee, sickness type, dates, half days, days deducted, status (open, returned, closed…) and reason. Filter by employee, department and start-date range.
- `breathehr_list_salaries`: List salaries. List salary records (amount, basis, payment schedule, start date) for the whole company, one employee or one department.
- `breathehr_list_bonuses`: List bonuses. List bonus records (amount, date, description) for the whole company, one employee or one department.
- `breathehr_list_benefits`: List benefits. List employee benefits (type, value, start/end) for the whole company, one employee or one department.
- `breathehr_list_employee_jobs`: List employee jobs. List job history records (job title, start/end dates, department, location) for all employees or one employee.
- `breathehr_list_training_courses`: List training courses. List employee training records (course name, type, status, dates, cost) for all employees or one employee.
- `breathehr_list_expense_claims`: List expense claims. List expense claims (employee, total, state, approver) filtered by employee and state.
- `breathehr_list_expenses`: List expenses. List individual expense items (date, description, type, amount, VAT, project). By default only unclaimed items; set include\_claimed to see all.
- `breathehr_list_change_requests`: List change requests. List employee self-service change requests (field, requested value, approval state) for all employees or one employee. Requested values of bank and NI fields are redacted.

### Changes data (3)

- `breathehr_create_leave_request`: Create leave request. WRITE: request leave for an employee (holiday by default, or other leave). It is created as a request, then follows the account's approval rules; the employee's approver is notified. Each call creates a new request.
- `breathehr_approve_leave_request`: Approve leave request. WRITE: approve a pending leave request; it becomes an absence and is deducted from the allowance. Recorded as done by the "API Employee".
- `breathehr_reject_leave_request`: Reject leave request. WRITE: reject a pending leave request with a reason the employee will see. Recorded as done by the "API Employee".

### Your UsefulAPI plan (4)

- `breathehr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `breathehr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Breathe HR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `breathehr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Breathe HR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `breathehr_cancel_subscription`: Cancel the paid plan. Cancel every paid Breathe HR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run breathehr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Breathe HR in Claude or ChatGPT?

See who is off and for how many days. Check an employee's holiday allowance and days left. Review leave requests and their approval status. Look through employees, departments and expense claims. Request leave and approve or reject leave requests. See [what you can do](https://usefulapi.io/breathe-hr/#uses) for the details.

### Is this an official Breathe HR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Breathe HR. The server calls the Breathe HR API with your own Breathe HR access, so it sees only the data that your account can see.

### Does this server handle personal data?

Yes. This server returns personal data about your employees, including sickness records. Sickness records are health data under GDPR Article 9: you need your own lawful basis to process them with an AI client. Bank details and national insurance numbers are never returned. See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Breathe HR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Breathe HR by UsefulAPI** and the URL `https://breathe-hr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Breathe HR API key**. Then turn on **Breathe HR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http breathe-hr https://breathe-hr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/breathe-hr/#connect).

### How do I connect Breathe HR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Breathe HR by UsefulAPI** and the URL `https://breathe-hr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Breathe HR API key**. Then install **Breathe HR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Breathe HR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Breathe HR API key**. See [Before you connect](https://usefulapi.io/breathe-hr/#setup) for where to find it.

### Do I put my Breathe HR key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Breathe HR API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Breathe HR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Breathe HR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Breathe HR.

### Can the AI change my Breathe HR data?

Yes, if you approve it. 3 of the 25 Breathe HR tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`breathehr_usage_status` is free). They do not change the limits of the Breathe HR API, which still apply. Each subscription covers this Breathe HR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `breathehr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `breathehr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `breathehr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Breathe HR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `breathehr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Breathe HR MCP server page](https://usefulapi.io/breathe-hr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
