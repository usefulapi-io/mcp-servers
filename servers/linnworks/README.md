# Linnworks MCP server

> Read Linnworks inventory, stock and orders; set stock levels and add order notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Linnworks).

- Server URL: https://linnworks.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/linnworks/

## Connect Linnworks to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Linnworks by UsefulAPI, URL https://linnworks.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Linnworks%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flinnworks.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http linnworks https://linnworks.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install linnworks@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Linnworks by UsefulAPI' https://linnworks.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add linnworks --url https://linnworks.usefulapi.io/mcp`, then `codex mcp login linnworks`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Linnworks by UsefulAPI, URL https://linnworks.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Linnworks by UsefulAPI, URL https://linnworks.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://linnworks.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application Id**, **Application Secret** and **Installation token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the application yourself, for free, in the **Linnworks Developer Portal** (developer.linnworks.com, sign in with your Linnworks account-holder email): **Create application → System Integration**. The Application Id and Secret are on its General page. Open the Installation URL shown there while logged in to your Linnworks account and install it: the page then shows the token. Give the application only the permissions you want an AI assistant to have. These values are used only to call the Linnworks API on your behalf and are never shown to anyone.

## Example requests

- Which open orders came in today and which are still waiting to be despatched?
- What is the stock level of SKU ABC-123 in each warehouse?
- How many units of each SKU did we sell last month, and how much stock is left of the top 20?
- Find the order with eBay reference 12-34567-89012 and show its tracking number.
- Add an internal note to order 150234: customer asked for a gift receipt.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Linnworks app installation, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Linnworks app installation, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Linnworks app installation, 1,000,000 tool calls / month

Each paid plan covers this Linnworks server only.

## Tools (24)

### Read only (18)

- `linnworks_list_stock_locations`: List stock locations. List the stock locations (warehouses, fulfilment centres) of the Linnworks account: id, name, address, whether it is a fulfilment centre. Use the ids as location\_id in other tools.
- `linnworks_search_inventory`: Search inventory. Search the product catalogue by SKU, title or barcode and return the items with their stock levels per location (and optionally pricing, suppliers, images, extended properties). An empty keyword lists items. Rows are compact by default (ids, SKU, title, barcode, and per location: stock level, available, in orders, due); detail "full" returns every field.
- `linnworks_get_inventory_item`: Get inventory item. One product by its stock item id: SKU (ItemNumber), title, barcode, quantities (in stock, in orders, due, available), prices, tax rate, category, dimensions and weight.
- `linnworks_get_inventory_item_extended_properties`: Get inventory item extended properties. Read a stock item's custom properties, optionally filtered by property name or type. Supply a stock item ID or SKU. POST /api/Inventory/GetInventoryItemExtendedProperties is a read operation.
- `linnworks_get_stock_levels`: Get stock levels. The stock level of one product at every location: in stock, in open orders, due on purchase orders, available, minimum level, unit cost and when it last changed.
- `linnworks_get_stock_history`: Get stock change history. The stock-level change history of one product (date, new level, change quantity, value, note), newest data first as Linnworks returns it; optionally for a single location, otherwise combined. Linnworks allows about 250 calls per minute for this method: for many products, send small groups of calls and stay below that. For units sold per SKU use linnworks\_get\_sold\_quantities, and for current levels of many products use linnworks\_get\_stock\_levels\_batch, instead of one history call per product.
- `linnworks_list_categories`: List categories. List the product categories (id and name).
- `linnworks_list_suppliers`: List suppliers. List the suppliers: id, name, contact, address, email, web page and currency.
- `linnworks_list_open_orders`: List open orders. Page through the open (not yet processed) orders of a fulfilment location. Rows are compact by default (order id and number, Linnworks' stock state of the order (FulfillmentState), references, source, status, dates, customer name, totals, item lines with SKU and quantity); detail "full" returns every field this list gives (shipping address, shipping, wide item lines; no billing address), or use linnworks\_get\_open\_orders\_details for chosen orders. Narrow with text filters (reference, customer, SKU ...) and a received-date range.
- `linnworks_get_open_orders_details`: Get open order details. Full details of open orders by their ids (up to 50): general info, shipping, customer, totals, items, folders, notes, identifiers, extended properties and bin racks. Pass include to load only some of the optional parts. Only works for open orders.
- `linnworks_get_order`: Get order. One order, open or processed, by its order id (a GUID): general info, shipping, customer, totals, items, notes.
- `linnworks_find_order_by_number`: Find order by order number. Find one order, open or processed, by its Linnworks order number (the integer shown in the order book). Returns an empty order when none matches.
- `linnworks_find_orders_by_reference`: Find orders by channel reference. Find orders by their channel reference number (for example an Amazon or eBay order number) or secondary reference. Returns at most 50 orders.
- `linnworks_search_processed_orders`: Search processed orders. Search processed (despatched) orders. Search by order number, tracking number, channel reference, customer name, email, postcode, address, SKU, source or sub-source, optionally within a date range (at most 3 months; a non-exact search covers only the last 3 months). Rows are compact by default (order id and number, references, source, dates, customer name, postcode, country, totals, shipping service, tracking number, flags); detail "full" returns every field (addresses, emails, phones, billing, weights). For units sold per SKU use linnworks\_get\_sold\_quantities.
- `linnworks_get_sold_quantities`: Get sold quantities by SKU. Units sold per SKU in a date range (at most 3 months), from processed orders, in one call: no item-by-item history calls. Leaves out cancelled orders, resends and exchanges (and says how many). Counts order lines as sold (a kit counts as its own SKU, not its components; service lines are left out); returns are not subtracted. Reads at most 2,000 orders per call: when there are more, complete is false; split the range and add the results. Returns SKU totals only, no customer data. POST /api/ProcessedOrders/SearchProcessedOrders + /api/Orders/GetOrdersById. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `linnworks_get_stock_levels_batch`: Get stock levels (many items). Current stock of up to 25 products in one call, at every location: stock level, available (stock level minus open orders), in open orders, due. Takes stock item ids (StockItemId from linnworks\_search\_inventory, order lines or linnworks\_get\_sold\_quantities); ids Linnworks does not return are listed in not\_found.
- `linnworks_get_order_notes`: Get order notes. The notes on an order (text, internal or external, who wrote them and when).
- `linnworks_list_postal_services`: List postal services. List the postal (shipping) services with their courier vendor, tracking and weight requirements and linked channels.

### Changes data (2)

- `linnworks_set_stock_level`: Set stock level. WRITE: set the stock level of one product (by SKU) at one location to an absolute quantity. This overwrites the current level and flows to the sales channels the item is listed on. Check the current level with linnworks\_get\_stock\_levels first.
- `linnworks_add_order_note`: Add order note. WRITE: add a note to an order (open or processed). Internal notes are visible only inside Linnworks; external notes may be passed to the sales channel. Adds a new note each call (not idempotent).

### Your UsefulAPI plan (4)

- `linnworks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `linnworks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Linnworks tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `linnworks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Linnworks (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `linnworks_cancel_subscription`: Cancel the paid plan. Cancel every paid Linnworks subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run linnworks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Linnworks in Claude or ChatGPT?

Check the stock level and history of a SKU. List open orders waiting to be despatched. Find an order by number or channel reference. Search despatched orders. Set a product's stock level at a location. Read or add notes on an order. See [what you can do](https://usefulapi.io/linnworks/#uses) for the details.

### Is this an official Linnworks product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Linnworks. The server calls the Linnworks API with your own Linnworks access, so it sees only the data that your account can see.

### How do I connect Linnworks to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Linnworks by UsefulAPI** and the URL `https://linnworks.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Application Id**, **Application Secret** and **Installation token**. Then turn on **Linnworks by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http linnworks https://linnworks.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/linnworks/#connect).

### How do I connect Linnworks to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Linnworks by UsefulAPI** and the URL `https://linnworks.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Application Id**, **Application Secret** and **Installation token**. Then install **Linnworks by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Linnworks MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Application Id**, **Application Secret** and **Installation token**. See [Before you connect](https://usefulapi.io/linnworks/#setup) for where to find them.

### Do I put my Linnworks key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application Id**, **Application Secret** and **Installation token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Linnworks credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Linnworks API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Linnworks.

### Can the AI change my Linnworks data?

Yes, if you approve it. 2 of the 20 Linnworks tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`linnworks_usage_status` is free). They do not change the limits of the Linnworks API, which still apply. Each subscription covers this Linnworks server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `linnworks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `linnworks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `linnworks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Linnworks tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `linnworks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Linnworks MCP server page](https://usefulapi.io/linnworks/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
