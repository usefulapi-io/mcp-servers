# QuickBooks Time MCP server

> Read users, jobcodes and timesheets; add or change timesheets and add jobcodes in QuickBooks Time. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by QuickBooks Time).

- Server URL: https://quickbooks-time.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/quickbooks-time/

## Connect QuickBooks Time to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name QuickBooks Time by UsefulAPI, URL https://quickbooks-time.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=QuickBooks%20Time%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fquickbooks-time.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http quickbooks-time https://quickbooks-time.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install quickbooks-time@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'QuickBooks Time by UsefulAPI' https://quickbooks-time.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add quickbooks-time --url https://quickbooks-time.usefulapi.io/mcp`, then `codex mcp login quickbooks-time`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name QuickBooks Time by UsefulAPI, URL https://quickbooks-time.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name QuickBooks Time by UsefulAPI, URL https://quickbooks-time.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://quickbooks-time.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **QuickBooks Time API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An admin creates the token in QuickBooks Time → **Feature Add-ons → Manage Add-ons → API** (install it if needed) → **Add a new application** → **Add Token**, then **Save**. The token acts as the QuickBooks Time user chosen when it was created, with that user's permissions. This server reads your users, jobcodes, projects and timesheets, and can add or change timesheets and create jobcodes when you ask it to. It never deletes anything. The token is used only to call the QuickBooks Time API on your behalf; it is never shown to anyone. Delete it any time on the same page to revoke access.

## Example requests

- Who is on the clock right now, and which jobcode are they on?
- Show my timesheets for last week and the total hours per jobcode.
- Add a 2-hour manual timesheet for jobcode 12345 on 2026-11-06.
- Which active jobcodes sit under our top-level customer jobcode?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this QuickBooks Time server only.

## Tools (13)

### Read only (6)

- `quickbookstime_get_current_user`: Get the signed-in user. Return the user that owns the access token: id, name, email, group and role. Use it first to learn the user id for other calls.
- `quickbookstime_list_users`: List users. List employees in the company with their ids, names, group and active state.
- `quickbookstime_list_jobcodes`: List jobcodes. List jobcodes (the things people track time against: customers, projects, tasks, breaks). Use the ids in timesheet calls.
- `quickbookstime_list_projects`: List projects. List projects (jobcodes with project settings, such as notes and activity).
- `quickbookstime_list_timesheets`: List timesheets. List time entries. Give start\_date (with end\_date), or ids, or modified\_since: the API rejects other calls. Use page to read more results.
- `quickbookstime_get_current_totals`: Get current totals. Return who is on the clock now, their current timesheet and jobcode, and today's total seconds. Read-only report (the API takes a POST).

### Changes data (3)

- `quickbookstime_create_timesheet`: Create a timesheet. Add one time entry for a user. type 'regular' needs start and end (ISO 8601 with offset). type 'manual' needs date (yyyy-mm-dd) and duration (seconds). Creates a new entry only; it never changes existing ones.
- `quickbookstime_update_timesheet`: Update a timesheet. Change one existing time entry: its jobcode, start, end, date, duration or notes. Only the fields you pass change.
- `quickbookstime_create_jobcode`: Create a jobcode. Add one jobcode (a customer, project or task) that people can track time against. Creates a new jobcode only.

### Your UsefulAPI plan (4)

- `quickbookstime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `quickbookstime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the QuickBooks Time tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `quickbookstime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for QuickBooks Time (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `quickbookstime_cancel_subscription`: Cancel the paid plan. Cancel every paid QuickBooks Time subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run quickbookstime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with QuickBooks Time in Claude or ChatGPT?

See who is on the clock right now. Total the hours per jobcode for a week. Find the jobcodes under a customer. Add a manual timesheet for a missed day. Correct one existing time entry. Create a jobcode for a new customer project. See [what you can do](https://usefulapi.io/quickbooks-time/#uses) for the details.

### Is this an official QuickBooks Time product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by QuickBooks Time. The server calls the QuickBooks Time API with your own QuickBooks Time access, so it sees only the data that your account can see.

### How do I connect QuickBooks Time to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **QuickBooks Time by UsefulAPI** and the URL `https://quickbooks-time.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **QuickBooks Time API access token**. Then turn on **QuickBooks Time by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http quickbooks-time https://quickbooks-time.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/quickbooks-time/#connect).

### How do I connect QuickBooks Time to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **QuickBooks Time by UsefulAPI** and the URL `https://quickbooks-time.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **QuickBooks Time API access token**. Then install **QuickBooks Time by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted QuickBooks Time MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **QuickBooks Time API access token**. See [Before you connect](https://usefulapi.io/quickbooks-time/#setup) for where to find it.

### Do I put my QuickBooks Time key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **QuickBooks Time API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my QuickBooks Time credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the QuickBooks Time API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in QuickBooks Time.

### Can the AI change my QuickBooks Time data?

Yes, if you approve it. 3 of the 9 QuickBooks Time tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`quickbookstime_usage_status` is free). They do not change the limits of the QuickBooks Time API, which still apply. Each subscription covers this QuickBooks Time server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `quickbookstime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `quickbookstime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `quickbookstime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a QuickBooks Time tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `quickbookstime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [QuickBooks Time MCP server page](https://usefulapi.io/quickbooks-time/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
