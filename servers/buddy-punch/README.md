# Buddy Punch MCP server

> Read employees, punches and time cards; record punches, breaks and time off in Buddy Punch. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Buddy Punch).

- Server URL: https://buddy-punch.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/buddy-punch/

## Connect Buddy Punch to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Buddy Punch by UsefulAPI, URL https://buddy-punch.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Buddy%20Punch%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbuddy-punch.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http buddy-punch https://buddy-punch.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install buddy-punch@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Buddy Punch by UsefulAPI' https://buddy-punch.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add buddy-punch --url https://buddy-punch.usefulapi.io/mcp`, then `codex mcp login buddy-punch`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Buddy Punch by UsefulAPI, URL https://buddy-punch.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Buddy Punch by UsefulAPI, URL https://buddy-punch.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://buddy-punch.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buddy Punch API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Buddy Punch → **Settings → Integrations → Developer API → Manage API Keys**. Give it the scopes the tools need (for example employees:read, punches:read, punches:write). The key is shown once; it acts as the administrator who created it. It is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Who clocked in late at our Berlin location this week?
- Show the time card totals for this pay period for everyone with overtime.
- Punch in Jane Smith at 08:00 today and note that she started at the warehouse.
- Which time off requests are pending for next month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Buddy Punch server only.

## Tools (21)

### Read only (12)

- `buddypunch_list_employees`: List employees. List employees of the company: name, email, active and manager flags, hire and termination dates, time zone. Needs the employees:read scope.
- `buddypunch_get_employee`: Get an employee. Get one employee by id, with pay amount, break rule, overtime type and time entry mode. Needs employees:read.
- `buddypunch_list_locations`: List locations. List the company's work locations (name, address, geofence settings). Needs locations:read.
- `buddypunch_list_pay_periods`: List pay periods. List pay periods, optionally for one pay period schedule. Needs payperiods:read.
- `buddypunch_list_punches`: List punches. List the clock punches of one time card (punch in/out times, location, department). Needs punches:read.
- `buddypunch_get_punch`: Get a punch. Get one punch by id, with its punch in and out times and location. Needs punches:read.
- `buddypunch_list_time_entries`: List time entries. List the time entries of one time card (worked hours by job and date). Needs timeentries:read.
- `buddypunch_list_time_cards`: List time cards. List the time cards of one pay period: one per employee, with approval status. Needs timecards:read.
- `buddypunch_get_time_card_details`: Get time card details. Get one time card's totals: regular, overtime, double time, time off, paid and unpaid breaks, approval status. Needs timecards:read.
- `buddypunch_list_time_off`: List time off. List time off entries, optionally for one employee or a date range. Needs pto:read.
- `buddypunch_list_time_off_types`: List time off types. List the time off (PTO) earning types, with their ids for buddypunch\_create\_time\_off\_request. Needs pto:read.
- `buddypunch_get_schedule`: Get schedule. Get the published shifts for a date range, optionally filtered by location, job code, position or employee. Needs shifts:read.

### Changes data (5)

- `buddypunch_punch_in`: Punch in an employee. Record a clock-in for an employee now or at punchDateTime. Changes the time records. Needs punches:write.
- `buddypunch_punch_out`: Punch out an employee. Record a clock-out for an employee now or at punchDateTime. Changes the time records. Needs punches:write.
- `buddypunch_start_break`: Start a break. Start a break for an employee under one break rule. Changes the time records. Needs punches:write.
- `buddypunch_end_break`: End a break. End the open break of an employee. Changes the time records. Needs punches:write.
- `buddypunch_create_time_off_request`: Create a time off request. Create a time off request for an employee: hours per day or per date range, with a time off type. Needs pto:write.

### Your UsefulAPI plan (4)

- `buddypunch_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `buddypunch_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Buddy Punch tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `buddypunch_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Buddy Punch (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `buddypunch_cancel_subscription`: Cancel the paid plan. Cancel every paid Buddy Punch subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run buddypunch\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Buddy Punch in Claude or ChatGPT?

Review who clocked in and when. Check time card totals for a pay period. See the scheduled shifts at a location. Clock an employee in or out. Start and end a break. Request time off for an employee. See [what you can do](https://usefulapi.io/buddy-punch/#uses) for the details.

### Is this an official Buddy Punch product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Buddy Punch. The server calls the Buddy Punch API with your own Buddy Punch access, so it sees only the data that your account can see.

### How do I connect Buddy Punch to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Buddy Punch by UsefulAPI** and the URL `https://buddy-punch.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Buddy Punch API key**. Then turn on **Buddy Punch by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http buddy-punch https://buddy-punch.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/buddy-punch/#connect).

### How do I connect Buddy Punch to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Buddy Punch by UsefulAPI** and the URL `https://buddy-punch.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Buddy Punch API key**. Then install **Buddy Punch by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Buddy Punch MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Buddy Punch API key**. See [Before you connect](https://usefulapi.io/buddy-punch/#setup) for where to find it.

### Do I put my Buddy Punch key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buddy Punch API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Buddy Punch credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Buddy Punch API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Buddy Punch.

### Can the AI change my Buddy Punch data?

Yes, if you approve it. 5 of the 17 Buddy Punch tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`buddypunch_usage_status` is free). They do not change the limits of the Buddy Punch API, which still apply. Each subscription covers this Buddy Punch server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `buddypunch_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `buddypunch_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `buddypunch_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Buddy Punch tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `buddypunch_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Buddy Punch MCP server page](https://usefulapi.io/buddy-punch/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
