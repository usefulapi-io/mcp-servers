# Lightspeed Retail (R-Series) MCP server

> Read Lightspeed R-Series items, stock, sales, customers and POs; create customers and set stock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lightspeed Retail (R-Series)).

- Server URL: https://lightspeed-r-series.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lightspeed-r-series/

## Connect Lightspeed Retail (R-Series) to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lightspeed Retail (R-Series) by UsefulAPI, URL https://lightspeed-r-series.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lightspeed%20Retail%20(R-Series)%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flightspeed-r-series.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lightspeed-r-series https://lightspeed-r-series.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lightspeed-r-series@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lightspeed Retail (R-Series) by UsefulAPI' https://lightspeed-r-series.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lightspeed-r-series --url https://lightspeed-r-series.usefulapi.io/mcp`, then `codex mcp login lightspeed-r-series`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lightspeed Retail (R-Series) by UsefulAPI, URL https://lightspeed-r-series.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lightspeed Retail (R-Series) by UsefulAPI, URL https://lightspeed-r-series.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lightspeed-r-series.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Lightspeed Retail (R-Series) account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your items, stock levels, sales, customers, vendors, purchase orders and employees, and can create customers, edit customers, work orders and items, and set stock levels when you ask it to. It can do only what the Lightspeed employee who signs in is allowed to do. You can revoke access any time from your Lightspeed Retail account settings.

## Example requests

- Which items are low on stock at my main store?
- What were my total sales yesterday across all of my stores?
- Show the purchase orders still waiting to arrive from our vendors.
- Look up the customer Jane Smith and show her contact details.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per store account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per store account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per store account, 1,000,000 tool calls / month

Each paid plan covers this Lightspeed Retail (R-Series) server only.

## Tools (38)

### Read only (26)

- `lightspeedrseries_get_account`: Get account. The connected Lightspeed Retail (R-Series) account: id, name, status, employee count/limit, default and purchasing currencies. Good first call.
- `lightspeedrseries_list_shops`: List shops. List the account's shops (store locations): shopID, name, time zone, archived flag. Use shopID to filter sales, inventory and purchase orders.
- `lightspeedrseries_list_items`: List items. Search the product catalog. Each item has itemID, description, SKUs (systemSku, customSku, upc, ean, manufacturerSku), defaultCost, categoryID and its Prices (price levels). Set include\_stock to add per-shop quantities (ItemShops; shopID 0 = all shops). Paginate with next\_url.
- `lightspeedrseries_get_item`: Get an item. One item by itemID with its prices, per-shop stock (ItemShops), category and other related records. For several items, call lightspeedrseries\_list\_items with item\_ids (up to 100 per call) instead: Lightspeed allows about 5 requests per second per account.
- `lightspeedrseries_list_inventory`: List inventory levels. Stock levels per item per shop (ItemShop records): qoh (quantity on hand), sellable, backorder, reorderPoint, reorderLevel, costs and values. shopID 0 is the all-shops summary. Paginate with next\_url.
- `lightspeedrseries_list_inventory_log`: List inventory history. Inventory change history (InventoryLog, read-only): one record per stock change with itemID, shopID, qohChange (+ received, - removed), costChange (the item's new unit cost after the change), reason (e.g. ManualQuantityAdjustment, ItemImport, AddInventoryForCount, RemoveForTransaction; the vendor's list is not exhaustive), createTime, employeeID, automated, and the source record when there is one: orderID (purchase order), saleID, transferID, inventoryCountID, vendorReturnID, itemImportID (0 = none). For receiving history use received\_only with a created\_from/created\_to range: stock received directly on items shows as a manual adjustment with orderID 0. There is no vendor field: a PO-based receipt gives the vendor via lightspeedrseries\_get\_purchase\_order. Newest first by default.
- `lightspeedrseries_list_categories`: List categories. Item categories (hierarchical): categoryID, name, fullPathName, parentID, nodeDepth.
- `lightspeedrseries_list_sales`: List sales. Sales history: saleID, completed/voided flags, completeTime, totals (calcSubtotal, calcTax1/2, total, balance), customerID, employeeID, shopID, registerID. Filter by a date range on completeTime (default) or timeStamp, shop, customer, employee. Set include\_lines for SaleLines (items sold). Paginate with next\_url.
- `lightspeedrseries_get_sale`: Get a sale. One sale by saleID with its line items (SaleLines with Item), payments (SalePayments with PaymentType) and customer.
- `lightspeedrseries_inventory_health_report`: Inventory health: dead stock and reorder list. Dead stock and a reorder list, computed here in ONE call from the completed, non-voided sales of the last `days` days and the stock on hand (one shop, or all shops together): dead\_stock = items with stock and no unit sold in the window, largest stock value first (qoh x average cost, else default cost); reorder = items that sold and have fewer than target\_days of stock left at that sales speed (or are at or below their reorder point), fewest days first, with units sold, units per day, days of cover and a suggested order quantity (enough for target\_days). Totals: stocked items, stock value, dead stock value and share; items without a cost count in items\_without\_cost (their stock value is not known). Reads at most 3,000 sales and 3,000 stock rows; complete is false when there were more or Lightspeed rate limited the reads. GET Sale.json (SaleLines), ItemShop.json, Item.json. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `lightspeedrseries_sales_by_category`: Sales by category report. Server-side sales-by-category report for a date range on completeTime: per item category the quantity, net revenue excluding tax (after discounts, refunds subtracted), cost of goods sold, gross profit and gross margin %, plus totals. Counts completed, non-voided sales only. Reads up to max\_pages pages of 100 sales in one call and stops starting new pages after about 25 seconds (each page takes Lightspeed a few seconds); if the range has more, complete is false: call again with the same arguments plus resume\_token, and that result holds the totals for the whole range so far. A date without a time covers the whole day; times are UTC unless an offset is given. Uses GET Sale.json with SaleLines and SaleLines.Item, and Category.json for names. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `lightspeedrseries_list_workorders`: List work orders. Service / repair work orders: workorderID (the work order number), timeIn (received), etaOut (due date), workorderStatusID with the WorkorderStatus name, shopID, customerID with the Customer, employeeID, note, internalNote, hookIn/hookOut, warranty, saleID. Filter by due date (etaOut range), received date (timeIn range), status ids (from lightspeedrseries\_list\_workorder\_statuses), shop, customer and employee. For work due today pass due\_from and due\_to as today's date. A date without a time covers the whole day; times are UTC unless an offset is given (e.g. 2026-11-24T00:00:00-05:00). Paginate with next\_url.
- `lightspeedrseries_list_workorder_statuses`: List work order statuses. The account's work order statuses: workorderStatusID, name, sortOrder, systemValue (open, estimate, waiting, finished, paid for the built-in ones). Use the ids to filter lightspeedrseries\_list\_workorders.
- `lightspeedrseries_list_customers`: List customers. Search customers by name, company or email: customerID, firstName, lastName, company, customerTypeID, createTime. Email search loads the Contact relation (emails, phones, addresses). Paginate with next\_url.
- `lightspeedrseries_get_customer`: Get a customer. One customer by customerID with Contact (emails, phones, addresses), customer type and notes.
- `lightspeedrseries_list_vendors`: List vendors. Suppliers: vendorID, name, accountNumber, archived.
- `lightspeedrseries_list_purchase_orders`: List purchase orders. Purchase orders to vendors: orderID, vendorID, shopID, orderedDate, arrivalDate, receivedDate, complete, totalQuantity, shipCost.
- `lightspeedrseries_get_purchase_order`: Get a purchase order. One purchase order by orderID with its lines (OrderLines: itemID, quantity, numReceived, price), vendor and shop.
- `lightspeedrseries_list_employees`: List employees. Employees: employeeID, firstName, lastName, lockOut, archived, employeeRoleID, limitToShopID. Use employeeID to filter sales.
- `lightspeedrseries_list_quotes`: List quotes. Saved quotes (uncompleted sales kept for a customer): quoteID, issueDate, notes, archived, employeeID, saleID (the sale that holds the quote now). Use lightspeedrseries\_get\_quote for one. Paginate with next\_url.
- `lightspeedrseries_get_quote`: Get a quote. One quote by quoteID: issueDate, notes, archived, employeeID, saleID.
- `lightspeedrseries_list_employee_hours`: List employee hours. Time clock entries: employeeHoursID, checkIn, checkOut, employeeID, shopID. Filter by clock-in date range, employee or shop. A bare end date covers that whole day; times are UTC unless an offset is given. Paginate with next\_url.
- `lightspeedrseries_list_registers`: List registers. Cash registers (points of sale): registerID, name, shopID, open (true when open), openTime, openEmployeeID, tipEnabled, cfdType. Filter by shop.
- `lightspeedrseries_list_payment_types`: List payment types. Payment methods (Cash, Credit Card, Gift Card, Credit Account, and the account's own): paymentTypeID, name, type, requireCustomer, archived, refundAsPaymentTypeID.
- `lightspeedrseries_get_credit_account`: Get a credit account. One credit account or gift card: name, balance (positive = owed by the customer, negative = a deposit), customerID, giftCard, archived, description. The gift card code shows only its last 4 characters. Read only.
- `lightspeedrseries_accounting_report`: Accounting report by day. Lightspeed's daily accounting totals for a date range, for an export to an accounting package: taxes\_by\_day (tax per tax category and shop), payments\_by\_day (amount per payment type and shop), tax\_class\_sales\_by\_day (sales per tax class and shop, with FIFO and average cost). Read only. Dates are YYYY-MM-DD. For the next page, call again with the same report and the next\_url value from the last call.

### Changes data (8)

- `lightspeedrseries_create_customer`: Create a customer. Create a new customer, optionally with a primary email and one phone number (stored in the customer's Contact). Give at least a first name, last name or company. Returns the new customer with its customerID.
- `lightspeedrseries_create_item`: Create a catalog item. Create one item in the retail catalog, in one request: description, SKUs, UPC/EAN, default cost, default price, category, tags and the starting stock in one shop. Check first that it does not exist (lightspeedrseries\_list\_items; for many rows from a spreadsheet use custom\_skus or upcs to check up to 100 at once). Each call creates a new item, so a repeat makes a duplicate.
- `lightspeedrseries_create_workorder`: Create a service work order. Open one service work order for an existing customer at a retail location. Confirm the customer, location and service note with the user before creating it.
- `lightspeedrseries_update_item`: Update an item. Change fields of an existing item: description, default cost, default price, SKUs, category. Only the fields you pass are changed; a new default price keeps the other price levels (such as MSRP). Stock and tags are not changed here (use lightspeedrseries\_update\_stock and lightspeedrseries\_update\_item\_tags).
- `lightspeedrseries_update_item_tags`: Add or remove item tags. Add tags to and/or remove tags from ONE item, keeping its other tags. Lightspeed replaces an item's whole tag set on every write, so this tool reads the current tags first and writes the full new list. Lightspeed stores names lowercase with only a-z, 0-9, - and \_ ("Summer Sale" is stored as summersale); names are compared in that form. A tag that is already there, or a tag to remove that the item does not have, is reported, not an error. For many items, call it once per item. To delete a tag from every item use Lightspeed itself. GET then PUT /Account/{accountID}/Item/{itemID}.json (Tags).
- `lightspeedrseries_update_stock`: Set stock level. CHANGES STOCK COUNTS: sets (does not add to) the quantity on hand of one item in one shop to `qoh`, by updating the item's ItemShop record. Use for correcting a few items; for many items use an inventory count in Lightspeed. Identify the shop by shop\_id, or by item\_shop\_id from lightspeedrseries\_get\_item's ItemShops. Not for shopID 0 (the all-shops summary). PUT /Account/{accountID}/Item/{itemID}.json with ItemShops.
- `lightspeedrseries_update_customer`: Update a customer. WRITE: change a customer's first name, last name, company, title, VAT number or company registration number. Only the fields you pass change. Contact details (emails, phones, addresses), discount, customer type, tax category and credit account are not changed here. Ask the user before changing a customer.
- `lightspeedrseries_update_workorder`: Update a work order. WRITE: change a work order's status, note, internal note, due date (eta\_out) or employee in charge. Only the fields you pass change; a note you pass replaces the old note. Get status ids from lightspeedrseries\_list\_workorder\_statuses. Ask the user before changing a work order.

### Your UsefulAPI plan (4)

- `lightspeedrseries_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lightspeedrseries_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lightspeed Retail (R-Series) tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lightspeedrseries_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lightspeed Retail (R-Series) (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lightspeedrseries_cancel_subscription`: Cancel the paid plan. Cancel every paid Lightspeed Retail (R-Series) subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lightspeedrseries\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lightspeed Retail (R-Series) in Claude or ChatGPT?

Find items that are low on stock. Sum up sales for a day or period. Track purchase orders from vendors. Look up or add a customer. Correct item details and stock counts. See [what you can do](https://usefulapi.io/lightspeed-r-series/#uses) for the details.

### Is this an official Lightspeed Retail (R-Series) product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lightspeed Retail (R-Series). The server calls the Lightspeed Retail (R-Series) API with your own Lightspeed Retail (R-Series) access, so it sees only the data that your account can see.

### How do I connect Lightspeed Retail (R-Series) to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lightspeed Retail (R-Series) by UsefulAPI** and the URL `https://lightspeed-r-series.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Lightspeed Retail (R-Series)** login page: sign in and approve the access. Then turn on **Lightspeed Retail (R-Series) by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lightspeed-r-series https://lightspeed-r-series.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lightspeed-r-series/#connect).

### How do I connect Lightspeed Retail (R-Series) to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lightspeed Retail (R-Series) by UsefulAPI** and the URL `https://lightspeed-r-series.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Lightspeed Retail (R-Series)** login page: sign in and approve the access. Then install **Lightspeed Retail (R-Series) by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lightspeed Retail (R-Series) MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Lightspeed Retail (R-Series) account. You sign in to Lightspeed Retail (R-Series) and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Lightspeed Retail (R-Series) account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lightspeed Retail (R-Series) credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lightspeed Retail (R-Series) API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Lightspeed Retail (R-Series) at any time.

### Can the AI change my Lightspeed Retail (R-Series) data?

Yes, if you approve it. 8 of the 34 Lightspeed Retail (R-Series) tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lightspeedrseries_usage_status` is free). They do not change the limits of the Lightspeed Retail (R-Series) API, which still apply. Each subscription covers this Lightspeed Retail (R-Series) server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lightspeedrseries_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lightspeedrseries_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lightspeedrseries_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lightspeed Retail (R-Series) tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lightspeedrseries_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lightspeed Retail (R-Series) MCP server page](https://usefulapi.io/lightspeed-r-series/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
