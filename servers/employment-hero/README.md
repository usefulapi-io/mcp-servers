# Employment Hero MCP server

> Read employees, leave, rostered shifts, timesheets, teams and departments in Employment Hero. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Employment Hero).

- Server URL: https://employment-hero.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/employment-hero/

## Connect Employment Hero to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Employment Hero by UsefulAPI, URL https://employment-hero.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Employment%20Hero%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Femployment-hero.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http employment-hero https://employment-hero.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install employment-hero@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Employment Hero by UsefulAPI' https://employment-hero.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add employment-hero --url https://employment-hero.usefulapi.io/mcp`, then `codex mcp login employment-hero`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Employment Hero by UsefulAPI, URL https://employment-hero.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Employment Hero by UsefulAPI, URL https://employment-hero.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://employment-hero.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Employment Hero account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads employees, leave, rosters, timesheets, teams and departments. It makes no changes to your Employment Hero data.

## Example requests

- Who is on leave this week, and who is still waiting for leave approval?
- Show the rostered shifts for next week that have no one assigned.
- List the active employees in the Finance team with their job title.
- What leave balance does a given employee have left in each leave category?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Employment Hero server only.

## Tools (16)

### Read only (12)

- `employmenthero_get_user_info`: Get the signed-in user and organisations. Return the signed-in user and every active membership (organisation\_id, member\_id, organisation\_name, role). Call this first to find the organisation\_id other tools need.
- `employmenthero_list_organisations`: List organisations. List the organisations this login can access, with id, name, country and phone.
- `employmenthero_get_organisation`: Get an organisation. Get one organisation by id.
- `employmenthero_list_employees`: List employees. List employees and contractors. Filter by status, team, department, work location or employing entity, or search by name, email, job title or worker code.
- `employmenthero_get_employee`: Get an employee. Get one employee's record: name, job title, status, start and termination dates, teams, cost centre and contact fields.
- `employmenthero_list_leave_requests`: List leave requests. List leave requests, filtered by date range, status, employee, leave category, submission date or payroll processing.
- `employmenthero_get_leave_request`: Get a leave request. Get one leave request by id.
- `employmenthero_list_leave_balances`: List leave balances. List one employee's leave balances, optionally for some leave categories.
- `employmenthero_list_rostered_shifts`: List rostered shifts. List rostered shifts in a date range of up to 30 days, filtered by status, location, member or unassigned shifts.
- `employmenthero_list_timesheet_entries`: List timesheet entries. List one employee's timesheet entries in a date range.
- `employmenthero_list_teams`: List teams. List the teams (called groups in the Employment Hero UI) in an organisation, with id, name and status.
- `employmenthero_list_departments`: List departments. List the departments in an organisation, with id, name, status and how many employees each has.

### Your UsefulAPI plan (4)

- `employmenthero_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `employmenthero_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Employment Hero tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `employmenthero_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Employment Hero (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `employmenthero_cancel_subscription`: Cancel the paid plan. Cancel every paid Employment Hero subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run employmenthero\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Employment Hero in Claude or ChatGPT?

Check leave requests waiting for approval. Find rostered shifts that have no one assigned. Review who is in a team and their job details. Check the leave balances of one employee. Compare timesheet entries with rostered shifts. See [what you can do](https://usefulapi.io/employment-hero/#uses) for the details.

### Is this an official Employment Hero product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Employment Hero. The server calls the Employment Hero API with your own Employment Hero access, so it sees only the data that your account can see.

### How do I connect Employment Hero to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Employment Hero by UsefulAPI** and the URL `https://employment-hero.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Employment Hero** login page: sign in and approve the access. Then turn on **Employment Hero by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http employment-hero https://employment-hero.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/employment-hero/#connect).

### How do I connect Employment Hero to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Employment Hero by UsefulAPI** and the URL `https://employment-hero.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Employment Hero** login page: sign in and approve the access. Then install **Employment Hero by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Employment Hero MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An Employment Hero account. You sign in to Employment Hero and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Employment Hero account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Employment Hero credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Employment Hero API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Employment Hero at any time.

### Can the AI change my Employment Hero data?

All 12 Employment Hero tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`employmenthero_usage_status` is free). They do not change the limits of the Employment Hero API, which still apply. Each subscription covers this Employment Hero server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `employmenthero_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `employmenthero_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `employmenthero_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Employment Hero tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `employmenthero_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Employment Hero MCP server page](https://usefulapi.io/employment-hero/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
