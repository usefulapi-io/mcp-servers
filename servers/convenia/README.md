# Convenia MCP server

> Read employees, absences, vacations, departments, cost centers and payroll runs in Convenia. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Convenia).

- Server URL: https://convenia.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/convenia/

## Connect Convenia to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Convenia by UsefulAPI, URL https://convenia.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Convenia%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fconvenia.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http convenia https://convenia.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install convenia@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Convenia by UsefulAPI' https://convenia.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add convenia --url https://convenia.usefulapi.io/mcp`, then `codex mcp login convenia`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Convenia by UsefulAPI, URL https://convenia.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Convenia by UsefulAPI, URL https://convenia.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://convenia.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Convenia integration token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Convenia under **Configurações → API → Adicionar novo token**. Select only the data this server should read: salary, document and bank data need their own permission. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which employees joined our company this year, and in which department?
- List the absences recorded for one employee in the last three months.
- Who left the company in October, and what was their dismissal type?
- Show the cost centers and job positions we use in Convenia.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Convenia server only.

## Tools (24)

### Read only (20)

- `convenia_get_token_permissions`: Show token permissions. Show the name of this integration token and the endpoints and fields it may read. Call this first to see what data is available.
- `convenia_list_employees`: List employees. List active employees with contract, department and job data, filtered with match or different. Good first call to find an employee id. Only the fields the integration token may read are returned: salary, document and bank data need their own permission on the token.
- `convenia_list_dismissed_employees`: List dismissed employees. List employees whose contract ended, with dismissal date, type and step. Filter by from\_date and to\_date (yyyy-mm-dd). Only the fields the integration token may read are returned: salary, document and bank data need their own permission on the token.
- `convenia_get_employee`: Get employee. Get one employee by id, with contract and personal data the token may read. Only the fields the integration token may read are returned: salary, document and bank data need their own permission on the token.
- `convenia_list_employee_absences`: List employee absences. List absences and leaves (faltas e afastamentos) of one employee. Use convenia\_list\_absence\_motives for the reason codes.
- `convenia_list_employee_dependents`: List employee dependents. List the dependents recorded for one employee. Only the fields the integration token may read are returned: salary, document and bank data need their own permission on the token.
- `convenia_list_employee_salary_history`: List employee salary history. List the salary history of one employee, with each change and its date. Salary data needs its own permission on the token.
- `convenia_list_employee_vacation_periods`: List vacation periods. List the vacation accrual periods (períodos aquisitivos) of one employee.
- `convenia_list_employee_vacation_requests`: List vacation requests. List the vacation requests (solicitações de férias) of one employee.
- `convenia_list_employee_changes`: List employee profile changes. List the profile changes recorded for one employee (who changed what, and when).
- `convenia_list_absence_motives`: List absence motives. List the reason codes used for absences and leaves. This list is public in Convenia.
- `convenia_list_departments`: List departments. List the departments of the company, with their ids.
- `convenia_list_jobs`: List jobs. List the job positions (cargos) of the company, with their ids.
- `convenia_list_cost_centers`: List cost centers. List the cost centers (centros de custo) of the company, with their ids.
- `convenia_list_payrolls`: List payrolls. List the payroll runs (folhas) of the company, filtered with match or different. Payroll data needs its own permission on the token.
- `convenia_get_payroll`: Get payroll. Get one payroll run by id. Payroll data needs its own permission on the token.
- `convenia_list_payroll_entries`: List payroll entries. List the entries (lançamentos) of one payroll run, filtered with match or different. Payroll data needs its own permission on the token.
- `convenia_list_payroll_events`: List payroll events. List the payroll events (eventos de folha) of one payroll run. Payroll data needs its own permission on the token.
- `convenia_list_states`: List states. List the Brazilian states (UF) with their ids.
- `convenia_list_cities`: List cities. List the cities of one state. Give state\_id (from convenia\_list\_states) or the state abbreviation (for example SP).

### Your UsefulAPI plan (4)

- `convenia_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `convenia_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Convenia tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `convenia_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Convenia (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `convenia_cancel_subscription`: Cancel the paid plan. Cancel every paid Convenia subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run convenia\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Convenia in Claude or ChatGPT?

Check who joined or left the company. Review one employee's absences and vacation requests. Map the company structure. Review a payroll run. Check one employee's salary history. Check what the integration token can read. See [what you can do](https://usefulapi.io/convenia/#uses) for the details.

### Is this an official Convenia product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Convenia. The server calls the Convenia API with your own Convenia access, so it sees only the data that your account can see.

### How do I connect Convenia to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Convenia by UsefulAPI** and the URL `https://convenia.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Convenia integration token**. Then turn on **Convenia by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http convenia https://convenia.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/convenia/#connect).

### How do I connect Convenia to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Convenia by UsefulAPI** and the URL `https://convenia.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Convenia integration token**. Then install **Convenia by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Convenia MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Convenia integration token**. See [Before you connect](https://usefulapi.io/convenia/#setup) for where to find it.

### Do I put my Convenia key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Convenia integration token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Convenia credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Convenia API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Convenia.

### Can the AI change my Convenia data?

All 20 Convenia tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`convenia_usage_status` is free). They do not change the limits of the Convenia API, which still apply. Each subscription covers this Convenia server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `convenia_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `convenia_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `convenia_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Convenia tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `convenia_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Convenia MCP server page](https://usefulapi.io/convenia/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
