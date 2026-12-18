# StatusCake MCP server

> Review uptime, SSL, pagespeed and heartbeat checks, alerts and maintenance windows; create checks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by StatusCake).

- Server URL: https://statuscake.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/statuscake/

## Connect StatusCake to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name StatusCake by UsefulAPI, URL https://statuscake.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=StatusCake%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstatuscake.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http statuscake https://statuscake.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install statuscake@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'StatusCake by UsefulAPI' https://statuscake.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add statuscake --url https://statuscake.usefulapi.io/mcp`, then `codex mcp login statuscake`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name StatusCake by UsefulAPI, URL https://statuscake.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name StatusCake by UsefulAPI, URL https://statuscake.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://statuscake.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **StatusCake API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy one in the StatusCake app under **Account → API Keys**. Your key is used only to call the StatusCake API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Are any of my website uptime checks down right now?
- Which SSL certificates on my sites expire in the next 30 days?
- How did my main website's uptime look over the last week?
- Create an uptime check for https://acme-example.com that tests every 5 minutes.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this StatusCake server only.

## Tools (25)

### Read only (16)

- `statuscake_list_uptime_checks`: List uptime checks. List uptime checks with their current status (up/down), type, URL, check rate, tags and uptime percentage. Filter by status or tags.
- `statuscake_get_uptime_check`: Get one uptime check. Fetch one uptime check in full — settings, current status, last test time, next location and the monitoring servers it runs on.
- `statuscake_get_uptime_history`: Get uptime check history. Individual test runs for one uptime check — when, from which location, the status code and the response time (ms). Newest first; follow links.next (or pass before) to page back.
- `statuscake_get_uptime_periods`: Get uptime check up/down periods. The up and down periods of one uptime check — when each started and ended and how long it lasted (ms). The direct answer to 'how long was it down?'.
- `statuscake_list_uptime_alerts`: List uptime check alerts. Alerts triggered by one uptime check — when, the status it changed to and the status code.
- `statuscake_list_ssl_checks`: List SSL checks. List SSL certificate checks with the certificate's validity window (valid\_from/valid\_until), issuer, cipher and score, and flags such as expired, broken, revoked or mixed content.
- `statuscake_get_ssl_check`: Get one SSL check. Fetch one SSL certificate check in full — expiry, issuer, cipher, scores, flags and any mixed-content resources found.
- `statuscake_list_pagespeed_checks`: List pagespeed checks. List pagespeed checks with their location, alert thresholds and latest stats (load time ms, page size kb, request count, latest issue).
- `statuscake_get_pagespeed_history`: Get pagespeed check history. Past runs of one pagespeed check — load time (ms), file size (kb), request count, throttling and the saved HAR file location.
- `statuscake_list_heartbeat_checks`: List heartbeat checks. List heartbeat (push) checks — jobs that must ping a StatusCake URL within a period — with their status, period and ping URL.
- `statuscake_get_heartbeat_check`: Get one heartbeat check. Fetch one heartbeat check in full, including its ping URL, period, status and when it last received a ping.
- `statuscake_list_contact_groups`: List contact groups. List contact groups — who gets alerted: email addresses, mobile numbers, integration ids and ping URL. Use their ids in a check's contact\_groups.
- `statuscake_list_maintenance_windows`: List maintenance windows. List maintenance windows (scheduled alert silences) with their start/end, timezone, repeat interval, state and the checks or tags they cover. Only works on accounts using the newer maintenance-windows feature.
- `statuscake_get_maintenance_window`: Get one maintenance window. Fetch one maintenance window by id.
- `statuscake_list_uptime_locations`: List uptime monitoring locations. List StatusCake's uptime monitoring servers — region, region code, IPv4/IPv6 and status. Use region codes in a check's regions; use the IPs for firewall allowlists.
- `statuscake_list_pagespeed_locations`: List pagespeed monitoring locations. List StatusCake's pagespeed monitoring servers — region, IPs and status.

### Changes data (5)

- `statuscake_create_uptime_check`: Create an uptime check. Start monitoring a URL, host or IP. Returns the new check's id as data.new\_id. Faster check rates and some regions depend on the plan.
- `statuscake_update_uptime_check`: Update an uptime check. Change an uptime check's settings. Only the fields you pass are changed; list fields (tags, contact\_groups, regions, dns\_ips) are REPLACED, and an empty list clears them. Pass paused=true to pause a check and paused=false to resume it.
- `statuscake_create_ssl_check`: Create an SSL check. Start monitoring a site's SSL certificate for expiry and problems. Returns the new id as data.new\_id.
- `statuscake_create_heartbeat_check`: Create a heartbeat check. Create a heartbeat (push) check for a cron job or worker: it goes down if StatusCake is not pinged within `period` seconds. Returns the new id as data.new\_id; fetch it with statuscake\_get\_heartbeat\_check to get the ping URL.
- `statuscake_create_maintenance_window`: Create a maintenance window. Schedule a maintenance window that silences alerts for the given uptime checks (by id and/or tag). start\_at/end\_at are RFC3339; only the date and time are used and are read as local time in `timezone`. At least one of tests or tags is required. Only works on accounts using the newer maintenance-windows feature.

### Your UsefulAPI plan (4)

- `statuscake_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `statuscake_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the StatusCake tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `statuscake_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for StatusCake (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `statuscake_cancel_subscription`: Cancel the paid plan. Cancel every paid StatusCake subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run statuscake\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with StatusCake in Claude or ChatGPT?

Find checks that are down and see how long. Check SSL certificates for expiry and problems. Review page load time and size. Check that cron jobs and workers still ping in. Start monitoring a site, certificate or cron job. Update uptime checks or schedule maintenance windows. See [what you can do](https://usefulapi.io/statuscake/#uses) for the details.

### Is this an official StatusCake product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by StatusCake. The server calls the StatusCake API with your own StatusCake access, so it sees only the data that your account can see.

### How do I connect StatusCake to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **StatusCake by UsefulAPI** and the URL `https://statuscake.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **StatusCake API key**. Then turn on **StatusCake by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http statuscake https://statuscake.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/statuscake/#connect).

### How do I connect StatusCake to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **StatusCake by UsefulAPI** and the URL `https://statuscake.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **StatusCake API key**. Then install **StatusCake by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted StatusCake MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **StatusCake API key**. See [Before you connect](https://usefulapi.io/statuscake/#setup) for where to find it.

### Do I put my StatusCake key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **StatusCake API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my StatusCake credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the StatusCake API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in StatusCake.

### Can the AI change my StatusCake data?

Yes, if you approve it. 5 of the 21 StatusCake tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`statuscake_usage_status` is free). They do not change the limits of the StatusCake API, which still apply. Each subscription covers this StatusCake server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `statuscake_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `statuscake_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `statuscake_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a StatusCake tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `statuscake_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [StatusCake MCP server page](https://usefulapi.io/statuscake/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
