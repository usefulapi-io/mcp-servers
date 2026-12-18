# Inventory Now MCP server

> Read items and orders; create and update items; record, complete and cancel orders in Inventory Now. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Inventory Now).

- Server URL: https://inventory-now.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/inventory-now/

## Connect Inventory Now to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Inventory Now by UsefulAPI, URL https://inventory-now.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Inventory%20Now%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finventory-now.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http inventory-now https://inventory-now.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install inventory-now@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Inventory Now by UsefulAPI' https://inventory-now.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add inventory-now --url https://inventory-now.usefulapi.io/mcp`, then `codex mcp login inventory-now`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Inventory Now by UsefulAPI, URL https://inventory-now.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Inventory Now by UsefulAPI, URL https://inventory-now.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://inventory-now.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Inventory Now API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the web app at inventorynow.app → **Developer API**, as the account owner on an active Pro subscription. Pick **Read Only** if the assistant should only look. Your key is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- How many blue mugs are left, and where are they stored?
- What is low on stock in the back room?
- Record a sale of 5 Widget A to Acme Corp with 7% tax.
- Show me the buy and sell orders from the last week.
- Cancel order 456 and put its stock back.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Inventory Now server only.

## Tools (15)

### Read only (6)

- `inventorynow_list_items`: List items. List inventory items, newest change first, with stock on hand (bought − sold − loss), prices, custom fields and barcodes. Filter by search text, category, location or stock status.
- `inventorynow_get_item`: Get an item. Get one item by id, with its photos, its expenses and profit figures (true\_profit, true\_margin).
- `inventorynow_get_items_summary`: Get items summary. Quick checksum of the whole inventory: sum, count, bought\_sum and sold\_sum (deleted items excluded). This is not a stock value or profit report.
- `inventorynow_list_orders`: List orders. List buy (supplier purchase) and sell (customer sale) orders, newest first, 100 per page, cancelled orders excluded. Use updated\_since to see changes, including cancellations.
- `inventorynow_get_order`: Get an order. Get one order with its lines, items, expenses and expense-aware profit.
- `inventorynow_get_settings`: Get account settings. Get the account's settings: currency symbol, the labels for category, location and custom fields, the low-stock default and which order status steps are on.

### Changes data (5)

- `inventorynow_create_item`: Create an item. Create an inventory item. Starts at zero stock: add stock with inventorynow\_create\_order (buy). If an item with the same internal\_id already exists it is updated instead, so a stable internal\_id makes a retry safe.
- `inventorynow_update_item`: Update an item. Update an item. Only the fields you send change. Stock counts are not changed here: use inventorynow\_create\_order.
- `inventorynow_create_order`: Record a buy or sell order. Record a purchase (buy, adds stock) or a sale (sell, removes stock) with one or more lines. A sale of more units than are on hand fails unless back orders are on. Set adjust\_stock to false to record the order without moving stock.
- `inventorynow_complete_order`: Complete an order. Mark an order completed and paid. If the account uses order status steps, completing also moves them.
- `inventorynow_cancel_order`: Cancel an order. Cancel an order and put its stock back: the counts the order moved are reversed. The order stays on record as cancelled.

### Your UsefulAPI plan (4)

- `inventorynow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `inventorynow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Inventory Now tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `inventorynow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Inventory Now (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `inventorynow_cancel_subscription`: Cancel the paid plan. Cancel every paid Inventory Now subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run inventorynow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Inventory Now in Claude or ChatGPT?

Check stock on hand for an item. Review buy and sell orders from the last week. Read the inventory totals and account labels. Record a buy or sell order. Cancel an order and restore its stock. Add a new item or update its details. See [what you can do](https://usefulapi.io/inventory-now/#uses) for the details.

### Is this an official Inventory Now product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Inventory Now. The server calls the Inventory Now API with your own Inventory Now access, so it sees only the data that your account can see.

### How do I connect Inventory Now to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Inventory Now by UsefulAPI** and the URL `https://inventory-now.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Inventory Now API key**. Then turn on **Inventory Now by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http inventory-now https://inventory-now.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/inventory-now/#connect).

### How do I connect Inventory Now to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Inventory Now by UsefulAPI** and the URL `https://inventory-now.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Inventory Now API key**. Then install **Inventory Now by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Inventory Now MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Inventory Now API key**. See [Before you connect](https://usefulapi.io/inventory-now/#setup) for where to find it.

### Do I put my Inventory Now key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Inventory Now API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Inventory Now credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Inventory Now API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Inventory Now.

### Can the AI change my Inventory Now data?

Yes, if you approve it. 5 of the 11 Inventory Now tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`inventorynow_usage_status` is free). They do not change the limits of the Inventory Now API, which still apply. Each subscription covers this Inventory Now server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `inventorynow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `inventorynow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `inventorynow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Inventory Now tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `inventorynow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Inventory Now MCP server page](https://usefulapi.io/inventory-now/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
