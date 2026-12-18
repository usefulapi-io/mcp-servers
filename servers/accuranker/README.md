# AccuRanker MCP server

> Read domains, keyword rankings and landing pages; search keywords by rank filters in AccuRanker. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AccuRanker).

- Server URL: https://accuranker.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/accuranker/

## Connect AccuRanker to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AccuRanker by UsefulAPI, URL https://accuranker.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AccuRanker%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faccuranker.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http accuranker https://accuranker.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install accuranker@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AccuRanker by UsefulAPI' https://accuranker.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add accuranker --url https://accuranker.usefulapi.io/mcp`, then `codex mcp login accuranker`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AccuRanker by UsefulAPI, URL https://accuranker.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AccuRanker by UsefulAPI, URL https://accuranker.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://accuranker.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AccuRanker Read API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in AccuRanker → **your profile** (app.accuranker.com/app/profile). Your token is used only to call the Read API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our tracked keywords moved up into the top 3 this week?
- Show the share of voice and average rank of our domain for the last 30 days.
- List the keywords that rank between 11 and 20 with commercial intent.
- Which landing pages have the highest traffic value this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AccuRanker server only.

## Tools (14)

### Read only (10)

- `accuranker_list_accounts`: List accounts. List the AccuRanker accounts the token can read (id and name). Use it first to confirm the connection.
- `accuranker_list_domains`: List domains. List tracked domains with their daily history (average rank, share of voice, traffic value, search volume) for a date range. Good first call to find a domain id.
- `accuranker_get_domain`: Get a domain. Get one tracked domain by id with its daily history for a date range (KPIs such as average rank and share of voice).
- `accuranker_list_keywords`: List keywords. List the keywords tracked for one domain, with rank history for a date range (rank, estimated visits, share of voice). Use it to find a keyword id.
- `accuranker_get_keyword`: Get a keyword. Get one tracked keyword of a domain by id, with its rank history for a date range.
- `accuranker_search_keywords`: Search keywords with filters. Find keywords of one domain that match filters, for example rank below 10 or a keyword that contains a word. Send a flat list of filters joined by one operator. Filter names come from accuranker\_list\_filters. Read only: the request body only selects data.
- `accuranker_list_landing_pages`: List landing pages. List the landing pages of one domain with their history (average rank, share of voice, traffic value, keywords) for a date range.
- `accuranker_list_tags`: List tags. List the keyword tags of one domain with their history (average rank, share of voice, traffic value, keywords) for a date range.
- `accuranker_list_segments`: List saved segments. List the saved segments (saved filter sets) this token can apply, with their filters. Pass a segment id as segment\_id to other tools.
- `accuranker_list_filters`: List filter names. List every filter name usable in accuranker\_search\_keywords, with its value type, allowed comparators and allowed values.

### Your UsefulAPI plan (4)

- `accuranker_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `accuranker_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AccuRanker tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `accuranker_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AccuRanker (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `accuranker_cancel_subscription`: Cancel the paid plan. Cancel every paid AccuRanker subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run accuranker\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AccuRanker in Claude or ChatGPT?

Find keywords that moved up. Read share of voice for a domain. Compare landing pages by traffic value. Review keyword tags and saved segments. See [what you can do](https://usefulapi.io/accuranker/#uses) for the details.

### Is this an official AccuRanker product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AccuRanker. The server calls the AccuRanker API with your own AccuRanker access, so it sees only the data that your account can see.

### How do I connect AccuRanker to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AccuRanker by UsefulAPI** and the URL `https://accuranker.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AccuRanker Read API token**. Then turn on **AccuRanker by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http accuranker https://accuranker.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/accuranker/#connect).

### How do I connect AccuRanker to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AccuRanker by UsefulAPI** and the URL `https://accuranker.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AccuRanker Read API token**. Then install **AccuRanker by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AccuRanker MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AccuRanker Read API token**. See [Before you connect](https://usefulapi.io/accuranker/#setup) for where to find it.

### Do I put my AccuRanker key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AccuRanker Read API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AccuRanker credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AccuRanker API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AccuRanker.

### Can the AI change my AccuRanker data?

All 10 AccuRanker tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`accuranker_usage_status` is free). They do not change the limits of the AccuRanker API, which still apply. Each subscription covers this AccuRanker server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `accuranker_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `accuranker_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `accuranker_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AccuRanker tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `accuranker_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AccuRanker MCP server page](https://usefulapi.io/accuranker/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
