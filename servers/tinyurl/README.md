# TinyURL MCP server

> Create and manage TinyURL short links: aliases, destinations, tags, archive, click analytics. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TinyURL).

- Server URL: https://tinyurl.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tinyurl/

## Connect TinyURL to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TinyURL by UsefulAPI, URL https://tinyurl.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TinyURL%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftinyurl.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tinyurl https://tinyurl.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tinyurl@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TinyURL by UsefulAPI' https://tinyurl.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tinyurl --url https://tinyurl.usefulapi.io/mcp`, then `codex mcp login tinyurl`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TinyURL by UsefulAPI, URL https://tinyurl.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TinyURL by UsefulAPI, URL https://tinyurl.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tinyurl.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TinyURL API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in TinyURL under **Settings → API** ([tinyurl.com/app/settings/api](https://tinyurl.com/app/settings/api)). Your token is used only to call the TinyURL API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many short links do I have in my account?
- Show the short links I created this month with their destinations.
- How many clicks did my short link spring-sale get this month?
- Create a short link for https://example.com/spring-sale named spring-sale.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TinyURL server only.

## Tools (12)

### Read only (4)

- `tinyurl_get_link`: Get a short link. Details of one short link: destination URL, tiny\_url, tags, created/expires dates, archived/deleted flags, analytics settings, total hits and owner.
- `tinyurl_list_links`: List short links. List the account's short links (type available = active, archived = archived), optionally created within a date range or filtered by alias or tag. The TinyURL API does not page this list: at most `limit` items (default 50, max 200) are returned together with the total, so narrow with from/to/search when truncated is true.
- `tinyurl_count_links`: Count short links. How many short links the account has (active or archived), optionally within a creation date range or filtered by alias or tag.
- `tinyurl_get_analytics`: Get click analytics. Aggregated click analytics for the account, or for one link (alias) or one tag, from a start date. report: timeline (clicks over time; interval minute/hour/day/week/month), general (browsers, operating systems, devices), weekday and hour (popularity), top\_sources (referrers), top\_languages, location (countries, or the regions of one country via region = ISO 3166 alpha-2 code). Which reports are available depends on the account's TinyURL plan. Visitor-level raw logs are not exposed.

### Changes data (4)

- `tinyurl_create_link`: Create a short link. WRITE: create ONE new short link for an http(s) destination URL. Optional custom alias (5-30 characters on tinyurl.com), domain (tinyurl.com or a branded domain), tags, expiry and description. Not idempotent: calling it again without an alias creates another link. Returns the new tiny\_url.
- `tinyurl_update_link`: Update a short link's alias, tags or settings. WRITE: change an existing short link's alias, tags, expiry, description or click-analytics switch. At least one new\_\* field is required. DESTRUCTIVE for what it replaces: new\_tags REPLACES all existing tags, and renaming the alias (new\_alias) makes the old short URL stop working. The destination URL is changed with tinyurl\_change\_destination.
- `tinyurl_change_destination`: Change a short link's destination URL. WRITE: point an existing short link at a new destination. DESTRUCTIVE: everyone who opens the short link is sent to the new URL from now on and the old destination is overwritten. The new URL must be http(s).
- `tinyurl_set_link_archived`: Archive or unarchive a short link. WRITE: archive an active short link (archived = true) or restore an archived one (archived = false). Archiving moves the link to the archived list; nothing is deleted and it can be restored. The API's archive endpoint is a toggle, so the link's current state is read first and nothing is changed when it already matches, and the state afterwards is checked. Do not run two archive calls for the same link at once. GET /alias/{domain}/{alias}, then PATCH /archive.

### Your UsefulAPI plan (4)

- `tinyurl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tinyurl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TinyURL tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tinyurl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TinyURL (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tinyurl_cancel_subscription`: Cancel the paid plan. Cancel every paid TinyURL subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tinyurl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TinyURL in Claude or ChatGPT?

Count and list our short links. Check clicks across the account, a link or a tag. Look up a short link's details. Create a short link. Change a short link's settings or destination. Archive or restore a short link. See [what you can do](https://usefulapi.io/tinyurl/#uses) for the details.

### Is this an official TinyURL product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TinyURL. The server calls the TinyURL API with your own TinyURL access, so it sees only the data that your account can see.

### How do I connect TinyURL to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TinyURL by UsefulAPI** and the URL `https://tinyurl.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TinyURL API token**. Then turn on **TinyURL by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tinyurl https://tinyurl.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tinyurl/#connect).

### How do I connect TinyURL to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TinyURL by UsefulAPI** and the URL `https://tinyurl.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TinyURL API token**. Then install **TinyURL by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TinyURL MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TinyURL API token**. See [Before you connect](https://usefulapi.io/tinyurl/#setup) for where to find it.

### Do I put my TinyURL key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TinyURL API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TinyURL credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TinyURL API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TinyURL.

### Can the AI change my TinyURL data?

Yes, if you approve it. 4 of the 8 TinyURL tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tinyurl_usage_status` is free). They do not change the limits of the TinyURL API, which still apply. Each subscription covers this TinyURL server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tinyurl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tinyurl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tinyurl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TinyURL tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tinyurl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TinyURL MCP server page](https://usefulapi.io/tinyurl/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
