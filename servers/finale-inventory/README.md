# Finale Inventory MCP server

> Read Finale Inventory products, stock, orders and shipments; create draft purchase orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Finale Inventory).

- Server URL: https://finale-inventory.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/finale-inventory/

## Connect Finale Inventory to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Finale Inventory by UsefulAPI, URL https://finale-inventory.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Finale%20Inventory%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffinale-inventory.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http finale-inventory https://finale-inventory.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install finale-inventory@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Finale Inventory by UsefulAPI' https://finale-inventory.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add finale-inventory --url https://finale-inventory.usefulapi.io/mcp`, then `codex mcp login finale-inventory`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Finale Inventory by UsefulAPI, URL https://finale-inventory.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Finale Inventory by UsefulAPI, URL https://finale-inventory.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://finale-inventory.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Finale account**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The account is the part after `app.finaleinventory.com/` in your Finale address. Create the key in Finale: gear icon → **Application settings → Users → API keys** (you need the Manage users and permissions permission) and copy the secret right away, it is shown only once. Finale keys have full access to the account, and direct API use depends on your Finale subscription tier. Your key is used only to call the Finale API on your behalf; it is never shown to anyone.

## Example requests

- How much stock do we have of SKU WIDGET-01 across locations?
- Which purchase orders are open with our suppliers?
- Show sales orders updated this week with their dates and totals.
- List recent stock adjustments from our physical counts.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Finale Inventory server only.

## Tools (20)

### Read only (13)

- `finale_list_facilities`: List locations (facilities). List Finale locations and sublocations: facilityName, facilityUrl (use it in other tools), parentFacilityUrl (set for sublocations), status.
- `finale_list_products`: List products. List products (SKUs): productId, internalName, status, productUrl, manufacturer, UPC, packing. Optional exact filters on productId and status. Collections come back ordered by lastUpdatedDate; for large catalogs narrow with updated\_since or page with next\_updated\_since.
- `finale_get_product`: Get a product. One product in full: ids, description, UPC/ASIN, dimensions and weight, cost, supplier list, reorder guidelines, price list, custom fields. GET /{account}/api/product/{id} (falls back to a productId filter when the resource URL differs).
- `finale_list_orders`: List orders (sales and purchase). List orders without their line items: orderId, type (SALES\_ORDER or PURCHASE\_ORDER), status (ORDER\_CREATED, ORDER\_LOCKED = committed, ORDER\_COMPLETED, ORDER\_CANCELLED), dates, origin/destination facility, reference number, total. Get the items with finale\_get\_order. For a large order history always pass updated\_since (Finale cuts unfiltered collections at 120,000 rows before applying other filters).
- `finale_get_order`: Get an order. One order in full: header, line items (productUrl, quantity, unitPrice), roles (customer or supplier), adjustments, shipment and invoice URLs, notes.
- `finale_list_shipments`: List shipments. List shipments (sales shipments, purchase receipts, transfers): shipmentId, type, status (for example SHIPMENT\_INPUT, SHIPMENT\_PACKED, SHIPMENT\_SHIPPED), order, origin/destination, dates, tracking code.
- `finale_get_shipment`: Get a shipment. One shipment in full, including its shipment items (product, facility, quantity), packages and transfers.
- `finale_list_parties`: List customers and suppliers. List party groups (customers, suppliers, carriers): partyId (derived from partyUrl; use it as supplier\_party\_id when drafting a purchase order), name (description), type, roles, status.
- `finale_list_inventory_items`: List stock entries. Current stock as Finale stores it: one entry per product, location, lot and order with quantityOnHand, quantityOnOrder (committed purchase orders) and quantityReserved (committed sales orders). The inventoryitem collection has no server-side filter, so the WHOLE collection is downloaded (one collection read of the 300 per hour; can be large on big accounts) and filtered here: pass product\_id or facility\_url. Returns one page of entries (limit, default 25): when next\_offset is set, pass it as offset to read the next page. For per-product totals use finale\_get\_product\_stock.
- `finale_get_product_stock`: Get stock levels of a product. Stock of one product summed over Finale's stock entries: totals for quantityOnHand, quantityOnOrder and quantityReserved, and the same per location/sublocation. Downloads the WHOLE inventoryitem collection (Finale offers no filter; large on big accounts), so it counts as one collection read of the 300 per hour: avoid calling it in a loop.
- `finale_list_inventory_transfers`: List stock transfers. List stock transfers between locations: product, from/to facility, quantity, lot, send and receive dates.
- `finale_list_stock_changes`: List stock changes (inventory variances). List stock changes (physical counts and adjustments already recorded in Finale): id, type, date, status, location, comments. Read-only history.
- `finale_list_invoices`: List invoices. List invoices (sales and purchase): invoiceId, invoiceIdUser, type (invoiceTypeId), status, invoiceUrl, primaryOrderUrl (the order it bills), invoice date, reference number. Line items (invoiceItemList) only when named in fields. Read-only.

### Changes data (3)

- `finale_create_draft_purchase_order`: Create a draft purchase order (WRITE). WRITE. Creates a purchase order for a supplier in status ORDER\_CREATED, i.e. an editable draft. It is NOT locked (committed), received, completed or emailed, no stock changes and no money moves: review and commit it in Finale. Products are looked up first (one single read each; products whose resource URL differs from the SKU cost collection reads, bounded to 3 or one full product-list read), then ONE POST creates the order; the call is never retried, so check finale\_list\_orders before repeating it after an error.
- `finale_create_sales_order`: Create a sales order (WRITE). WRITE. Creates a sales order for a customer. By default it stays a draft (ORDER\_CREATED, editable in Finale). With commit: true the tool then commits it through the lock action Finale returns (ORDER\_LOCKED: the order can no longer be edited until unlocked in Finale, and Finale reserves stock for it); nothing is shipped, invoiced or completed. Products are looked up first (up to 20 lines: one single read each; more lines: ONE read of the whole product list), then ONE POST creates the order. The call is never retried. order\_id is required and must be unique, so repeating a call with the same order\_id never creates a second order (Finale refuses the duplicate id); after an unclear error check finale\_get\_order with that id. POST /{account}/api/order/, then POST {actionUrlLock}.
- `finale_receive_purchase_order`: Receive a purchase order (WRITE, changes stock). WRITE, CHANGES STOCK. Records goods received against a COMMITTED purchase order (ORDER\_LOCKED): creates a purchase receipt (PURCHASE\_SHIPMENT) with the received lines and sublocations, then receives it through the receive action Finale returns, which adds the quantities to stock at the order's cost (status SHIPMENT\_DELIVERED = Received). Partial receipts are fine. Checks first, and changes nothing when one fails: the order is a committed purchase order; every product is a line on it; every facility\_url is a sublocation of this account; each quantity is at most the ordered quantity minus what earlier received receipts of this order already received (order lines with a packing such as cases are refused: receive those in Finale). With receive: false the receipt is created but NOT received (editable in Finale, no stock change). The call is never retried. receipt\_id is required: when the order already has a (not cancelled) receipt with that name, the tool refuses, so repeating a call is safe. Two DIFFERENT calls for the same order at the same moment are not coordinated: do not run them in parallel. Reads: the order, its existing receipts (at most 25), the location list and the products; then POST /{account}/api/shipment/ and POST {actionUrlReceive}.

### Your UsefulAPI plan (4)

- `finale_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `finale_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Finale Inventory tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `finale_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Finale Inventory (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `finale_cancel_subscription`: Cancel the paid plan. Cancel every paid Finale Inventory subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run finale\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Finale Inventory in Claude or ChatGPT?

Check stock of a product across locations. Review open purchase and sales orders. Follow shipments and stock transfers. Look at products, suppliers and past stock counts. Prepare a draft purchase order for a supplier. See [what you can do](https://usefulapi.io/finale-inventory/#uses) for the details.

### Is this an official Finale Inventory product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Finale Inventory. The server calls the Finale Inventory API with your own Finale Inventory access, so it sees only the data that your account can see.

### How do I connect Finale Inventory to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Finale Inventory by UsefulAPI** and the URL `https://finale-inventory.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Finale account**, **API key** and **API secret**. Then turn on **Finale Inventory by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http finale-inventory https://finale-inventory.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/finale-inventory/#connect).

### How do I connect Finale Inventory to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Finale Inventory by UsefulAPI** and the URL `https://finale-inventory.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Finale account**, **API key** and **API secret**. Then install **Finale Inventory by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Finale Inventory MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Finale account**, **API key** and **API secret**. See [Before you connect](https://usefulapi.io/finale-inventory/#setup) for where to find them.

### Do I put my Finale Inventory key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Finale account**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Finale Inventory credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Finale Inventory API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Finale Inventory.

### Can the AI change my Finale Inventory data?

Yes, if you approve it. 3 of the 16 Finale Inventory tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`finale_usage_status` is free). They do not change the limits of the Finale Inventory API, which still apply. Each subscription covers this Finale Inventory server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `finale_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `finale_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `finale_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Finale Inventory tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `finale_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Finale Inventory MCP server page](https://usefulapi.io/finale-inventory/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
