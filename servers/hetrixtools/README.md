# HetrixTools MCP server

> Read uptime monitors, downtimes, blacklist reports and metrics; pause monitors in HetrixTools. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HetrixTools).

- Server URL: https://hetrixtools.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hetrixtools/

## Connect HetrixTools to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HetrixTools by UsefulAPI, URL https://hetrixtools.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HetrixTools%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhetrixtools.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hetrixtools https://hetrixtools.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hetrixtools@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HetrixTools by UsefulAPI' https://hetrixtools.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hetrixtools --url https://hetrixtools.usefulapi.io/mcp`, then `codex mcp login hetrixtools`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HetrixTools by UsefulAPI, URL https://hetrixtools.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HetrixTools by UsefulAPI, URL https://hetrixtools.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hetrixtools.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HetrixTools API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy it in HetrixTools → **Account → API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our uptime monitors are down right now, and since when?
- Show the downtimes of our checkout monitor from the last 30 days.
- Is any of our IP addresses listed on a blacklist today?
- Pause the uptime monitor for the staging site, then unpause it after the deploy.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HetrixTools server only.

## Tools (21)

### Read only (16)

- `hetrixtools_get_api_scope`: Get API key scope. Show what the connected API key may do: full access, or only the listed API calls and assets. Use it first when a call returns 403.
- `hetrixtools_get_account_limits`: Get account limits. Show current usage and plan limits: uptime monitors, blacklist monitors, sub-accounts, SMS credits, blacklist check credits and account balance.
- `hetrixtools_list_activity_log`: List account activity. List the account activity log (changes made in the account, and optionally browsing events).
- `hetrixtools_list_contact_lists`: List contact lists. List the notification contact lists (who gets alerts, and through which channels).
- `hetrixtools_list_blacklist_monitors`: List blacklist monitors. List blacklist monitors (IP addresses and domains watched for DNS blacklist listings), with their listing state.
- `hetrixtools_get_blacklist_report`: Get a blacklist report. Get the blacklist report of one blacklist monitor for a day: listed or not, and on which lists.
- `hetrixtools_list_blacklist_history`: List blacklist history. List blacklist listing and delisting events over time, filtered by target, list or change type.
- `hetrixtools_list_uptime_monitors`: List uptime monitors. List uptime monitors with their current uptime and monitor status, type and target. Good first call to find monitor ids.
- `hetrixtools_get_uptime_report`: Get an uptime report. Get the uptime summary and history of one uptime monitor for the last 1-30 days, or for one month.
- `hetrixtools_list_downtimes`: List downtimes. List the downtime incidents of one uptime monitor, with start, end and duration.
- `hetrixtools_get_location_fail_log`: Get the location fail log. Show the errors that monitoring locations logged for an uptime monitor, scanning back from a time. Each minute with entries counts once.
- `hetrixtools_get_network_diagnostics`: Get network diagnostics. Get the network diagnostics (traceroute-style data from monitoring locations) for one downtime.
- `hetrixtools_get_private_notes`: Get private notes. Read the private notes of one uptime monitor (visible to the account only).
- `hetrixtools_get_server_agent_metrics`: Get server agent metrics. Get CPU, memory, disk, network and service metrics from the server monitoring agent of one uptime monitor.
- `hetrixtools_list_status_pages`: List status pages. List the public status pages of the account.
- `hetrixtools_list_scheduled_maintenance`: List scheduled maintenance. List scheduled maintenance windows, optionally for one uptime monitor.

### Changes data (1)

- `hetrixtools_set_monitor_paused`: Pause or unpause an uptime monitor. Pause an uptime monitor (no checks or alerts while paused) or unpause it. Pausing also ends any maintenance mode on the monitor, and it stays paused until unpaused. Repeating the same request is harmless.

### Your UsefulAPI plan (4)

- `hetrixtools_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hetrixtools_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HetrixTools tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hetrixtools_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HetrixTools (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hetrixtools_cancel_subscription`: Cancel the paid plan. Cancel every paid HetrixTools subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hetrixtools\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HetrixTools in Claude or ChatGPT?

Check which monitors are down and since when. Review uptime and the failing monitoring locations. Review IP addresses listed on DNS blacklists. Pause a monitor during planned work. Read server metrics and private notes. See [what you can do](https://usefulapi.io/hetrixtools/#uses) for the details.

### Is this an official HetrixTools product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HetrixTools. The server calls the HetrixTools API with your own HetrixTools access, so it sees only the data that your account can see.

### How do I connect HetrixTools to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HetrixTools by UsefulAPI** and the URL `https://hetrixtools.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HetrixTools API key**. Then turn on **HetrixTools by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hetrixtools https://hetrixtools.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hetrixtools/#connect).

### How do I connect HetrixTools to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HetrixTools by UsefulAPI** and the URL `https://hetrixtools.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HetrixTools API key**. Then install **HetrixTools by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HetrixTools MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HetrixTools API key**. See [Before you connect](https://usefulapi.io/hetrixtools/#setup) for where to find it.

### Do I put my HetrixTools key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HetrixTools API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HetrixTools credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HetrixTools API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HetrixTools.

### Can the AI change my HetrixTools data?

Yes, if you approve it. 1 of the 17 HetrixTools tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hetrixtools_usage_status` is free). They do not change the limits of the HetrixTools API, which still apply. Each subscription covers this HetrixTools server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hetrixtools_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hetrixtools_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hetrixtools_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HetrixTools tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hetrixtools_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HetrixTools MCP server page](https://usefulapi.io/hetrixtools/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
