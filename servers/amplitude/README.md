# Amplitude MCP server

> Read events, funnels, retention, users and revenue from one project in Amplitude. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Amplitude).

- Server URL: https://amplitude.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/amplitude/

## Connect Amplitude to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Amplitude by UsefulAPI, URL https://amplitude.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Amplitude%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Famplitude.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http amplitude https://amplitude.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install amplitude@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Amplitude by UsefulAPI' https://amplitude.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add amplitude --url https://amplitude.usefulapi.io/mcp`, then `codex mcp login amplitude`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Amplitude by UsefulAPI, URL https://amplitude.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Amplitude by UsefulAPI, URL https://amplitude.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://amplitude.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Amplitude project API key**, **Amplitude project secret key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in your Amplitude project settings (API keys). The keys are used only to call the Dashboard REST API for this project. Each project needs its own connection. Choose the data region that the project uses.

## Example requests

- Which events did we track last week, and how many users triggered each?
- What is our signup-to-first-purchase conversion rate for the last 30 days?
- Show weekly retention for users who first opened the app in October.
- Break down our active users by country for the last month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Amplitude server only.

## Tools (16)

### Read only (12)

- `amplitude_list_events`: List events. List the event types of the project, with whether each is marked inactive. Good first call to find event names for the other tools.
- `amplitude_event_segmentation`: Event segmentation. Count an event (or compare two events) over a date range, optionally segmented and grouped. Metrics: uniques, totals, pct\_dau, average, histogram, sums, value\_avg.
- `amplitude_funnel_analysis`: Funnel analysis. Conversion through an ordered list of events (2 or more steps) over a date range. mode: ordered, unordered or sequential.
- `amplitude_retention_analysis`: Retention analysis. Share of users who return after a start action (for example first use). Use \_new or \_active as the start, \_all or \_active as the return. rm: nday, rolling, bracket or nday\_or\_before.
- `amplitude_active_user_counts`: Active or new user counts. Number of active or new users per day, week or month over a date range, optionally segmented and grouped by one property.
- `amplitude_session_length_distribution`: Session length distribution. Number of sessions per length bucket over a date range. Custom buckets: set the time unit (seconds, minutes, hours, days), min, max and size.
- `amplitude_average_session_length`: Average session length. Average session length per day over a date range.
- `amplitude_revenue_ltv`: Revenue LTV. Revenue per user (ARPU), revenue per paying user (ARPPU), total revenue or paying users over a date range. m: 0 = ARPU, 1 = ARPPU, 2 = total revenue, 3 = paying users.
- `amplitude_property_composition`: Property composition. Breakdown of users by one property (for example country, platform, version or gp:plan) over a date range.
- `amplitude_search_users`: Search users. Find users by Amplitude ID, device ID, user ID, or a user ID prefix. Returns matching user summaries.
- `amplitude_user_activity`: User activity. Event stream of one user, newest first by default. Use offset and limit to page.
- `amplitude_get_chart_results`: Get saved chart results. Results of a saved chart in the project, by chart ID (the ID in the chart's web address).

### Your UsefulAPI plan (4)

- `amplitude_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `amplitude_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Amplitude tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `amplitude_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Amplitude (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `amplitude_cancel_subscription`: Cancel the paid plan. Cancel every paid Amplitude subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run amplitude\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Amplitude in Claude or ChatGPT?

Count events and users. Measure funnels and retention. Track active users and revenue. Break down users by a property. Look up the activity of one user. See [what you can do](https://usefulapi.io/amplitude/#uses) for the details.

### Is this an official Amplitude product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Amplitude. The server calls the Amplitude API with your own Amplitude access, so it sees only the data that your account can see.

### How do I connect Amplitude to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Amplitude by UsefulAPI** and the URL `https://amplitude.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Amplitude project API key**, **Amplitude project secret key** and **Data region**. Then turn on **Amplitude by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http amplitude https://amplitude.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/amplitude/#connect).

### How do I connect Amplitude to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Amplitude by UsefulAPI** and the URL `https://amplitude.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Amplitude project API key**, **Amplitude project secret key** and **Data region**. Then install **Amplitude by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Amplitude MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Amplitude project API key**, **Amplitude project secret key** and **Data region**. See [Before you connect](https://usefulapi.io/amplitude/#setup) for where to find them.

### Do I put my Amplitude key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Amplitude project API key**, **Amplitude project secret key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Amplitude credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Amplitude API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Amplitude.

### Can the AI change my Amplitude data?

All 12 Amplitude tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`amplitude_usage_status` is free). They do not change the limits of the Amplitude API, which still apply. Each subscription covers this Amplitude server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `amplitude_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `amplitude_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `amplitude_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Amplitude tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `amplitude_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Amplitude MCP server page](https://usefulapi.io/amplitude/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
