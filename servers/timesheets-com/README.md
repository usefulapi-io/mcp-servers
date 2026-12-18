# Timesheets.com MCP server

> Read users, clock status, items and reports, and create users or assign items in Timesheets.com. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Timesheets.com).

- Server URL: https://timesheets-com.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/timesheets-com/

## Connect Timesheets.com to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Timesheets.com by UsefulAPI, URL https://timesheets-com.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Timesheets.com%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftimesheets-com.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http timesheets-com https://timesheets-com.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install timesheets-com@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Timesheets.com by UsefulAPI' https://timesheets-com.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add timesheets-com --url https://timesheets-com.usefulapi.io/mcp`, then `codex mcp login timesheets-com`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Timesheets.com by UsefulAPI, URL https://timesheets-com.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Timesheets.com by UsefulAPI, URL https://timesheets-com.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://timesheets-com.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Timesheets.com API key** and **Timesheets.com authorization token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A Primary Administrator creates both in Timesheets.com's API settings (API dashboard). The key and token are used only to call the Timesheets.com API on your behalf; they are never shown to anyone. Use the token again when it expires.

## Example requests

- Who clocked in today, and who is still on the clock?
- Give me the hourly report for last month, grouped by customer.
- Which projects did the team log time to in October, and how many hours?
- Add these three employees to the Acme customer and make it their default.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Timesheets.com server only.

## Tools (26)

### Read only (15)

- `timesheets_list_users`: List users. List users of the company, with UserID, name, email, access level and status. Filter by user ids and status.
- `timesheets_get_user_info`: Get user info. Get report details for users: name, pay and tracking settings, supervisor. Empty user\_ids returns all users.
- `timesheets_list_items`: List items. List customers, projects, account codes, vendors or events. Filter by status, text and ids.
- `timesheets_get_item`: Get an item. Get one customer, project, account code, vendor or event by id.
- `timesheets_get_clock_shift`: Get a user's clock shift. Get a user's current clock status: clock-in and break times, location, hours for the shift and for today. Needs admin access to that user. Timesheets API: GET /clock/shift/user/{UserID} (key only).
- `timesheets_list_clock_shifts`: List clock shifts. List clock status for several users, or for the users one supervisor manages. Timesheets API: GET /clock/shift/users (key only).
- `timesheets_list_project_timers`: List project timers. List a user's running project timers, optionally by customer, project or account code.
- `timesheets_get_record_history`: Get record history. Get the revision history of one hourly, project or expense record. Needs admin access to the record's employee.
- `timesheets_get_hourly_report`: Get an hourly time report. Get an hourly time report for a date range, grouped and summarised or detailed. Processed = approved and finished records; unprocessed = the rest.
- `timesheets_list_payroll_periods`: List hourly payroll periods. List hourly payroll periods that start and end in a date range.
- `timesheets_get_payroll_period`: Get one hourly payroll period. Get the hourly payroll report of one period, optionally for some users.
- `timesheets_preview_payroll`: Preview an hourly payroll run. Preview the hourly payroll for a date range and users. It is a preview: the call does not close a payroll period.
- `timesheets_get_project_report`: Get a project time report. Get a project time report for a date range, by user, customer, project or account code.
- `timesheets_get_expense_report`: Get an expense report. Get an expense report for a date range, by user, vendor, event, customer, project or account code.
- `timesheets_get_server_reference`: Get server reference data. Get the company's enum constants (user statuses, access types, record statuses) or the timezone ids used by timesheets\_create\_user.

### Changes data (7)

- `timesheets_create_user`: Create a user. Create a user in the company. Sends an invitation email only when send\_notification\_email is true (default false).
- `timesheets_assign_user_items`: Assign items to a user. Add customers, projects or account codes to a user. Existing assignments stay. Set defaults with default\_id (customer, project) or the default\_\*\_id fields (accountcode).
- `timesheets_unassign_user_items`: Remove items from a user. Remove customers, projects or account codes from a user. Only the listed ids are removed. Removing a default resets it to the company default.
- `timesheets_create_vendor`: Create a vendor. Create a vendor (used on expense records).
- `timesheets_update_vendor`: Update a vendor. Change fields of one vendor. Only the given fields change.
- `timesheets_create_event`: Create an event. Create an event (an expense or activity tag).
- `timesheets_update_event`: Update an event. Change the name or description of one event.

### Your UsefulAPI plan (4)

- `timesheets_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `timesheets_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Timesheets.com tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `timesheets_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Timesheets.com (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `timesheets_cancel_subscription`: Cancel the paid plan. Cancel every paid Timesheets.com subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run timesheets\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Timesheets.com in Claude or ChatGPT?

See who is clocked in today. Build the hourly report for a period. Preview a payroll run before it closes. Assign customers or projects to a user. Invite a new employee. See [what you can do](https://usefulapi.io/timesheets-com/#uses) for the details.

### Is this an official Timesheets.com product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Timesheets.com. The server calls the Timesheets.com API with your own Timesheets.com access, so it sees only the data that your account can see.

### How do I connect Timesheets.com to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Timesheets.com by UsefulAPI** and the URL `https://timesheets-com.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Timesheets.com API key** and **Timesheets.com authorization token**. Then turn on **Timesheets.com by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http timesheets-com https://timesheets-com.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/timesheets-com/#connect).

### How do I connect Timesheets.com to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Timesheets.com by UsefulAPI** and the URL `https://timesheets-com.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Timesheets.com API key** and **Timesheets.com authorization token**. Then install **Timesheets.com by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Timesheets.com MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Timesheets.com API key** and **Timesheets.com authorization token**. See [Before you connect](https://usefulapi.io/timesheets-com/#setup) for where to find them.

### Do I put my Timesheets.com key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Timesheets.com API key** and **Timesheets.com authorization token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Timesheets.com credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Timesheets.com API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Timesheets.com.

### Can the AI change my Timesheets.com data?

Yes, if you approve it. 7 of the 22 Timesheets.com tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`timesheets_usage_status` is free). They do not change the limits of the Timesheets.com API, which still apply. Each subscription covers this Timesheets.com server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `timesheets_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `timesheets_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `timesheets_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Timesheets.com tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `timesheets_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Timesheets.com MCP server page](https://usefulapi.io/timesheets-com/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
