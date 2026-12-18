# Wincher MCP server

> Read Wincher keyword rankings, SERPs, competitors and history; add keywords, groups and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wincher).

- Server URL: https://wincher.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wincher/

## Connect Wincher to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wincher by UsefulAPI, URL https://wincher.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wincher%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwincher.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wincher https://wincher.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wincher@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wincher by UsefulAPI' https://wincher.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wincher --url https://wincher.usefulapi.io/mcp`, then `codex mcp login wincher`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wincher by UsefulAPI, URL https://wincher.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wincher by UsefulAPI, URL https://wincher.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wincher.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wincher Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Wincher → **Account → Personal Access Tokens**. The Wincher API is part of the higher paid plans. The token acts with your user's permissions and is used only to call the Wincher API on your behalf; it is never shown to anyone.

## Example requests

- Which of my keywords rank in the top 10 right now?
- How did my keyword rankings change over the last month?
- Who are my tracked competitors and how do they rank?
- Which keyword groups do I have, and how are they ranking on average?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Wincher server only.

## Tools (26)

### Read only (19)

- `wincher_get_account`: Get account and plan limits. The Wincher account behind the token: id, timezone and the plan limits with current usage (websites, users, keywords, keyword lookups, map-tracking credits, history days). Check keyword usage here before adding keywords.
- `wincher_get_user`: Get current user. The Wincher user the token belongs to: id, role, state, project access and profile (name, email, language).
- `wincher_list_search_engines`: List search engines. The search engines Wincher can track (id, domain such as google.com, country, languages, default location).
- `wincher_search_locations`: Search tracking locations. Search the locations Wincher can track rankings for (code, name, country), most popular first, at most 100. Both are required by the API: an ISO country code and a free-text search (at least 3 characters).
- `wincher_list_projects`: List projects. List projects (folders that group websites): id, name, website\_ids, user\_ids, and optionally the ranking summary for a period.
- `wincher_list_websites`: List tracked websites. List the websites tracked in Wincher: id, domain, display name, search engine, location, language, mobile flag, keyword/group/competitor counts, competitors and brand keywords. Optionally with the ranking summary for a period. Page with limit and offset (default 10 websites per page).
- `wincher_get_website`: Get website. One tracked website with its settings, competitors, brand keywords, counts and (for the period) ranking summary.
- `wincher_list_keywords`: List keywords. List the keywords tracked for a website with groups, volume, CPC, difficulty, competition, search intents and, with include\_ranking, the latest position, traffic, ranking pages, SERP features and best position in the period. Positions are tracked down to the top 30. Page with limit and offset: default 25 keywords, or 10 when include\_ranking is true (ranking data is large).
- `wincher_get_keyword`: Get keyword. One tracked keyword with its groups, volume, CPC, difficulty and (default) ranking for the period.
- `wincher_get_keyword_serps`: Get keyword SERPs. The most recent search result pages Wincher stored for a keyword (up to 30): date, search volume, SERP features and the ranking results (position, URL, domain, traffic).
- `wincher_get_keyword_ranking_history`: Get keyword ranking history. Historical position (or estimated traffic) for ONE keyword as time series, optionally split per ranking page or per competitor.
- `wincher_get_ranking_history_bulk`: Get ranking history for several keywords. Historical positions for up to 50 keywords at once (one time series per keyword). This is a read: it uses POST only because the keyword id list goes in the body.
- `wincher_list_groups`: List keyword groups. List the keyword groups of a website: id, name, keyword\_ids, average difficulty, search-intent counts and optionally ranking summaries.
- `wincher_get_group`: Get keyword group. One keyword group with its keyword ids and (optionally) ranking summary for the period.
- `wincher_list_competitors`: List competitors. The competitor domains tracked for a website (id, domain, created\_at).
- `wincher_list_competitor_ranking_summaries`: Competitor ranking summaries. Ranking summaries (average position, share of voice, traffic, position distribution, volume) for the website's competitors over a period, for comparison with your own.
- `wincher_list_competitor_keyword_positions`: Competitor keyword positions. For each tracked keyword, the position of your site and of each competitor in the period.
- `wincher_list_annotations`: List annotations. The annotations (notes on the ranking graphs: automatic, alert and user-written) for a website, optionally within a period.
- `wincher_list_segments`: List segments. The saved segments (keyword filters) usable as segment\_id in other tools. By default also temporary ones; only\_named limits to saved ones.

### Changes data (3)

- `wincher_add_keywords`: Add keywords to track. WRITE: start tracking up to 50 new keywords on ONE website. EACH keyword uses one keyword slot of the plan's keyword quota (see wincher\_get\_account), and it is tracked and updated from then on; this tool cannot remove keywords again. Each keyword may name a preferred\_url (the landing page expected to rank). Invalid or already-tracked keywords are ignored by Wincher (not created). 'groups' are keyword group NAMES to put every keyword in (may be empty; use names from wincher\_list\_groups, an unknown name may create a new group).
- `wincher_create_group`: Create keyword group. WRITE: create a keyword group on a website, optionally containing existing keywords (ids from wincher\_list\_keywords). Uses no keyword quota.
- `wincher_create_annotation`: Create annotation. WRITE: add a user annotation (a note shown on the ranking graphs, e.g. 'Launched new landing page') for a date, optionally tied to specific keywords; without keyword\_ids it is a global note for the website. Visible to everyone with access to the website. Uses no keyword quota.

### Your UsefulAPI plan (4)

- `wincher_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wincher_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wincher tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wincher_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wincher (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wincher_cancel_subscription`: Cancel the paid plan. Cancel every paid Wincher subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wincher\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wincher in Claude or ChatGPT?

Find which keywords rank in the top 10. See how rankings changed over time. Look at the search results page for a keyword. Compare your rankings with competitors. Review keyword groups or create a new one. Add new keywords to track. See [what you can do](https://usefulapi.io/wincher/#uses) for the details.

### Is this an official Wincher product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wincher. The server calls the Wincher API with your own Wincher access, so it sees only the data that your account can see.

### How do I connect Wincher to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wincher by UsefulAPI** and the URL `https://wincher.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Wincher Personal Access Token**. Then turn on **Wincher by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wincher https://wincher.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wincher/#connect).

### How do I connect Wincher to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wincher by UsefulAPI** and the URL `https://wincher.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Wincher Personal Access Token**. Then install **Wincher by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wincher MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Wincher Personal Access Token**. See [Before you connect](https://usefulapi.io/wincher/#setup) for where to find it.

### Do I put my Wincher key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wincher Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wincher credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wincher API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wincher.

### Can the AI change my Wincher data?

Yes, if you approve it. 3 of the 22 Wincher tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wincher_usage_status` is free). They do not change the limits of the Wincher API, which still apply. Each subscription covers this Wincher server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wincher_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wincher_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wincher_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wincher tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wincher_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wincher MCP server page](https://usefulapi.io/wincher/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
