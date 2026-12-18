# PassPass MCP server

> Read events, orders, attendees and per-event analytics in PassPass. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PassPass).

- Server URL: https://passpass.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/passpass/

## Connect PassPass to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PassPass by UsefulAPI, URL https://passpass.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PassPass%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpasspass.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http passpass https://passpass.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install passpass@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PassPass by UsefulAPI' https://passpass.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add passpass --url https://passpass.usefulapi.io/mcp`, then `codex mcp login passpass`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PassPass by UsefulAPI, URL https://passpass.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PassPass by UsefulAPI, URL https://passpass.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://passpass.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PassPass API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in PassPass → **organization Developer Settings** (API keys). The key only reaches the organizations it was issued for, with only the scopes it was given. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our events are on sale now, and how many tickets have sold for each?
- Show me the paid orders from the last 7 days.
- How many attendees are on the list for the Saturday event?
- Which traffic sources brought the most visitors to our spring event in the last 30 days?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PassPass server only.

## Tools (20)

### Read only (16)

- `passpass_get_me`: Get API key details. Show the API key in use: its scopes, the organization it belongs to and its key name and prefix. The full key is never shown. Use it first to see which endpoints the key can call.
- `passpass_list_organizations`: List organizations. List the organizations this API key can address (usually one).
- `passpass_get_organization`: Get an organization. Get one organization this API key can address: name, slug, currency and short description.
- `passpass_list_events`: List events. List events of the organization with title, status, visibility, dates, capacity, sold count and ticket types. Good first call.
- `passpass_get_event`: Get an event. Get one event by id, including its ticket types, prices, capacity and sold count.
- `passpass_list_orders`: List orders. List orders, most recent first. Only paid orders are returned unless status is set: use status all for pending and cancelled orders too. Filter by event and creation time.
- `passpass_get_order`: Get an order. Get one order by id: buyer, line items, amounts, fees and status.
- `passpass_list_event_attendees`: List attendees of an event. List the attendees of one event: name, email, ticket, seat and status. The QR access token is never returned.
- `passpass_list_order_attendees`: List attendees of an order. List the attendees who belong to one order. The QR access token is never returned.
- `passpass_get_event_kpis`: Get event KPIs. Revenue, tickets sold, visitors and conversion rate for one event in a time window.
- `passpass_get_event_timeline`: Get event sales timeline. Daily sales and visitor counts for one event in a time window.
- `passpass_get_event_ticket_mix`: Get event ticket mix. Sales split across the ticket types of one event in a time window.
- `passpass_get_event_sources`: Get event traffic sources. Traffic sources of one event, grouped by one UTM dimension (source, medium, campaign, referrer, device or embed).
- `passpass_get_event_funnel`: Get event conversion funnel. Conversion funnel of one event, from page view to purchase, in a time window.
- `passpass_get_event_segments`: Get event buyer segments. New versus returning buyers of one event in a time window.
- `passpass_get_event_geo`: Get event visitor locations. Where the visitors of one event came from, by city or by country, in a time window.

### Your UsefulAPI plan (4)

- `passpass_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `passpass_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PassPass tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `passpass_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PassPass (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `passpass_cancel_subscription`: Cancel the paid plan. Cancel every paid PassPass subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run passpass\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PassPass in Claude or ChatGPT?

Check which events sell tickets. Review recent paid orders. List the attendees of an event or an order. Review event revenue, daily sales and ticket mix. Find where event visitors come from. See [what you can do](https://usefulapi.io/passpass/#uses) for the details.

### Is this an official PassPass product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PassPass. The server calls the PassPass API with your own PassPass access, so it sees only the data that your account can see.

### How do I connect PassPass to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PassPass by UsefulAPI** and the URL `https://passpass.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PassPass API key**. Then turn on **PassPass by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http passpass https://passpass.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/passpass/#connect).

### How do I connect PassPass to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PassPass by UsefulAPI** and the URL `https://passpass.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PassPass API key**. Then install **PassPass by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PassPass MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PassPass API key**. See [Before you connect](https://usefulapi.io/passpass/#setup) for where to find it.

### Do I put my PassPass key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PassPass API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PassPass credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PassPass API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PassPass.

### Can the AI change my PassPass data?

All 16 PassPass tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`passpass_usage_status` is free). They do not change the limits of the PassPass API, which still apply. Each subscription covers this PassPass server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `passpass_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `passpass_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `passpass_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PassPass tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `passpass_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PassPass MCP server page](https://usefulapi.io/passpass/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
