# Linkly MCP server

> Read short links, clicks and conversions; create or update short links in Linkly. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Linkly).

- Server URL: https://linkly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/linkly/

## Connect Linkly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Linkly by UsefulAPI, URL https://linkly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Linkly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flinkly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http linkly https://linkly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install linkly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Linkly by UsefulAPI' https://linkly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add linkly --url https://linkly.usefulapi.io/mcp`, then `codex mcp login linkly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Linkly by UsefulAPI, URL https://linkly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Linkly by UsefulAPI, URL https://linkly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://linkly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Linkly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your Linkly workspace settings under **API**. Your key is used only to call the Linkly API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our short links got the most clicks in the last 30 days?
- Show me the top referrers for the spring campaign links.
- Create a short link for https://example.com/offer with utm\_campaign spring.
- Which countries did the clicks on our pricing link come from this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Linkly server only.

## Tools (14)

### Read only (9)

- `linkly_list_workspaces`: List workspaces. List the Linkly workspaces this API key can access, with their ids. Call this first to find the workspace\_id for the other tools.
- `linkly_list_links`: List links. List the short links in a workspace, with click totals (today, 30 days, all time), domain and destination. Supports search, sorting and pages.
- `linkly_get_link`: Get link. Get one short link: destination, short URL, UTM parameters, rules and settings. Click counts are not included; use linkly\_get\_clicks or linkly\_list\_links for them.
- `linkly_get_clicks`: Get clicks. Get a click time series for a workspace or for chosen links, with filters for country, browser, platform, referer, bots and unique visitors. Analytics calls draw on the workspace's plan allowance.
- `linkly_get_click_counters`: Get click counters. Get the top values of one click dimension (for example country, city, referer, utm\_source, destination) with click counts.
- `linkly_list_conversions`: List conversions. List recorded conversions (goal events tied to clicks) for a workspace, newest first, with a page cursor.
- `linkly_list_domains`: List domains. List the custom short-link domains of a workspace, with their ids and verification state.
- `linkly_list_workspace_webhooks`: List workspace webhooks. List the click-notification webhooks subscribed to a workspace.
- `linkly_list_link_webhooks`: List link webhooks. List the click-notification webhooks subscribed to one short link.

### Changes data (1)

- `linkly_create_or_update_link`: Create or update link. Create a short link in a workspace (give url and workspace\_id), or update an existing link (give its id and only the fields to change). An update changes where a live short link sends visitors.

### Your UsefulAPI plan (4)

- `linkly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `linkly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Linkly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `linkly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Linkly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `linkly_cancel_subscription`: Cancel the paid plan. Cancel every paid Linkly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run linkly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Linkly in Claude or ChatGPT?

Review the click totals of the short links. Compare where the clicks come from. Check the conversions and domains of a campaign. Create a short link for a campaign URL. See [what you can do](https://usefulapi.io/linkly/#uses) for the details.

### Is this an official Linkly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Linkly. The server calls the Linkly API with your own Linkly access, so it sees only the data that your account can see.

### How do I connect Linkly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Linkly by UsefulAPI** and the URL `https://linkly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Linkly API key**. Then turn on **Linkly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http linkly https://linkly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/linkly/#connect).

### How do I connect Linkly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Linkly by UsefulAPI** and the URL `https://linkly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Linkly API key**. Then install **Linkly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Linkly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Linkly API key**. See [Before you connect](https://usefulapi.io/linkly/#setup) for where to find it.

### Do I put my Linkly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Linkly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Linkly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Linkly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Linkly.

### Can the AI change my Linkly data?

Yes, if you approve it. 1 of the 10 Linkly tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`linkly_usage_status` is free). They do not change the limits of the Linkly API, which still apply. Each subscription covers this Linkly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `linkly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `linkly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `linkly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Linkly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `linkly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Linkly MCP server page](https://usefulapi.io/linkly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
