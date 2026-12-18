# Frase MCP server

> Read sites, content, audits and search data, and start research or audits in Frase. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Frase).

- Server URL: https://frase.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/frase/

## Connect Frase to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Frase by UsefulAPI, URL https://frase.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Frase%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffrase.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http frase https://frase.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install frase@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Frase by UsefulAPI' https://frase.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add frase --url https://frase.usefulapi.io/mcp`, then `codex mcp login frase`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Frase by UsefulAPI, URL https://frase.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Frase by UsefulAPI, URL https://frase.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://frase.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Frase API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Frase → **Settings → API**. The key is used only to call the Frase API on your behalf and to derive a private account id; it is never shown to anyone. Keys start with `sk_live_` or `sk_test_`.

## Example requests

- Which of our sites has the most content opportunities this month?
- Show my top Search Console queries for the last 28 days and their positions.
- What is my site health score and which issues are open?
- Start a topic research on 'payroll software for clinics' for our main site.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Frase server only.

## Tools (25)

### Read only (19)

- `frase_get_account`: Get account. Show which Frase organization this API key belongs to. Not metered. Good first call to confirm the connection.
- `frase_get_usage`: Get usage and quota. Show plan, subscription status, meters and resource counts for this organization. Use it to check remaining API runs before a create call.
- `frase_list_sites`: List sites. List the sites in this Frase organization with their ids. Start here to find a site\_id.
- `frase_site_health`: Get site health. Show site health for one site: audit summary, scores, issue counts and the last audit id.
- `frase_list_content`: List content. List articles in Frase with their status, site and schedule. Filter by status, site, monitoring or scheduled dates.
- `frase_get_content`: Get content. Get one article by id, with its body, scores and status.
- `frase_list_briefs`: List briefs. List content briefs with their status and site. A brief is the outline used before writing an article.
- `frase_get_brief`: Get brief. Get one brief by id: its outline sections and status.
- `frase_list_research`: List research. List topic research sessions for a site. Research feeds the briefs.
- `frase_get_research`: Get research. Get one research session by id: query, status and findings.
- `frase_list_audits`: List audits. List site audits with their status. Use it to find an audit id.
- `frase_get_audit`: Get audit. Get one site audit by id: scores, issues and, when asked, page results.
- `frase_list_opportunities`: List opportunities. List content opportunities: topics and pages Frase suggests creating or improving. Filter by view, source and status.
- `frase_get_opportunity`: Get opportunity. Get one content opportunity by id: topic, source and reasoning.
- `frase_list_clusters`: List topic clusters. List topic clusters: groups of related content around a pillar page.
- `frase_list_cms_posts`: List CMS posts. List posts in the site's CMS (blog posts and pages) with status and performance sort. site\_id is required.
- `frase_get_cms_post`: Get CMS post. Get one CMS post by id.
- `frase_get_search_queries`: Get Search Console queries. Show the top Google Search Console queries for a site: clicks, impressions, CTR and position. site\_id is required.
- `frase_get_ai_visibility`: Get AI visibility. Show how often AI answers (ChatGPT, Perplexity, Gemini and others) name this organization for tracked prompts, with a platform breakdown and daily trend.

### Changes data (2)

- `frase_start_research`: Start research. Start a new topic research job for a site. It uses plan credits and runs in the background: check it with frase\_get\_research.
- `frase_start_audit`: Start audit. Start a one-time site audit. It uses plan credits and runs in the background: check it with frase\_get\_audit. Recurring audits are not started here.

### Your UsefulAPI plan (4)

- `frase_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `frase_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Frase tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `frase_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Frase (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `frase_cancel_subscription`: Cancel the paid plan. Cancel every paid Frase subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run frase\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Frase in Claude or ChatGPT?

Find content opportunities. Check search performance and site health. Start a topic research and check it later. Plan articles from briefs. Check AI visibility. See [what you can do](https://usefulapi.io/frase/#uses) for the details.

### Is this an official Frase product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Frase. The server calls the Frase API with your own Frase access, so it sees only the data that your account can see.

### How do I connect Frase to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Frase by UsefulAPI** and the URL `https://frase.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Frase API key**. Then turn on **Frase by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http frase https://frase.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/frase/#connect).

### How do I connect Frase to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Frase by UsefulAPI** and the URL `https://frase.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Frase API key**. Then install **Frase by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Frase MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Frase API key**. See [Before you connect](https://usefulapi.io/frase/#setup) for where to find it.

### Do I put my Frase key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Frase API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Frase credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Frase API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Frase.

### Can the AI change my Frase data?

Yes, if you approve it. 2 of the 21 Frase tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`frase_usage_status` is free). They do not change the limits of the Frase API, which still apply. Each subscription covers this Frase server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `frase_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `frase_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `frase_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Frase tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `frase_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Frase MCP server page](https://usefulapi.io/frase/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
