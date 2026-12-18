# Calamari MCP server

> Read employees, absences, balances and clock-ins; create absence requests and teams in Calamari. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Calamari).

- Server URL: https://calamari.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/calamari/

## Connect Calamari to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Calamari by UsefulAPI, URL https://calamari.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Calamari%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcalamari.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http calamari https://calamari.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install calamari@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Calamari by UsefulAPI' https://calamari.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add calamari --url https://calamari.usefulapi.io/mcp`, then `codex mcp login calamari`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Calamari by UsefulAPI, URL https://calamari.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Calamari by UsefulAPI, URL https://calamari.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://calamari.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account subdomain (for example acme)** and **Calamari API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before **.calamari.io** in your Calamari address. Create the key in Calamari under **Configuration → Integrations → API**, with API access enabled, and choose access to **all endpoints**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who is clocked in right now, and who is on break?
- Which employees in the Engineering team are off next week?
- How many vacation days does Maria have left this year?
- Show the timesheet balances for the last month for the Support team.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Calamari server only.

## Tools (25)

### Read only (19)

- `calamari_list_employees`: List employees. List one page of employees with their profile, team, position and contract. Use the returned totalPages to read further pages.
- `calamari_search_employees`: Search employees. Find employees by one identifier, or by contract type, position or team.
- `calamari_list_teams`: List teams. List the teams with their id and name.
- `calamari_list_positions`: List positions. List the job positions with their id and name.
- `calamari_list_contract_types`: List contract types. List the contract types with their id and name.
- `calamari_list_working_weeks`: List working weeks. List the working-week schedules (working days per week).
- `calamari_list_absence_types`: List absence types. List the absence types (leave, sick, remote work) with their id and duration unit.
- `calamari_find_absence_requests`: Find one employee's absence requests. List one employee's absence requests in a date range (ISO dates).
- `calamari_find_absence_requests_advanced`: Find absence requests by team or position. List absence requests in a date range, filtered by absence type, team or position.
- `calamari_get_entitlement_balance`: Get one entitlement balance. Get one employee's balance for one absence type on a date (remaining, used, unlimited flag).
- `calamari_list_entitlement_balances`: List one employee's balances. List one employee's balance for every absence type on a date.
- `calamari_find_entitlement_balances`: Find balances by team, position or contract. List the balances of many employees for one absence type, filtered by team, position, contract type or employee.
- `calamari_find_holidays`: Find public holidays. List the public holidays that apply to one employee in a date range.
- `calamari_list_current_shift_status`: List who is clocked in. Show each employee's current shift status (STARTED, STOPPED or BREAK).
- `calamari_get_current_shift_status`: Get one employee's shift status. Show one employee's current shift status (STARTED, STOPPED or BREAK).
- `calamari_get_presence_report`: Get the presence report. Report who was present in a date range, one page at a time. Use the page number to read further pages.
- `calamari_list_projects`: List time-tracking projects. List the time-tracking projects (project types) with their id and name.
- `calamari_find_time_entries`: Find timesheet entries. List timesheet entries in a date range, filtered by team, position or contract type.
- `calamari_find_timesheet_balances`: Find timesheet balances. Show the worked-time balance (overtime or deficit) in a date range, filtered by team, position or contract type.

### Changes data (2)

- `calamari_create_absence_request`: Create an absence request. Create an absence request for one employee. This is a real request: it notifies the approvers and uses the employee's balance once approved.
- `calamari_create_team`: Create a team. Create a team with its members and managers, given as Calamari person ids.

### Your UsefulAPI plan (4)

- `calamari_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `calamari_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Calamari tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `calamari_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Calamari (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `calamari_cancel_subscription`: Cancel the paid plan. Cancel every paid Calamari subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run calamari\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Calamari in Claude or ChatGPT?

See who is clocked in right now. Check who is off in a date range. Check leave balances before a request. Review timesheet balances for a team. Create an absence request for an employee. Create a team with its members. See [what you can do](https://usefulapi.io/calamari/#uses) for the details.

### Is this an official Calamari product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Calamari. The server calls the Calamari API with your own Calamari access, so it sees only the data that your account can see.

### How do I connect Calamari to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Calamari by UsefulAPI** and the URL `https://calamari.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account subdomain (for example acme)** and **Calamari API key**. Then turn on **Calamari by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http calamari https://calamari.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/calamari/#connect).

### How do I connect Calamari to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Calamari by UsefulAPI** and the URL `https://calamari.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account subdomain (for example acme)** and **Calamari API key**. Then install **Calamari by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Calamari MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account subdomain (for example acme)** and **Calamari API key**. See [Before you connect](https://usefulapi.io/calamari/#setup) for where to find them.

### Do I put my Calamari key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account subdomain (for example acme)** and **Calamari API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Calamari credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Calamari API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Calamari.

### Can the AI change my Calamari data?

Yes, if you approve it. 2 of the 21 Calamari tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`calamari_usage_status` is free). They do not change the limits of the Calamari API, which still apply. Each subscription covers this Calamari server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `calamari_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `calamari_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `calamari_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Calamari tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `calamari_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Calamari MCP server page](https://usefulapi.io/calamari/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
