# Jisr MCP server

> Read employees, attendance, leave and payroll; create employee records and import device punches. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Jisr).

- Server URL: https://jisr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jisr/

## Connect Jisr to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Jisr by UsefulAPI, URL https://jisr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jisr%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjisr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jisr https://jisr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jisr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Jisr by UsefulAPI' https://jisr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jisr --url https://jisr.usefulapi.io/mcp`, then `codex mcp login jisr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Jisr by UsefulAPI, URL https://jisr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Jisr by UsefulAPI, URL https://jisr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jisr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hosting region**, **Organization slug**, **Open API key** and **Open API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Jisr an administrator opens the **Open API** settings, creates a key, picks which APIs it may call (grant only what you need: payroll and financial data are separate permissions) and copies the key and **secret** (the secret is shown only once). The slug is the first part of your Jisr address (`abcd` for abcd.jisr.net). Choose Saudi cloud if your Jisr address ends in .jisr.net.sa. Use scoped credentials you authorize for this connection. Requested HR, attendance, payroll, bank/IBAN and identity records pass to your chosen AI client and its LLM provider; API credentials are not sent to the LLM. Choose only data you are authorized to process in that AI service. Tools can register employees (sending invitations) and submit device attendance punches, which may affect payroll. No salary payment or journal posting tools are exposed. Employee monthly payables requires vendor enablement. Revoke the API key in Jisr to stop access; already minted vendor sessions may remain valid until expiry.

## Example requests

- Who joined the company this month?
- Show last month's attendance summary: who was late or absent the most?
- What are the annual leave balances for employees 101, 102 and 103?
- List the payroll transactions of the default pay group for 2026-09-01.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Jisr organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Jisr organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Jisr organization, 1,000,000 tool calls / month

Each paid plan covers this Jisr server only.

## Tools (20)

### Read only (14)

- `jisr_list_employees`: List employees. List the organization's employees (active by default) with code, names (English/Arabic), job title, department, business unit, employment type, line manager, joining date and status. Filter by active/inactive status, creation date and joining, termination or deletion date ranges. If the API key also has the 'Get Employee Financial Info' / 'Accounting Info' permissions, Jisr adds salary, bank (IBAN) and accounting fields: sensitive HR data.
- `jisr_get_employee`: Get employee. One employee's profile by id (UUID from jisr\_list\_employees): names, code, gender, marital status, phone, emails, date of birth, passport/ID number, address, line manager, department, business unit, employment type, location, nationality and contract.
- `jisr_get_employee_financial_info`: Get employee financial info. One employee's financial details by id: salary components and bank account (IBAN). Sensitive payroll data; needs the 'Get Employee Financial Info' permission on the API key.
- `jisr_list_lookup`: List lookup values. List one of the organization's lookup tables: departments, employment\_types, business\_units, locations, nationalities or outsourcing\_companies, with their ids and English/Arabic names. Use the ids when creating an employee.
- `jisr_list_attendance_summary`: List attendance summary. Attendance summary per employee for a date range (default: the current month): total working hours, late arrival, early departure, extra and approved overtime, absence days and records. Filter by one employee or by active/inactive status.
- `jisr_list_attendance_punches`: List attendance punches. List raw clock-in/out punches that were received from punch devices, either the ones that were processed successfully or the ones that failed, in a time window (Jisr's default: the last hour). Each punch has id, punch\_time, employee\_code, terminal\_sn and clocking\_id.
- `jisr_get_annual_leave_balances`: Get annual leave balances. Annual leave balance summaries per employee (all employees, or only the given employee codes, at most 100). Only the annual leave type is supported by Jisr.
- `jisr_list_paygroups`: List pay groups. List the organization's pay groups (id and name). The pay group id is needed for payroll and accrual queries.
- `jisr_list_payroll_transactions`: List payroll transactions. Payroll transactions per employee for one settlement type. type 'payrun' (the regular payroll) needs pay\_period and paygroup\_id; 'final\_settlements', 'vacations\_settlements' and 'out\_off\_payroll\_transactions' need a from/to date range. Optionally filter by employee ids or transaction type ids (jisr\_list\_gl\_transaction\_types). Sensitive payroll data.
- `jisr_list_accrual_transactions`: List accrual transactions. Accruals per employee for a confirmed pay period: vacations, end\_of\_service or tickets\_provision (amount, vacation days). Sensitive payroll data.
- `jisr_get_employee_monthly_payables`: Get employee monthly payables. One employee's payables for a month: net salary, earnings, additions and deductions with breakdowns. Only available to organizations Jisr has whitelisted for this API. Sensitive payroll data.
- `jisr_list_gl_transaction_types`: List transaction types. List the payroll (GL) transaction types: id, category (allowances, loan types...), English/Arabic name and status. Use the ids to filter jisr\_list\_payroll\_transactions.
- `jisr_list_audit_events`: List audit events. The organization's audit trail: who did what and when (module, feature, action, actor, success). Filter by module, event name, event type and a time range.
- `jisr_list_webhooks`: List webhooks. List the webhooks registered for the organization: name, endpoint host, method, status. Authentication data, custom header values and the endpoint's path and query (they can hold secrets) are hidden. Read-only; this server does not create or change webhooks.

### Changes data (2)

- `jisr_create_employee`: Create employee. WRITE: register a new employee in Jisr (they are invited to the system by email). Not reversible through this server: there is no delete tool. Get department\_id, employment\_type\_id, location\_id and nationality\_id from jisr\_list\_lookup first. Names need at least two parts.
- `jisr_create_attendance_punches`: Import attendance punches. WRITE: send a batch of raw clock-in/out punches (at most 100) from a punch device into Jisr attendance. Jisr processes them asynchronously; check the result with jisr\_list\_attendance\_punches. Each punch carries the unique id its device generated; do not invent ids.

### Your UsefulAPI plan (4)

- `jisr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jisr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jisr tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jisr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jisr (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jisr_cancel_subscription`: Cancel the paid plan. Cancel every paid Jisr subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jisr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Jisr in Claude or ChatGPT?

Review employee records. Check attendance and leave. Review payroll transactions. Register a new employee. Import device attendance punches. See [what you can do](https://usefulapi.io/jisr/#uses) for the details.

### Is this an official Jisr product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Jisr. The server calls the Jisr API with your own Jisr access, so it sees only the data that your account can see.

### How do I connect Jisr to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Jisr by UsefulAPI** and the URL `https://jisr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hosting region**, **Organization slug**, **Open API key** and **Open API secret**. Then turn on **Jisr by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jisr https://jisr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jisr/#connect).

### How do I connect Jisr to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Jisr by UsefulAPI** and the URL `https://jisr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hosting region**, **Organization slug**, **Open API key** and **Open API secret**. Then install **Jisr by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Jisr MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hosting region**, **Organization slug**, **Open API key** and **Open API secret**. See [Before you connect](https://usefulapi.io/jisr/#setup) for where to find them.

### Do I put my Jisr key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hosting region**, **Organization slug**, **Open API key** and **Open API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Jisr credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Jisr API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Jisr.

### Can the AI change my Jisr data?

Yes, if you approve it. 2 of the 16 Jisr tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jisr_usage_status` is free). They do not change the limits of the Jisr API, which still apply. Each subscription covers this Jisr server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jisr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jisr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jisr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Jisr tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jisr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Jisr MCP server page](https://usefulapi.io/jisr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
