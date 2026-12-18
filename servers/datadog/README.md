# Datadog MCP server

> Read monitors, logs, metrics and incidents, and mute or unmute hosts in Datadog. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Datadog).

- Server URL: https://datadog.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/datadog/

## Connect Datadog to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Datadog by UsefulAPI, URL https://datadog.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Datadog%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdatadog.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http datadog https://datadog.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install datadog@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Datadog by UsefulAPI' https://datadog.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add datadog --url https://datadog.usefulapi.io/mcp`, then `codex mcp login datadog`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Datadog by UsefulAPI, URL https://datadog.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Datadog by UsefulAPI, URL https://datadog.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://datadog.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Datadog API key**, **Datadog application key** and **Datadog site**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create both in Datadog → **Organization Settings → API Keys** (API key) and **Application Keys**. The application key carries your user's permissions. Your keys are used only to call the Datadog API on your behalf; they are never shown to anyone. The site is the address in your Datadog URL, for example datadoghq.eu for the EU site.

## Example requests

- Which monitors are in alert right now, and which team owns them?
- Search the prod logs for errors from the checkout service in the last hour.
- Show the p95 latency of the API over the last 24 hours, grouped by host.
- Mute the web-03 host for two hours with a note about the deploy.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Datadog server only.

## Tools (23)

### Read only (17)

- `datadog_get_current_user`: Get the signed-in user. Return the Datadog user that owns the application key, with the organization it belongs to. Use it to check the connection.
- `datadog_list_monitors`: List monitors. List monitors in the organization with their status. Filter by name, tags, or group state (alert, warn, no data).
- `datadog_search_monitors`: Search monitors. Search monitors with a query such as status:alert or tag:env:prod, and get the counts by status.
- `datadog_get_monitor`: Get a monitor. Return one monitor with its query, thresholds, message and state.
- `datadog_list_dashboards`: List dashboards. List the dashboards in the organization (titles, ids, and authors). Use count and start to page.
- `datadog_get_dashboard`: Get a dashboard. Return one dashboard with its widgets and their queries.
- `datadog_query_metrics`: Query metric time series. Run a metric query over a time range and return the points. Example query: avg:system.cpu.user{env:prod} by {host}.
- `datadog_search_logs`: Search logs. Search log events by query and time range, newest first by default. Use limit and cursor to page.
- `datadog_list_events`: List events. List events such as deploys, alerts and custom events that match a search query, in a time range.
- `datadog_list_hosts`: List hosts. List the hosts that report to Datadog, with their apps and tags. Filter by text, and sort by name, apps, CPU, I/O wait or load.
- `datadog_list_incidents`: List incidents. List incidents in the organization, newest first.
- `datadog_get_incident`: Get an incident. Return one incident with its title, status, severity and timeline fields.
- `datadog_list_slos`: List service level objectives. List service level objectives (SLOs) with their targets and current status. Filter by a query or by tags.
- `datadog_list_synthetic_tests`: List synthetic tests. List the synthetic API and browser tests with their names, types and status.
- `datadog_list_downtimes`: List downtimes. List scheduled and active downtimes that silence monitors.
- `datadog_list_teams`: List teams. List the teams in the organization with their names and handles.
- `datadog_list_users`: List users. List the users in the organization with their status and roles.

### Changes data (2)

- `datadog_mute_host`: Mute a host. Mute all monitors for one host, so its alerts stop. Optionally set an end time and a message. If the host is already muted, set override to true to replace its mute.
- `datadog_unmute_host`: Unmute a host. Unmute a host, so its monitors alert again. Re-running it on an unmuted host has no effect.

### Your UsefulAPI plan (4)

- `datadog_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `datadog_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Datadog tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `datadog_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Datadog (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `datadog_cancel_subscription`: Cancel the paid plan. Cancel every paid Datadog subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run datadog\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Datadog in Claude or ChatGPT?

See which monitors are in alert. Search logs for errors. Read a metric time series. Review incidents and SLO status. Mute a host during maintenance. See [what you can do](https://usefulapi.io/datadog/#uses) for the details.

### Is this an official Datadog product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Datadog. The server calls the Datadog API with your own Datadog access, so it sees only the data that your account can see.

### How do I connect Datadog to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Datadog by UsefulAPI** and the URL `https://datadog.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Datadog API key**, **Datadog application key** and **Datadog site**. Then turn on **Datadog by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http datadog https://datadog.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/datadog/#connect).

### How do I connect Datadog to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Datadog by UsefulAPI** and the URL `https://datadog.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Datadog API key**, **Datadog application key** and **Datadog site**. Then install **Datadog by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Datadog MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Datadog API key**, **Datadog application key** and **Datadog site**. See [Before you connect](https://usefulapi.io/datadog/#setup) for where to find them.

### Do I put my Datadog key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Datadog API key**, **Datadog application key** and **Datadog site**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Datadog credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Datadog API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Datadog.

### Can the AI change my Datadog data?

Yes, if you approve it. 2 of the 19 Datadog tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`datadog_usage_status` is free). They do not change the limits of the Datadog API, which still apply. Each subscription covers this Datadog server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `datadog_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `datadog_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `datadog_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Datadog tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `datadog_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Datadog MCP server page](https://usefulapi.io/datadog/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
