# ButterCMS MCP server

> Read blog posts, authors, categories, tags, pages and collection items in ButterCMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ButterCMS).

- Server URL: https://buttercms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/buttercms/

## Connect ButterCMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ButterCMS by UsefulAPI, URL https://buttercms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ButterCMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbuttercms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http buttercms https://buttercms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install buttercms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ButterCMS by UsefulAPI' https://buttercms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add buttercms --url https://buttercms.usefulapi.io/mcp`, then `codex mcp login buttercms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ButterCMS by UsefulAPI, URL https://buttercms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ButterCMS by UsefulAPI, URL https://buttercms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://buttercms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ButterCMS Read API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the ButterCMS dashboard → **Settings → General → API Tokens**. Each site has its own token. The token is used only to read your content on your behalf and to derive a private account id.

## Example requests

- List my five newest blog posts and who wrote each one.
- Search my blog for posts about pricing and show the summaries.
- Show all items in my 'testimonials' collection.
- Get the homepage Single Page and list its headline fields.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ButterCMS server only.

## Tools (19)

### Read only (15)

- `buttercms_list_posts`: List blog posts. List published blog posts, newest first, with optional filters by author, category or tag. Use exclude\_body to get short results.
- `buttercms_get_post`: Get a blog post. Get one blog post by slug, with the full body, metadata, and the next and previous posts.
- `buttercms_search_posts`: Search blog posts. Full-text search in blog post titles, bodies and summaries. Results are sorted by relevance.
- `buttercms_list_authors`: List authors. List all blog authors. Set include to 'recent\_posts' to embed the recent posts of each one.
- `buttercms_get_author`: Get an author. Get one blog author by slug. Set include to 'recent\_posts' to embed the recent posts.
- `buttercms_list_categories`: List categories. List all blog categories. Set include to 'recent\_posts' to embed the recent posts of each one.
- `buttercms_get_category`: Get a category. Get one blog category by slug. Set include to 'recent\_posts' to embed the recent posts.
- `buttercms_list_tags`: List tags. List all blog tags. Set include to 'recent\_posts' to embed the recent posts of each one.
- `buttercms_get_tag`: Get a tag. Get one blog tag by slug. Set include to 'recent\_posts' to embed the recent posts.
- `buttercms_list_pages`: List pages. List pages of one page type, or all Single Pages with page\_type '\*'. Filtering and ordering work only for a real page type.
- `buttercms_get_page`: Get a page. Get one page by page type and slug. Use '\*' as page\_type for a Single Page.
- `buttercms_search_pages`: Search pages. Search the direct content of pages by text. Results are sorted by relevance.
- `buttercms_get_collections`: Get collections by key. Get the items of one or more collections at once. Every key must be an existing collection key. Read API: GET /content/?keys=a,b.
- `buttercms_list_collection_items`: List collection items. List the items of one collection, with paging, ordering and field filters. Each item meta.id is the item id.
- `buttercms_get_collection_item`: Get a collection item. Get one collection item by its numeric id.

### Your UsefulAPI plan (4)

- `buttercms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `buttercms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ButterCMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `buttercms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ButterCMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `buttercms_cancel_subscription`: Cancel the paid plan. Cancel every paid ButterCMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run buttercms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ButterCMS in Claude or ChatGPT?

Find a blog post by keyword. Audit the blog structure. Review the pages of a site. Read the content of a collection. See [what you can do](https://usefulapi.io/buttercms/#uses) for the details.

### Is this an official ButterCMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ButterCMS. The server calls the ButterCMS API with your own ButterCMS access, so it sees only the data that your account can see.

### How do I connect ButterCMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ButterCMS by UsefulAPI** and the URL `https://buttercms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ButterCMS Read API token**. Then turn on **ButterCMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http buttercms https://buttercms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/buttercms/#connect).

### How do I connect ButterCMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ButterCMS by UsefulAPI** and the URL `https://buttercms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ButterCMS Read API token**. Then install **ButterCMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ButterCMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ButterCMS Read API token**. See [Before you connect](https://usefulapi.io/buttercms/#setup) for where to find it.

### Do I put my ButterCMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ButterCMS Read API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ButterCMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ButterCMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ButterCMS.

### Can the AI change my ButterCMS data?

All 15 ButterCMS tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`buttercms_usage_status` is free). They do not change the limits of the ButterCMS API, which still apply. Each subscription covers this ButterCMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `buttercms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `buttercms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `buttercms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ButterCMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `buttercms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ButterCMS MCP server page](https://usefulapi.io/buttercms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
