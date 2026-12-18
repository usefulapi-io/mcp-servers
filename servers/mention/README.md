# Mention MCP server

> Read alerts, mentions, authors, statistics and shares in Mention. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mention).

- Server URL: https://mention.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mention/

## Connect Mention to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mention by UsefulAPI, URL https://mention.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mention%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmention.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mention https://mention.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mention@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mention by UsefulAPI' https://mention.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mention --url https://mention.usefulapi.io/mcp`, then `codex mcp login mention`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mention by UsefulAPI, URL https://mention.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mention by UsefulAPI, URL https://mention.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mention.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mention access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Mention → **app settings** (the API add-on must be on your plan). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which new mentions did my brand alert find this week?
- Show the most active authors for our competitor alert over the last 30 days.
- How many mentions per day did we get on each alert in January?
- List the unread mentions for the product-launch alert.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mention server only.

## Tools (15)

### Read only (11)

- `mention_get_my_account`: Get my account. Get the Mention account the access token belongs to (name, email, language).
- `mention_list_alerts`: List alerts. List the monitoring alerts (saved searches) of the account, with their keywords, sources and languages.
- `mention_get_alert`: Get an alert. Get one alert by id: its keywords, excluded keywords, languages, countries and sources.
- `mention_list_mentions`: List mentions. List the mentions (posts and articles) found by one alert, newest first. Filter by date, source or unread state.
- `mention_get_mention`: Get a mention. Get one mention by id with its full details (title, description, source, author, tasks).
- `mention_get_mention_task`: Get a mention task. Get one task on a mention, including the teammate it is assigned to.
- `mention_list_authors`: List authors. List the most active authors (influencers) found by one alert, with their scores.
- `mention_get_stats`: Get statistics. Get mention statistics for one or more alerts over a date range, per day, week or month.
- `mention_list_tags`: List alert tags. List the tags of one alert, with the number of mentions tagged.
- `mention_get_alert_preferences`: Get alert preferences. Get the notification preferences of one alert (email, push and desktop frequency, weight).
- `mention_list_shares`: List alert shares. List the people and teams an alert is shared with, and their permissions.

### Your UsefulAPI plan (4)

- `mention_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mention_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mention tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mention_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mention (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mention_cancel_subscription`: Cancel the paid plan. Cancel every paid Mention subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mention\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mention in Claude or ChatGPT?

Read new mentions for an alert. Read one mention and its task. Find the most active authors. Chart mention volume over time. Check who sees an alert. See [what you can do](https://usefulapi.io/mention/#uses) for the details.

### Is this an official Mention product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mention. The server calls the Mention API with your own Mention access, so it sees only the data that your account can see.

### How do I connect Mention to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mention by UsefulAPI** and the URL `https://mention.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mention access token**. Then turn on **Mention by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mention https://mention.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mention/#connect).

### How do I connect Mention to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mention by UsefulAPI** and the URL `https://mention.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mention access token**. Then install **Mention by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mention MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mention access token**. See [Before you connect](https://usefulapi.io/mention/#setup) for where to find it.

### Do I put my Mention key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mention access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mention credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mention API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mention.

### Can the AI change my Mention data?

All 11 Mention tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mention_usage_status` is free). They do not change the limits of the Mention API, which still apply. Each subscription covers this Mention server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mention_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mention_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mention_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mention tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mention_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mention MCP server page](https://usefulapi.io/mention/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
