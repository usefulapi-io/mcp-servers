# Jet HR MCP server

> Read Jet HR employees, absences, clockings, payroll; create, approve, delete leave; create expenses. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Jet HR).

- Server URL: https://jet-hr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jet-hr/

## Connect Jet HR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Jet HR by UsefulAPI, URL https://jet-hr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jet%20HR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjet-hr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jet-hr https://jet-hr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jet-hr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Jet HR by UsefulAPI' https://jet-hr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jet-hr --url https://jet-hr.usefulapi.io/mcp`, then `codex mcp login jet-hr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Jet HR by UsefulAPI, URL https://jet-hr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Jet HR by UsefulAPI, URL https://jet-hr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jet-hr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jet HR API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A Jet HR admin creates the token in Jet HR under **Company Settings (Impostazioni azienda) → API → + Nuova**. Choose Accessible resources: All (or pick the resources you want to use; read-only is fine for reports), then copy the token (it starts with `T_` and is shown only once). Your token is used only to call the Jet HR API on your behalf; it is never shown to anyone.

## Example requests

- Who is on leave next week, and which absence requests are still pending?
- List all employees whose contract ends in the next 90 days.
- Approve the pending holiday request of Maria Rossi.
- Show the payslips of last month for the Milan headquarters.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Jet HR server only.

## Tools (37)

### Read only (29)

- `jethr_list_employees`: List employees. List the company's employees with the full record: name, fiscal code, work and personal email, job title and level, contract kind and dates, annual gross salary (RAL), manager, headquarters and custom fields. Contains personal data; for a lighter list use jethr\_list\_employee\_overviews. Paged: pass next\_page as page.
- `jethr_get_employee`: Get an employee. One employee's full record (contract, salary, manager, headquarters, custom fields).
- `jethr_list_employee_overviews`: List employees (overview). List employees with the lighter overview record: name, fiscal code, work email, job title, contract dates, probation end, manager, headquarters and custom fields (no salary or personal contact data). Needs only the employee\_overview:read scope. Paged: pass next\_page as page.
- `jethr_get_employee_overview`: Get an employee (overview). One employee's overview record (job title, contract dates, manager, headquarters, custom fields).
- `jethr_list_terminations`: List terminations. List employee terminations (resignations and dismissals recorded in Jet HR). Paged: pass next\_page as page.
- `jethr_list_hirings`: List hirings. List hiring processes (drafts and onboarding in progress), optionally by status (for example INCOMPLETE or COMPLETED). Paged: pass next\_page as page.
- `jethr_get_hiring`: Get a hiring. One hiring process with its status and data.
- `jethr_list_contractors`: List contractors. List external contractors (collaborators) and their collaborations, optionally filtered by contractor, linked employee or a collaboration date window. Paged: pass next\_page as page.
- `jethr_get_contractor`: Get a contractor. One contractor with their collaborations.
- `jethr_list_absence_requests`: List presence and absence requests. List leave, sickness, remote-work and other presence/absence requests with status (APPROVED, REJECTED, PENDING), kind, dates, hours, note and approver. Filters combine with AND. Use status filtering on the result for pending requests. Paged: pass next\_page as page.
- `jethr_list_absence_policies`: List absence policies. List the company's absence policies with their active request kinds (codename, name, approval and attachment rules) and the employees assigned to each. The codename is what jethr\_create\_absence\_request needs. Paged: pass next\_page as page.
- `jethr_get_absence_request_kind`: Get an absence request kind. One absence request kind setting: codename, whether it needs approval or a note, whether it can be requested in hours or days, duration limits.
- `jethr_list_clockings`: List clockings. List time-clock events (in, out, work and break start/end, overtime) with employee, timestamp, method (web, mobile, badge, QR code), workplace and location. Paged: pass next\_page as page.
- `jethr_list_payrolls`: List payrolls. List the company's monthly payrolls (year and month, status and totals). Sensitive financial data. Paged: pass next\_page as page.
- `jethr_list_payslips`: List payslips. List employee payslips, optionally for one employee, year or month. Sensitive payroll data. Paged: pass next\_page as page.
- `jethr_list_bonuses`: List bonuses. List payroll bonuses (employee, payroll month, amount, kind, note), optionally for one employee, year or month. Paged: pass next\_page as page.
- `jethr_list_bonus_kinds`: List bonus kinds. List the bonus kinds (categories) the company can use in payroll. Paged: pass next\_page as page.
- `jethr_list_fringe_benefits`: List fringe benefits. List fringe benefits assigned in payroll (employee, payroll month, amount, kind), optionally for one employee, year or month. Paged: pass next\_page as page.
- `jethr_list_fringe_benefit_kinds`: List fringe benefit kinds. List the fringe benefit kinds (categories) available in payroll. Paged: pass next\_page as page.
- `jethr_list_payslip_extra_deductions`: List payslip extra deductions. List extra deductions applied to payslips (employee, payroll month, amount, kind), optionally for one employee, year or month. Paged: pass next\_page as page.
- `jethr_list_payslip_extra_deduction_kinds`: List payslip extra deduction kinds. List the extra deduction kinds (categories) available on payslips. Paged: pass next\_page as page.
- `jethr_list_documents`: List documents. List documents stored in Jet HR (payslips, contracts and other files): metadata per document, optionally by employee, kind name, payroll period or last-update window. Paged: pass next\_page as page.
- `jethr_list_expenses`: List expense reimbursement requests. List expense reimbursement requests (employee, amount, currency, kind, description, payment date, receipts, status). Paged: pass next\_page as page.
- `jethr_list_expense_policies`: List expense policies. List the company's expense policies (which expense kinds and limits apply to which employees). Paged: pass next\_page as page.
- `jethr_list_devices`: List devices. List company devices (laptops, phones...) and the employee each is assigned to, optionally by employee or device uuid. Paged: pass next\_page as page.
- `jethr_get_device`: Get a device. One company device with its assignment.
- `jethr_list_company_headquarters`: List company headquarters. List the company's headquarters (legal and operative sites), optionally by kind. Paged: pass next\_page as page.
- `jethr_list_company_ccnl`: List company CCNL. List the national collective labour agreements (CCNL) the company applies. Paged: pass next\_page as page.
- `jethr_list_trip_refund_policies`: List trip daily refund policies. List the company's business-trip daily refund policies (needed as trip\_name for trip absence requests). Paged: pass next\_page as page.

### Changes data (4)

- `jethr_create_absence_request`: Create a presence or absence request. Create a leave, sickness, remote-work or other presence/absence request for an employee. WRITES to the company's HR records. codename is the request kind (from jethr\_list\_absence\_policies); give start\_date and end\_date for day requests, or start\_date + start\_time + time\_duration for hourly requests. send\_notification=true makes Jet HR notify the people involved (approvers/employee) and needs confirm\_notification=true; default false. Some kinds need extra fields (child data, trip data, sickness certificate): Jet HR answers with a validation error naming them.
- `jethr_update_absence_request`: Update, approve or reject an absence request. Change a presence/absence request: dates, hours, note, or its status (APPROVED, REJECTED, PENDING; give rejection\_reason when rejecting). WRITES to the company's HR records; approving or rejecting is visible to the employee, and send\_notification=true notifies the people involved (default false; needs confirm\_notification=true). Only the fields you pass change.
- `jethr_delete_absence_request`: Delete a presence or absence request. Permanently delete a presence/absence request (it disappears from the employee's calendar and balance). Cannot be undone; needs confirm=true.
- `jethr_create_expense`: Create an expense reimbursement request. Create an expense reimbursement request for an employee (no receipt files; those are uploaded in Jet HR). WRITES to the company's records as a reimbursement request. amount is the EUR amount; amount\_total is the amount in amount\_total\_currency (the same value for EUR).

### Your UsefulAPI plan (4)

- `jethr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jethr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jet HR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jethr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jet HR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jethr_cancel_subscription`: Cancel the paid plan. Cancel every paid Jet HR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jethr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Jet HR in Claude or ChatGPT?

See who is on leave and which requests are pending. Find employees whose contract ends soon. Create, approve, reject or delete a leave request. Review clockings and overtime. Check payrolls, payslips and bonuses. Create an expense reimbursement request. See [what you can do](https://usefulapi.io/jet-hr/#uses) for the details.

### Is this an official Jet HR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Jet HR. The server calls the Jet HR API with your own Jet HR access, so it sees only the data that your account can see.

### How do I connect Jet HR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Jet HR by UsefulAPI** and the URL `https://jet-hr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Jet HR API token**. Then turn on **Jet HR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jet-hr https://jet-hr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jet-hr/#connect).

### How do I connect Jet HR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Jet HR by UsefulAPI** and the URL `https://jet-hr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Jet HR API token**. Then install **Jet HR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Jet HR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Jet HR API token**. See [Before you connect](https://usefulapi.io/jet-hr/#setup) for where to find it.

### Do I put my Jet HR key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jet HR API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Jet HR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Jet HR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Jet HR.

### Can the AI change my Jet HR data?

Yes, if you approve it. 4 of the 33 Jet HR tools can create or change data. The other 29 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jethr_usage_status` is free). They do not change the limits of the Jet HR API, which still apply. Each subscription covers this Jet HR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jethr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jethr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jethr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Jet HR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jethr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Jet HR MCP server page](https://usefulapi.io/jet-hr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
