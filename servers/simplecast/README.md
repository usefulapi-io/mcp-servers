# Simplecast MCP server

> Read podcasts, episodes, seasons and download and listener analytics in Simplecast. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Simplecast).

- Server URL: https://simplecast.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/simplecast/

## Connect Simplecast to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Simplecast by UsefulAPI, URL https://simplecast.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Simplecast%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsimplecast.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http simplecast https://simplecast.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install simplecast@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Simplecast by UsefulAPI' https://simplecast.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add simplecast --url https://simplecast.usefulapi.io/mcp`, then `codex mcp login simplecast`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Simplecast by UsefulAPI, URL https://simplecast.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Simplecast by UsefulAPI, URL https://simplecast.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://simplecast.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Simplecast API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Simplecast → **Private Apps** page. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my episodes got the most downloads in the last 30 days?
- Show downloads per week for my podcast this quarter.
- Which podcast apps and countries do my listeners use?
- List the episodes of season 2 with their publish dates.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Simplecast server only.

## Tools (20)

### Read only (16)

- `simplecast_get_current_user`: Get the current user. Get the user and account that own the API token, with links to its podcasts and subscriptions.
- `simplecast_list_podcasts`: List podcasts. List the podcasts in the account (title, status, id). Good first call to find a podcast id.
- `simplecast_get_podcast`: Get a podcast. Get one podcast with its metadata, site, language and links.
- `simplecast_list_episodes`: List episodes of a podcast. List the episodes of a podcast, with title, status, season and publish date.
- `simplecast_get_episode`: Get an episode. Get one episode with its description, audio, season, number and publish state.
- `simplecast_get_episode_markers`: List ad markers of an episode. List the ad markers (pre-roll, mid-roll, post-roll) of an episode.
- `simplecast_list_seasons`: List seasons of a podcast. List the seasons of a podcast.
- `simplecast_list_season_episodes`: List episodes of a season. List the episodes of one season.
- `simplecast_list_distribution_channels`: List distribution channels of a podcast. List where a podcast is distributed (Apple Podcasts, Spotify and others) with the channel links.
- `simplecast_get_downloads`: Get download analytics. Get the number of downloads over time for a podcast or an episode.
- `simplecast_get_listeners`: Get unique listener analytics. Get the number of unique listeners over time for a podcast or an episode.
- `simplecast_get_episode_analytics`: Get analytics grouped by episode. Get download analytics for a podcast, one row per episode. Pass episode\_ids to limit the rows.
- `simplecast_get_top_episodes`: Get the top 10 episodes. Get the ten most downloaded episodes of a podcast.
- `simplecast_get_location_analytics`: Get download analytics by location. Get downloads by country for a podcast or an episode. Pass country (a country id from an earlier result) to get its states.
- `simplecast_get_technology_analytics`: Get download analytics by technology. Get downloads split by one technology dimension: podcast app, browser, device class, device, listening method, network type, operating system, provider or web player.
- `simplecast_get_time_of_week`: Get downloads by time of week. Get when listeners download a podcast, by day of week and hour.

### Your UsefulAPI plan (4)

- `simplecast_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `simplecast_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Simplecast tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `simplecast_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Simplecast (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `simplecast_cancel_subscription`: Cancel the paid plan. Cancel every paid Simplecast subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run simplecast\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Simplecast in Claude or ChatGPT?

Report the downloads of a show. Find your best episodes. See where listeners are. Review the episodes of a season. Check the ad markers and channels. See [what you can do](https://usefulapi.io/simplecast/#uses) for the details.

### Is this an official Simplecast product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Simplecast. The server calls the Simplecast API with your own Simplecast access, so it sees only the data that your account can see.

### How do I connect Simplecast to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Simplecast by UsefulAPI** and the URL `https://simplecast.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Simplecast API token**. Then turn on **Simplecast by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http simplecast https://simplecast.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/simplecast/#connect).

### How do I connect Simplecast to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Simplecast by UsefulAPI** and the URL `https://simplecast.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Simplecast API token**. Then install **Simplecast by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Simplecast MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Simplecast API token**. See [Before you connect](https://usefulapi.io/simplecast/#setup) for where to find it.

### Do I put my Simplecast key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Simplecast API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Simplecast credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Simplecast API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Simplecast.

### Can the AI change my Simplecast data?

All 16 Simplecast tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`simplecast_usage_status` is free). They do not change the limits of the Simplecast API, which still apply. Each subscription covers this Simplecast server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `simplecast_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `simplecast_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `simplecast_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Simplecast tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `simplecast_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Simplecast MCP server page](https://usefulapi.io/simplecast/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
