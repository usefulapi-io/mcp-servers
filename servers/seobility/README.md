# Seobility MCP server

> Read audit problems, keyword rankings and backlinks, and run live SEO checks in Seobility. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Seobility).

- Server URL: https://seobility.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/seobility/

## Connect Seobility to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Seobility by UsefulAPI, URL https://seobility.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Seobility%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fseobility.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http seobility https://seobility.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install seobility@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Seobility by UsefulAPI' https://seobility.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add seobility --url https://seobility.usefulapi.io/mcp`, then `codex mcp login seobility`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Seobility by UsefulAPI, URL https://seobility.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Seobility by UsefulAPI, URL https://seobility.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://seobility.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Seobility MCP access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Seobility → **Account Settings → MCP**. The MCP is part of the paid plans. Your token is used only to call the Seobility MCP on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my keywords are close to entering the top 3 on Google?
- What are the biggest Website Audit problems in my main project, and what should I fix first?
- Which backlinks did my site lose this week?
- Run a TF\*IDF check of my page for 'running shoes' on google.de.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Seobility server only.

## Tools (29)

### Read only (25)

- `seobility_user_info`: Account info and limits. Account details with the real limits of this account: projects, keywords, pages and competitors allowed, and whether the MCP is enabled. Start here.
- `seobility_get_credits`: MCP credit balance. Remaining MCP credits. Live tools (for example seobility\_seo\_check) use credits, so check this before a batch of live calls.
- `seobility_list_projects`: List projects. List the projects of the account with their ids and URLs. Use it to find a project\_id. Set compact to true for a smaller reply.
- `seobility_list_crawls`: List Website Audit crawls. List the Website Audit crawls of a project, newest first, with completion reason, pages found and finish time.
- `seobility_get_crawler_settings`: Crawler settings. Crawl settings of a project (crawl scope, page limits and crawl options). Explains a crawl that looks too small.
- `seobility_get_health_status`: Uptime health status. Uptime Monitoring status and response-time data for a project's monitored site.
- `seobility_get_site_audit_overview`: Website Audit overview. Overview of a project's latest Website Audit: which reports have findings, per category, plus score distribution and HTTP status spread.
- `seobility_get_site_audit_problems`: Website Audit problems. Prioritized Website Audit problems of a project: importance, priority, category, count and total impact per report.
- `seobility_get_report`: Website Audit report rows. Rows of one Website Audit report (for example title-problems or pages-broken). Use the analysis slug from seobility\_get\_site\_audit\_problems.
- `seobility_get_report_meta`: Website Audit report metadata. Columns and metadata of one Website Audit report, so the rows of seobility\_get\_report can be read.
- `seobility_get_page_analysis`: Analyze one crawled page. Details of one crawled URL in a project: title, meta tags, headings, links, content and the issues found on that page.
- `seobility_list_keywords`: List tracked keywords. Keywords tracked in a project with their current rank, search volume and rank change. The vendor pages long lists: check total, offset and limit in the reply before you assume the list is complete. Large projects return a big reply.
- `seobility_get_keyword_count`: Count tracked keywords. How many keyword rows a project tracks. Cheap check before a full keyword list.
- `seobility_get_keyword_rankings`: Keyword ranking snapshot. The current SERP snapshot for one tracked keyword: ranking URLs and positions.
- `seobility_get_keyword_overview`: Keyword overview. Short overview of one tracked keyword: current position, search volume and competition. Cheap.
- `seobility_get_keyword_ranked_pages`: Pages ranking for a keyword. Each URL of the project that ranks for one tracked keyword, with its position over time.
- `seobility_get_rankings_overview`: Rankings overview. Ranking overview of a project for desktop and mobile, with the changes over the time window.
- `seobility_get_rankings_winners_and_losers`: Ranking winners and losers. Keywords that gained or lost the most positions in a project within the time window.
- `seobility_get_backlinks_overview`: Backlink overview. Backlink profile of a project: referring domain and backlink counts.
- `seobility_get_backlinks_new`: New backlinks. New backlinks of a project.
- `seobility_get_backlinks_lost`: Lost backlinks. Lost backlinks of a project.
- `seobility_list_competitors`: List competitors. Competitor domains tracked in a project.
- `seobility_seo_check`: Live SEO check of one URL. Run a live SEO check on any URL, without adding it to a project. Uses MCP credits; run it for one page at a time.
- `seobility_tfidf_check`: Live TF-IDF content check. Live TF\*IDF analysis of one URL for one search term in one market: term use compared with the top-ranking pages. Uses MCP credits.
- `seobility_backlink_check`: Live backlink check of one URL. Live backlink lookup for one URL, without adding it to a project. Uses MCP credits.

### Your UsefulAPI plan (4)

- `seobility_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `seobility_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Seobility tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `seobility_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Seobility (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `seobility_cancel_subscription`: Cancel the paid plan. Cancel every paid Seobility subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run seobility\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Seobility in Claude or ChatGPT?

Find the biggest Website Audit problems first. Review keyword rankings and their changes. See which keywords gained or lost the most. Review backlinks gained and lost. Run a live check on one page. See [what you can do](https://usefulapi.io/seobility/#uses) for the details.

### Is this an official Seobility product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Seobility. The server calls the Seobility API with your own Seobility access, so it sees only the data that your account can see.

### How do I connect Seobility to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Seobility by UsefulAPI** and the URL `https://seobility.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Seobility MCP access token**. Then turn on **Seobility by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http seobility https://seobility.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/seobility/#connect).

### How do I connect Seobility to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Seobility by UsefulAPI** and the URL `https://seobility.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Seobility MCP access token**. Then install **Seobility by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Seobility MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Seobility MCP access token**. See [Before you connect](https://usefulapi.io/seobility/#setup) for where to find it.

### Do I put my Seobility key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Seobility MCP access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Seobility credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Seobility API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Seobility.

### Can the AI change my Seobility data?

All 25 Seobility tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`seobility_usage_status` is free). They do not change the limits of the Seobility API, which still apply. Each subscription covers this Seobility server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `seobility_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `seobility_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `seobility_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Seobility tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `seobility_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Seobility MCP server page](https://usefulapi.io/seobility/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
