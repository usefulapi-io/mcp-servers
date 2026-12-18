# Zenserp MCP server

> Search Google, images, news, maps, shopping, YouTube, jobs, hotels, flights and trends with Zenserp. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zenserp).

- Server URL: https://zenserp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zenserp/

## Connect Zenserp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zenserp by UsefulAPI, URL https://zenserp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zenserp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzenserp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zenserp https://zenserp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zenserp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zenserp by UsefulAPI' https://zenserp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zenserp --url https://zenserp.usefulapi.io/mcp`, then `codex mcp login zenserp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zenserp by UsefulAPI, URL https://zenserp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zenserp by UsefulAPI, URL https://zenserp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zenserp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zenserp API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your Zenserp dashboard at **app.zenserp.com** (the key is shown after you log in). Every search the AI runs spends requests from your Zenserp plan's monthly quota. Your key is used only to call the Zenserp API on your behalf; it is never shown to anyone.

## Example requests

- What are the top search results for 'best coffee roaster Prague'?
- Find coffee shops near Leeds city centre with their ratings and phone numbers.
- What is the latest news about electric delivery vans?
- How many search requests do I have left on my plan?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Zenserp server only.

## Tools (23)

### Read only (5)

- `zenserp_get_status`: Get remaining requests. The number of search requests left on this Zenserp key's plan (remaining\_requests). Free: it spends no quota.
- `zenserp_list_search_engines`: List search engines. The search engine hosts Zenserp supports (values for search\_engine). GET /v2/search\_engines. The docs do not say whether helper lists are charged; they are not searches.
- `zenserp_list_languages`: List languages (hl). The supported interface language codes (values for hl).
- `zenserp_list_countries`: List countries (gl). The supported country codes (values for gl).
- `zenserp_search_locations`: Search geo locations. The supported geo locations (values for location), as Google's canonical names. The list is long: pass query to keep only entries that contain it, and limit to cap the count.

### Changes data (14)

- `zenserp_search`: Search the web (SERP). Live search-engine result page as JSON: organic results, ads (paid\_results), featured snippets, related questions and searches, knowledge graph. Google by default; set search\_engine for Bing, Yandex or DuckDuckGo. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. ai\_overview=true also returns Google's AI Overview and costs 3 requests when one is returned (Small plan or higher).
- `zenserp_image_search`: Search Google Images. Google image results (thumbnails, source pages, sizes). SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. Each page holds 100 images. GET /v2/search (tbm=isch).
- `zenserp_news_search`: Search Google News. Google News results for a query: title, source, date, snippet. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. GET /v2/search (tbm=nws).
- `zenserp_video_search`: Search Google Videos. Google video results for a query (title, channel, length, link). SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. GET /v2/search (tbm=vid).
- `zenserp_maps_search`: Search Google local and maps. Google local/maps results: shops, cafes and other businesses with address, rating, phone and coordinates. Set location for accurate results. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. GET /v2/search (tbm=lcl).
- `zenserp_shopping_search`: Search Google Shopping. Google Shopping listings for a query: product, price, merchant, rating, and the product\_id for zenserp\_shopping\_product. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. GET /v2/search (tbm=shop).
- `zenserp_youtube_search`: Search YouTube. YouTube search results (videos, channels, ads) for a query, optionally by location. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. GET /v2/search (search\_engine=youtube.com).
- `zenserp_reverse_image_search`: Reverse image search. Pages and sources that contain a given image (Google reverse image search). SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. GET /v2/search (image\_url).
- `zenserp_jobs_search`: Search Google Jobs. Google Jobs listings for a query (jobs\_results: title, company, location, source, apply url). Google returns one page; there is no paging. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly. GET /v2/search (ibp=htl;jobs).
- `zenserp_shopping_product`: Get Google Shopping product page. Product page data from Google Shopping: description, merchant offers, variations. product\_id comes from zenserp\_shopping\_search. With gpc\_id (from the same result) it returns the whole product cluster across merchants. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly.
- `zenserp_hotels`: Search Google Hotels. Google Hotels offers for a hotel or place. Send check\_in and check\_out together, or Google falls back to today's rates. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly.
- `zenserp_flights`: Search Google Flights. Google Flights options. Best: origin and destination as 3-letter airport codes plus departure\_date (dates and curr are honoured only then). A free-text q or a tfs string from a Google Flights URL also works. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly.
- `zenserp_trends`: Get Google Trends. Trending searches from Google Trends for a country, optionally narrowed to given keywords or a category. Trending data covers at most the past 7 days. SPENDS 1 request of the monthly quota per successful call (failed calls are not charged); do not repeat a call needlessly.
- `zenserp_answer_engine`: Ask an AI answer engine. Send a prompt to an AI answer engine (ChatGPT, Perplexity, Gemini or Copilot) and get its answer\_text with citations; with brand it also reports whether and where that brand was cited. SPENDS quota at Zenserp's premium per-answer rate (see Zenserp pricing), is slow (seconds to a minute), and must not be repeated needlessly. Plan gate: Medium unlocks ChatGPT, Large adds Perplexity, Premium adds Gemini, Enterprise adds Copilot.

### Your UsefulAPI plan (4)

- `zenserp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zenserp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zenserp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zenserp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zenserp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zenserp_cancel_subscription`: Cancel the paid plan. Cancel every paid Zenserp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zenserp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zenserp in Claude or ChatGPT?

See the top search results for a keyword. Find local businesses with ratings and phones. Read the latest news about a topic. Compare product prices across merchants. Check what AI answer engines say about a brand. Check how many searches are left. See [what you can do](https://usefulapi.io/zenserp/#uses) for the details.

### Is this an official Zenserp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zenserp. The server calls the Zenserp API with your own Zenserp access, so it sees only the data that your account can see.

### How do I connect Zenserp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zenserp by UsefulAPI** and the URL `https://zenserp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zenserp API key**. Then turn on **Zenserp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zenserp https://zenserp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zenserp/#connect).

### How do I connect Zenserp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zenserp by UsefulAPI** and the URL `https://zenserp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zenserp API key**. Then install **Zenserp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zenserp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zenserp API key**. See [Before you connect](https://usefulapi.io/zenserp/#setup) for where to find it.

### Do I put my Zenserp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zenserp API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zenserp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zenserp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zenserp.

### Can the AI change my Zenserp data?

Yes, if you approve it. 14 of the 19 Zenserp tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zenserp_usage_status` is free). They do not change the limits of the Zenserp API, which still apply. Each subscription covers this Zenserp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zenserp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zenserp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zenserp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zenserp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zenserp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zenserp MCP server page](https://usefulapi.io/zenserp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
