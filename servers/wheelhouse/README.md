# Wheelhouse MCP server

> Read listings, price recommendations, reservations and KPIs; set custom rates in Wheelhouse. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wheelhouse).

- Server URL: https://wheelhouse.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wheelhouse/

## Connect Wheelhouse to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wheelhouse by UsefulAPI, URL https://wheelhouse.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wheelhouse%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwheelhouse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wheelhouse https://wheelhouse.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wheelhouse@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wheelhouse by UsefulAPI' https://wheelhouse.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wheelhouse --url https://wheelhouse.usefulapi.io/mcp`, then `codex mcp login wheelhouse`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wheelhouse by UsefulAPI, URL https://wheelhouse.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wheelhouse by UsefulAPI, URL https://wheelhouse.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wheelhouse.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wheelhouse RM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Wheelhouse → **Api Key** (your account settings). Your key is used only to call the RM API on your behalf and to derive a private account id; it is never shown to anyone. Writes change live prices in your account.

## Example requests

- Which of my listings are priced below their recommendation for the next 30 nights?
- Show the reservations for my Lisbon apartment in December.
- Set a 10% adjustment on weekends for 20 to 23 December on the beach house.
- Which of my listings have pricing flags I should fix?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wheelhouse server only.

## Tools (30)

### Read only (22)

- `wheelhouse_list_listings`: List listings. List the listings in your Wheelhouse portfolio with their id, channel, wheelhouse\_id, title, market, currency and active state. Call this first: other tools need the id and channel values from here.
- `wheelhouse_get_listing`: Get a listing. Get one listing with its title, location, room and property type, preferences summary and market.
- `wheelhouse_get_pricing_tier`: Get pricing tier. Get a listing's pricing tier and recommendation horizon (how many days ahead prices are recommended).
- `wheelhouse_get_listing_flags`: Get listing flags. List the system flags on a listing: setups that stop Wheelhouse from pricing it as recommended, such as fixed prices or a minimum above the recommendation.
- `wheelhouse_get_recent_changes`: Get recent changes. Get the times of the latest preference change (settings) and custom rate change (rates) on a listing. Cheap way to see whether anything moved.
- `wheelhouse_get_listing_kpis`: Get listing KPIs. Get rolling-window performance KPIs for a listing (occupancy, revenue, ADR and similar). basis: current (today) or stly (same time last year).
- `wheelhouse_get_price_recommendations`: Get price recommendations. Get the daily recommended nightly prices for a listing over its recommendation horizon, with the min stay settings applied.
- `wheelhouse_get_price_calendar`: Get price calendar. Get the price calendar of a listing: the price Wheelhouse has posted or would post for each stay date. Optional date range.
- `wheelhouse_get_base_price_recommendation`: Get base price recommendation. Get the base price recommendation options for a listing.
- `wheelhouse_get_min_max_prices`: Get minimum and maximum prices. Get the minimum and maximum price calendar of a listing (the price floor and ceiling per date).
- `wheelhouse_get_bulk_price_recommendations`: Get price recommendations for many listings. Get daily price recommendations for up to 10 listings in one call. All listings must share one channel (or pass "wheelhouse" with wheelhouse\_ids).
- `wheelhouse_list_price_models`: List price models. List the price models a customer can pick from, with their ids and names.
- `wheelhouse_get_preferences`: Get pricing preferences. Get the full set of pricing preferences for a listing: base price, minimum and maximum price, minimum stay, discounts, seasonality and more.
- `wheelhouse_get_preferences_changelog`: Get preferences changelog. Get the history of changes to a listing's pricing preferences, optionally for a date range.
- `wheelhouse_get_custom_rates`: Get custom rates. List the active and upcoming custom rates set on a listing (fixed prices or percent adjustments per date range).
- `wheelhouse_get_reservations`: Get reservations. Get the reservations of a listing in a date range (guest stays, booking dates, revenue).
- `wheelhouse_get_listing_notes`: Get listing notes. List the notes on a listing (pricing reminders and comments), optionally for a date range.
- `wheelhouse_list_segments`: List portfolio segments. List the portfolio segments of your account (groups of listings you manage together).
- `wheelhouse_list_dynamic_sets`: List dynamic sets. List dynamic sets (property groups with shared performance metrics), optionally by name or kind.
- `wheelhouse_list_markets`: List markets for a country. List the Wheelhouse markets in a country with their ids, names and postal codes.
- `wheelhouse_list_notifications`: List notifications. List the active Wheelhouse notifications for your account (pricing alerts and warnings that need a look).
- `wheelhouse_get_usage`: Get API usage. Get your RM API usage (request volume, error rates, response times) over the last few days. Cached by the API for a few minutes.

### Changes data (4)

- `wheelhouse_add_listing_note`: Add a listing note. WRITE: create a note on a listing, optionally for a stay-date range and settings sections. Does not change prices.
- `wheelhouse_sync_listing`: Sync a listing now. WRITE: trigger a manual sync of one listing with its channel. Safe to repeat.
- `wheelhouse_set_custom_rate`: Set a custom rate. WRITE, CHANGES LIVE PRICES: set a custom rate for a listing over a date range. fixed = a nightly price per weekday (needs currency). adjustment = percent of the recommendation per weekday (100 = no change). Delete it with wheelhouse\_delete\_custom\_rates.
- `wheelhouse_delete_custom_rates`: Delete custom rates. WRITE, CHANGES LIVE PRICES: delete the custom rates of a listing in a date range, so the recommendation applies again.

### Your UsefulAPI plan (4)

- `wheelhouse_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wheelhouse_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wheelhouse tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wheelhouse_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wheelhouse (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wheelhouse_cancel_subscription`: Cancel the paid plan. Cancel every paid Wheelhouse subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wheelhouse\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wheelhouse in Claude or ChatGPT?

Find listings priced below their recommendation. Find the setups that stop recommended pricing. Review occupancy and revenue against last year. Set a percent price adjustment for a date range. Add a pricing note to a listing. See [what you can do](https://usefulapi.io/wheelhouse/#uses) for the details.

### Is this an official Wheelhouse product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wheelhouse. The server calls the Wheelhouse API with your own Wheelhouse access, so it sees only the data that your account can see.

### How do I connect Wheelhouse to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wheelhouse by UsefulAPI** and the URL `https://wheelhouse.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Wheelhouse RM API key**. Then turn on **Wheelhouse by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wheelhouse https://wheelhouse.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wheelhouse/#connect).

### How do I connect Wheelhouse to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wheelhouse by UsefulAPI** and the URL `https://wheelhouse.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Wheelhouse RM API key**. Then install **Wheelhouse by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wheelhouse MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Wheelhouse RM API key**. See [Before you connect](https://usefulapi.io/wheelhouse/#setup) for where to find it.

### Do I put my Wheelhouse key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wheelhouse RM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wheelhouse credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wheelhouse API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wheelhouse.

### Can the AI change my Wheelhouse data?

Yes, if you approve it. 4 of the 26 Wheelhouse tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wheelhouse_usage_status` is free). They do not change the limits of the Wheelhouse API, which still apply. Each subscription covers this Wheelhouse server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wheelhouse_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wheelhouse_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wheelhouse_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wheelhouse tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wheelhouse_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wheelhouse MCP server page](https://usefulapi.io/wheelhouse/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
