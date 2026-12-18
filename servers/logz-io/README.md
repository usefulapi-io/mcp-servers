# Logz.io MCP server

> Search logs, read alerts, enable or disable them, and read dashboards in Logz.io. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Logz.io).

- Server URL: https://logz-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/logz-io/

## Connect Logz.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Logz.io by UsefulAPI, URL https://logz-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Logz.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flogz-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http logz-io https://logz-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install logz-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Logz.io by UsefulAPI' https://logz-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add logz-io --url https://logz-io.usefulapi.io/mcp`, then `codex mcp login logz-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Logz.io by UsefulAPI, URL https://logz-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Logz.io by UsefulAPI, URL https://logz-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://logz-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Logz.io API token** and **Account region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the token in Logz.io → **Settings → Tools → Manage tokens → API tokens**. The region is the two-letter code in your Logz.io address bar (app.logz.io is US). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me the ERROR logs from the checkout service in the last hour.
- Which alerts fired in the last 24 hours, and how severe were they?
- Disable the alert 'High 5xx rate on API', then list the alerts that are still enabled.
- Open the 'Production overview' dashboard and summarise its panels.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Logz.io server only.

## Tools (18)

### Read only (13)

- `logzio_whoami`: Show the connected account. Return the name and id of the Logz.io account this token belongs to.
- `logzio_list_log_types`: List log types. List the log types (log type names) that the account has received. Use them to narrow a log search.
- `logzio_list_time_based_accounts`: List log accounts. List the time-based log accounts (main and sub accounts) with retention and name settings.
- `logzio_list_archive_settings`: List archive settings. List the archiving settings of the account (where logs are archived and how).
- `logzio_search_logs`: Search logs. Search log messages with a Lucene query inside a time range. Returns the matching hits. Use `*` as the query for all logs. Returns up to 100 hits per call; page with `from`.
- `logzio_list_alerts`: List alerts. List the alert rules of the account with their enabled state, tags and search time frame.
- `logzio_get_alert`: Get an alert. Return one alert rule by id, with its query, conditions and notification settings.
- `logzio_list_triggered_alerts`: List triggered alerts. List alerts that fired, with their name, severity and event date. Filter by severity, name text or tags.
- `logzio_list_insights`: List insights. List the log insights that Logz.io found for the account (new error patterns and similar).
- `logzio_list_audit_events`: List audit events. List account audit trail events (who changed what, and when), newest first by default.
- `logzio_list_dashboard_folders`: List dashboard folders. List the dashboard folders (projects) of the account.
- `logzio_list_dashboards`: List dashboards. List the dashboards of the account with their folder id and name.
- `logzio_get_dashboard`: Get a dashboard. Return one dashboard with its panels and queries. Needs the folder id and dashboard uid from logzio\_list\_dashboards.

### Changes data (1)

- `logzio_set_alert_enabled`: Enable or disable an alert. Enable or disable one alert rule. A disabled alert sends no notifications until it is enabled again. Repeating the same call leaves the alert in the same state.

### Your UsefulAPI plan (4)

- `logzio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `logzio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Logz.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `logzio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Logz.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `logzio_cancel_subscription`: Cancel the paid plan. Cancel every paid Logz.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run logzio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Logz.io in Claude or ChatGPT?

Search logs for errors. Review alerts that fired. Disable a noisy alert rule. Read insights and the audit trail. Summarize a dashboard. See [what you can do](https://usefulapi.io/logz-io/#uses) for the details.

### Is this an official Logz.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Logz.io. The server calls the Logz.io API with your own Logz.io access, so it sees only the data that your account can see.

### How do I connect Logz.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Logz.io by UsefulAPI** and the URL `https://logz-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Logz.io API token** and **Account region**. Then turn on **Logz.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http logz-io https://logz-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/logz-io/#connect).

### How do I connect Logz.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Logz.io by UsefulAPI** and the URL `https://logz-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Logz.io API token** and **Account region**. Then install **Logz.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Logz.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Logz.io API token** and **Account region**. See [Before you connect](https://usefulapi.io/logz-io/#setup) for where to find them.

### Do I put my Logz.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Logz.io API token** and **Account region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Logz.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Logz.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Logz.io.

### Can the AI change my Logz.io data?

Yes, if you approve it. 1 of the 14 Logz.io tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`logzio_usage_status` is free). They do not change the limits of the Logz.io API, which still apply. Each subscription covers this Logz.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `logzio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `logzio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `logzio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Logz.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `logzio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Logz.io MCP server page](https://usefulapi.io/logz-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
