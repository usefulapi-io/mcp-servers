# MiJornada MCP server

> Read employees, work hours, absences, projects and statements to invoice in MiJornada. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MiJornada).

- Server URL: https://mijornada.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mijornada/

## Connect MiJornada to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MiJornada by UsefulAPI, URL https://mijornada.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MiJornada%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmijornada.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mijornada https://mijornada.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mijornada@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MiJornada by UsefulAPI' https://mijornada.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mijornada --url https://mijornada.usefulapi.io/mcp`, then `codex mcp login mijornada`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MiJornada by UsefulAPI, URL https://mijornada.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MiJornada by UsefulAPI, URL https://mijornada.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mijornada.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MiJornada API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in MiJornada under **Company \> Integrations**. Only the company owner can create it. Give it the read scopes you need. The key is used only to call the MiJornada API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which employees worked more than 40 hours in the week of 2026-10-05?
- List the absences approved for the team in November 2026.
- How many project hours did we log against client Acme last month?
- Give me the worked and break minutes per person for October, for payroll.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MiJornada server only.

## Tools (15)

### Read only (11)

- `mijornada_get_account`: Get account and key. Return the company (name, time zone) and the key this server uses: its scopes and purpose. Use it to test the connection.
- `mijornada_list_employees`: List employees. List the people in the company, with name, email, employee code, worksite and status. Filter by exact email, employee code, worksite or status. MiJornada API: GET /employees (scope employees:read).
- `mijornada_get_employee`: Get employee. Return one employee by id. MiJornada API: GET /employees/{id} (scope employees:read).
- `mijornada_list_worksites`: List worksites. List the company's workplaces (worksites). Use the ids as worksite\_id filters. MiJornada API: GET /worksites (scope employees:read).
- `mijornada_list_workdays`: List working days. List one row per person and day: worked minutes, breaks, first clock-in, last clock-out, and whether an approved correction applies. These are the figures in force, so use this for payroll. Window: up to 93 days. Pass include\_timeline to add each day's movements. MiJornada API: GET /workdays (scope time:read).
- `mijornada_list_time_events`: List clock events. List the raw clock events (in, break, out) in time order. Approved corrections do not change these rows: use mijornada\_list\_workdays for the figures in force. Window: up to 93 days. MiJornada API: GET /time-events (scope time:read).
- `mijornada_list_absences`: List absences. List vacations and other absences that overlap the range: type, dates, state and days. Medical leave appears as a plain absence, with no reason or documents. Window: up to a year. MiJornada API: GET /absences (scope absences:read).
- `mijornada_list_clients`: List clients. List the clients the company works for. Archived clients are left out unless include\_archived is true. MiJornada API: GET /clients (scope projects:read).
- `mijornada_list_projects`: List projects. List the jobs, sites or assignments the company tracks hours against. Filter by state or client. Rates and money budgets appear only when the key has billing:read. MiJornada API: GET /projects (scope projects:read).
- `mijornada_list_project_time`: List project hours. List minutes per person, day, project and activity. A day's lines add up to the minutes worked that day; time on no project has no project\_id. Window: up to 93 days. MiJornada API: GET /project-time (scope projects:read).
- `mijornada_list_valuations`: List statements to invoice. List issued statements to invoice: approved hours, materials and other lines, priced, with VAT per line. They are not invoices and have no tax validity. Drafts are not listed. Window: up to a year of issue dates. MiJornada API: GET /valuations (scope billing:read).

### Your UsefulAPI plan (4)

- `mijornada_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mijornada_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MiJornada tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mijornada_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MiJornada (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mijornada_cancel_subscription`: Cancel the paid plan. Cancel every paid MiJornada subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mijornada\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MiJornada in Claude or ChatGPT?

Check worked hours for a pay period. Find long weeks and missing clock-outs. Review absences for a team. Total project hours for a client. Read statements to invoice. See [what you can do](https://usefulapi.io/mijornada/#uses) for the details.

### Is this an official MiJornada product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MiJornada. The server calls the MiJornada API with your own MiJornada access, so it sees only the data that your account can see.

### How do I connect MiJornada to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MiJornada by UsefulAPI** and the URL `https://mijornada.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MiJornada API key**. Then turn on **MiJornada by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mijornada https://mijornada.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mijornada/#connect).

### How do I connect MiJornada to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MiJornada by UsefulAPI** and the URL `https://mijornada.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MiJornada API key**. Then install **MiJornada by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MiJornada MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MiJornada API key**. See [Before you connect](https://usefulapi.io/mijornada/#setup) for where to find it.

### Do I put my MiJornada key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MiJornada API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MiJornada credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MiJornada API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MiJornada.

### Can the AI change my MiJornada data?

All 11 MiJornada tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mijornada_usage_status` is free). They do not change the limits of the MiJornada API, which still apply. Each subscription covers this MiJornada server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mijornada_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mijornada_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mijornada_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MiJornada tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mijornada_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MiJornada MCP server page](https://usefulapi.io/mijornada/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
