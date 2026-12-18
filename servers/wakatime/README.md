# WakaTime MCP server

> Read your WakaTime coding time: summaries, stats, projects, goals, commits and leaderboards. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WakaTime).

- Server URL: https://wakatime.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wakatime/

## Connect WakaTime to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WakaTime by UsefulAPI, URL https://wakatime.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WakaTime%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwakatime.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wakatime https://wakatime.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wakatime@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WakaTime by UsefulAPI' https://wakatime.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wakatime --url https://wakatime.usefulapi.io/mcp`, then `codex mcp login wakatime`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WakaTime by UsefulAPI, URL https://wakatime.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WakaTime by UsefulAPI, URL https://wakatime.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wakatime.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WakaTime Secret API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it at **wakatime.com → Settings → Account → Secret API Key** (wakatime.com/settings/api-key). This server only reads your data, but the key itself gives full access to your WakaTime account. Your key is used only to call the WakaTime API on your behalf; it is never shown to anyone. You can reset it at any time on the same page.

## Example requests

- How many hours did I code last week, and in which projects?
- Which programming languages did I use most this month?
- What was my best coding day over the last 30 days?
- Am I on track with my coding goals this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WakaTime server only.

## Tools (27)

### Read only (23)

- `wakatime_get_user`: Get current user. The WakaTime user this key belongs to: id, username, display name, email, timezone, plan, last plugin/project/branch and last heartbeat time.
- `wakatime_get_summaries`: Get daily summaries. Coding activity as one summary per day for a date range: grand total plus breakdowns by project, language, editor, operating system, category, dependencies and machine, with cumulative total and daily average. Give start and end, or one named range. Use project (and branches) to also get per-branch and per-file entities.
- `wakatime_get_stats`: Get coding stats. Aggregated coding stats for a range: total time, daily average, best day, AI vs human line changes, and the full breakdown by language, project, editor, operating system, category, dependencies and machine. If the reply says it is still calculating, call again shortly.
- `wakatime_get_all_time_since_today`: Get all-time total. Total coding time since the user's WakaTime account (or one project) was created, with daily average and the range covered.
- `wakatime_get_status_bar_today`: Get today's coding time. Today's coding activity as shown in an editor status bar: grand total plus breakdowns by project, language, editor and more. Cached data only; an empty summary means the cache is still being filled.
- `wakatime_get_insight`: Get insight. One WakaTime insight for a range: stats, weekdays (average per weekday), days (per-day totals, optionally one weekday), ai\_days, best\_day, daily\_average, or a breakdown by projects, languages, editors, categories, machines or operating\_systems.
- `wakatime_get_durations`: Get durations for a day. The coding sessions (durations) of one day, each with start time, length in seconds and the project (or other slice) it belongs to. Needs the read\_heartbeats scope for OAuth tokens.
- `wakatime_get_heartbeats`: Get heartbeats for a day. The raw heartbeats (activity pings from editor plugins) of one day: entity (file path or domain), type, category, project, branch, language, time, lines and AI line changes. Large days are cut to `limit` heartbeats starting at `offset`; total\_heartbeats says how many the day has. Needs the read\_heartbeats scope for OAuth tokens.
- `wakatime_list_projects`: List projects. The user's WakaTime projects with id, name, repository, color, clients, first and last heartbeat time and badge/public-url flags. Optionally filter by a name search.
- `wakatime_list_machines`: List machines. The machines (computers) that sent coding activity: id, name, host name, IP, timezone and last-seen time.
- `wakatime_list_user_agents`: List editors and plugins used. The editor and plugin user agents that sent coding activity: editor, version, OS, AI model if any, and last-seen time.
- `wakatime_list_commits`: List project commits. Commits of a WakaTime project with the time spent coding on each (needs a connected repository). Filter by author or branch; paged. Needs the read\_heartbeats scope for OAuth tokens.
- `wakatime_get_commit`: Get project commit. One commit of a WakaTime project by hash, with the time spent coding on it. Needs the read\_heartbeats scope for OAuth tokens.
- `wakatime_list_goals`: List goals. The user's coding goals: title, type, target seconds, status, chart data per period, languages/projects/editors it covers and who it is shared with. Needs the read\_goals scope for OAuth tokens.
- `wakatime_get_goal`: Get goal. One goal by id with its chart data (cached; an empty chart means the cache is still building, retry shortly).
- `wakatime_list_orgs`: List organizations. The WakaTime organizations the user belongs to: id, name, people count, keystroke timeout and timezone preferences and what the user may do. Needs the read\_orgs scope for OAuth tokens.
- `wakatime_list_org_dashboards`: List organization dashboards. The dashboards of an organization: id, name, timezone, member count and what the user may view or join.
- `wakatime_list_org_dashboard_members`: List dashboard members. The members of an organization dashboard: id, username, full name, email, photo and whether their activity is view-only hidden.
- `wakatime_get_org_dashboard_summaries`: Get dashboard summaries for a day. One day of coding activity for every developer on an organization dashboard (grand total plus breakdowns per member).
- `wakatime_get_org_member_summaries`: Get dashboard member summaries. One dashboard member's coding activity as daily summaries for a date range (give start and end, or a named range).
- `wakatime_list_private_leaderboards`: List private leaderboards. The private leaderboards the user is in: id, name, time range, member count and edit rights. Needs the read\_private\_leaderboards scope for OAuth tokens.
- `wakatime_get_private_leaderboard`: Get private leaderboard. The ranking of a private leaderboard: rank, member and total coding time (or AI lines / AI spend) per language, country and board type; paged (without page it starts at the user's own page).
- `wakatime_get_public_leaders`: Get public leaderboard. WakaTime's public leaderboard of the most active coders over the last 7 days, filterable by language, country, hireable badge and ranking type; paged. Each leader is reduced to rank, name, username, country, total and daily-average time and top 3 languages.

### Your UsefulAPI plan (4)

- `wakatime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wakatime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WakaTime tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wakatime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WakaTime (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wakatime_cancel_subscription`: Cancel the paid plan. Cancel every paid WakaTime subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wakatime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WakaTime in Claude or ChatGPT?

See your coding hours by project and language. Find your best coding day and daily average. Check if you are on track with your goals. See the time spent coding on each commit. Review team coding activity by day or member. Look at a leaderboard. See [what you can do](https://usefulapi.io/wakatime/#uses) for the details.

### Is this an official WakaTime product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WakaTime. The server calls the WakaTime API with your own WakaTime access, so it sees only the data that your account can see.

### How do I connect WakaTime to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WakaTime by UsefulAPI** and the URL `https://wakatime.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **WakaTime Secret API Key**. Then turn on **WakaTime by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wakatime https://wakatime.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wakatime/#connect).

### How do I connect WakaTime to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WakaTime by UsefulAPI** and the URL `https://wakatime.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **WakaTime Secret API Key**. Then install **WakaTime by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WakaTime MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **WakaTime Secret API Key**. See [Before you connect](https://usefulapi.io/wakatime/#setup) for where to find it.

### Do I put my WakaTime key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WakaTime Secret API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WakaTime credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WakaTime API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WakaTime.

### Can the AI change my WakaTime data?

All 23 WakaTime tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wakatime_usage_status` is free). They do not change the limits of the WakaTime API, which still apply. Each subscription covers this WakaTime server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wakatime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wakatime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wakatime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WakaTime tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wakatime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WakaTime MCP server page](https://usefulapi.io/wakatime/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
