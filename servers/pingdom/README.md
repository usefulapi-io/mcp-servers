# Pingdom MCP server

> Check uptime, outages and response times; pause checks and schedule maintenance windows in Pingdom. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pingdom).

- Server URL: https://pingdom.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pingdom/

## Connect Pingdom to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pingdom by UsefulAPI, URL https://pingdom.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pingdom%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpingdom.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pingdom https://pingdom.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pingdom@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pingdom by UsefulAPI' https://pingdom.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pingdom --url https://pingdom.usefulapi.io/mcp`, then `codex mcp login pingdom`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pingdom by UsefulAPI, URL https://pingdom.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pingdom by UsefulAPI, URL https://pingdom.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pingdom.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pingdom API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in My Pingdom → **Settings → Pingdom API** (API tokens). A **Read access** token is enough to read everything; pausing a check or creating a maintenance window needs **Read/Write**. Your token is used only to call the Pingdom API on your behalf; it is never shown to anyone.

## Example requests

- Which of my checks are down right now?
- Show the uptime of the website check for the last 30 days.
- List the outages of the API check this week and how long each lasted.
- Pause the staging check until I turn it back on.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Pingdom server only.

## Tools (28)

### Read only (22)

- `pingdom_get_credits`: Get account credits and limits. Check slots (limit, used, available), SMS credits, SMS auto-refill settings and RUM site/pageview limits of the Pingdom account.
- `pingdom_list_probes`: List probe servers. Pingdom's probe servers for uptime and transaction checks: id, country, city, hostname, IP addresses and whether active.
- `pingdom_list_checks`: List uptime checks. List uptime checks with id, name, host, type, status (up/down/paused/unknown/unconfirmed\_down), resolution, last test/error time and last response time. Filter by tag. Use the ids with the other tools.
- `pingdom_get_check`: Get uptime check. One uptime check in detail: type and settings (URL/port, encryption, expected strings, response-time threshold), resolution, alert settings, probe filters, tags, integration ids and current status. HTTP basic-auth credentials, custom request headers and POST data are never returned.
- `pingdom_get_results`: Get raw check results. Raw test results of an uptime check, newest first: time, probe, status (up/down/unconfirmed/unknown), response time in ms and status description. Defaults to the last 24 hours. Page with next\_offset (the API allows offsets up to 43200).
- `pingdom_get_uptime_summary`: Get average response time and uptime. Average response time and total up/down/unknown seconds of an uptime check over a period; optionally split by country or probe. 'from' is required by Pingdom for a meaningful range.
- `pingdom_get_outages`: Get outages (status changes). Status changes (up / down / unknown intervals with start and end) of an uptime check for a period; defaults to the last week.
- `pingdom_get_performance`: Get performance by interval. Average response time (and optionally up/down/unmonitored seconds) of an uptime check per hour, day or week sub-interval, for graphs.
- `pingdom_get_hours_of_day`: Get response time by hour of day. Average response time of an uptime check for each hour of the day (0-23) over a period: what an average day looks like. Defaults to the last week.
- `pingdom_get_summary_probes`: Get probes that tested a check. The probes that performed tests for an uptime check during a period (id, country, city, region).
- `pingdom_list_analyses`: List root cause analyses. The latest root cause analysis runs for an uptime check (id, timestamp of the first failed test). Fetch one with pingdom\_get\_analysis.
- `pingdom_get_analysis`: Get root cause analysis. The raw result of one root cause analysis (what the probes saw when the check failed: traceroute, HTTP exchange). Pingdom documents this data as primarily internal.
- `pingdom_list_alerts`: List sent alerts. Alerts Pingdom generated (who was notified, via which medium, for which check, status and message), newest first. Filter by period or check ids.
- `pingdom_list_contacts`: List alerting contacts. Alerting contacts (users and contact-only people) with their notification targets (email, SMS, push), paused state and team membership.
- `pingdom_list_teams`: List alerting teams. Alerting teams and their members.
- `pingdom_list_maintenance_windows`: List maintenance windows. Maintenance windows with description, start/end, recurrence and the uptime and transaction checks they cover.
- `pingdom_get_maintenance_window`: Get maintenance window. One maintenance window by id, with its covered checks.
- `pingdom_list_maintenance_occurrences`: List maintenance occurrences. Occurrences (concrete runs) of maintenance windows, optionally of one window, effective in a period.
- `pingdom_list_transaction_checks`: List transaction checks. Transaction (multi-step, TMS) checks with id, name, status, interval, region and tags. Filter by type (script or recorded) or tag.
- `pingdom_get_transaction_check`: Get transaction check. One transaction check with its steps, region, interval, alert settings and tags. Credentials typed into steps (passwords, tokens) and request headers are never returned.
- `pingdom_get_transaction_status_report`: Get transaction check status changes. Status changes (up/down intervals) of one transaction check for a period (default: last week), or, without check\_id, of every transaction check in the organization (paged).
- `pingdom_get_transaction_performance_report`: Get transaction check performance. Performance report of one transaction check per hour, day or week interval, with step details and optional uptime. Hour resolution allows at most 8 days, day resolution 6 months.

### Changes data (2)

- `pingdom_set_check_paused`: Pause or unpause an uptime check. WRITE: pause (paused=true) or resume (paused=false) ONE uptime check. A paused check stops testing, so it sends no alerts and records no uptime until resumed; use it deliberately and unpause when done. Changes nothing else about the check. Needs a Read/Write API token. PUT /checks/{id} with only 'paused'.
- `pingdom_create_maintenance_window`: Create a maintenance window. WRITE: create ONE one-off maintenance window covering the listed checks (at least one). While it is active the covered checks are not tested as down and send no alerts, so keep the window short and the check list exact. Max 14 days. Not recurring; it cannot be deleted by this server. Needs a Read/Write API token.

### Your UsefulAPI plan (4)

- `pingdom_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pingdom_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pingdom tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pingdom_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pingdom (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pingdom_cancel_subscription`: Cancel the paid plan. Cancel every paid Pingdom subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pingdom\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pingdom in Claude or ChatGPT?

See which checks are down right now. Report uptime and outages for a period. Find the probes and raw results of a check. Check the status of transaction checks. Pause a check during planned work. Schedule a maintenance window for a release. See [what you can do](https://usefulapi.io/pingdom/#uses) for the details.

### Is this an official Pingdom product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pingdom. The server calls the Pingdom API with your own Pingdom access, so it sees only the data that your account can see.

### How do I connect Pingdom to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pingdom by UsefulAPI** and the URL `https://pingdom.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Pingdom API token**. Then turn on **Pingdom by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pingdom https://pingdom.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pingdom/#connect).

### How do I connect Pingdom to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pingdom by UsefulAPI** and the URL `https://pingdom.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Pingdom API token**. Then install **Pingdom by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pingdom MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Pingdom API token**. See [Before you connect](https://usefulapi.io/pingdom/#setup) for where to find it.

### Do I put my Pingdom key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pingdom API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pingdom credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pingdom API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pingdom.

### Can the AI change my Pingdom data?

Yes, if you approve it. 2 of the 24 Pingdom tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pingdom_usage_status` is free). They do not change the limits of the Pingdom API, which still apply. Each subscription covers this Pingdom server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pingdom_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pingdom_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pingdom_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pingdom tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pingdom_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pingdom MCP server page](https://usefulapi.io/pingdom/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
