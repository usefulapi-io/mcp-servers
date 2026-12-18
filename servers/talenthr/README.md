# TalentHR MCP server

> Read employees, leave, recruiting and reports; book or decide leave and add applicant notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TalentHR).

- Server URL: https://talenthr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/talenthr/

## Connect TalentHR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TalentHR by UsefulAPI, URL https://talenthr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TalentHR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftalenthr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http talenthr https://talenthr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install talenthr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TalentHR by UsefulAPI' https://talenthr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add talenthr --url https://talenthr.usefulapi.io/mcp`, then `codex mcp login talenthr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TalentHR by UsefulAPI, URL https://talenthr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TalentHR by UsefulAPI, URL https://talenthr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://talenthr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TalentHR API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in TalentHR → **Settings → Domain settings → API**. Choose a **read-only** key if you only want to look things up: the three write tools then answer with a permission error. HR data is personal data, so give the key to this connection only if you are allowed to. Only connect HR data you are authorized to process with your chosen AI client and its LLM provider: requested employee, candidate, compensation, asset and time-off records reach those services; API keys do not. A customer API-enabled plan is required, and vendor charges are separate. Time-off booking emails the manager (or the employee if the manager is unavailable); approving/rejecting emails the employee. Preapproved requests bypass manager approval when permitted. Recruiting notes are internal. No request is automatically retried; check TalentHR after an uncertain write. Revoke the dedicated API key in TalentHR to stop access. Usage/billing follows the tenant domain when readable, otherwise the key; rotating a key without domain-settings access can change that identity.

## Example requests

- Who is on vacation next week, and who has a request still waiting for approval?
- How many vacation days does Maria Ionescu have left this year?
- Show our headcount by department and the hires and leavers of the last 12 months.
- List the applicants for the open Sales Manager position and add a note to the latest one.

## Pricing

- Free: $0 per TalentHR tenant/key, 50 tool calls / month
- Pro: $15/mo · $150/yr per TalentHR tenant/key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per TalentHR tenant/key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per TalentHR tenant/key, 1,000,000 tool calls / month

Each paid plan covers this TalentHR server only.

## Tools (33)

### Read only (26)

- `talenthr_list_employees`: List employees (directory). List the company's employees from the TalentHR directory with name, e-mail, job title, department, division, location, employment status, manager id, hire date and phone. Paged (limit max 100): use next\_offset to continue. Filter by location, department, division or employment status (emp\_state) with `filter`; get the ids from talenthr\_get\_directory\_filters. Use `custom_fields` to add extra field slugs (from the company's custom fields). Returns personal data; summarize only what the user asked for.
- `talenthr_get_directory_filters`: Get directory filters. List the valid filter options (departments, divisions, locations, employment statuses) with their ids, to build the `filter` argument of talenthr\_list\_employees and talenthr\_get\_calendar.
- `talenthr_get_employee`: Get an employee. Get one employee's profile: birth date, hire and termination date, personal e-mail, work phone, address, nationality, gender, job title, department, division, location, role, seniority and custom fields. Contains sensitive personal data (it can include the SSN); only fetch it when the user asked about that person.
- `talenthr_get_employee_job`: Get an employee's job history. Get one employee's job information: employment status history, manager records, job records (title, department, location over time), compensation records and benefits. Compensation is sensitive; only fetch it when the user asked.
- `talenthr_get_organization_chart`: Get the organization chart. List all current employees with their manager (reports\_to\_employee\_id), job title and role, to answer who reports to whom.
- `talenthr_list_departments`: List departments. List all departments of the company with their ids (the ids are what talenthr\_list\_employees filters and employee records refer to).
- `talenthr_list_divisions`: List divisions. List all divisions of the company with their ids (the ids are what talenthr\_list\_employees filters and employee records refer to).
- `talenthr_list_locations`: List locations. List all locations (with address and remote flag) of the company with their ids (the ids are what talenthr\_list\_employees filters and employee records refer to).
- `talenthr_list_job_titles`: List job titles. List all job titles of the company with their ids (the ids are what talenthr\_list\_employees filters and employee records refer to).
- `talenthr_list_time_off_types`: List time off types. List the time off types (vacation, sick leave, ...) with id, yearly budget, whether approval is needed and whether it is paid. The id is needed to book a request with talenthr\_create\_time\_off\_request.
- `talenthr_list_employee_time_off_requests`: List an employee's time off requests. List one employee's time off requests (dates, type, days, approved or pending, canceled). Paged: use next\_offset to continue. A request with approved=null is still pending.
- `talenthr_get_employee_time_off_budgets`: Get an employee's time off balances. Get one employee's time off budgets per type and cycle: budget, original budget, used days and accrual figures, i.e. how many days they have left. Optionally limit to the current cycle (active) or one cycle id.
- `talenthr_get_calendar`: Get the time off calendar. Who is off when: employees with their time off requests and the holidays for a date range. Without end\_date the range runs to the end of the start month (max 2 years). Without a filter it includes every employee (also terminated). Filter with keys time\_off (pending, approved), department, division, location, emp\_state and time\_off\_type (e.g. time\_off=pending,approved;department=6), or one employee with employee\_id.
- `talenthr_list_holidays`: List holidays. List the company holidays of a year (current year by default) with date and who they apply to.
- `talenthr_list_benefits`: List benefits. List the company's benefits with category, cost, dates and who they are required for. Optional `filter` with keys location, department, division, job\_title, emp\_state and employee (e.g. location=36;emp\_state=1,2).
- `talenthr_get_employee_benefits`: Get an employee's benefits. List the benefits one employee has (category, cost, start and end date).
- `talenthr_list_assets`: List company assets. List the company's assets (laptops, phones, subscriptions, memberships) with status, category, serial number, cost, purchase and warranty dates. Paged: use next\_offset to continue. `search` matches name, description or category; `filter` takes status and category ids (e.g. status=1,2;category=19).
- `talenthr_get_employee_assets`: Get an employee's assets. List the assets (inventory and memberships) assigned to one employee. Paged: use next\_offset to continue.
- `talenthr_list_job_positions`: List job positions. List the company's job positions (open and closed) with title, status, location, department, publish date and the hiring steps. The id is used to list a position's applicants.
- `talenthr_list_job_position_applicants`: List applicants of a job position. List the applicants of one job position with contact data, current hiring step and whether they are disqualified. Paged: use next\_offset to continue. `search` matches first name, last name and e-mail.
- `talenthr_list_applicants`: List all applicants. List every candidate across all job positions with contact data and the number of applications. Paged: use next\_offset to continue. `search` matches first name, last name and e-mail; `starred_only` returns only the starred candidates (the talent pool).
- `talenthr_get_applicant`: Get an applicant. Get one candidate with contact data, description, CV info and all applications with the hiring step each one is in. The application ids are used by talenthr\_create\_applicant\_note.
- `talenthr_get_headcount_report`: Get the headcount report. Headcount per month over a period (total and optionally grouped by gender, location, department, division, ...), plus the current headcount.
- `talenthr_get_hires_leaves_report`: Get the hires and leaves report. Hires, terminations and attrition rate per month over a period.
- `talenthr_get_time_off_report`: Get the time off report. Approved, non-canceled time off summarized per month and per weekday, split by time off type, for a period.
- `talenthr_list_time_tracking_entries`: List time tracking entries. List time tracking entries across all employees (start, end, duration, tags) for a period or date range. Paged: use next\_offset to continue. working\_now=true lists only running timers. Needs a key whose user may see everyone's time tracking.

### Changes data (3)

- `talenthr_create_time_off_request`: Book a time off request. WRITE: book a time off request for an employee (talenthr\_list\_time\_off\_types gives the type id). Unless preapproved=true, TalentHR automatically E-MAILS THE EMPLOYEE'S MANAGER to approve or reject it. preapproved=true auto-approves it when the key's user is allowed to (so no manager decides): only use it when the user explicitly said the time off is already approved. Dates must be within one year from today and inside a time off cycle. Optionally give amount\_options (days per date: 1, 0.5, 0 for non-working days; every date from start to end needs a value); when omitted TalentHR works it out. Cannot be undone through this server.
- `talenthr_reply_time_off_request`: Approve or reject a time off request. WRITE: approve (accept=true) or reject (accept=false) a pending time off request. TalentHR automatically E-MAILS THE EMPLOYEE the decision. A request that was already answered or canceled cannot be answered again. Only do this when the user explicitly asked for that decision on that request (find ids with talenthr\_list\_employee\_time\_off\_requests or talenthr\_get\_calendar).
- `talenthr_create_applicant_note`: Add a note to a job application. WRITE: add an internal note to a job application (visible to the hiring team in TalentHR; no one is e-mailed). Needs the job position id and the application id (talenthr\_get\_applicant lists an applicant's applications with their job\_position\_id). Notes cannot be edited or deleted through this server.

### Your UsefulAPI plan (4)

- `talenthr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `talenthr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TalentHR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `talenthr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TalentHR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `talenthr_cancel_subscription`: Cancel the paid plan. Cancel every paid TalentHR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run talenthr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TalentHR in Claude or ChatGPT?

Review team availability. Check leave balances. Review headcount trends. Book agreed time off. Respond to pending leave. Record a recruiting note. See [what you can do](https://usefulapi.io/talenthr/#uses) for the details.

### Is this an official TalentHR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TalentHR. The server calls the TalentHR API with your own TalentHR access, so it sees only the data that your account can see.

### How do I connect TalentHR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TalentHR by UsefulAPI** and the URL `https://talenthr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TalentHR API key**. Then turn on **TalentHR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http talenthr https://talenthr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/talenthr/#connect).

### How do I connect TalentHR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TalentHR by UsefulAPI** and the URL `https://talenthr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TalentHR API key**. Then install **TalentHR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TalentHR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TalentHR API key**. See [Before you connect](https://usefulapi.io/talenthr/#setup) for where to find it.

### Do I put my TalentHR key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TalentHR API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TalentHR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TalentHR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TalentHR.

### Can the AI change my TalentHR data?

Yes, if you approve it. 3 of the 29 TalentHR tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`talenthr_usage_status` is free). They do not change the limits of the TalentHR API, which still apply. Each subscription covers this TalentHR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `talenthr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `talenthr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `talenthr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TalentHR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `talenthr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TalentHR MCP server page](https://usefulapi.io/talenthr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
