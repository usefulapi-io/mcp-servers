# SmartHR MCP server

> Employees, departments, dependents and employee invitations. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SmartHR).

- Server URL: https://smarthr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smarthr/

## Connect SmartHR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SmartHR by UsefulAPI, URL https://smarthr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SmartHR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmarthr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smarthr https://smarthr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smarthr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SmartHR by UsefulAPI' https://smarthr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smarthr --url https://smarthr.usefulapi.io/mcp`, then `codex mcp login smarthr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SmartHR by UsefulAPI, URL https://smarthr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SmartHR by UsefulAPI, URL https://smarthr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smarthr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartHR subdomain** and **SmartHR access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the first part of your SmartHR address (`https://**yourcompany**.smarthr.jp`). An authorized administrator or responsible user issues a dedicated access token in **Common settings → External system integration → Access tokens**; copy it when it is shown, it cannot be displayed again. The token acts with its own permissions and can be revoked there at any time. If your tenant restricts API access by IP address, it must allow this service. Use only the read/write permissions you need. Requested employee, dependent and organizational data passes to your chosen AI client and its LLM provider. Employee/dependent outputs exclude bank, insurance, salary and identification-image fields. Write tools create/update employees and departments or add dependents; inviting an employee sends an email. Revoke this token in SmartHR to stop vendor access. Billing follows your tenant subdomain and survives token rotation.

## Example requests

- Who joined the company in the last 30 days and which department are they in?
- List all employees on leave or retired this year.
- How many employees does each department have?
- Register a new employee Taro Yamada, hired on 2026-11-01, in the Sales department.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per SmartHR tenant, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per SmartHR tenant, 100,000 tool calls / month
- Max: $95/mo · $950/yr per SmartHR tenant, 1,000,000 tool calls / month

Each paid plan covers this SmartHR server only.

## Tools (27)

### Read only (17)

- `smarthr_list_employees`: List employees. List employees (従業員) of the SmartHR tenant, with filters: free-text name/department/position search, status (employed, absent, retired), employee number, employment type, department, position, hire and resignation date ranges. Returns a compact record per employee; use `fields` for more. Sensitive data (bank accounts, insurance numbers, residence cards, salary, ID images) is never returned.
- `smarthr_get_employee`: Get an employee. Get one employee (従業員) by id. Returns a compact record; use `fields` for more (address, phone, birth date, custom fields, contract dates). Sensitive data is never returned.
- `smarthr_list_dependents`: List an employee's dependents. List the dependents (家族情報) registered for one employee: name, relation, birth date, living arrangement and support status. Pension numbers, income and documents are not returned.
- `smarthr_list_maternity_childcare_leaves`: List an employee's maternity and childcare leaves. List the maternity and childcare leave records (産休育休) of one employee: expected birth, leave start/end and scheduled return dates. Bank, insurance and memo data are not returned.
- `smarthr_list_departments`: List departments. List departments (部署) with their hierarchy (parent, children), code and company.
- `smarthr_get_department`: Get a department. Get one department (部署) by id, with its parent and children.
- `smarthr_list_positions`: List positions. List positions / job titles (役職) with their rank and code.
- `smarthr_list_employment_types`: List employment types. List employment types (雇用形態), e.g. full-timer, part-timer, contract worker, with their ids for filtering and writes.
- `smarthr_list_grades`: List grades. List grades (等級) with their rank.
- `smarthr_list_job_categories`: List job categories. List job categories (職種).
- `smarthr_list_companies`: List companies. List the companies (会社) of the tenant: name, code, corporate number, address, phone.
- `smarthr_list_business_establishments`: List business establishments. List business establishments (事業所): name, social insurance and labor insurance registration data, company.
- `smarthr_list_employee_custom_fields`: List employee custom field definitions. List the definitions of the tenant's custom employee fields (カスタム従業員項目): name, type and, for dropdowns, the choices. Use them to read the values in custom\_fields.
- `smarthr_list_dependent_relations`: List dependent relations. List the relation types for dependents (続柄: spouse, child, parent...) with their ids, needed by smarthr\_create\_dependent.
- `smarthr_list_users`: List users. List SmartHR users (login accounts): email, administrator flag, role, linked employee, and the invitation status (created, opened, accepted, answered). Use it to find the administrator id for smarthr\_invite\_employee.
- `smarthr_list_employee_input_forms`: List employee input forms. List the employee information collection forms (従業員情報収集フォーム) that an invitation can use.
- `smarthr_list_webhooks`: List webhooks. List the configured webhooks (target URL, which employee and dependent events notify). Read-only; secret tokens and the query string of the target URL are never shown.

### Changes data (6)

- `smarthr_create_employee`: Create an employee. WRITE: Register a new employee (従業員) in SmartHR. Nothing is sent to the employee; to invite them to fill in their own data use smarthr\_invite\_employee afterwards. Only the fields you give are set. The tenant plan may cap the number of employees (error plan\_limit\_exceeded). Returns the created employee as a compact record.
- `smarthr_update_employee`: Update an employee. WRITE: Change fields of one existing employee (partial update: only the fields you give change; others stay). Typical uses: set the status to absent or retired with the resignation date, correct a name, email or phone, move the employee to other departments (department\_ids replaces the current list), change positions. SmartHR does not allow clearing a name that is already filled in. Returns the updated employee as a compact record.
- `smarthr_create_department`: Create a department. WRITE: Create a department (部署). Give the parent department id to nest it. Returns the created department.
- `smarthr_update_department`: Update a department. WRITE: Rename or move one department (partial update: only the fields you give change). Returns the updated department.
- `smarthr_create_dependent`: Create a dependent. WRITE: Register a dependent (家族情報) for an employee. Needs the relation id from smarthr\_list\_dependent\_relations. Returns the created dependent without pension number, income or documents.
- `smarthr_invite_employee`: Invite an employee by email. WRITE, SENDS AN EMAIL: Invite an employee to SmartHR. SmartHR emails the address stored on the employee (the employee must have one) an invitation to create their login and, with an input form, to fill in their own data. Asking again re-sends it (and updates the invited address if it changed). An employee who already accepted cannot be invited again. Confirm with the user before calling.

### Your UsefulAPI plan (4)

- `smarthr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smarthr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SmartHR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smarthr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SmartHR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smarthr_cancel_subscription`: Cancel the paid plan. Cancel every paid SmartHR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smarthr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SmartHR in Claude or ChatGPT?

Review employee changes. Understand the organization. Review employee dependents and leave. Maintain employee and department records. See [what you can do](https://usefulapi.io/smarthr/#uses) for the details.

### Is this an official SmartHR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SmartHR. The server calls the SmartHR API with your own SmartHR access, so it sees only the data that your account can see.

### How do I connect SmartHR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SmartHR by UsefulAPI** and the URL `https://smarthr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SmartHR subdomain** and **SmartHR access token**. Then turn on **SmartHR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smarthr https://smarthr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smarthr/#connect).

### How do I connect SmartHR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SmartHR by UsefulAPI** and the URL `https://smarthr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SmartHR subdomain** and **SmartHR access token**. Then install **SmartHR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SmartHR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SmartHR subdomain** and **SmartHR access token**. See [Before you connect](https://usefulapi.io/smarthr/#setup) for where to find them.

### Do I put my SmartHR key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartHR subdomain** and **SmartHR access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SmartHR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SmartHR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SmartHR.

### Can the AI change my SmartHR data?

Yes, if you approve it. 6 of the 23 SmartHR tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smarthr_usage_status` is free). They do not change the limits of the SmartHR API, which still apply. Each subscription covers this SmartHR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smarthr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smarthr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smarthr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SmartHR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smarthr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SmartHR MCP server page](https://usefulapi.io/smarthr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
