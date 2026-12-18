# Feed API MCP server

> Read products, stock, suppliers, orders and shipments in Feed API. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Feed API).

- Server URL: https://feed-api.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/feed-api/

## Connect Feed API to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Feed API by UsefulAPI, URL https://feed-api.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Feed%20API%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffeed-api.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http feed-api https://feed-api.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install feed-api@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Feed API by UsefulAPI' https://feed-api.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add feed-api --url https://feed-api.usefulapi.io/mcp`, then `codex mcp login feed-api`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Feed API by UsefulAPI, URL https://feed-api.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Feed API by UsefulAPI, URL https://feed-api.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://feed-api.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Feed API reseller API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Feed API reseller dashboard → **Settings → API Keys**. Keys start with `fapi_`. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our wholesale products are low on stock?
- Show the orders placed this week and their current status.
- Find the order I placed with reference ORDER-1042 and list its shipments.
- Which suppliers can accept orders right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Feed API server only.

## Tools (16)

### Read only (12)

- `feedapi_list_products`: List products. List active products in your Feed API catalogue, with variants, stock quantities and computed reseller prices. Use updated\_since for an incremental sync.
- `feedapi_get_product`: Get a product. Get one product with its images, category, supplier and all variants.
- `feedapi_list_product_variants`: List product variants. List the active variants of one product with current stock\_qty and computed\_price. Good for a stock or price refresh.
- `feedapi_list_suppliers`: List suppliers. List the suppliers trading on Feed API. can\_accept\_orders shows whether a supplier can take orders now.
- `feedapi_get_supplier`: Get a supplier. Get one supplier's contact and country details.
- `feedapi_list_inventory_movements`: List stock movements. List stock changes for your catalogue (order\_placed, supplier\_edit, return\_restocked and so on), 100 rows per page. Use since for incremental polling.
- `feedapi_list_orders`: List orders. List your orders, newest filters first, with optional status, supplier and date filters. external\_ref finds the order you created with that reference.
- `feedapi_get_order`: Get an order. Get one order with its line items, shipping address, tracking and supplier. reseller\_\* fields are the amounts charged; reseller\_reference\_\* fields are your own selling-price snapshot.
- `feedapi_list_order_shipments`: List order shipments. List the shipments (tracking details) of one order.
- `feedapi_list_order_status_history`: List order status history. List the status changes of one order, in time order.
- `feedapi_list_order_returns`: List order returns. List the return requests raised on one order.
- `feedapi_list_order_cancellations`: List item cancellations. List the item-level cancellations of one order (an order can be partly cancelled and still stand).

### Your UsefulAPI plan (4)

- `feedapi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `feedapi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Feed API tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `feedapi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Feed API (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `feedapi_cancel_subscription`: Cancel the paid plan. Cancel every paid Feed API subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run feedapi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Feed API in Claude or ChatGPT?

Find wholesale products low on stock. Track an order and its shipments. Check which suppliers can take orders. Review returns and cancellations. See [what you can do](https://usefulapi.io/feed-api/#uses) for the details.

### Is this an official Feed API product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Feed API. The server calls the Feed API API with your own Feed API access, so it sees only the data that your account can see.

### How do I connect Feed API to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Feed API by UsefulAPI** and the URL `https://feed-api.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Feed API reseller API key**. Then turn on **Feed API by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http feed-api https://feed-api.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/feed-api/#connect).

### How do I connect Feed API to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Feed API by UsefulAPI** and the URL `https://feed-api.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Feed API reseller API key**. Then install **Feed API by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Feed API MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Feed API reseller API key**. See [Before you connect](https://usefulapi.io/feed-api/#setup) for where to find it.

### Do I put my Feed API key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Feed API reseller API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Feed API credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Feed API API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Feed API.

### Can the AI change my Feed API data?

All 12 Feed API tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`feedapi_usage_status` is free). They do not change the limits of the Feed API API, which still apply. Each subscription covers this Feed API server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `feedapi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `feedapi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `feedapi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Feed API tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `feedapi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Feed API MCP server page](https://usefulapi.io/feed-api/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
