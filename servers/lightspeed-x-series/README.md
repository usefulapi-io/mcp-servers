# Lightspeed Retail (X-Series) MCP server

> Read Lightspeed X-Series products, stock, sales, customers, stock orders; one-call sales reports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lightspeed Retail (X-Series)).

- Server URL: https://lightspeed-x-series.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lightspeed-x-series/

## Connect Lightspeed Retail (X-Series) to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lightspeed Retail (X-Series) by UsefulAPI, URL https://lightspeed-x-series.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lightspeed%20Retail%20(X-Series)%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flightspeed-x-series.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lightspeed-x-series https://lightspeed-x-series.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lightspeed-x-series@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lightspeed Retail (X-Series) by UsefulAPI' https://lightspeed-x-series.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lightspeed-x-series --url https://lightspeed-x-series.usefulapi.io/mcp`, then `codex mcp login lightspeed-x-series`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lightspeed Retail (X-Series) by UsefulAPI, URL https://lightspeed-x-series.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lightspeed Retail (X-Series) by UsefulAPI, URL https://lightspeed-x-series.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lightspeed-x-series.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Lightspeed Retail (X-Series) account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your products, stock levels, sales, customers, suppliers, stock orders, outlets, registers and staff, and can create and update customers, set product prices and set stock levels when you ask it to. You can remove its access any time in your Lightspeed Retail back office.

## Example requests

- What were my total sales yesterday, by outlet and payment type?
- Which products are below their reorder point at my main outlet?
- Show the supplier stock orders that have not arrived yet.
- Find the customer jane@example.com and add a note to her record.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per store account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per store account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per store account, 1,000,000 tool calls / month

Each paid plan covers this Lightspeed Retail (X-Series) server only.

## Tools (34)

### Read only (26)

- `lightspeedxseries_get_retailer`: Get retailer. The connected store: id, name, domain prefix, store URL, country, currency, time zone, tax-exclusive setting, loyalty and gift-card settings. Good first call (use the time zone to turn a local day into UTC for sales searches).
- `lightspeedxseries_list_outlets`: List outlets. List the store's outlets (locations): id, name, address, currency, time zone, default tax. Use the outlet id to filter sales, stock and stock orders. Paginate with next\_after.
- `lightspeedxseries_get_outlet`: Get outlet. One outlet by id.
- `lightspeedxseries_list_registers`: List registers. List registers (tills): id, name, outlet\_id, is\_open, open/close times and invoice numbering. Paginate with next\_after.
- `lightspeedxseries_get_register_payments_summary`: Get register payments summary. Payment totals by payment type for one register since it was opened (the end-of-day / cash-up view).
- `lightspeedxseries_list_taxes`: List taxes. List tax groups and their rates (id, name, is\_default, rates). The vendor returns the whole list in one reply (no cursor).
- `lightspeedxseries_list_users`: List users. List the store's users (staff): id, username, display name, email, account type (cashier, manager, admin), enabled flag, restricted outlets. Paginate with next\_after.
- `lightspeedxseries_get_user_sale_totals`: Get user sale totals. Sales totals for one staff user, as the vendor computes them (no date filter; use sales\_summary for a period).
- `lightspeedxseries_list_products`: List products. List products (variants) in the catalog: id, family\_id, sku, variant\_name, prices (price\_excluding\_tax / price\_including\_tax), active flags, codes, suppliers, version. The product NAME lives on the product family: add includes=\["families"\] to get it. Paginate with next\_after (stop when data is empty). With sku set, only that SKU is looked up and the other filters are ignored. For text/brand/supplier filters use search\_products; for stock use get\_inventory\_levels.
- `lightspeedxseries_get_product`: Get product. One product (variant) by id, with its prices, codes, suppliers and outlet taxes.
- `lightspeedxseries_search_products`: Search products. Filter products by SKU, brand, supplier, tag, product type or variant parent. Uses offset paging: pass next\_offset to continue (null = last page).
- `lightspeedxseries_get_inventory_levels`: Get inventory levels. Stock on hand per product per outlet: product\_id, location\_id (= outlet id), current\_inventory\_level, reorder threshold/amount, quantity\_to\_procure, average cost, total cost, supplier. Filter by outlet\_ids, product\_ids (or root\_product\_ids for variant families), supplier\_ids; to\_be\_procured\_only keeps products with a positive quantity\_to\_procure (the vendor's re-order suggestion, which accounts for open orders); for a plain below-reorder-point list, compare current\_inventory\_level with reorder\_threshold yourself. Offset paging: pass next\_offset to continue (null = last page). Read-only even though the vendor takes the filter as a POST body.
- `lightspeedxseries_list_brands`: List brands. List product brands (id, name). Paginate with next\_after.
- `lightspeedxseries_list_tags`: List tags. List product tags (id, name). Paginate with next\_after.
- `lightspeedxseries_list_suppliers`: List suppliers. List suppliers: id, name, default markup and contact details. Paginate with next\_after.
- `lightspeedxseries_list_consignments`: List stock orders (consignments). List consignments: supplier stock orders (type SUPPLIER), transfers between outlets (OUTLET), stocktakes (STOCKTAKE) and returns (RETURN), with status (OPEN, SENT, DISPATCHED, RECEIVED, STOCKTAKE\_\*, CLOSED, CANCELLED), outlet, supplier, due and received dates, totals. Paginate with next\_after.
- `lightspeedxseries_get_consignment`: Get consignment. One consignment (stock order, transfer, stocktake or return) by id.
- `lightspeedxseries_list_consignment_products`: List consignment products. The product lines of one consignment: product\_id, SKU, ordered count, received quantity, cost. Paginate with next\_after (stop when data is empty).
- `lightspeedxseries_list_sales`: List sales (change feed). Sales in version order, oldest changes first: the way to sync everything that changed. It has NO date filter: for a period use search\_sales or sales\_summary. Each sale: id, date, invoice\_number, state, customer\_id, source (outlet, register, user), payments, line\_items, totals. Paginate with next\_after (stop when data is empty).
- `lightspeedxseries_get_sale`: Get sale. One sale by id with its line items, payments, taxes and totals.
- `lightspeedxseries_search_sales`: Search sales. Find sales by date range (UTC), state, outlet, register, user, customer, payment type, product or invoice number. Uses offset paging: pass next\_offset to continue (null = last page). Replies can be large: for totals over a period use sales\_summary instead of paging through this.
- `lightspeedxseries_sales_summary`: Sales summary (totals for a period). Totals for a period computed here from up to max\_pages x page\_size sales, so a report needs ONE tool call instead of dozens: sale count and net / tax / gross (tax-inclusive) totals, plus breakdowns by state, UTC day, outlet and payment type name, and the top products by quantity. By default only closed sales are counted (states containing 'closed'); set counted\_states to change that. Dates are UTC (convert local days with the retailer's time zone). If the reply says truncated, call again with offset = next\_offset and add the figures up. Uses GET /search?type=sales. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `lightspeedxseries_list_customers`: List customers. List customers in version order: id, customer\_code, name, email, phone, balance, loyalty\_balance, year\_to\_date, customer group. To find one by name or email use search\_customers. Paginate with next\_after (stop when data is empty).
- `lightspeedxseries_search_customers`: Search customers. Find customers by email, first name, last name, company name, phone, mobile or customer code. Uses offset paging: pass next\_offset to continue (null = last page).
- `lightspeedxseries_get_customer`: Get customer. One customer by id: contact details, addresses, customer group, balance, loyalty balance, year-to-date spend.
- `lightspeedxseries_list_customer_groups`: List customer groups. List customer groups (id, name). Use the id as customer\_group\_id when creating or updating a customer. Paginate with next\_after.

### Changes data (4)

- `lightspeedxseries_create_customer`: Create customer. WRITE: create a new customer. Give at least a first name, last name or company name. Check search\_customers first so you do not create a duplicate.
- `lightspeedxseries_update_customer`: Update customer. WRITE: change fields of an existing customer. Only the fields you pass change: the tool first reads the customer and sends the vendor its full record with your changes applied (the vendor's update is a full PUT). Cannot delete a customer or change balances. Lightspeed offers no partial update for customers, so a change made by someone else in the moments between the tool's read and its write can be overwritten.
- `lightspeedxseries_update_product_prices`: Update product prices. WRITE: set the selling price of one product (variant). Pass price\_excluding\_tax or price\_including\_tax as a decimal string such as "24.99" (set one; the store's tax setting decides which the till uses). Nothing else on the product changes. Read the product first and confirm the new price with the user.
- `lightspeedxseries_set_product_stock`: Set product stock and reorder levels. WRITE: set the stock on hand (current\_amount) and/or the reorder point and reorder amount of ONE product at ONE outlet. current\_amount is the NEW TOTAL on hand, not a change: it overwrites the count, so sales made since you last read it are lost from the count. Read get\_inventory\_levels first and confirm the number with the user. Other outlets and all other product fields stay as they are. PATCH /products/{product\_id} (outlet\_inventories).

### Your UsefulAPI plan (4)

- `lightspeedxseries_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lightspeedxseries_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lightspeed Retail (X-Series) tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lightspeedxseries_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lightspeed Retail (X-Series) (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lightspeedxseries_cancel_subscription`: Cancel the paid plan. Cancel every paid Lightspeed Retail (X-Series) subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lightspeedxseries\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lightspeed Retail (X-Series) in Claude or ChatGPT?

Check sales totals and the till's payment totals. Find a sale by date, customer or invoice number. Check stock on hand and reorder levels. Track supplier stock orders and transfers. Look up, add or update a customer. Change a product's price, stock count or reorder level. See [what you can do](https://usefulapi.io/lightspeed-x-series/#uses) for the details.

### Is this an official Lightspeed Retail (X-Series) product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lightspeed Retail (X-Series). The server calls the Lightspeed Retail (X-Series) API with your own Lightspeed Retail (X-Series) access, so it sees only the data that your account can see.

### How do I connect Lightspeed Retail (X-Series) to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lightspeed Retail (X-Series) by UsefulAPI** and the URL `https://lightspeed-x-series.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Lightspeed Retail (X-Series)** login page: sign in and approve the access. Then turn on **Lightspeed Retail (X-Series) by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lightspeed-x-series https://lightspeed-x-series.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lightspeed-x-series/#connect).

### How do I connect Lightspeed Retail (X-Series) to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lightspeed Retail (X-Series) by UsefulAPI** and the URL `https://lightspeed-x-series.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Lightspeed Retail (X-Series)** login page: sign in and approve the access. Then install **Lightspeed Retail (X-Series) by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lightspeed Retail (X-Series) MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Lightspeed Retail (X-Series) account. You sign in to Lightspeed Retail (X-Series) and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Lightspeed Retail (X-Series) account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lightspeed Retail (X-Series) credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lightspeed Retail (X-Series) API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Lightspeed Retail (X-Series) at any time.

### Can the AI change my Lightspeed Retail (X-Series) data?

Yes, if you approve it. 4 of the 30 Lightspeed Retail (X-Series) tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lightspeedxseries_usage_status` is free). They do not change the limits of the Lightspeed Retail (X-Series) API, which still apply. Each subscription covers this Lightspeed Retail (X-Series) server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lightspeedxseries_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lightspeedxseries_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lightspeedxseries_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lightspeed Retail (X-Series) tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lightspeedxseries_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lightspeed Retail (X-Series) MCP server page](https://usefulapi.io/lightspeed-x-series/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
