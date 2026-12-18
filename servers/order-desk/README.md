# Order Desk MCP server

> Search Order Desk orders and inventory; read order items and shipments; create or update orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Order Desk).

- Server URL: https://order-desk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/order-desk/

## Connect Order Desk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Order Desk by UsefulAPI, URL https://order-desk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Order%20Desk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Forder-desk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http order-desk https://order-desk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install order-desk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Order Desk by UsefulAPI' https://order-desk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add order-desk --url https://order-desk.usefulapi.io/mcp`, then `codex mcp login order-desk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Order Desk by UsefulAPI, URL https://order-desk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Order Desk by UsefulAPI, URL https://order-desk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://order-desk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store ID** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Order Desk under **Store Settings → API** (create the key there if the tab shows none). The key gives full read and write access to that store, so keep it private. A wrong Store ID is blocked by Order Desk, so copy it carefully. Your credentials are used only to call the Order Desk API on your behalf; they are never shown to anyone.

## Example requests

- Which orders in my New folder were added in the last 3 days?
- Show me order 736745 with its items and shipments.
- Add tracking number 9400111899223 (USPS) to order 736745 and move it to the Shipped folder.
- Which inventory items are below 5 in stock?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per store, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per store, 100,000 tool calls / month
- Max: $95/mo · $950/yr per store, 1,000,000 tool calls / month

Each paid plan covers this Order Desk server only.

## Tools (19)

### Read only (7)

- `orderdesk_get_store`: Get store settings and folders. The store's name, id, FOLDERS (id -\> name; orders live in exactly one folder, and folder ids are needed to filter and move orders) and key settings (timezone, locale, stock behavior, shipping methods). The API key and mail credentials are never returned.
- `orderdesk_list_orders`: List orders. Search orders, newest first, with items, addresses, totals, payment and shipments. Filters combine with AND. Prefer a date range: Order Desk asks clients to avoid open-ended queries. Page with limit and offset (next\_offset).
- `orderdesk_get_order`: Get order. One order by Order Desk's internal id: addresses, items, totals, payment, notes, discounts, checkout data and shipments. To find an order by your own id, use orderdesk\_list\_orders with source\_id.
- `orderdesk_list_order_items`: List order items. The line items of one order (name, SKU, price, quantity, weight, delivery type, variations).
- `orderdesk_list_order_shipments`: List order shipments. The shipments recorded against an order: carrier, tracking number and URL, method, weight, cost, dates.
- `orderdesk_list_inventory_items`: List inventory items. Search the store's inventory (SKU, name, price, cost, weight, stock, location). Order Desk returns every match with no paging, so narrow with search/code/name; limit and offset slice the result here.
- `orderdesk_get_inventory_item`: Get inventory item. One inventory item by Order Desk's internal id.

### Changes data (8)

- `orderdesk_create_order`: Create order. WRITE: add a new order to the store. Needs at least one item, and a name or company in the shipping or customer address (if only one address is given the other is copied from it). Omit folder\_id to land in the first folder. Order Desk rejects an order it recognizes as a duplicate and names the existing order id.
- `orderdesk_update_order`: Update order. WRITE: change fields of an existing order. Order Desk's PUT replaces the whole record, so this reads the order, applies only the fields you pass (shipping/customer address fields and checkout\_data/order\_metadata keys are merged into what is there, other values replaced) and sends the complete record back, items included. The order keeps its folder; use orderdesk\_move\_orders to move it.
- `orderdesk_add_order_item`: Add order item. WRITE: add one line item to an existing order; Order Desk recalculates the totals.
- `orderdesk_add_order_note`: Add order history note. WRITE: append an entry to an order's history. History is append-only (entries cannot be edited or removed) and an order holds at most 250 entries, so do not use it for routine polling.
- `orderdesk_add_shipment`: Add shipment. WRITE: record a shipment (carrier and tracking number) against an order. One shipment per parcel; several shipments represent a partial fulfillment. Use "n/a" when there is no tracking number. If tracking\_url is omitted Order Desk derives it.
- `orderdesk_move_orders`: Move orders to a folder. WRITE: move one or more orders to another folder. Moving runs the rules attached to the destination folder (which can send e-mail, call fulfillment services, etc.) and writes a history entry. Pass exactly one of destination\_folder\_id or destination\_folder\_name (see orderdesk\_get\_store). Returns each order's previous folder.
- `orderdesk_create_inventory_item`: Create inventory item. WRITE: add an inventory item. The code (SKU) must match the code your orders arrive with.
- `orderdesk_update_inventory_item`: Update inventory item. WRITE: change fields of an inventory item, for example its stock count. Order Desk's PUT replaces the whole record, so this reads the item, applies only the fields you pass (metadata and variation keys are merged) and sends the complete record back.

### Your UsefulAPI plan (4)

- `orderdesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `orderdesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Order Desk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `orderdesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Order Desk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `orderdesk_cancel_subscription`: Cancel the paid plan. Cancel every paid Order Desk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run orderdesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Order Desk in Claude or ChatGPT?

Find orders in a folder from the last days. Show one order with its items and shipments. Find inventory items that are low in stock. Add tracking to an order and move it. Create or change an order. Update the stock count of an inventory item. See [what you can do](https://usefulapi.io/order-desk/#uses) for the details.

### Is this an official Order Desk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Order Desk. The server calls the Order Desk API with your own Order Desk access, so it sees only the data that your account can see.

### How do I connect Order Desk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Order Desk by UsefulAPI** and the URL `https://order-desk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store ID** and **API key**. Then turn on **Order Desk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http order-desk https://order-desk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/order-desk/#connect).

### How do I connect Order Desk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Order Desk by UsefulAPI** and the URL `https://order-desk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store ID** and **API key**. Then install **Order Desk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Order Desk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store ID** and **API key**. See [Before you connect](https://usefulapi.io/order-desk/#setup) for where to find them.

### Do I put my Order Desk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store ID** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Order Desk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Order Desk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Order Desk.

### Can the AI change my Order Desk data?

Yes, if you approve it. 8 of the 15 Order Desk tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`orderdesk_usage_status` is free). They do not change the limits of the Order Desk API, which still apply. Each subscription covers this Order Desk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `orderdesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `orderdesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `orderdesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Order Desk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `orderdesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Order Desk MCP server page](https://usefulapi.io/order-desk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
