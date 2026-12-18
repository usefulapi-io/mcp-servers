# Adafruit IO MCP server

> Read Adafruit IO feeds, data, groups and dashboards; publish a data point or create a feed. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Adafruit IO).

- Server URL: https://adafruit-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/adafruit-io/

## Connect Adafruit IO to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Adafruit IO by UsefulAPI, URL https://adafruit-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Adafruit%20IO%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fadafruit-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http adafruit-io https://adafruit-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install adafruit-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Adafruit IO by UsefulAPI' https://adafruit-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add adafruit-io --url https://adafruit-io.usefulapi.io/mcp`, then `codex mcp login adafruit-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Adafruit IO by UsefulAPI, URL https://adafruit-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Adafruit IO by UsefulAPI, URL https://adafruit-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://adafruit-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Adafruit IO username** and **Adafruit IO key (AIO key)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both at io.adafruit.com → click **My Key** (top right). The AIO key gives full access to your account, including publishing to feeds that can drive your devices; regenerating it there cuts this server off at once. Your key is used only to call the Adafruit IO API on your behalf; it is never shown to anyone.

## Example requests

- What was the last temperature reading from my greenhouse feed?
- Show the humidity readings from my greenhouse feed over the last 24 hours.
- List all my feeds and when each last received data.
- Which dashboards do I have, and which widgets are on my home dashboard?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Adafruit IO server only.

## Tools (21)

### Read only (15)

- `adafruitio_get_user`: Get user. The Adafruit IO account this key belongs to: id, name, username, time zone, created/updated times, plus the data rate limit when reported.
- `adafruitio_get_throttle`: Get data rate limit. The account's data rate limit (data-record modifications per minute: 30 on free accounts, 60 on Plus) and the current active data rate. Check it before publishing many points.
- `adafruitio_list_feeds`: List feeds. List all of the account's feeds with key, name, description, unit, visibility, enabled flag, last value and last update.
- `adafruitio_get_feed`: Get feed. One feed by key: name, description, unit, visibility, last value, status settings and the groups it belongs to.
- `adafruitio_get_feed_details`: Get feed details. A feed with its details block: first and last data point and the number of stored points.
- `adafruitio_list_feed_data`: List feed data. Data points of a feed (max 1000 per call). Newest first, except that with start\_time the API returns the oldest page after that time. Filter by time range and limit; to read further back call again with the reply's next\_page\_args (the same filters plus `before`).
- `adafruitio_get_last_data`: Get latest data point. The most recent data point of a feed (value, location, created\_at).
- `adafruitio_get_data_point`: Get data point. One stored data point of a feed by its id.
- `adafruitio_get_feed_chart`: Get feed chart data. Aggregated chart data for a feed: values sliced by `resolution` minutes over the last `hours` (or a start/end range), using avg, sum, min, max, val or val\_count. Good for trends without downloading every point.
- `adafruitio_list_groups`: List groups. List the account's groups (named sets of feeds) with their feeds.
- `adafruitio_get_group`: Get group. One group by key with its feeds.
- `adafruitio_list_dashboards`: List dashboards. List the account's dashboards with key, name, description and visibility.
- `adafruitio_get_dashboard`: Get dashboard. One dashboard by key.
- `adafruitio_list_blocks`: List dashboard blocks. The blocks (widgets: gauges, toggles, charts, sliders...) of a dashboard with their feeds, position and properties. Integration secrets in properties are removed.
- `adafruitio_list_activities`: List activity log. The account's activity log (feed/data/dashboard changes), optionally within a time range.

### Changes data (2)

- `adafruitio_publish_data_point`: Publish data point. WRITE: publish one data point (a value) to a feed. This can drive REAL DEVICES: anything subscribed to the feed (relays, motors, lights, heaters, locks, dashboard toggles) will receive and may act on the value, and it cannot be undone from here. Only publish a value the user has asked for. Counts against the account's data rate limit (30 per minute on free accounts, 60 on Plus).
- `adafruitio_create_feed`: Create feed. WRITE: create a new, empty feed (private by default), optionally inside an existing group. Adds a feed only; it does not change or delete anything existing, and fails if the name is taken.

### Your UsefulAPI plan (4)

- `adafruitio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `adafruitio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Adafruit IO tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `adafruitio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Adafruit IO (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `adafruitio_cancel_subscription`: Cancel the paid plan. Cancel every paid Adafruit IO subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run adafruitio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Adafruit IO in Claude or ChatGPT?

Get the latest reading of a feed. Look at a feed's readings and trend over time. List your feeds and when each last got data. Explore dashboards and their widgets. Publish a data point or create a feed. See [what you can do](https://usefulapi.io/adafruit-io/#uses) for the details.

### Is this an official Adafruit IO product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Adafruit IO. The server calls the Adafruit IO API with your own Adafruit IO access, so it sees only the data that your account can see.

### How do I connect Adafruit IO to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Adafruit IO by UsefulAPI** and the URL `https://adafruit-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Adafruit IO username** and **Adafruit IO key (AIO key)**. Then turn on **Adafruit IO by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http adafruit-io https://adafruit-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/adafruit-io/#connect).

### How do I connect Adafruit IO to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Adafruit IO by UsefulAPI** and the URL `https://adafruit-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Adafruit IO username** and **Adafruit IO key (AIO key)**. Then install **Adafruit IO by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Adafruit IO MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Adafruit IO username** and **Adafruit IO key (AIO key)**. See [Before you connect](https://usefulapi.io/adafruit-io/#setup) for where to find them.

### Do I put my Adafruit IO key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Adafruit IO username** and **Adafruit IO key (AIO key)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Adafruit IO credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Adafruit IO API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Adafruit IO.

### Can the AI change my Adafruit IO data?

Yes, if you approve it. 2 of the 17 Adafruit IO tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`adafruitio_usage_status` is free). They do not change the limits of the Adafruit IO API, which still apply. Each subscription covers this Adafruit IO server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `adafruitio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `adafruitio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `adafruitio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Adafruit IO tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `adafruitio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Adafruit IO MCP server page](https://usefulapi.io/adafruit-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
