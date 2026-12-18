# Ticketsauce MCP server

> Read Ticketsauce events, orders and ticket check-in IDs (read-only). A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ticketsauce).

- Server URL: https://ticketsauce.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ticketsauce/

## Connect Ticketsauce to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ticketsauce by UsefulAPI, URL https://ticketsauce.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ticketsauce%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fticketsauce.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ticketsauce https://ticketsauce.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ticketsauce@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ticketsauce by UsefulAPI' https://ticketsauce.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ticketsauce --url https://ticketsauce.usefulapi.io/mcp`, then `codex mcp login ticketsauce`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ticketsauce by UsefulAPI, URL https://ticketsauce.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ticketsauce by UsefulAPI, URL https://ticketsauce.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ticketsauce.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Log in to Ticketsauce, hover **My Account** (top right), click **API**, and copy the Client ID and Client Secret (click **Generate API Keys** if the secret is not shown). They are used only to call the Ticketsauce API on your behalf; they are never shown to anyone. The API only reads: this server cannot change your events or orders.

## Example requests

- Which of my events start this weekend, and how many tickets has each sold?
- List the orders for my next event placed in the last 24 hours.
- Find the order for jane@example.com on the Summer Fest event and show her tickets.
- Which orders over $200 used a promo code?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Ticketsauce server only.

## Tools (9)

### Read only (5)

- `ticketsauce_list_events`: List events. List the events you own on Ticketsauce with id, name, slug, start/end (local and UTC), venue address, timezone, organization, privacy type, whether tickets are on sale, and the event and ticket-shop URLs. Filter by start/end/created dates (yyyy-mm-dd, UTC), a phrase such as this\_weekend, organization or partner. The API has no paging for events. Use the event id for orders and check-ins.
- `ticketsauce_get_event`: Get event. One event by id or slug: everything in the list plus summary and description (text and HTML), order\_count and ticket\_count (tickets sold, not refunded or voided). Replies are cached for an hour.
- `ticketsauce_list_orders`: List orders of an event. Orders of one event, oldest first by default (pass sort\_dir desc for newest first): order id, status, buyer name, email, phone and address, totals (total\_paid, refund\_amount, taxes, fees), promo code, ticket\_count, paid date. Contains your customers' personal data. Filter by order or modified dates, a phrase, buyer email or last name (exact match), totals, or promo use; optionally embed tickets, questionnaire answers and line-item fees. Paged: per\_page up to 500, then pass next\_page. Replies are cached for an hour.
- `ticketsauce_get_order`: Get order. One order by id, with its buyer details, totals and its tickets (ticket type, name, price, redeemed state, promo code). Contains personal data. Replies are cached for an hour.
- `ticketsauce_list_checkin_ids`: List ticket check-in ids. The ticket check-in ids of one event, for door/scanning reconciliation (the API documents no response fields; the reply is returned as is). Paged: per\_page up to 5000, then pass next\_page. Replies are cached for 5 minutes.

### Your UsefulAPI plan (4)

- `ticketsauce_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ticketsauce_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ticketsauce tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ticketsauce_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ticketsauce (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ticketsauce_cancel_subscription`: Cancel the paid plan. Cancel every paid Ticketsauce subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ticketsauce\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ticketsauce in Claude or ChatGPT?

Review the events you are running. Review recent orders for an event. Find a buyer's order and tickets. Audit promo code use. Pull check-in IDs for door reconciliation. See [what you can do](https://usefulapi.io/ticketsauce/#uses) for the details.

### Is this an official Ticketsauce product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ticketsauce. The server calls the Ticketsauce API with your own Ticketsauce access, so it sees only the data that your account can see.

### How do I connect Ticketsauce to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ticketsauce by UsefulAPI** and the URL `https://ticketsauce.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client Secret**. Then turn on **Ticketsauce by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ticketsauce https://ticketsauce.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ticketsauce/#connect).

### How do I connect Ticketsauce to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ticketsauce by UsefulAPI** and the URL `https://ticketsauce.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client Secret**. Then install **Ticketsauce by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ticketsauce MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/ticketsauce/#setup) for where to find them.

### Do I put my Ticketsauce key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ticketsauce credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ticketsauce API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ticketsauce.

### Can the AI change my Ticketsauce data?

All 5 Ticketsauce tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ticketsauce_usage_status` is free). They do not change the limits of the Ticketsauce API, which still apply. Each subscription covers this Ticketsauce server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ticketsauce_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ticketsauce_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ticketsauce_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ticketsauce tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ticketsauce_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ticketsauce MCP server page](https://usefulapi.io/ticketsauce/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
