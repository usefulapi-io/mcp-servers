# DataForSEO MCP server

> Get keyword volume, Google results, domain rankings and backlinks in DataForSEO. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DataForSEO).

- Server URL: https://dataforseo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dataforseo/

## Connect DataForSEO to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DataForSEO by UsefulAPI, URL https://dataforseo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DataForSEO%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdataforseo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dataforseo https://dataforseo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dataforseo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DataForSEO by UsefulAPI' https://dataforseo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dataforseo --url https://dataforseo.usefulapi.io/mcp`, then `codex mcp login dataforseo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DataForSEO by UsefulAPI, URL https://dataforseo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DataForSEO by UsefulAPI, URL https://dataforseo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dataforseo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DataForSEO API login** and **DataForSEO API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in DataForSEO → **API Access** (`app.dataforseo.com/api-access`). The API password is separate from your account password. Your credentials are used only to call the API on your behalf. Each call uses credits from your account.

## Example requests

- Which keywords does example.com rank for in the US, and which of them are losing position?
- What is the monthly search volume and difficulty for these 20 keywords in the UK?
- Show the top 10 organic Google results for 'project management software' in Germany.
- Which domains link to example.com, and how many of them are new this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this DataForSEO server only.

## Tools (21)

### Read only (17)

- `dataforseo_account_info`: Account info. Show the DataForSEO account behind this login: login, balance, daily limits and rate limits. Free, and a good first call to check the connection.
- `dataforseo_google_locations`: Google locations. Find Google search locations (full name, location code, country) for the SERP and keyword tools. Free. The list is filtered here, so the reply stays short.
- `dataforseo_google_languages`: Google languages. List the Google search languages (full name and code) for the SERP and keyword tools. Free.
- `dataforseo_serp_google_organic`: Google organic results. Live Google organic results for one keyword, location and language: ranking pages, titles, snippets and SERP features. Give a location (name or code) and a language (name or code). Costs DataForSEO credits per call.
- `dataforseo_serp_google_maps`: Google Maps results. Live Google Maps results for one keyword and location: local businesses with rating, reviews, address and category. Costs DataForSEO credits per call.
- `dataforseo_keyword_search_volume`: Keyword search volume. Monthly Google Ads search volume, competition and CPC for up to 1000 keywords in one location and language. Costs DataForSEO credits per call.
- `dataforseo_keyword_difficulty`: Keyword difficulty. Google keyword difficulty score (0-100) for up to 1000 keywords in one location and language. Costs DataForSEO credits per call.
- `dataforseo_keyword_suggestions`: Keyword suggestions. Keyword ideas that contain or relate to a seed keyword, with volume, difficulty and intent. Returns up to 1000 rows (the API allows 10,000; this cap keeps replies a manageable size). Costs DataForSEO credits per call.
- `dataforseo_related_keywords`: Related keywords. Keywords related to a seed keyword from related-search data, with volume and SERP data. Costs DataForSEO credits per call.
- `dataforseo_keywords_for_site`: Keywords for a site. Keywords a domain or page is relevant for, with search volume and ranking data. Costs DataForSEO credits per call.
- `dataforseo_domain_rank_overview`: Domain rank overview. Organic keyword count, estimated traffic and traffic value for one bare domain in one location and language. Costs DataForSEO credits per call.
- `dataforseo_ranked_keywords`: Ranked keywords. Keywords a domain ranks for in Google search, with position, volume and the ranking URL. Costs DataForSEO credits per call.
- `dataforseo_competitors_domain`: Competing domains. Domains that compete with one bare domain for the same organic keywords, with shared keyword counts. Costs DataForSEO credits per call.
- `dataforseo_backlinks_summary`: Backlink summary. Summary of a domain's or page's backlinks: total backlinks, referring domains, and spam score. Costs DataForSEO credits per call.
- `dataforseo_backlinks_referring_domains`: Referring domains. List the domains that link to a target, with their backlink counts and rank. Costs DataForSEO credits per call.
- `dataforseo_backlinks_list`: Backlinks list. List individual backlinks to a target: source page, anchor text, link type and first-seen date. Costs DataForSEO credits per call.
- `dataforseo_on_page_instant_pages`: Page audit (instant). Analyze one live web page: status, title, meta, headings, links, load timing and issues. Costs DataForSEO credits per call.

### Your UsefulAPI plan (4)

- `dataforseo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dataforseo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DataForSEO tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dataforseo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DataForSEO (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dataforseo_cancel_subscription`: Cancel the paid plan. Cancel every paid DataForSEO subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dataforseo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DataForSEO in Claude or ChatGPT?

Size a keyword list before you write content. Find keyword ideas around a seed term. See where a domain ranks and who competes with it. Check Google results for a keyword in one market. Review the backlinks of a domain or page. Audit one live web page. See [what you can do](https://usefulapi.io/dataforseo/#uses) for the details.

### Is this an official DataForSEO product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DataForSEO. The server calls the DataForSEO API with your own DataForSEO access, so it sees only the data that your account can see.

### How do I connect DataForSEO to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DataForSEO by UsefulAPI** and the URL `https://dataforseo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DataForSEO API login** and **DataForSEO API password**. Then turn on **DataForSEO by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dataforseo https://dataforseo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dataforseo/#connect).

### How do I connect DataForSEO to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DataForSEO by UsefulAPI** and the URL `https://dataforseo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DataForSEO API login** and **DataForSEO API password**. Then install **DataForSEO by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DataForSEO MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DataForSEO API login** and **DataForSEO API password**. See [Before you connect](https://usefulapi.io/dataforseo/#setup) for where to find them.

### Do I put my DataForSEO key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DataForSEO API login** and **DataForSEO API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DataForSEO credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DataForSEO API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DataForSEO.

### Can the AI change my DataForSEO data?

All 17 DataForSEO tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dataforseo_usage_status` is free). They do not change the limits of the DataForSEO API, which still apply. Each subscription covers this DataForSEO server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dataforseo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dataforseo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dataforseo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DataForSEO tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dataforseo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DataForSEO MCP server page](https://usefulapi.io/dataforseo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
