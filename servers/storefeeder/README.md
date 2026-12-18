# StoreFeeder MCP server

> Search products, stock and orders; adjust stock and add order notes in StoreFeeder. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by StoreFeeder).

- Server URL: https://storefeeder.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/storefeeder/

## Connect StoreFeeder to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name StoreFeeder by UsefulAPI, URL https://storefeeder.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=StoreFeeder%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstorefeeder.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http storefeeder https://storefeeder.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install storefeeder@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'StoreFeeder by UsefulAPI' https://storefeeder.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add storefeeder --url https://storefeeder.usefulapi.io/mcp`, then `codex mcp login storefeeder`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name StoreFeeder by UsefulAPI, URL https://storefeeder.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name StoreFeeder by UsefulAPI, URL https://storefeeder.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://storefeeder.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key**, **API user email** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

These values sign in an API user on your StoreFeeder account. The API user needs the warehouse and channel permissions the tools use. Your values are used only to call StoreFeeder on your behalf; they are never shown to anyone.

## Example requests

- Which orders are ready to pick in StoreFeeder, and which warehouse holds them?
- How much stock do we hold for SKU ABC-123 across all stock locations?
- Show the inventory log for product 4521 in November.
- Add a stock adjustment of minus 2 units to product 4521 with the reason 'damaged'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this StoreFeeder server only.

## Tools (21)

### Read only (15)

- `storefeeder_get_current_user`: Get current API user. Return the API user this connection uses: name, email, last login and admin status. Also the cheapest connection check.
- `storefeeder_list_channels`: List sales channels. List the sales channels (marketplaces and shops) on the account with their type and active flag. Use the ChannelID in order and listing searches.
- `storefeeder_list_warehouses`: List warehouses. List the warehouses on the account, with the default warehouse flag and sender details. Use the WarehouseID in other searches.
- `storefeeder_list_stock_locations`: List stock locations. List stock locations (bins and shelves), optionally for one warehouse or one SKU.
- `storefeeder_list_suppliers`: List suppliers. List the suppliers on the account with currency, code and minimum order value.
- `storefeeder_list_order_statuses`: List order statuses. List the order statuses used in StoreFeeder, with a description of each. Use the names in order searches.
- `storefeeder_search_products`: Search products. Search products by SKU, EAN, warehouse, supplier or last change date. Returns product records with stock.
- `storefeeder_get_product`: Get product. Return one product by its StoreFeeder product ID, with all its data (suppliers, stock locations, barcodes).
- `storefeeder_get_product_inventory_logs`: Get product inventory log. Return the inventory change log of one product in a UTC date range: who changed stock, when and why.
- `storefeeder_get_warehouse_inventory`: Get warehouse inventory report. Return every product in one warehouse with its current inventory, one page at a time.
- `storefeeder_list_listings`: List channel listings. List the marketplace listings (product offers on a channel) with price, status and channel identifier.
- `storefeeder_list_purchase_orders`: List purchase orders. List purchase orders to suppliers, filtered by raised date, supplier, warehouse or status.
- `storefeeder_search_orders`: Search orders. Search orders by date, status, channel, warehouse or tracking number. Customer names, addresses, emails and phone numbers are not returned.
- `storefeeder_get_order`: Get order. Return one order by its StoreFeeder order number: lines, status, totals and tracking. Customer names, addresses, emails and phone numbers are not returned.
- `storefeeder_get_order_logs`: Get order log. Return the change history of one order: who changed what, from which value to which, and when. Old and new values of address, email, phone and customer changes are shown as \[removed\].

### Changes data (2)

- `storefeeder_adjust_stock`: Adjust stock (relative). Change the stock of one product by a relative amount (plus or minus units), optionally in one stock location, with a reason. This changes live inventory.
- `storefeeder_add_order_note`: Add order note. Add a note with a subject and body to one order. The note stays on the order. PATCH /orders/{orderNumber}/notes. Note type: OrderQuery (the value in the vendor docs).

### Your UsefulAPI plan (4)

- `storefeeder_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `storefeeder_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the StoreFeeder tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `storefeeder_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for StoreFeeder (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `storefeeder_cancel_subscription`: Cancel the paid plan. Cancel every paid StoreFeeder subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run storefeeder\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with StoreFeeder in Claude or ChatGPT?

Check stock for a SKU. Review the inventory log of a product. Read a warehouse inventory report. Track orders and their status. Trace changes to an order. Adjust stock or add an order note. See [what you can do](https://usefulapi.io/storefeeder/#uses) for the details.

### Is this an official StoreFeeder product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by StoreFeeder. The server calls the StoreFeeder API with your own StoreFeeder access, so it sees only the data that your account can see.

### How do I connect StoreFeeder to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **StoreFeeder by UsefulAPI** and the URL `https://storefeeder.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key**, **API user email** and **API user password**. Then turn on **StoreFeeder by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http storefeeder https://storefeeder.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/storefeeder/#connect).

### How do I connect StoreFeeder to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **StoreFeeder by UsefulAPI** and the URL `https://storefeeder.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key**, **API user email** and **API user password**. Then install **StoreFeeder by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted StoreFeeder MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key**, **API user email** and **API user password**. See [Before you connect](https://usefulapi.io/storefeeder/#setup) for where to find them.

### Do I put my StoreFeeder key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key**, **API user email** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my StoreFeeder credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the StoreFeeder API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in StoreFeeder.

### Can the AI change my StoreFeeder data?

Yes, if you approve it. 2 of the 17 StoreFeeder tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`storefeeder_usage_status` is free). They do not change the limits of the StoreFeeder API, which still apply. Each subscription covers this StoreFeeder server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `storefeeder_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `storefeeder_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `storefeeder_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a StoreFeeder tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `storefeeder_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [StoreFeeder MCP server page](https://usefulapi.io/storefeeder/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
