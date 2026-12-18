# Simple Analytics MCP server

> Read Simple Analytics stats: pageviews, visitors, pages, referrers, events and data exports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Simple Analytics).

- Server URL: https://simple-analytics.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/simple-analytics/

## Connect Simple Analytics to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Simple Analytics by UsefulAPI, URL https://simple-analytics.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Simple%20Analytics%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsimple-analytics.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http simple-analytics https://simple-analytics.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install simple-analytics@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Simple Analytics by UsefulAPI' https://simple-analytics.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add simple-analytics --url https://simple-analytics.usefulapi.io/mcp`, then `codex mcp login simple-analytics`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Simple Analytics by UsefulAPI, URL https://simple-analytics.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Simple Analytics by UsefulAPI, URL https://simple-analytics.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://simple-analytics.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Simple Analytics API key** and **Simple Analytics user id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Simple Analytics → **Account settings**: the key starts with `sa_api_key_`, the user id with `sa_user_id_`. They are used only to call the Simple Analytics API on your behalf; they are never shown to anyone. Your plan must include API access.

## Example requests

- How many visitors and pageviews did my site get last month?
- What were my top 10 pages over the last 7 days?
- Which websites sent me the most visitors this month?
- Show daily pageviews for my site for the last 30 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Simple Analytics server only.

## Tools (10)

### Read only (6)

- `simpleanalytics_list_websites`: List websites. List the websites of the Simple Analytics account (hostnames to use in the other tools). Good first call.
- `simpleanalytics_get_stats`: Get traffic summary. Aggregated traffic for one website and date range: total pageviews, unique visitors and the median seconds on page. Optional filters narrow it to a page, country, referrer, UTM value, browser, OS, device or metadata value.
- `simpleanalytics_get_timeseries`: Get traffic over time. Pageviews and visitors per hour, day, week, month or year for one website and date range (time series for charts and trends). Optional filters as in simpleanalytics\_get\_stats.
- `simpleanalytics_get_breakdown`: Get top pages, referrers, countries or devices. Top values of one dimension for one website and date range, each with pageviews and visitors: pages, countries, referrers, UTM sources/mediums/campaigns/contents/terms, browsers, operating systems or device types. Optional filters as in simpleanalytics\_get\_stats.
- `simpleanalytics_get_events`: Get event counts. How often custom events happened on one website in a date range. Pass event names, or leave names out for all events (up to 1000).
- `simpleanalytics_export_datapoints`: Export raw data points. Raw, unsampled page views or events of one website for a date range, as rows with only the fields asked for. The reply is capped at max\_rows (default 100, max 1000) rows and 2 MB; "truncated" says more exist, so narrow the range. Rows are cut to about 40 000 characters of JSON. Dates: YYYY-MM-DD, or YYYY-MM-DDTHH for one hour (start and end the same day). Robots are left out unless asked. Needs the user id too.

### Your UsefulAPI plan (4)

- `simpleanalytics_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `simpleanalytics_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Simple Analytics tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `simpleanalytics_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Simple Analytics (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `simpleanalytics_cancel_subscription`: Cancel the paid plan. Cancel every paid Simple Analytics subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run simpleanalytics\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Simple Analytics in Claude or ChatGPT?

Check visitors and pageviews for a period. Show traffic over time. Find top pages, referrers, countries or devices. Count how often custom events happened. Export raw page views or events. See [what you can do](https://usefulapi.io/simple-analytics/#uses) for the details.

### Is this an official Simple Analytics product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Simple Analytics. The server calls the Simple Analytics API with your own Simple Analytics access, so it sees only the data that your account can see.

### How do I connect Simple Analytics to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Simple Analytics by UsefulAPI** and the URL `https://simple-analytics.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Simple Analytics API key** and **Simple Analytics user id**. Then turn on **Simple Analytics by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http simple-analytics https://simple-analytics.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/simple-analytics/#connect).

### How do I connect Simple Analytics to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Simple Analytics by UsefulAPI** and the URL `https://simple-analytics.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Simple Analytics API key** and **Simple Analytics user id**. Then install **Simple Analytics by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Simple Analytics MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Simple Analytics API key** and **Simple Analytics user id**. See [Before you connect](https://usefulapi.io/simple-analytics/#setup) for where to find them.

### Do I put my Simple Analytics key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Simple Analytics API key** and **Simple Analytics user id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Simple Analytics credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Simple Analytics API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Simple Analytics.

### Can the AI change my Simple Analytics data?

All 6 Simple Analytics tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`simpleanalytics_usage_status` is free). They do not change the limits of the Simple Analytics API, which still apply. Each subscription covers this Simple Analytics server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `simpleanalytics_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `simpleanalytics_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `simpleanalytics_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Simple Analytics tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `simpleanalytics_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Simple Analytics MCP server page](https://usefulapi.io/simple-analytics/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
