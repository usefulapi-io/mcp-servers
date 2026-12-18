# Talenox MCP server

> Review employees, payroll and leave, and approve or reject Talenox leave applications. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Talenox).

- Server URL: https://talenox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/talenox/

## Connect Talenox to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Talenox by UsefulAPI, URL https://talenox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Talenox%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftalenox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http talenox https://talenox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install talenox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Talenox by UsefulAPI' https://talenox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add talenox --url https://talenox.usefulapi.io/mcp`, then `codex mcp login talenox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Talenox by UsefulAPI, URL https://talenox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Talenox by UsefulAPI, URL https://talenox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://talenox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Talenox API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Talenox ([app.talenox.com](https://app.talenox.com)) under the top right menu → **API Settings**. The token acts as the user who created it. To approve leave, use the leave approver’s API token. Usage and subscriptions belong to this API token; replacing it creates a separate connection identity. Your token is used only to call the Talenox API on your behalf; it is never shown to anyone.

## Example requests

- Who is on leave next week, and who approves each request?
- Show the pending leave applications for October.
- How many days of annual leave does Alex Tan have left?
- Which payroll runs for September are still in draft?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API token, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API token, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API token, 1,000,000 tool calls / month

Each paid plan covers this Talenox server only.

## Tools (32)

### Read only (26)

- `talenox_list_employees`: List employees. List the company's employees as a short summary (id, employee\_id, names, email, hired/resign dates, current job). Talenox returns every employee in one reply, so use search to narrow and limit/offset to page here. Use talenox\_get\_employee for the full record. Sensitive fields (national id, passport, bank account) are never included.
- `talenox_get_employee`: Get an employee. Get one employee's full record: personal details, jobs, cost centres, custom fields. National id, passport, bank account and health fields are left out unless include\_sensitive is true.
- `talenox_get_job`: Get a job record. Get one job record of an employee (title, department, start/end date, pay amount and rate, currency). Job ids are in the employee's `jobs` list.
- `talenox_list_branches`: List branches. List the company's branches with their head and employee ids.
- `talenox_get_branch`: Get a branch. Get one branch (name, address, head, employee ids).
- `talenox_list_cost_centres`: List cost centres. List the company's cost centres with their employee ids.
- `talenox_list_roles`: List employee roles. List the company's employee roles (access roles).
- `talenox_get_role`: Get an employee role. Get one employee role.
- `talenox_get_company_settings`: Get company settings. Get the company's API-related settings (for example whether an employee may belong to several cost centres).
- `talenox_list_working_days`: List working-day schedules. List the working-day schedules (weekly pattern Sunday to Saturday: full\_day, first\_half, second\_half, not\_working) and who is on each.
- `talenox_get_working_day`: Get a working-day schedule. Get one working-day schedule.
- `talenox_list_holiday_policies`: List holiday policies. List the company's public-holiday policies (country, state, default flag). Paged: pass next\_last\_seen\_id as last\_seen\_id.
- `talenox_get_holiday_policy`: Get a holiday policy. Get one holiday policy with its calendar events between two dates.
- `talenox_list_company_holidays`: List company holidays. List the company's holidays (from its default holiday policy) for a year.
- `talenox_list_leave_applications`: List leave applications. List leave applications that overlap a date range, optionally by status, employee, approver or leave type. Paged: pass next\_last\_seen\_id as last\_seen\_id. Uses Talenox's leave API (beta).
- `talenox_get_leave_application`: Get a leave application. Get one leave application (employee, dates, half-day markers, amount, status, approvers, attachments).
- `talenox_list_leave_types`: List leave types. List the leave types of the company, or those an employee may apply for (employee\_id). Paged: pass next\_last\_seen\_id as last\_seen\_id.
- `talenox_get_leave_type`: Get a leave type. Get one leave type (name, half-day allowed, quantity type, policy dates).
- `talenox_get_leave_balance`: Get leave balances. Get an employee's leave balance on a date, for every leave type or for one (leave\_type\_id). A type that does not apply to the employee comes back with an error text instead of a balance.
- `talenox_get_leave_entitlement_period`: Get leave entitlement periods. Get the entitlement periods (start and end dates) of one leave type for an employee around a date.
- `talenox_list_off_in_lieus`: List off in lieu types. List the off-in-lieu types of the company, or of one employee. Paged: pass next\_last\_seen\_id as last\_seen\_id.
- `talenox_get_off_in_lieu_balance`: Get off in lieu balances. Get an employee's off-in-lieu balance on a date, for every off in lieu or for one (off\_in\_lieu\_id).
- `talenox_list_payroll_payments`: List payroll payments. List the payroll payment runs of a month (period, pay group, status Draft or Processed, bank file state).
- `talenox_get_payroll_payment`: Get a payroll payment. Get one payroll payment run (period, status, bank file and cheque export state).
- `talenox_list_custom_pay_items`: List custom pay items. List the company's pay item definitions (name, category such as Adhoc or Recurring, taxable, gross/net setting).
- `talenox_get_payslips_data`: Get payslip data. Get the payslip figures (gross, net, deductions, year-to-date) of a month as data, for all employees or the listed ones. Read only: nothing is created, processed or published. Contains salary data.

### Changes data (2)

- `talenox_approve_leave_application`: Approve a leave application. WRITE: approve a leave application as the token's user. The employee's balance and payroll are affected and Talenox may notify them. Read the application first (talenox\_get\_leave\_application) and confirm with the user.
- `talenox_reject_leave_application`: Reject a leave application. WRITE: reject a leave application as the token's user. Talenox may notify the employee. Read the application first (talenox\_get\_leave\_application) and confirm with the user.

### Your UsefulAPI plan (4)

- `talenox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `talenox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Talenox tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `talenox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Talenox (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `talenox_cancel_subscription`: Cancel the paid plan. Cancel every paid Talenox subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run talenox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Talenox in Claude or ChatGPT?

Review leave for a date range. Check an employee leave balance. Review payroll run status. Approve a selected leave application. See [what you can do](https://usefulapi.io/talenox/#uses) for the details.

### Is this an official Talenox product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Talenox. The server calls the Talenox API with your own Talenox access, so it sees only the data that your account can see.

### Does this server handle personal data?

Yes. This server can return employee and payroll information. Employee lookups hide sensitive identifiers by default; the employee tool can include them when explicitly requested. Connect only a token with access to information you intend to use with your AI client. See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Talenox to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Talenox by UsefulAPI** and the URL `https://talenox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Talenox API token**. Then turn on **Talenox by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http talenox https://talenox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/talenox/#connect).

### How do I connect Talenox to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Talenox by UsefulAPI** and the URL `https://talenox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Talenox API token**. Then install **Talenox by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Talenox MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Talenox API token**. See [Before you connect](https://usefulapi.io/talenox/#setup) for where to find it.

### Do I put my Talenox key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Talenox API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Talenox credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Talenox API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Talenox.

### Can the AI change my Talenox data?

Yes, if you approve it. 2 of the 28 Talenox tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`talenox_usage_status` is free). They do not change the limits of the Talenox API, which still apply. Each subscription covers this Talenox server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `talenox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `talenox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `talenox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Talenox tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `talenox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Talenox MCP server page](https://usefulapi.io/talenox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
