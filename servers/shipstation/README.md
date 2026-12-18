# ShipStation MCP server

> Read orders, shipments, rates and stores; create, hold and tag orders in ShipStation. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ShipStation).

- Server URL: https://shipstation.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shipstation/

## Connect ShipStation to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ShipStation by UsefulAPI, URL https://shipstation.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ShipStation%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshipstation.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shipstation https://shipstation.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shipstation@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ShipStation by UsefulAPI' https://shipstation.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shipstation --url https://shipstation.usefulapi.io/mcp`, then `codex mcp login shipstation`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ShipStation by UsefulAPI, URL https://shipstation.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ShipStation by UsefulAPI, URL https://shipstation.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shipstation.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShipStation API Key** and **ShipStation API Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in ShipStation → **Settings → API Settings**. The API is available on certain plans; your plan must include API access. Your key and secret are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which orders are awaiting shipment from the Shopify store, and which are on hold?
- Show every shipment created yesterday with its tracking number.
- Which carrier services does our UPS account offer for international parcels?
- Tag the order with number 10482 as Fragile.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ShipStation server only.

## Tools (31)

### Read only (21)

- `shipstation_list_orders`: List orders. List orders with status, dates, ship-to address, items, totals, carrier choice and tag ids. Filter by order number (starts-with), customer name, SKU keyword, status, store and date ranges. Use it to find an orderId for the other order tools.
- `shipstation_get_order`: Get order. Get one order by its ShipStation orderId, with items, addresses, notes and advanced options.
- `shipstation_list_orders_by_tag`: List orders by tag. List orders that have a given status and tag. Get tag ids from shipstation\_list\_tags.
- `shipstation_list_shipments`: List shipments. List shipments with labels created in ShipStation: carrier, service, tracking number, ship and void dates, recipient. Orders marked shipped outside ShipStation do not appear (use shipstation\_list\_fulfillments).
- `shipstation_list_fulfillments`: List fulfillments. List orders marked shipped, in ShipStation or through the API, with tracking numbers and ship dates.
- `shipstation_list_carriers`: List carriers. List the shipping carrier accounts connected to this ShipStation account, with account numbers and balances.
- `shipstation_get_carrier`: Get carrier account. Get one connected carrier account by carrier code, including its balance.
- `shipstation_list_carrier_services`: List carrier services. List the shipping services a carrier offers (for example fedex\_ground), with domestic and international flags.
- `shipstation_list_carrier_packages`: List carrier packages. List the package types a carrier supports (for example flat\_rate\_envelope).
- `shipstation_get_shipping_rates`: Get shipping rates. Get shipping rates for a parcel from a carrier. This quotes only; it buys no label. Weight and the destination are required.
- `shipstation_list_products`: List products. List products in the catalog with SKU, name, price, dimensions, weight, default carrier and warehouse location. Filter by SKU, name, UPC, category, type, tag or creation dates.
- `shipstation_get_product`: Get product. Get one product by productId, with its default carrier, service and package codes.
- `shipstation_list_stores`: List stores. List the sales-channel stores connected to this account, with marketplace, active flag and refresh dates.
- `shipstation_get_store`: Get store. Get one connected store by storeId, with its status mappings.
- `shipstation_get_store_refresh_status`: Get store refresh status. Get whether a store is refreshing its orders now, and when it last refreshed.
- `shipstation_list_customers`: List customers. List customers with name, address, email and marketplace usernames. Filter by state, country, marketplace or tag.
- `shipstation_get_customer`: Get customer. Get one customer by customerId, with address and marketplace usernames.
- `shipstation_list_users`: List users. List the ShipStation user accounts on this account (names and user ids), for order assignment.
- `shipstation_list_warehouses`: List ship-from locations. List ship-from locations (the API calls them warehouses), with origin and return addresses.
- `shipstation_list_webhooks`: List webhooks. List the webhooks registered on this account: event type, target URL, store and active flag.
- `shipstation_list_tags`: List tags. List the order and customer tags defined on this account, with tag ids and colors. Use the ids in the tag tools.

### Changes data (6)

- `shipstation_create_or_update_order`: Create or update order. Create an order, or update one when orderKey matches an existing order. Without orderKey, every call creates a new order, so pass a stable orderKey to avoid duplicates. Only open orders (awaiting\_payment, awaiting\_shipment, on\_hold) can be updated. The whole order must be sent: no partial updates.
- `shipstation_mark_order_shipped`: Mark order shipped. Mark an order as shipped without creating a label. notifyCustomer true emails the customer, so set it only when the user asks.
- `shipstation_hold_order`: Hold order until date. Put an order on hold until a date; it returns to awaiting\_shipment on that date.
- `shipstation_restore_order_from_hold`: Release order from hold. Move an on-hold order back to awaiting\_shipment now.
- `shipstation_add_order_tag`: Add tag to order. Add a tag to an order. Get tag ids from shipstation\_list\_tags.
- `shipstation_remove_order_tag`: Remove tag from order. Remove a tag from an order.

### Your UsefulAPI plan (4)

- `shipstation_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shipstation_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ShipStation tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shipstation_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ShipStation (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shipstation_cancel_subscription`: Cancel the paid plan. Cancel every paid ShipStation subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shipstation\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ShipStation in Claude or ChatGPT?

Find orders awaiting shipment. Track shipments and fulfillments. Compare carrier services and rates. Create or update an order. Hold or tag orders. See [what you can do](https://usefulapi.io/shipstation/#uses) for the details.

### Is this an official ShipStation product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ShipStation. The server calls the ShipStation API with your own ShipStation access, so it sees only the data that your account can see.

### How do I connect ShipStation to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ShipStation by UsefulAPI** and the URL `https://shipstation.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ShipStation API Key** and **ShipStation API Secret**. Then turn on **ShipStation by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shipstation https://shipstation.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shipstation/#connect).

### How do I connect ShipStation to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ShipStation by UsefulAPI** and the URL `https://shipstation.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ShipStation API Key** and **ShipStation API Secret**. Then install **ShipStation by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ShipStation MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ShipStation API Key** and **ShipStation API Secret**. See [Before you connect](https://usefulapi.io/shipstation/#setup) for where to find them.

### Do I put my ShipStation key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShipStation API Key** and **ShipStation API Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ShipStation credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ShipStation API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ShipStation.

### Can the AI change my ShipStation data?

Yes, if you approve it. 6 of the 27 ShipStation tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shipstation_usage_status` is free). They do not change the limits of the ShipStation API, which still apply. Each subscription covers this ShipStation server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shipstation_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shipstation_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shipstation_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ShipStation tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shipstation_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ShipStation MCP server page](https://usefulapi.io/shipstation/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
