# Finnhub MCP server

> Quotes, company profiles, fundamentals, earnings and IPO calendars, plus market and company news. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Finnhub).

- Server URL: https://finnhub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/finnhub/

## Connect Finnhub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Finnhub by UsefulAPI, URL https://finnhub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Finnhub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffinnhub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http finnhub https://finnhub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install finnhub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Finnhub by UsefulAPI' https://finnhub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add finnhub --url https://finnhub.usefulapi.io/mcp`, then `codex mcp login finnhub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Finnhub by UsefulAPI, URL https://finnhub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Finnhub by UsefulAPI, URL https://finnhub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://finnhub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Finnhub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it on your Finnhub **Dashboard** after signing up (free tier works). Your API key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Is the US stock market open right now, and which session is it in?
- Show the latest general market news headlines and when they were published.
- Which companies are going public in the next two weeks?
- Which companies report earnings next week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Finnhub server only.

## Tools (27)

### Read only (23)

- `finnhub_quote`: Real-time quote. Real-time quote for a stock — current price (c), change (d), percent change (dp), high (h), low (l), open (o), previous close (pc) and unix timestamp (t).
- `finnhub_symbol_search`: Symbol search. Search for stock symbols by name or ticker — returns best-matching symbols with descriptions and types.
- `finnhub_company_profile`: Company profile. General company profile — name, country, currency, exchange, industry, market cap, share outstanding, IPO date, logo and more. Provide at least one of `symbol`, `isin` or `cusip`.
- `finnhub_company_news`: Company news. Latest company news for a symbol over a date range (up to 1 year back).
- `finnhub_market_news`: Market news. General latest market news by category.
- `finnhub_basic_financials`: Basic financials. Key financial metrics for a company — valuation, margins, growth, per-share and 52-week ratios.
- `finnhub_recommendation_trends`: Recommendation trends. Analyst recommendation trends over time — counts of strong buy / buy / hold / sell / strong sell by period.
- `finnhub_earnings_surprises`: Earnings surprises. Historical quarterly EPS surprises — actual vs. estimated EPS by period.
- `finnhub_price_target`: Price target. Analyst price targets for a symbol — high / low / median / mean target. Note: this is a premium-tier Finnhub endpoint (may return 403 on the free plan).
- `finnhub_peers`: Company peers. Peer companies for a symbol (same country and GICS sub-industry).
- `finnhub_insider_transactions`: Insider transactions. Insider transactions (Form 3/4/5 filings) for a company, optionally within a date range.
- `finnhub_sec_filings`: SEC filings. SEC filings for a company (for example 10-K and 10-Q), or the latest filings when no symbol, cik or accessNumber is given. If the API returns 403, your Finnhub plan may not include this endpoint.
- `finnhub_earnings_transcripts`: Earnings call transcripts list. List earnings call transcripts for a symbol: id, title, time, year and quarter. Leave symbol empty for the latest transcripts. Use an id with finnhub\_earnings\_transcript.
- `finnhub_earnings_transcript`: Earnings call transcript. Full earnings call transcript by id: title, time, audio link, participants and speaker turns. Coverage is US, UK, European, Australian and Canadian companies; a 403 can mean the plan lacks it.
- `finnhub_stock_symbols`: Stock symbols. List all symbols supported on an exchange.
- `finnhub_market_status`: Market status. Current market open/closed status and session for an exchange.
- `finnhub_forex_rates`: Forex rates. Exchange rates of all forex pairs against one base currency, for the latest data or a given date. Good for currency conversion.
- `finnhub_crypto_candles`: Crypto candles. Candlestick (open, high, low, close, volume, time) data for a crypto pair over a time range.
- `finnhub_earnings_calendar`: Earnings calendar. Upcoming and historical earnings release calendar, optionally filtered by date range and/or symbol.
- `finnhub_ipo_calendar`: IPO calendar. IPO calendar for a date range — upcoming and recent initial public offerings.
- `finnhub_economic_calendar`: Economic calendar. Recent and upcoming economic releases with country, event, actual, estimate, previous value, impact and time. Historical events and surprises need a Finnhub Enterprise plan.
- `finnhub_economic_codes`: Economic indicator codes. List the Finnhub codes of supported economic indicators, with country, name and unit. Use a code with finnhub\_economic\_data.
- `finnhub_economic_data`: Economic indicator data. Historical values (date, value) of one economic indicator, by Finnhub code from finnhub\_economic\_codes.

### Your UsefulAPI plan (4)

- `finnhub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `finnhub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Finnhub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `finnhub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Finnhub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `finnhub_cancel_subscription`: Cancel the paid plan. Cancel every paid Finnhub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run finnhub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Finnhub in Claude or ChatGPT?

Check a stock's price and company facts. Compare a company with its peers. See what analysts expect and how earnings turned out. Find upcoming earnings reports and IPOs. Read the latest news for a company or the market. Check insider transactions for a company. See [what you can do](https://usefulapi.io/finnhub/#uses) for the details.

### Is this an official Finnhub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Finnhub. The server calls the Finnhub API with your own Finnhub access, so it sees only the data that your account can see.

### How do I connect Finnhub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Finnhub by UsefulAPI** and the URL `https://finnhub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Finnhub API key**. Then turn on **Finnhub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http finnhub https://finnhub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/finnhub/#connect).

### How do I connect Finnhub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Finnhub by UsefulAPI** and the URL `https://finnhub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Finnhub API key**. Then install **Finnhub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Finnhub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Finnhub API key**. See [Before you connect](https://usefulapi.io/finnhub/#setup) for where to find it.

### Do I put my Finnhub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Finnhub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Finnhub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Finnhub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Finnhub.

### Can the AI change my Finnhub data?

All 23 Finnhub tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`finnhub_usage_status` is free). They do not change the limits of the Finnhub API, which still apply. Each subscription covers this Finnhub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `finnhub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `finnhub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `finnhub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Finnhub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `finnhub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Finnhub MCP server page](https://usefulapi.io/finnhub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
