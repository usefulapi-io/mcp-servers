# SpyFu MCP server

> Read domain stats, competitors, keywords, rankings and ad history in SpyFu. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SpyFu).

- Server URL: https://spyfu.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spyfu/

## Connect SpyFu to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SpyFu by UsefulAPI, URL https://spyfu.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SpyFu%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspyfu.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spyfu https://spyfu.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spyfu@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SpyFu by UsefulAPI' https://spyfu.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spyfu --url https://spyfu.usefulapi.io/mcp`, then `codex mcp login spyfu`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SpyFu by UsefulAPI, URL https://spyfu.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SpyFu by UsefulAPI, URL https://spyfu.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spyfu.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SpyFu API ID** and **SpyFu Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in SpyFu → **Account Settings → API Usage**. API access needs a Pro + AI or Team/Agency plan. SpyFu bills API usage per row returned; this server keeps result pages small. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Who are the top SEO competitors of example.com, and which keywords do we share?
- Show the most valuable organic keywords of competitor.com in the UK.
- What are the search volume and cost per click of these 10 keywords?
- Which keywords did competitor.com start bidding on recently?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SpyFu server only.

## Tools (23)

### Read only (19)

- `spyfu_get_domain_stats`: Get latest domain stats. Latest SEO and PPC stats of a domain: monthly organic clicks, paid clicks, budget, ranking keywords, strength. Use past\_n\_months for more months. SpyFu bills the account for each row returned, so keep page\_size small. API: GET domain\_stats\_api/v2/getLatestDomainStats.
- `spyfu_get_domain_stats_history`: Get full domain stats history. Monthly SEO and PPC stats of a domain for all months SpyFu has (many rows, billed per row). Prefer spyfu\_get\_domain\_stats unless you need the full history. API: GET domain\_stats\_api/v2/getAllDomainStats.
- `spyfu_get_domain_stats_for_month`: Get domain stats for one month. SEO and PPC stats of a domain for one month (yyyy-mm). API: GET domain\_stats\_api/v2/getDomainStatsForExactDate.
- `spyfu_get_bulk_domain_stats`: Get stats for several domains. SEO and PPC stats for up to 20 domains in one call (comma-separated). By default only the latest month per domain. API: GET domain\_stats\_api/v2/getBulkDomainStats.
- `spyfu_find_matching_domains`: Find domains matching a keyword. Find domains that match a search phrase, with traffic, budget and strength figures. SpyFu bills the account for each row returned, so keep page\_size small. API: GET domain\_stats\_api/v2/getMatchingDomains.
- `spyfu_get_top_competitors`: Get top competitors of a domain. Top competitor domains by keyword overlap. channel: seo, ppc or combined. SpyFu bills the account for each row returned, so keep page\_size small. API: GET competitors\_api/v2/\<channel\>/getTopCompetitors.
- `spyfu_get_competing_keywords`: Get keywords shared by domains. Keywords that several domains rank or advertise for (overlap) or that only the first domain has (is\_intersection false and exclude\_domains set). channel: seo or ppc. SpyFu bills the account for each row returned, so keep page\_size small. API: GET keyword\_api/v2/kombat/getCompeting\<Seo|Ppc\>Keywords.
- `spyfu_get_seo_keywords`: Get organic keywords of a domain. Organic keywords a domain ranks for, with rank, search volume, clicks and cost. search\_type picks the view: MostValuable, NewlyRanked, GainedRanks, LostRanks, GainedClicks, LostClicks, JustMadeIt (reached top 10), JustFellOff (left top 10). SpyFu bills the account for each row returned, so keep page\_size small. API: GET serp\_api/v2/seo/getSeoKeywords.
- `spyfu_get_outranking_keywords`: Get keywords where a domain outranks another. Organic keywords where domain ranks above compare\_domain (search\_type TheyOutrankYou) or where domain just passed compare\_domain (TheyJustSurpassedYou). SpyFu bills the account for each row returned, so keep page\_size small. API: GET serp\_api/v2/seo/getOrganicOutrankingKeywords.
- `spyfu_get_top_pages`: Get top pages of a domain. Top organic pages of a domain by estimated traffic (search\_type MostTraffic) or newly ranking pages (New). SpyFu bills the account for each row returned, so keep page\_size small. API: GET serp\_api/v2/seo/getTopPages.
- `spyfu_get_serp_analysis`: Analyze the results page of a keyword. The organic results (domains, ranks, traffic, strength) for one keyword. Returns up to 105 rows by default; set page\_size low. API: GET serp\_api/v2/seo/getSerpAnalysisKeywords.
- `spyfu_get_ranking_history`: Get ranking changes of a domain over time. Rank changes of a domain between two dates. query\_type: MostValuable, FellFromTop10, MadeTheTop10, NewKeywords, NoLongerRanks, GainedRanks, LostRanks, GainedClicks, LostClicks. SpyFu bills the account for each row returned, so keep page\_size small. API: GET organic\_history\_api/v2/historic/getHistoricRankingsForDomain.
- `spyfu_get_keyword_information`: Get metrics for keywords. Search volume, difficulty, cost per click and clicks for up to 20 given keywords. Billed per keyword row. API: GET keyword\_api/v2/related/getKeywordInformation.
- `spyfu_get_related_keywords`: Get related keywords. Keyword ideas for a seed keyword. type: related (default), questions, transactions, also\_ranks\_for, also\_buys\_ads\_for, phrase\_match. SpyFu bills the account for each row returned, so keep page\_size small. API: GET keyword\_api/v2/related/getRelatedKeywords or getKeywordExpansions.
- `spyfu_get_ppc_keywords`: Get paid keywords of a domain. Keywords a domain buys ads for. kind: most\_successful (default) or new. SpyFu bills the account for each row returned, so keep page\_size small. API: GET keyword\_api/v2/ppc/getMostSuccessful or getNewKeywords.
- `spyfu_get_paid_serps`: Get paid search results of a domain. Search result pages where a domain showed ads, with ad position and count. SpyFu bills the account for each row returned, so keep page\_size small. API: GET serp\_api/v2/ppc/getPaidSerps.
- `spyfu_get_domain_ad_history`: Get ad history of a domain. Ads (copy, position, keywords) a domain ran in search results over time. Rows are costly (about $3 per 1000). SpyFu bills the account for each row returned, so keep page\_size small. API: GET cloud\_ad\_history\_api/v2/domain/getDomainAdHistory.
- `spyfu_get_term_ad_history`: Get ad history of a keyword. Ads that ran for one keyword over time, with the advertisers. Rows are costly (about $3 per 1000). SpyFu bills the account for each row returned, so keep page\_size small. API: GET cloud\_ad\_history\_api/v2/term/getTermAdHistory.
- `spyfu_get_api_usage`: Get API usage for a month. Rows used and cost of the SpyFu API for a month (yyyy-mm), in total, by day or by method. API: GET accounts\_api/v2/usage/month/{month}\[/daily|/method\].

### Your UsefulAPI plan (4)

- `spyfu_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spyfu_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SpyFu tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spyfu_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SpyFu (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spyfu_cancel_subscription`: Cancel the paid plan. Cancel every paid SpyFu subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spyfu\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SpyFu in Claude or ChatGPT?

Find the top competitors of a domain. Find keyword gaps. Research a keyword. Study the ads of a competitor. Track a domain over time. See [what you can do](https://usefulapi.io/spyfu/#uses) for the details.

### Is this an official SpyFu product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SpyFu. The server calls the SpyFu API with your own SpyFu access, so it sees only the data that your account can see.

### How do I connect SpyFu to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SpyFu by UsefulAPI** and the URL `https://spyfu.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SpyFu API ID** and **SpyFu Secret Key**. Then turn on **SpyFu by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spyfu https://spyfu.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spyfu/#connect).

### How do I connect SpyFu to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SpyFu by UsefulAPI** and the URL `https://spyfu.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SpyFu API ID** and **SpyFu Secret Key**. Then install **SpyFu by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SpyFu MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SpyFu API ID** and **SpyFu Secret Key**. See [Before you connect](https://usefulapi.io/spyfu/#setup) for where to find them.

### Do I put my SpyFu key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SpyFu API ID** and **SpyFu Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SpyFu credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SpyFu API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SpyFu.

### Can the AI change my SpyFu data?

All 19 SpyFu tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spyfu_usage_status` is free). They do not change the limits of the SpyFu API, which still apply. Each subscription covers this SpyFu server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spyfu_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spyfu_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spyfu_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SpyFu tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spyfu_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SpyFu MCP server page](https://usefulapi.io/spyfu/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
