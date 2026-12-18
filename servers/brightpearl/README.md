# Brightpearl MCP server

> Search Brightpearl orders, products, stock, contacts and payments; add notes, update order status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Brightpearl).

- Server URL: https://brightpearl.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/brightpearl/

## Connect Brightpearl to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Brightpearl by UsefulAPI, URL https://brightpearl.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Brightpearl%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbrightpearl.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http brightpearl https://brightpearl.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install brightpearl@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Brightpearl by UsefulAPI' https://brightpearl.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add brightpearl --url https://brightpearl.usefulapi.io/mcp`, then `codex mcp login brightpearl`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Brightpearl by UsefulAPI, URL https://brightpearl.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Brightpearl by UsefulAPI, URL https://brightpearl.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://brightpearl.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account code**, **Data centre (first part of your Brightpearl address)**, **Private app reference**, **Token type** and **Private app token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Brightpearl open **App Store → Private Apps → Add Private App** (an account administrator with the settings permission). Choose a **staff app** (the token acts as one staff member and respects that member's permissions) or a system app (account token). Copy the app's **reference** and **token**. The account code and data centre are in your Brightpearl address: euw1.brightpearlapp.com/**mycompany**.login is data centre euw1, account mycompany. Your credentials are used only to call the Brightpearl API on your behalf; they are never shown to anyone.

## Example requests

- Which sales orders were placed yesterday and are still waiting to be shipped?
- How much stock of SKU ABC-123 do we have in each warehouse?
- Show the full details and notes of order 100182.
- Find the customer with the email anna@example.com and list their latest orders.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Brightpearl server only.

## Tools (29)

### Read only (22)

- `brightpearl_get_account_configuration`: Get account configuration. The Brightpearl account's configuration as key/value pairs: base currency, tax scheme, time zone, default and new-order status ids, nominal codes, weight unit, whether multiple warehouses are enabled.
- `brightpearl_search_orders`: Search orders. Search sales orders, sales credits, purchase orders and purchase credits. Every filter is optional and they combine (AND); each result row has orderId, orderTypeId, contactId, orderStatusId, orderStockStatusId, createdOn, updatedOn, customerRef, externalRef, warehouseId and more. Use brightpearl\_get\_orders for the full order. Order type ids: brightpearl\_list\_order\_types; status ids: brightpearl\_list\_order\_statuses.
- `brightpearl_get_orders`: Get orders. Full details of one or more orders by id: type, status, payment/stock/shipping status, dates, currency, totals, assignment, customer/supplier, billing and delivery parties, and the order rows (product, quantity, price, tax). Up to 50 ids.
- `brightpearl_get_order_notes`: Get order notes. All notes on one order (text, author contact id, date, whether it is public on the customer portal, the order status at the time).
- `brightpearl_list_order_statuses`: List order statuses. The account's order statuses (id, name, order type code SO/PO/SC/PC, sort order, disabled, visible to the customer, state such as draft). Use the ids to filter orders or to change an order's status.
- `brightpearl_list_order_types`: List order types. The four order types with their ids and codes (1 SO sales order, 2 PO purchase order, 3 SC sales credit, 4 PC purchase credit), for the order search.
- `brightpearl_search_products`: Search products. Search the product catalogue. Every filter is optional and they combine (AND); each result row has productId, productName, SKU, barcode, EAN, UPC, ISBN, MPN, stockTracked, createdOn, updatedOn, brightpearlCategoryCode, productGroupId, brandId, productTypeId, productStatus, primarySupplierId. Use brightpearl\_get\_products for full details.
- `brightpearl_get_products`: Get products. Full details of one or more products by id: identity (SKU, barcodes), brand, type, stock-tracking, weight and dimensions, tax code, sales-channel names/descriptions/categories, bundle composition, variations, per-warehouse reorder levels, supplier and status. Up to 50 ids.
- `brightpearl_get_product_prices`: Get product prices. Prices of products per price list: for each product and price list the currency, SKU and the quantity-break price map (e.g. {"1":"12","100":"11"}). Up to 50 product ids; optionally only some price lists (ids from brightpearl\_list\_price\_lists). GET /product-service/product-price/{product ids}/price-list/{price list ids}.
- `brightpearl_get_product_availability`: Get product stock availability. Stock availability of stock-tracked products: for each product the totals across all warehouses (inStock, onHand, allocated, inTransit) and the same per warehouse; optionally per location, with on-order quantities. Up to 50 product ids.
- `brightpearl_list_price_lists`: List price lists. The price lists (id, name, code, currency, SELL or BUY, gross or net). Id 0 is the cost price list.
- `brightpearl_search_brands`: Search brands. Search product brands by name; each row has brandId, brandName, createdOn, updatedOn.
- `brightpearl_search_categories`: Search product categories. Search Brightpearl product categories; each row has id, name, parentId, active, createdOn, updatedOn.
- `brightpearl_list_warehouses`: List warehouses. The warehouses (id, name, type, address id, click-and-collect settings, weekly operating hours). Use the ids for stock and order filters.
- `brightpearl_list_shipping_methods`: List shipping methods. The shipping methods (id, name, code, carrier, price breaks, countries).
- `brightpearl_search_goods_out_notes`: Search goods-out notes (shipments). Search goods-out notes, the pick/pack/ship records of sales orders; each row has goodsOutNoteId, printed, picked, packed, shipped, shippedOn, orderId, shippingMethodId, warehouseId, createdOn, releaseDate, transfer.
- `brightpearl_search_goods_in_notes`: Search goods-in notes (stock received). Search goods-in records (stock received against purchase orders, by batch and location); each row has purchaseOrderId, batchId, productId, locationId, price, currCode, receivedQuantity, onHand, createdDate, receivedDate, warehouseId.
- `brightpearl_search_contacts`: Search contacts. Search contacts (customers, suppliers and staff). Every filter is optional and they combine (AND); each result row has contactId, primaryEmail, firstName, lastName, companyName, isSupplier, isStaff, isCustomer, createdOn, updatedOn, lastOrderedOn and more. Use brightpearl\_get\_contacts for the full record.
- `brightpearl_get_contacts`: Get contacts. Full records of one or more contacts by id: name, emails, phones, status, supplier/staff flags, financial details (price list, tax code, credit limit and terms), assignment, organisation, tags, dates; optionally custom fields and the full postal addresses. Up to 50 ids.
- `brightpearl_search_customer_payments`: Search customer payments. Search payments received against sales orders; each row has paymentId, transactionRef, paymentMethodCode, paymentType, orderId, currencyCode, amountAuthorized, amountPaid, paymentDate, createdOn, journalId.
- `brightpearl_list_payment_methods`: List payment methods. The payment methods (name, code, active, bank accounts with currency and nominal code).
- `brightpearl_list_tax_codes`: List tax codes. The tax codes (id, code, description, rate).

### Changes data (3)

- `brightpearl_add_order_note`: Add order note. WRITE: add a note to an existing order. The note is private (staff only) unless is\_public is true, which makes it visible on the customer portal. Returns the new note id. Notes cannot be removed with this server.
- `brightpearl_update_order_status`: Update order status. WRITE: move an existing order to another status (ids from brightpearl\_list\_order\_statuses; the new status must exist, be visible and belong to this order's type). Brightpearl adds an order note on success, and status changes can trigger the account's alerts and automations. Moving a sales order to the account's 'cancelled' status removes its reservations and coupons and is refused while goods-out notes or payments exist.
- `brightpearl_add_contact_note`: Add contact note. WRITE: add a note to a contact's timeline (for example a record of correspondence). The note is private (staff only) unless is\_public is true, which makes it visible on the customer portal. Returns the new note id. Notes cannot be removed with this server.

### Your UsefulAPI plan (4)

- `brightpearl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `brightpearl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Brightpearl tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `brightpearl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Brightpearl (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `brightpearl_cancel_subscription`: Cancel the paid plan. Cancel every paid Brightpearl subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run brightpearl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Brightpearl in Claude or ChatGPT?

Find sales orders that still wait to be shipped. Check stock of a product in each warehouse. Look up a customer and their latest orders. Check payments and shipments of orders. Add a note or change the status of an order. See [what you can do](https://usefulapi.io/brightpearl/#uses) for the details.

### Is this an official Brightpearl product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Brightpearl. The server calls the Brightpearl API with your own Brightpearl access, so it sees only the data that your account can see.

### How do I connect Brightpearl to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Brightpearl by UsefulAPI** and the URL `https://brightpearl.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account code**, **Data centre (first part of your Brightpearl address)**, **Private app reference**, **Token type** and **Private app token**. Then turn on **Brightpearl by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http brightpearl https://brightpearl.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/brightpearl/#connect).

### How do I connect Brightpearl to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Brightpearl by UsefulAPI** and the URL `https://brightpearl.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account code**, **Data centre (first part of your Brightpearl address)**, **Private app reference**, **Token type** and **Private app token**. Then install **Brightpearl by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Brightpearl MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account code**, **Data centre (first part of your Brightpearl address)**, **Private app reference**, **Token type** and **Private app token**. See [Before you connect](https://usefulapi.io/brightpearl/#setup) for where to find them.

### Do I put my Brightpearl key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account code**, **Data centre (first part of your Brightpearl address)**, **Private app reference**, **Token type** and **Private app token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Brightpearl credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Brightpearl API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Brightpearl.

### Can the AI change my Brightpearl data?

Yes, if you approve it. 3 of the 25 Brightpearl tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`brightpearl_usage_status` is free). They do not change the limits of the Brightpearl API, which still apply. Each subscription covers this Brightpearl server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `brightpearl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `brightpearl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `brightpearl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Brightpearl tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `brightpearl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Brightpearl MCP server page](https://usefulapi.io/brightpearl/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
