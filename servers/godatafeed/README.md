# GoDataFeed MCP server

> Read feeds and orders; acknowledge orders, record shipments and update status in GoDataFeed. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GoDataFeed).

- Server URL: https://godatafeed.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/godatafeed/

## Connect GoDataFeed to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GoDataFeed by UsefulAPI, URL https://godatafeed.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GoDataFeed%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgodatafeed.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http godatafeed https://godatafeed.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install godatafeed@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GoDataFeed by UsefulAPI' https://godatafeed.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add godatafeed --url https://godatafeed.usefulapi.io/mcp`, then `codex mcp login godatafeed`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GoDataFeed by UsefulAPI, URL https://godatafeed.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GoDataFeed by UsefulAPI, URL https://godatafeed.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://godatafeed.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GoDataFeed Consumer Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it under **Settings \> Stores \> your store \> GoDataFeed API** (add an API configuration). The key is used only to call the GoDataFeed API for your store.

## Example requests

- How many product feeds does our GoDataFeed store have?
- Show me the orders from last week that are not acknowledged yet.
- Acknowledge this order with our order number 10482.
- Record shipment tracking number 1Z999 for this order, shipped today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GoDataFeed server only.

## Tools (15)

### Read only (8)

- `godatafeed_count_feeds`: Count feeds. Count the product feeds in the store. Use this first to check the store has feeds.
- `godatafeed_list_feeds`: List feeds. List the product feeds with their names and status, one page at a time.
- `godatafeed_get_feed`: Get a feed. Get one feed by its id (FeedId).
- `godatafeed_count_orders`: Count orders. Count the orders in a purchase date range, optionally by status.
- `godatafeed_list_orders`: List orders. List orders in a purchase date range, optionally by status, one page at a time. Use status New to find orders not yet acknowledged.
- `godatafeed_get_order`: Get an order. Get one order by its GoDataFeed OrderId (from godatafeed\_list\_orders), with its items and status. The marketplace order number is not accepted here.
- `godatafeed_get_order_fulfillments`: List order fulfillments. List the fulfillments (shipments) recorded for one order.
- `godatafeed_get_order_fulfillment`: Get an order fulfillment. Get one fulfillment (shipment) of one order.

### Changes data (3)

- `godatafeed_acknowledge_order`: Acknowledge an order. Acknowledge one order after it is in your own system: sets its status to processing and sends your order number to the marketplace. One order per call.
- `godatafeed_update_order_status`: Update order status. Set the destination status of one order, for example Shipped (with tracking) or Canceled. This changes the order at the marketplace. Use the date and time the order was shipped.
- `godatafeed_insert_fulfillment`: Record a fulfillment. Record a shipment (fulfillment) with a tracking number for one order. The fulfillment goes to the marketplace. Add the item SKU to attach it to one line item.

### Your UsefulAPI plan (4)

- `godatafeed_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `godatafeed_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GoDataFeed tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `godatafeed_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GoDataFeed (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `godatafeed_cancel_subscription`: Cancel the paid plan. Cancel every paid GoDataFeed subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run godatafeed\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GoDataFeed in Claude or ChatGPT?

Check the feeds in a store. Review orders not yet acknowledged. Look up shipments for an order. Acknowledge an order in your own system. Record a shipment and its status. See [what you can do](https://usefulapi.io/godatafeed/#uses) for the details.

### Is this an official GoDataFeed product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GoDataFeed. The server calls the GoDataFeed API with your own GoDataFeed access, so it sees only the data that your account can see.

### How do I connect GoDataFeed to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GoDataFeed by UsefulAPI** and the URL `https://godatafeed.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GoDataFeed Consumer Key**. Then turn on **GoDataFeed by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http godatafeed https://godatafeed.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/godatafeed/#connect).

### How do I connect GoDataFeed to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GoDataFeed by UsefulAPI** and the URL `https://godatafeed.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GoDataFeed Consumer Key**. Then install **GoDataFeed by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GoDataFeed MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GoDataFeed Consumer Key**. See [Before you connect](https://usefulapi.io/godatafeed/#setup) for where to find it.

### Do I put my GoDataFeed key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GoDataFeed Consumer Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GoDataFeed credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GoDataFeed API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GoDataFeed.

### Can the AI change my GoDataFeed data?

Yes, if you approve it. 3 of the 11 GoDataFeed tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`godatafeed_usage_status` is free). They do not change the limits of the GoDataFeed API, which still apply. Each subscription covers this GoDataFeed server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `godatafeed_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `godatafeed_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `godatafeed_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GoDataFeed tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `godatafeed_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GoDataFeed MCP server page](https://usefulapi.io/godatafeed/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
