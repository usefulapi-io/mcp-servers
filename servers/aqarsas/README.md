# Aqarsas MCP server

> Search Saudi deals, get market stats, rank top sales and look up property histories in Aqarsas. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Aqarsas).

- Server URL: https://aqarsas.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/aqarsas/

## Connect Aqarsas to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Aqarsas by UsefulAPI, URL https://aqarsas.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Aqarsas%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faqarsas.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http aqarsas https://aqarsas.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install aqarsas@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Aqarsas by UsefulAPI' https://aqarsas.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add aqarsas --url https://aqarsas.usefulapi.io/mcp`, then `codex mcp login aqarsas`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Aqarsas by UsefulAPI, URL https://aqarsas.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Aqarsas by UsefulAPI, URL https://aqarsas.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://aqarsas.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aqarsas API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Aqarsas issues API keys through its support team (API Integration plan). Your key is used only to call the Aqarsas API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What was the total value of residential deals in Riyadh's Al-Narjis district in May 2026?
- Show the 10 most expensive commercial transactions in Jeddah this year.
- Find recent deals near the property with RER number 1234567890000000.
- How many land deals were registered in Makkah last month, and how does that compare with the month before?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Aqarsas server only.

## Tools (9)

### Read only (5)

- `aqarsas_search_transactions`: Search real estate transactions. Search registered Saudi real estate transactions by date, region, city, district, plan, unit, category, property type, price and area. The API returns up to 5,000 matching rows (a random 5,000 when more match); this tool returns the first `limit` of them. Each row has the date, category, property kind, price per m², total price, area, location, plan and unit, and a non-standard flag such as mortgage or gift.
- `aqarsas_get_market_stats`: Get market statistics. Aggregate Saudi real estate deal statistics: the number of deals, the total deal value, or the total area, broken down by category and property type, for a date range and a region, city or district. If hai is given, city is required.
- `aqarsas_get_top_transactions`: Get top transactions. Rank Saudi real estate transactions by total deal price, price per m², or area, highest or lowest first, for a date range and a region, city or district. Date sorting is not offered here.
- `aqarsas_get_property_details`: Get property details. Look up a land plot or property and return up to 5 matching records, each with its full transaction history (up to 100 deals per record). Use rer\_realestate\_number when known; otherwise give state, city, m566 and unit, and area to rank close matches. Spatial fields (coordinates, elevation, zoning) appear only for accounts with spatial access.
- `aqarsas_find_nearby_transactions`: Find nearby transactions. Find recent deals on properties near a reference property, for comparable-sales analysis. The reference is identified by rer\_realestate\_number, or by state, city, m566 and unit (exactly one match is required). RER deal ids are masked by the API.

### Your UsefulAPI plan (4)

- `aqarsas_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `aqarsas_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Aqarsas tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `aqarsas_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Aqarsas (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `aqarsas_cancel_subscription`: Cancel the paid plan. Cancel every paid Aqarsas subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run aqarsas\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Aqarsas in Claude or ChatGPT?

Estimate a property's value from nearby deals. Compare deal volume and value across districts. Rank the largest deals in a city. Pull the deal list for a district and plan. Review the deal history of a land plot. See [what you can do](https://usefulapi.io/aqarsas/#uses) for the details.

### Is this an official Aqarsas product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Aqarsas. The server calls the Aqarsas API with your own Aqarsas access, so it sees only the data that your account can see.

### How do I connect Aqarsas to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Aqarsas by UsefulAPI** and the URL `https://aqarsas.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Aqarsas API key**. Then turn on **Aqarsas by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http aqarsas https://aqarsas.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/aqarsas/#connect).

### How do I connect Aqarsas to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Aqarsas by UsefulAPI** and the URL `https://aqarsas.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Aqarsas API key**. Then install **Aqarsas by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Aqarsas MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Aqarsas API key**. See [Before you connect](https://usefulapi.io/aqarsas/#setup) for where to find it.

### Do I put my Aqarsas key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aqarsas API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Aqarsas credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Aqarsas API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Aqarsas.

### Can the AI change my Aqarsas data?

All 5 Aqarsas tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`aqarsas_usage_status` is free). They do not change the limits of the Aqarsas API, which still apply. Each subscription covers this Aqarsas server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `aqarsas_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `aqarsas_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `aqarsas_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Aqarsas tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `aqarsas_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Aqarsas MCP server page](https://usefulapi.io/aqarsas/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
