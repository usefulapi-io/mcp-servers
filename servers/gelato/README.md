# Gelato MCP server

> Browse the Gelato catalog, prices, orders and shipping; quote, create draft orders and products. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gelato).

- Server URL: https://gelato.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gelato/

## Connect Gelato to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gelato by UsefulAPI, URL https://gelato.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gelato%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgelato.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gelato https://gelato.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gelato@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gelato by UsefulAPI' https://gelato.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gelato --url https://gelato.usefulapi.io/mcp`, then `codex mcp login gelato`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gelato by UsefulAPI, URL https://gelato.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gelato by UsefulAPI, URL https://gelato.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gelato.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gelato API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in the Gelato dashboard → **Developer → API Keys**. The key can create and cancel orders on your account. Your key is used only to call the Gelato API on your behalf; it is never shown to anyone.

## Example requests

- Which print products are available in the posters catalog?
- How much would it cost to produce 50 mugs, and what are the shipping options?
- Show my most recent orders and whether they have shipped.
- Are the products I sell in stock in the EU region?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Gelato server only.

## Tools (24)

### Read only (15)

- `gelato_list_catalogs`: List product catalogs. List Gelato's product catalogs (posters, cards, t-shirts, mugs, photo books, ...) with their catalogUid and title. Start here to find products. GET product.gelatoapis.com/v3/catalogs.
- `gelato_get_catalog`: Get catalog. One catalog with the attributes that define its products (e.g. PaperFormat, PaperType, ColorType) and each attribute's possible values. Use them as attribute\_filters in gelato\_search\_products.
- `gelato_search_products`: Search catalog products. List the products of a catalog, optionally filtered by attribute values, with each product's productUid, attributes, weight and dimensions, plus hit counts per attribute value.
- `gelato_get_product`: Get product. One catalog product by productUid: attributes, weight, supported and unsupported countries, whether it is printable or stockable, and valid page counts for multi-page products.
- `gelato_get_product_prices`: Get product prices. Gelato's production prices of a product for every quantity tier, optionally for one destination country and currency. page\_count is required for multi-page products. Shipping is not included (use gelato\_quote\_order).
- `gelato_get_cover_dimensions`: Get cover dimensions. Cover layout of a multi-page product (photo book, brochure) in millimetres: spine, front, back, bleed and wraparound areas, for designing the cover file.
- `gelato_check_stock`: Check stock availability. Stock status of stockable products per stock region (US-CA, EU, UK, OC, AS, SA, ROW): in-stock, out-of-stock-replenishable (with a replenishment date), out-of-stock, non-stockable or not-supported.
- `gelato_list_shipment_methods`: List shipment methods. Gelato's shipment methods (shipmentMethodUid, name, type normal/express/pallet, tracking, business/private, supported destination countries), optionally only those for one destination country. GET shipment.gelatoapis.com/v1/shipment-methods.
- `gelato_search_orders`: Search orders. Search orders and drafts, newest first: id, your reference ids, order type, fulfillment and financial status, channel, store, country, currency, totals and dates. Filter by status, type, country, channel, store, reference, date range or free text (recipient name or order reference).
- `gelato_fulfillment_report`: Fulfillment report. Order and spend report computed from Gelato orders (Gelato has no report endpoint): per day, week, month, country, channel or store, the orders, items, spend (totalInclVat, what Gelato charges, one currency), average order, and how many shipped, are in production, need action or were canceled. Also an attention list of open orders that need action (failed, on hold, not connected, pending approval) or are still in production at least stuck\_after\_days after they were placed. Drafts are left out. Spend follows the financial status: canceled, refunded and refused orders add nothing; partially refunded orders add their gross total. complete is false when a read stopped early or orders moved while it ran; counters show orders with missing fields. Reads POST /v4/orders:search (pages of 100 that overlap by 10, up to 100 pages for the period and 20 for open orders). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `gelato_get_order`: Get order. One order by Gelato order id (the id from gelato\_search\_orders, not a shop order number or your order reference): type (order/draft), fulfillment and financial status, items with their files and statuses, shipment with packages and tracking codes/URLs, shipping address, receipts and totals.
- `gelato_quote_order`: Quote order. Price an order before placing it: product prices and the available shipment methods (shipmentMethodUid, price, min/max delivery days and dates) per fulfillment facility, for a recipient address. Nothing is created or charged. Pass a returned shipmentMethodUid to gelato\_create\_order.
- `gelato_list_store_products`: List store products. Products of a connected e-commerce store (Shopify, Etsy, WooCommerce, ...) as Gelato knows them: id, title, status (created/publishing/publishing\_error/active), external id, variants with their productUid, preview images and dates. The store id is in the Gelato dashboard URL of the store and on its orders (storeId). GET ecommerce.gelatoapis.com/v1/stores/{storeId}/products.
- `gelato_get_store_product`: Get store product. One product of a connected store: title, description, status, variants (with productUid and external ids), options, preview and publishing state.
- `gelato_get_template`: Get template. A product template made in the Gelato dashboard: title, description, preview, and its variants (id, title, productUid; pass the variant id as template\_variant\_id) with their image placeholders (names to fill in gelato\_create\_product\_from\_template).

### Changes data (5)

- `gelato_create_order`: Create order (draft by default). Create an order. By default it is a DRAFT: nothing is produced or charged until it is submitted with gelato\_submit\_draft\_order (or in the dashboard). With order\_type "order" Gelato starts production and charges the account right away. Shipment: a shipmentMethodUid from gelato\_quote\_order, or "normal"/"standard"/"express"; omitted = the cheapest.
- `gelato_submit_draft_order`: Submit draft order. Convert a DRAFT order into a regular order: Gelato starts production and charges the account. Items stay as they are. Only drafts can be submitted. PATCH /v4/orders/{orderId} {"orderType":"order"}.
- `gelato_cancel_order`: Cancel order. Cancel an order before production. Gelato refuses (HTTP 409) once any item is printed or the order has shipped. This cannot be undone.
- `gelato_delete_draft_order`: Delete draft order. Permanently delete a DRAFT order (regular orders cannot be deleted; cancel them instead).
- `gelato_create_product_from_template`: Create store product from template. Create a product in a connected store from a template, with your own images in the template's placeholders. Gelato creates the product, then publishes variants and mockups in the background (track it with gelato\_get\_store\_product). Hidden in the online store unless visible\_in\_online\_store is true.

### Your UsefulAPI plan (4)

- `gelato_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gelato_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gelato tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gelato_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gelato (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gelato_cancel_subscription`: Cancel the paid plan. Cancel every paid Gelato subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gelato\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gelato in Claude or ChatGPT?

Browse the catalog and find a product. Price a product and quote shipping. Check stock by region. Track recent orders and shipments. Create, submit or delete drafts, or cancel orders. Create a store product from a template. See [what you can do](https://usefulapi.io/gelato/#uses) for the details.

### Is this an official Gelato product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gelato. The server calls the Gelato API with your own Gelato access, so it sees only the data that your account can see.

### How do I connect Gelato to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gelato by UsefulAPI** and the URL `https://gelato.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gelato API key**. Then turn on **Gelato by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gelato https://gelato.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gelato/#connect).

### How do I connect Gelato to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gelato by UsefulAPI** and the URL `https://gelato.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gelato API key**. Then install **Gelato by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gelato MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gelato API key**. See [Before you connect](https://usefulapi.io/gelato/#setup) for where to find it.

### Do I put my Gelato key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gelato API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gelato credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gelato API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gelato.

### Can the AI change my Gelato data?

Yes, if you approve it. 5 of the 20 Gelato tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gelato_usage_status` is free). They do not change the limits of the Gelato API, which still apply. Each subscription covers this Gelato server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gelato_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gelato_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gelato_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gelato tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gelato_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gelato MCP server page](https://usefulapi.io/gelato/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
