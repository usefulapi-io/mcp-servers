# Flex HR MCP server

> Read employees, departments, work schedules, clock events, time off and holidays in Flex HR. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Flex HR).

- Server URL: https://flex-hr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/flex-hr/

## Connect Flex HR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Flex HR by UsefulAPI, URL https://flex-hr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Flex%20HR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fflex-hr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http flex-hr https://flex-hr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install flex-hr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Flex HR by UsefulAPI' https://flex-hr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add flex-hr --url https://flex-hr.usefulapi.io/mcp`, then `codex mcp login flex-hr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Flex HR by UsefulAPI, URL https://flex-hr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Flex HR by UsefulAPI, URL https://flex-hr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://flex-hr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In flex open **Open API settings** (설정 → Open API 설정), click add, choose **Client Credential** and select the information scopes you need. The client secret is shown once. The Open API must be part of your flex plan, and you need HR information permission.

## Example requests

- Who joined the company this month, and in which department?
- Who clocked in late on 3 November?
- Which employees are on leave next week?
- Show the public holidays in December.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Flex HR server only.

## Tools (20)

### Read only (16)

- `flexhr_list_departments`: List departments. List the company's departments (조직): code, parent code, name, visibility and validity dates.
- `flexhr_list_department_heads`: List department heads. List the current heads (조직장) of the given department codes.
- `flexhr_list_job_items`: List job items. List job codes: job roles (직무), positions (직위), titles (직책), ranks (직급) and job groups (직군).
- `flexhr_list_cost_centers`: List cost centers. List the active cost centers (코스트센터).
- `flexhr_list_custom_properties`: List custom property definitions. List the company's custom property definitions (커스텀 정보), grouped by category. Definitions only, no employee values.
- `flexhr_list_employee_numbers`: List employee numbers. List one page of employee numbers (사번) with a nextPageKey for the next page.
- `flexhr_get_employees`: Get employees. Get employees by employee number: name, email, join and leave dates, primary department, job role, rank, title and level. Personal fields are never returned.
- `flexhr_get_employee_departments`: Get employee departments. Get the department and job title of employees on a reference date (default: today).
- `flexhr_list_employee_changes`: List employee changes. List employees whose HR data changed on a date (joins, leaves, transfers and similar), one page at a time. A same-day query can show changes not yet final.
- `flexhr_get_work_schedules`: Get work schedules. Get the planned work blocks and time-off blocks per day for employees, up to 31 days.
- `flexhr_get_work_clock_events`: Get work clock events. Get clock-in and clock-out events of employees in a period, up to 31 days. Network and location data are never returned.
- `flexhr_get_work_schedules_with_clocks`: Get work schedules with clock data. Get planned schedules together with the actual clock data per day, including work in progress and breaks, up to 31 days.
- `flexhr_get_time_off_uses`: Get time-off uses. Get the time off employees used in a period (form name, from and to date-times), up to 31 days.
- `flexhr_get_annual_time_off_buckets`: Get annual time-off buckets. Get the annual leave grants (연차 부여) of employees.
- `flexhr_get_leave_of_absence`: Get leave of absence. Get the current leave-of-absence (휴직) status of employees.
- `flexhr_list_holidays`: List holidays. List public and company holidays between two dates, up to 366 days.

### Your UsefulAPI plan (4)

- `flexhr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `flexhr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Flex HR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `flexhr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Flex HR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `flexhr_cancel_subscription`: Cancel the paid plan. Cancel every paid Flex HR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run flexhr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Flex HR in Claude or ChatGPT?

Look up employees and their departments. Check joins, leaves and transfers. Compare planned work with clock events. Review time off and leave of absence. Find public and company holidays. Check department heads and job codes. See [what you can do](https://usefulapi.io/flex-hr/#uses) for the details.

### Is this an official Flex HR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Flex HR. The server calls the Flex HR API with your own Flex HR access, so it sees only the data that your account can see.

### How do I connect Flex HR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Flex HR by UsefulAPI** and the URL `https://flex-hr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client id** and **Client secret**. Then turn on **Flex HR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http flex-hr https://flex-hr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/flex-hr/#connect).

### How do I connect Flex HR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Flex HR by UsefulAPI** and the URL `https://flex-hr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client id** and **Client secret**. Then install **Flex HR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Flex HR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client id** and **Client secret**. See [Before you connect](https://usefulapi.io/flex-hr/#setup) for where to find them.

### Do I put my Flex HR key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Flex HR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Flex HR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Flex HR.

### Can the AI change my Flex HR data?

All 16 Flex HR tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`flexhr_usage_status` is free). They do not change the limits of the Flex HR API, which still apply. Each subscription covers this Flex HR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `flexhr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `flexhr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `flexhr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Flex HR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `flexhr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Flex HR MCP server page](https://usefulapi.io/flex-hr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
