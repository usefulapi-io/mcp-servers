# SimplyRETS MCP server

> Search SimplyRETS MLS listings and open houses; read listing and market analytics. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SimplyRETS).

- Server URL: https://simplyrets.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/simplyrets/

## Connect SimplyRETS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SimplyRETS by UsefulAPI, URL https://simplyrets.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SimplyRETS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsimplyrets.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http simplyrets https://simplyrets.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install simplyrets@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SimplyRETS by UsefulAPI' https://simplyrets.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add simplyrets --url https://simplyrets.usefulapi.io/mcp`, then `codex mcp login simplyrets`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SimplyRETS by UsefulAPI, URL https://simplyrets.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SimplyRETS by UsefulAPI, URL https://simplyrets.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://simplyrets.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SimplyRETS API key** and **SimplyRETS API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both on your app at **simplyrets.com/account** (Apps). To try it without an account, use the public demo pair **simplyrets** / **simplyrets** (trial data only; everyone who uses the demo pair shares one usage count, so do not subscribe on it: use your own app's key for that). Your credentials are used only to call the SimplyRETS API on your behalf; the secret is never shown to anyone.

## Example requests

- Find active 3-bedroom homes in Houston under $500,000, newest first.
- Which open houses are scheduled this weekend?
- Give me market statistics for listings in zip code 77096.
- Show the full details of the listing with SimplyRETS id 1005192.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this SimplyRETS server only.

## Tools (14)

### Read only (10)

- `simplyrets_get_account_info`: Get account info. What these API credentials can reach: the MLS vendor ids (needed as `vendor` on multi-MLS apps), the time of each vendor's last sync, usernames and the available endpoints (/properties, /openhouses, /agents, /offices, /properties/analytics). OPTIONS /.
- `simplyrets_get_feed_metadata`: Get feed metadata. Values present in an MLS feed, to build valid searches: statuses, property types, cities, counties, neighborhoods, areas and features, plus the last sync time. OPTIONS /properties.
- `simplyrets_search_listings`: Search listings. Search MLS listings (SimplyRETS /properties): by keyword, status, type, price, beds, baths, area, year, city, zip, neighborhood, agent, broker, features or a map polygon. Returns address, price, status, photos, agent, office, property details and remarks, without empty fields. Pass count=true to get the total. Page with next.offset or next.lastId.
- `simplyrets_get_listing`: Get listing. One listing by its SimplyRETS id (`mlsId`, the number in search results; NOT the public MLS number `listingId`). Full detail: address, geo, price, photos, agent, office, property, school, tax, remarks.
- `simplyrets_list_open_houses`: List open houses. Upcoming open houses with the listing they belong to: filter by property type, listing id, city, broker, agent, price, size, beds, baths and start date. Page with next.offset or next.lastId.
- `simplyrets_get_open_house`: Get open house. One open house by its key (the `openHouseKey` of a list result).
- `simplyrets_list_agents`: List agents. The agent roster of the MLS feed: id, name, address, contact and office. Needs the Agents API add-on on your SimplyRETS app (the demo credentials return an empty list).
- `simplyrets_list_offices`: List offices. The brokerage office roster of the MLS feed, newest modification first. Needs the Offices API add-on on your SimplyRETS app (the demo credentials cannot use it). Pass count=true for the total.
- `simplyrets_get_market_analytics`: Get market analytics. Statistics for the listings a search matches (same filters as simplyrets\_search\_listings): total count, average price, bedrooms, full baths, living area, lot size and year built, and the number of listings per area. Use it for market summaries of a city, zip or price band.
- `simplyrets_get_listing_analytics`: Get listing analytics. Analytics for one listing, such as its price per square foot.

### Your UsefulAPI plan (4)

- `simplyrets_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `simplyrets_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SimplyRETS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `simplyrets_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SimplyRETS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `simplyrets_cancel_subscription`: Cancel the paid plan. Cancel every paid SimplyRETS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run simplyrets\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SimplyRETS in Claude or ChatGPT?

Search MLS listings by price, beds, city and more. Read the full details of one listing. Find upcoming open houses. Get market statistics for an area. Check the price per square foot of a listing. Look up agents and brokerage offices. See [what you can do](https://usefulapi.io/simplyrets/#uses) for the details.

### Is this an official SimplyRETS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SimplyRETS. The server calls the SimplyRETS API with your own SimplyRETS access, so it sees only the data that your account can see.

### How do I connect SimplyRETS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SimplyRETS by UsefulAPI** and the URL `https://simplyrets.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SimplyRETS API key** and **SimplyRETS API secret**. Then turn on **SimplyRETS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http simplyrets https://simplyrets.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/simplyrets/#connect).

### How do I connect SimplyRETS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SimplyRETS by UsefulAPI** and the URL `https://simplyrets.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SimplyRETS API key** and **SimplyRETS API secret**. Then install **SimplyRETS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SimplyRETS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SimplyRETS API key** and **SimplyRETS API secret**. See [Before you connect](https://usefulapi.io/simplyrets/#setup) for where to find them.

### Do I put my SimplyRETS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SimplyRETS API key** and **SimplyRETS API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SimplyRETS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SimplyRETS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SimplyRETS.

### Can the AI change my SimplyRETS data?

All 10 SimplyRETS tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`simplyrets_usage_status` is free). They do not change the limits of the SimplyRETS API, which still apply. Each subscription covers this SimplyRETS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `simplyrets_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `simplyrets_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `simplyrets_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SimplyRETS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `simplyrets_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SimplyRETS MCP server page](https://usefulapi.io/simplyrets/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
