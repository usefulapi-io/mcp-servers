# updown.io MCP server

> Check updown.io uptime checks, downtimes, response metrics and status pages, and create checks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by updown.io).

- Server URL: https://updown-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/updown-io/

## Connect updown.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name updown.io by UsefulAPI, URL https://updown-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=updown.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fupdown-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http updown-io https://updown-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install updown-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'updown.io by UsefulAPI' https://updown-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add updown-io --url https://updown-io.usefulapi.io/mcp`, then `codex mcp login updown-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name updown.io by UsefulAPI, URL https://updown-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name updown.io by UsefulAPI, URL https://updown-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://updown-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Updown.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it at [updown.io → **Settings → API keys**](https://updown.io/settings/edit). The **read-only** key is enough for every read tool (checks, downtimes, metrics, problems, recipients, status pages); to create/update checks, add recipients or edit status pages, paste the **read/write** key instead. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Is anything on my account down right now?
- What was the uptime of my website over the last 30 days?
- Which of my checks have had downtime this week and for how long?
- Add an uptime check for https://acme-example.com/ every minute.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this updown.io server only.

## Tools (18)

### Read only (9)

- `updown_list_checks`: List checks. List all monitoring checks on the account with their status (down, uptime, last\_status, error), period, SSL certificate and domain-expiry info. Optionally filter client-side by status or a text match on URL/alias.
- `updown_get_check`: Get one check. Fetch a single check by token, optionally with the last hour of performance metrics and/or the detailed results of the last 5 requests.
- `updown_list_downtimes`: List a check's downtimes. List the downtimes of one check, newest first, 100 per page: error, started\_at, ended\_at, duration (seconds) and a details URL.
- `updown_get_check_metrics`: Get a check's metrics. Get aggregated metrics for one check over a time range: uptime, apdex, timings (redirect/namelookup/connection/handshake/response/total, ms) and request counts by response time. Optionally group by 'time' or by 'host' (monitoring location). Data is hourly (daily after 2 days, monthly after 40 days); the range must span at least one hour. Uptime is not returned when grouping.
- `updown_find_problems`: Find checks with problems. One-call health overview across every check: which are DOWN (since when, error), which have an invalid SSL certificate, which certificates or domains expire within N days, and which checks are paused or muted. Built from GET /api/checks.
- `updown_list_recipients`: List alert recipients. List the alert recipients/channels on the account (email, sms, slack, telegram, webhook, zapier, ...). The `id` (e.g. email:3719031852) is what check `recipients` take.
- `updown_list_status_pages`: List status pages. List the account's status pages: token, public URL, name, description, visibility (public/protected/private) and the ordered check tokens shown.
- `updown_list_nodes`: List monitoring nodes. List updown.io's monitoring/webhook servers keyed by location code (lan, mia, tor, rbx, fra, cap, hel, sin, tok, syd) with IPv4, IPv6, city, country and coordinates. Public — no API key needed.
- `updown_list_node_ips`: List monitoring node IPs. List updown.io's server IP addresses — e.g. to allowlist the monitors in a firewall. Choose all, ipv4 or ipv6. Public — no API key needed.

### Changes data (5)

- `updown_create_check`: Create a check. Add a new monitoring check. The type (http, https, tcp, tcps, icmp) is inferred from the URL scheme; pass type 'pulse' (and no URL) for a cron/heartbeat check. Each check consumes updown credits while enabled. Requires the read/write API key.
- `updown_update_check`: Update a check. Change a check's settings — URL, period, alias, string match, recipients, headers, locations — or pause/resume it (enabled) or mute its alerts (mute\_until). Only the fields you pass are changed. Caution: URLs returned by a read-only key hide basic-auth credentials; re-sending such a URL erases them. Requires the read/write API key.
- `updown_add_recipient`: Add an alert recipient. Add an alert recipient: an email address, phone number (sms), webhook URL, Slack-compatible incoming-webhook URL, or Microsoft Teams webhook URL. Returns the new (or already-existing) recipient with its id. By default it is selected on ALL existing checks; pass selected=false to add it unattached. Slack/Telegram/Zapier/Statuspage integrations must be set up in the web UI. Requires the read/write API key.
- `updown_create_status_page`: Create a status page. Create a status page showing the given checks, in order. Returns its token and URL. Requires the read/write API key.
- `updown_update_status_page`: Update a status page. Change a status page's checks (replaces the list, order respected), name, description, visibility or access key. Only the fields you pass are changed. Requires the read/write API key.

### Your UsefulAPI plan (4)

- `updown_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `updown_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the updown.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `updown_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for updown.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `updown_cancel_subscription`: Cancel the paid plan. Cancel every paid updown.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run updown\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with updown.io in Claude or ChatGPT?

Check downtime, SSL certificates and domain expiry. Report uptime and response times of a site. List the downtimes of a check. Add a check or change an existing one. Set up alert recipients and a status page. See [what you can do](https://usefulapi.io/updown-io/#uses) for the details.

### Is this an official updown.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by updown.io. The server calls the updown.io API with your own updown.io access, so it sees only the data that your account can see.

### How do I connect updown.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **updown.io by UsefulAPI** and the URL `https://updown-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Updown.io API key**. Then turn on **updown.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http updown-io https://updown-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/updown-io/#connect).

### How do I connect updown.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **updown.io by UsefulAPI** and the URL `https://updown-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Updown.io API key**. Then install **updown.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted updown.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Updown.io API key**. See [Before you connect](https://usefulapi.io/updown-io/#setup) for where to find it.

### Do I put my updown.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Updown.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my updown.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the updown.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in updown.io.

### Can the AI change my updown.io data?

Yes, if you approve it. 5 of the 14 updown.io tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`updown_usage_status` is free). They do not change the limits of the updown.io API, which still apply. Each subscription covers this updown.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `updown_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `updown_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `updown_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a updown.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `updown_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [updown.io MCP server page](https://usefulapi.io/updown-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
