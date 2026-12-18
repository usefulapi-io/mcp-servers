# Oh Dear MCP server

> Read monitors, uptime and broken links; snooze checks and start maintenance in Oh Dear. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Oh Dear).

- Server URL: https://ohdear.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ohdear/

## Connect Oh Dear to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Oh Dear by UsefulAPI, URL https://ohdear.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Oh%20Dear%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fohdear.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ohdear https://ohdear.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ohdear@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Oh Dear by UsefulAPI' https://ohdear.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ohdear --url https://ohdear.usefulapi.io/mcp`, then `codex mcp login ohdear`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Oh Dear by UsefulAPI, URL https://ohdear.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Oh Dear by UsefulAPI, URL https://ohdear.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ohdear.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Oh Dear API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Oh Dear → **API access**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our monitors are down right now?
- What was the uptime of example.com over the last 30 days, by day?
- Snooze the broken-links check on our blog for 60 minutes while we fix the links.
- List the broken links from the latest crawl of our shop.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Oh Dear server only.

## Tools (24)

### Read only (16)

- `ohdear_get_account`: Get the account. Return the Oh Dear user behind the API token, with the teams it can access. Use it to confirm the connection.
- `ohdear_list_monitors`: List monitors. List the monitors (sites) in the account, paginated. Each monitor lists its checks with ids.
- `ohdear_get_monitor`: Get a monitor. Return one monitor by id, with its checks (the check ids are used by the snooze tools).
- `ohdear_find_monitor_by_url`: Find a monitor by URL. Return the monitor for a monitored URL, for example https://example.com.
- `ohdear_get_uptime`: Get uptime percentages. Return uptime percentages for a monitor, grouped by hour, day or month.
- `ohdear_list_downtime_periods`: List downtime periods. List the downtime periods of a monitor, filtered by start and end time.
- `ohdear_get_check_summary`: Get a check summary. Return the current result and summary text for one check type on a monitor (for example uptime or broken\_links).
- `ohdear_list_check_runs`: List check runs. List the historical runs of one check type on a monitor, filtered by time and result.
- `ohdear_get_broken_links`: Get broken links. Return the broken links found by the last crawl (or one run) of a monitor.
- `ohdear_get_mixed_content`: Get mixed content. Return the mixed-content results (HTTP resources on HTTPS pages) of a monitor.
- `ohdear_get_certificate_health`: Get certificate health. Return the TLS certificate health and chain details of a monitor.
- `ohdear_get_latest_lighthouse_report`: Get the latest Lighthouse report. Return the latest Lighthouse report of a monitor: scores, core web vitals and issues.
- `ohdear_list_status_pages`: List status pages. List the status pages in the account, paginated.
- `ohdear_get_status_page`: Get a status page. Return one status page by id, with its recent updates.
- `ohdear_list_maintenance_periods`: List maintenance periods. List the maintenance periods of a monitor, filtered by start and end time.
- `ohdear_list_tags`: List tags. List the tags of the account and the sites each tag covers.

### Changes data (4)

- `ohdear_snooze_check`: Snooze a check. WRITE: pause the notifications of one check for a number of minutes (the check stays monitored). Get the check id from ohdear\_get\_monitor. Each call restarts the timer from now, so a repeated call extends the snooze.
- `ohdear_unsnooze_check`: Remove a check snooze. WRITE: end the snooze of one check so its notifications resume.
- `ohdear_start_maintenance`: Start maintenance. WRITE: start an immediate maintenance window on a monitor. Alerts for it are paused until the window ends (default 3600 seconds, minimum 5).
- `ohdear_stop_maintenance`: Stop maintenance. WRITE: stop the running maintenance window on a monitor so alerts resume.

### Your UsefulAPI plan (4)

- `ohdear_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ohdear_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Oh Dear tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ohdear_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Oh Dear (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ohdear_cancel_subscription`: Cancel the paid plan. Cancel every paid Oh Dear subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ohdear\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Oh Dear in Claude or ChatGPT?

Find a monitor and see its checks. Report uptime and downtime for a site. Find broken links, mixed content and certificate issues. Review Lighthouse scores and status pages. Pause the alerts of one check during a fix. Open a maintenance window on a monitor. See [what you can do](https://usefulapi.io/ohdear/#uses) for the details.

### Is this an official Oh Dear product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Oh Dear. The server calls the Oh Dear API with your own Oh Dear access, so it sees only the data that your account can see.

### How do I connect Oh Dear to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Oh Dear by UsefulAPI** and the URL `https://ohdear.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Oh Dear API token**. Then turn on **Oh Dear by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ohdear https://ohdear.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ohdear/#connect).

### How do I connect Oh Dear to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Oh Dear by UsefulAPI** and the URL `https://ohdear.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Oh Dear API token**. Then install **Oh Dear by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Oh Dear MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Oh Dear API token**. See [Before you connect](https://usefulapi.io/ohdear/#setup) for where to find it.

### Do I put my Oh Dear key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Oh Dear API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Oh Dear credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Oh Dear API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Oh Dear.

### Can the AI change my Oh Dear data?

Yes, if you approve it. 4 of the 20 Oh Dear tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ohdear_usage_status` is free). They do not change the limits of the Oh Dear API, which still apply. Each subscription covers this Oh Dear server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ohdear_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ohdear_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ohdear_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Oh Dear tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ohdear_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Oh Dear MCP server page](https://usefulapi.io/ohdear/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
