# Matomo MCP server

> Read visits, top pages, traffic sources, goals and live counts in Matomo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Matomo).

- Server URL: https://matomo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/matomo/

## Connect Matomo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Matomo by UsefulAPI, URL https://matomo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Matomo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmatomo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http matomo https://matomo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install matomo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Matomo by UsefulAPI' https://matomo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add matomo --url https://matomo.usefulapi.io/mcp`, then `codex mcp login matomo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Matomo by UsefulAPI, URL https://matomo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Matomo by UsefulAPI, URL https://matomo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://matomo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Matomo address** and **Token (token_auth)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Matomo Cloud: type **yourname.matomo.cloud**. Self-hosted: type your own host, for example **analytics.yourcompany.com**, and add the folder if Matomo is not at the root, for example **analytics.yourcompany.com/matomo**. Do not type https:// or a port. Create the token in Matomo under **Administration → Personal → Security**. Connecting makes one read request to check the token.

## Example requests

- How many visits and actions did my website get last month, compared with the month before?
- Which pages had the most views last week, and which pages were exit pages?
- Where did my visitors come from this month: search engines, campaigns or other websites?
- How many goal conversions did we get this month, and what was the revenue?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Matomo server only.

## Tools (22)

### Read only (18)

- `matomo_list_sites`: List websites. List the Matomo websites this token can view: ID, name, main URL, time zone and currency. Use it first to find an idSite. Matomo: SitesManager.getSitesWithAtLeastViewAccess.
- `matomo_get_site`: Get website settings. Show one website's settings: name, main URL, time zone, currency, site search settings and excluded IPs. Matomo: SitesManager.getSiteFromId.
- `matomo_get_visits_summary`: Visits summary. Show the headline numbers for a website and period: visits, actions, bounces, average visit length, and unique visitors when Matomo reports them for the period. Matomo: VisitsSummary.get.
- `matomo_get_top_pages`: Top pages. List the most viewed page URLs of a website for a period, most page views first, one row per URL (not per directory). Matomo: Actions.getPageUrls.
- `matomo_get_entry_pages`: Entry pages. List the URLs where visits started on a website for a period, one row per URL, with entrances, bounces and exits. Matomo: Actions.getEntryPageUrls.
- `matomo_get_exit_pages`: Exit pages. List the URLs where visits ended on a website for a period, one row per URL, with exits and page views. Matomo: Actions.getExitPageUrls.
- `matomo_get_site_search_keywords`: Site search keywords. List the terms visitors searched for on the website's internal search for a period, with searches and pages viewed per search. Matomo: Actions.getSiteSearchKeywords.
- `matomo_get_referrer_types`: Traffic sources. Show where visits came from by channel for a period: direct entry, search engines, websites, campaigns and social networks. Matomo: Referrers.getReferrerType.
- `matomo_get_referring_websites`: Referring websites. List the websites that sent the most visits for a period, with visits and conversion figures. Matomo: Referrers.getWebsites.
- `matomo_get_search_engines`: Search engines. List the search engines that sent visits for a period, with visits and actions. Matomo: Referrers.getSearchEngines.
- `matomo_get_search_keywords`: Search keywords. List the search keywords that brought visits for a period, with visits and actions. Matomo: Referrers.getKeywords.
- `matomo_get_campaigns`: Campaigns. List the marketing campaigns that brought visits for a period (utm\_campaign values), with visits and conversions. Matomo: Referrers.getCampaigns.
- `matomo_get_countries`: Visitor countries. List the countries of visitors for a period, with visits, actions and time on site. Matomo: UserCountry.getCountry.
- `matomo_get_device_types`: Device types. Show the device types of visitors for a period (desktop, smartphone, tablet and others), with visits. Matomo: DevicesDetection.getType.
- `matomo_get_browsers`: Browsers. List the browsers of visitors for a period, with visits and actions. Matomo: DevicesDetection.getBrowsers.
- `matomo_list_goals`: List goals. List the active goals of a website: ID, name, match pattern and default revenue. Inactive goals are not listed. Matomo: Goals.getGoals.
- `matomo_get_goal_report`: Goal conversions. Show conversions, conversion rate and revenue of a website for a period. Pass goal\_id for one goal, or leave it empty for all goals. Matomo: Goals.get.
- `matomo_get_live_counts`: Live visit counts. Show aggregated real-time counts for a website over the last minutes: visits, actions and unique visitors. Aggregated only: no visitor details. Matomo: Live.getCounters.

### Your UsefulAPI plan (4)

- `matomo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `matomo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Matomo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `matomo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Matomo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `matomo_cancel_subscription`: Cancel the paid plan. Cancel every paid Matomo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run matomo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Matomo in Claude or ChatGPT?

Read headline visit numbers for a period. Find the top pages and exit pages. See where visitors come from. Check goal conversions and revenue. Watch live visitor counts. See [what you can do](https://usefulapi.io/matomo/#uses) for the details.

### Is this an official Matomo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Matomo. The server calls the Matomo API with your own Matomo access, so it sees only the data that your account can see.

### How do I connect Matomo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Matomo by UsefulAPI** and the URL `https://matomo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Matomo address** and **Token (token_auth)**. Then turn on **Matomo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http matomo https://matomo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/matomo/#connect).

### How do I connect Matomo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Matomo by UsefulAPI** and the URL `https://matomo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Matomo address** and **Token (token_auth)**. Then install **Matomo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Matomo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Matomo address** and **Token (token_auth)**. See [Before you connect](https://usefulapi.io/matomo/#setup) for where to find them.

### Do I put my Matomo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Matomo address** and **Token (token_auth)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Matomo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Matomo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Matomo.

### Can the AI change my Matomo data?

All 18 Matomo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`matomo_usage_status` is free). They do not change the limits of the Matomo API, which still apply. Each subscription covers this Matomo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `matomo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `matomo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `matomo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Matomo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `matomo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Matomo MCP server page](https://usefulapi.io/matomo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
