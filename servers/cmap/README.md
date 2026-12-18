# CMap MCP server

> Read projects, timesheets, expenses, unpaid invoices, contacts and time off in CMap. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CMap).

- Server URL: https://cmap.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cmap/

## Connect CMap to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CMap by UsefulAPI, URL https://cmap.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CMap%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcmap.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cmap https://cmap.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cmap@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CMap by UsefulAPI' https://cmap.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cmap --url https://cmap.usefulapi.io/mcp`, then `codex mcp login cmap`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CMap by UsefulAPI, URL https://cmap.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CMap by UsefulAPI, URL https://cmap.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cmap.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client Application client ID** and **Client Application client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In CMap, an administrator opens **Admin → Users & Security → Client Application Management** and creates a Client Application of type **Client Credentials** with a Security Group that limits its access. Copy the client ID and the client secret (the secret is shown once). The API is available to CMap enterprise clients only. Leave the tenant ID empty if the application reaches one tenant. Disable or delete the Client Application in CMap to end access.

## Example requests

- Which projects in our tenant were updated this month?
- Show the unpaid invoices for the London office.
- List the timesheet entries for last week and the total hours per project.
- What is the time-off allowance left for Maria this year?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CMap server only.

## Tools (36)

### Read only (32)

- `cmap_list_tenants`: List tenants. List the CMap tenants this client application may reach (GET /v1/Tenants). Their Id is the tenant\_id.
- `cmap_get_tenant_info`: Get tenant info. Get details of the current CMap tenant.
- `cmap_get_current_user`: Get current user. Get the user the client application acts as.
- `cmap_list_users`: List users. List users in the tenant, optionally filtered by text.
- `cmap_get_user_figures`: Get user figures. Get the figures (rates, targets, settings) of one user.
- `cmap_list_companies`: List companies. List companies, optionally filtered by text.
- `cmap_get_company`: Get company. Get one company by id.
- `cmap_list_company_addresses`: List company addresses. List the addresses of one company.
- `cmap_list_contacts`: List contacts. List contacts, optionally filtered by company, text, e-mail or name.
- `cmap_get_contact`: Get contact. Get one contact by id.
- `cmap_list_activities`: List activities. List activities (tasks, calls, meetings), optionally filtered by due date, contact or open state.
- `cmap_get_activity`: Get activity. Get one activity by id.
- `cmap_list_projects`: List projects. List projects, optionally filtered by type, text, status, contact or company.
- `cmap_get_project`: Get project. Get one project by id.
- `cmap_list_updated_projects`: List projects updated in a period. List projects changed between two dates.
- `cmap_get_project_rates`: Get project rates. Get the rates set on one project.
- `cmap_get_project_budget`: Get project budget section. Get one section of a project budget: tabs, stages, tasks, externals, additionals, adjustments or expense\_additionals.
- `cmap_list_timesheets`: List timesheet entries. List timesheet entries for a week, optionally for one project or internal code.
- `cmap_get_timesheet_entry`: Get timesheet entry. Get one timesheet entry by id.
- `cmap_list_timesheet_tasks`: List timesheet tasks of a project. List the tasks that timesheet entries may book to on one project.
- `cmap_list_timesheets_for_invoice`: List timesheet entries of an invoice. List the timesheet entries billed on one invoice.
- `cmap_list_expense_claims`: List expense claims. List the signed-in user's expense claims (GET /v1/Expenses). Without a status: the 5 most recent, paged by page and claimsPerPage. With a status: all of the user's claims in that status.
- `cmap_get_expense_claim`: Get expense claim. Get one expense claim by id.
- `cmap_get_expense_item`: Get expense item. Get one item of an expense claim.
- `cmap_list_expense_categories`: List expense categories. List the expense categories.
- `cmap_list_unpaid_invoices`: List unpaid invoices. List the unpaid invoices of one office.
- `cmap_list_invoices_for_import`: List invoices ready for import. List invoices that an external system can import, optionally for one office.
- `cmap_list_time_off`: List time off of all users. List the time off (holidays) of all users.
- `cmap_list_my_time_off`: List my time off. List the time off of the current user.
- `cmap_get_time_off`: Get time off. Get one time-off record by id.
- `cmap_get_time_off_allowance`: Get time-off allowance. Get the time-off allowance of one user, or of the current user when no user id is given.
- `cmap_list_resources`: List reference data. List one kind of reference data: VAT rates, expense categories, offices, currencies, project types and more.

### Your UsefulAPI plan (4)

- `cmap_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cmap_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CMap tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cmap_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CMap (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cmap_cancel_subscription`: Cancel the paid plan. Cancel every paid CMap subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cmap\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CMap in Claude or ChatGPT?

Review projects changed in a period. Check timesheet entries for a week. Check unpaid invoices of one office. Review expense claims and their items. Check time-off allowances. Look up a company and its contacts. See [what you can do](https://usefulapi.io/cmap/#uses) for the details.

### Is this an official CMap product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CMap. The server calls the CMap API with your own CMap access, so it sees only the data that your account can see.

### How do I connect CMap to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CMap by UsefulAPI** and the URL `https://cmap.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client Application client ID** and **Client Application client secret**. Then turn on **CMap by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cmap https://cmap.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cmap/#connect).

### How do I connect CMap to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CMap by UsefulAPI** and the URL `https://cmap.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client Application client ID** and **Client Application client secret**. Then install **CMap by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CMap MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client Application client ID** and **Client Application client secret**. See [Before you connect](https://usefulapi.io/cmap/#setup) for where to find them.

### Do I put my CMap key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client Application client ID** and **Client Application client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CMap credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CMap API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CMap.

### Can the AI change my CMap data?

All 32 CMap tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cmap_usage_status` is free). They do not change the limits of the CMap API, which still apply. Each subscription covers this CMap server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cmap_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cmap_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cmap_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CMap tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cmap_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CMap MCP server page](https://usefulapi.io/cmap/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
