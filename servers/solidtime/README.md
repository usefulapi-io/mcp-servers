# solidtime MCP server

> Start and stop timers, log time entries, and read projects, tasks and time entries in solidtime. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by solidtime).

- Server URL: https://solidtime.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/solidtime/

## Connect solidtime to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name solidtime by UsefulAPI, URL https://solidtime.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=solidtime%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsolidtime.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http solidtime https://solidtime.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install solidtime@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'solidtime by UsefulAPI' https://solidtime.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add solidtime --url https://solidtime.usefulapi.io/mcp`, then `codex mcp login solidtime`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name solidtime by UsefulAPI, URL https://solidtime.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name solidtime by UsefulAPI, URL https://solidtime.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://solidtime.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **solidtime API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in solidtime → **Profile Settings** → **Create API Token**. The token is shown once. It is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Start a timer for project Website, billable, with the description 'Homepage copy'.
- What did I track last week, grouped by project?
- Stop my running timer.
- List the open tasks in project Website.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this solidtime server only.

## Tools (17)

### Read only (10)

- `solidtime_get_current_user`: Get my user. Return the signed-in solidtime user: id, name, email, timezone and week start. Use it to check the connection.
- `solidtime_list_organizations`: List my organizations. List the organizations (workspaces) you belong to, with your role. Each item's id is the member\_id for time entries in that organization.
- `solidtime_get_active_timer`: Get the running timer. Return the time entry that is running now (no end time), or say that no timer runs.
- `solidtime_list_projects`: List projects. List projects in an organization. Archived projects are hidden unless archived is true or all.
- `solidtime_get_project`: Get a project. Return one project: name, client, billable flag, estimated and spent time.
- `solidtime_list_clients`: List clients. List clients in an organization.
- `solidtime_list_tags`: List tags. List tags in an organization. Use the tag ids in time entries.
- `solidtime_list_tasks`: List tasks. List tasks in an organization, optionally for one project. Done tasks are hidden unless done is true or all.
- `solidtime_list_time_entries`: List time entries. List time entries in an organization, newest first. Filter by member, time window, running or billable state. At most 500 per call; use offset to page.
- `solidtime_get_time_report`: Get a time report. Total tracked time and cost for a period, grouped by day, week, month, year, user, project, task, client, billable, description, tag or type. sub\_group needs group. Seconds (divide by 3600 for hours); cost in cents.

### Changes data (3)

- `solidtime_start_timer`: Start a timer. Start a timer now for a member. The API refuses a second running timer (time\_entry\_still\_running), so stop the running timer first with solidtime\_stop\_timer.
- `solidtime_stop_timer`: Stop the running timer. Stop the timer that runs now, setting its end to the current UTC time. Fails when no timer runs. Reads the running entry first, then updates it.
- `solidtime_create_time_entry`: Log a time entry. Log a finished time entry with a start and an end, for a member. Use solidtime\_start\_timer for a running one.

### Your UsefulAPI plan (4)

- `solidtime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `solidtime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the solidtime tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `solidtime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for solidtime (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `solidtime_cancel_subscription`: Cancel the paid plan. Cancel every paid solidtime subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run solidtime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with solidtime in Claude or ChatGPT?

Start or stop a timer. Log a finished time entry. Review tracked time by project. Find open tasks in a project. See [what you can do](https://usefulapi.io/solidtime/#uses) for the details.

### Is this an official solidtime product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by solidtime. The server calls the solidtime API with your own solidtime access, so it sees only the data that your account can see.

### How do I connect solidtime to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **solidtime by UsefulAPI** and the URL `https://solidtime.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **solidtime API token**. Then turn on **solidtime by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http solidtime https://solidtime.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/solidtime/#connect).

### How do I connect solidtime to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **solidtime by UsefulAPI** and the URL `https://solidtime.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **solidtime API token**. Then install **solidtime by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted solidtime MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **solidtime API token**. See [Before you connect](https://usefulapi.io/solidtime/#setup) for where to find it.

### Do I put my solidtime key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **solidtime API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my solidtime credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the solidtime API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in solidtime.

### Can the AI change my solidtime data?

Yes, if you approve it. 3 of the 13 solidtime tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`solidtime_usage_status` is free). They do not change the limits of the solidtime API, which still apply. Each subscription covers this solidtime server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `solidtime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `solidtime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `solidtime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a solidtime tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `solidtime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [solidtime MCP server page](https://usefulapi.io/solidtime/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
