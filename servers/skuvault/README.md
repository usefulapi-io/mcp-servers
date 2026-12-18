# SkuVault MCP server

> Products, inventory, sales, purchase orders and stock adjustments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SkuVault).

- Server URL: https://skuvault.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/skuvault/

## Connect SkuVault to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SkuVault by UsefulAPI, URL https://skuvault.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SkuVault%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fskuvault.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http skuvault https://skuvault.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install skuvault@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SkuVault by UsefulAPI' https://skuvault.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add skuvault --url https://skuvault.usefulapi.io/mcp`, then `codex mcp login skuvault`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SkuVault by UsefulAPI, URL https://skuvault.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SkuVault by UsefulAPI, URL https://skuvault.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://skuvault.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SkuVault tenant token** and **SkuVault user token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in SkuVault under **Admin → Integrations**, or request them with SkuVault's getTokens API call (your login email and password; this server never asks for your password). Use an enabled dedicated user with only the permissions this integration needs. Requested inventory, product, sales and purchase-order data passes to your chosen AI client and its LLM provider. When requested, three write tools add stock, remove stock or set the quantity at a warehouse location; these change inventory records. Disable that user to stop its API access, or revoke/regenerate its tokens using SkuVault's controls. Billing follows the tenant token: rotating only the user token keeps the identity; replacing the tenant token starts a new usage and billing identity.

## Example requests

- Which SKUs are below their reorder point?
- Show the sales that are ready to ship and what is in stock for them.
- Which purchase orders are still open, and from which suppliers?
- Where in the warehouse is SKU ABC-123 stored, and how many are available?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per SkuVault account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per SkuVault account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per SkuVault account, 1,000,000 tool calls / month

Each paid plan covers this SkuVault server only.

## Tools (26)

### Read only (19)

- `skuvault_list_warehouses`: List warehouses. List the regular warehouses (Id and Code). The numeric Id is what the stock tools and skuvault\_list\_transactions need. SkuVault throttles this call to 1 per minute.
- `skuvault_list_locations`: List locations. List the locations in enabled warehouses with warehouse, location code, parent location/container and total quantity. Heavy throttling (5/min).
- `skuvault_list_products`: List products. List products (not kits) with description, cost, prices, brand, supplier, classification, reorder point and quantities (on hand, available, pending, picked, incoming...). Filter by SKU or code, or by modification time. Alternate SKUs come back as separate rows (IsAlternateSKU) unless you filter. Heavy throttling (5/min).
- `skuvault_get_product`: Get product. One product (not a kit) by SKU or by code: details plus all quantities (on hand, available, pending, picked, incoming, in stock). Give exactly one of sku or code. Light throttling (20/min).
- `skuvault_list_kits`: List kits. List kits with their component lines, optional available quantity and cost. Needs a modified-time window (defaults to all time). The page size is not documented: keep following `next` until a page comes back empty. Heavy throttling (5/min).
- `skuvault_list_brands`: List brands. List the brands created in SkuVault (Name, IsEnabled), 1,000 per page. Heavy throttling (5/min).
- `skuvault_list_suppliers`: List suppliers. List the suppliers in the account (Name, IsEnabled), 10,000 per page. Heavy throttling (5/min).
- `skuvault_list_classifications`: List classifications. List product classifications and their named attributes, 1,000 per page. Heavy throttling (5/min).
- `skuvault_get_inventory_by_location`: Get inventory by location. Where each product is stored: per SKU (or code) the locations with warehouse code, quantity and whether the location is a reserve location. Filter by SKUs or by codes (not both). Heavy throttling (5/min).
- `skuvault_get_available_quantities`: Get available quantities. Sellable (available) quantity per SKU across all warehouses, with last-modified time. Use modified\_after to see only what changed. Heavy throttling (5/min).
- `skuvault_get_item_quantities`: Get item quantities. Product quantities per SKU: total on hand, available, held, pending and picked. Filter by product codes or modification time. Heavy throttling (5/min).
- `skuvault_get_warehouse_quantities`: Get warehouse quantities. SKUs and quantities held in one warehouse. Get the warehouse id from skuvault\_list\_warehouses. Heavy throttling (5/min).
- `skuvault_list_transactions`: List inventory transactions. Inventory transaction history (adds, removes, picks, creates) with user, SKU, quantity before/after, location, reason, note and the sale it belongs to. The date range may span at most 7 days. Filter by user email, warehouse id, type, reasons or sale id. Heavy throttling (5/min).
- `skuvault_list_sales`: List sales by status. List sales (orders) that are ReadyToShip (default) or Pending, or look up specific sales by order id (then status is ignored): items, kits, shipping and contact info, totals. Not paged by the vendor. Heavy throttling (5/min).
- `skuvault_list_sales_by_date`: List sales by date. Sales within a date range, by sale date or by last-modified date: items, kits, fulfillment/processed quantities, shipping, contact info and totals. The date range may span at most 7 days. The most common way to pull orders. Heavy throttling (5/min).
- `skuvault_list_sold_items`: List sold items. Items sold in a date range: date, SKU, quantity and total price per line, optionally breaking kits into components and including transfer sales. The date range may span at most 14 days. Heavy throttling (5/min).
- `skuvault_list_purchase_orders`: List purchase orders. List purchase orders with supplier, dates, status, payment status, costs and line items (SKU, quantity, received quantity). By default completed POs are left out: set status Completed to see them. Specific PO numbers override the date and status filters. 10,000 per page. Heavy throttling (5/min).
- `skuvault_list_po_receives`: List purchase order receives. Purchase-order receiving history: what was received (SKU, quantity, location, user, dates) followed by quantity corrections. Filter by warehouse codes, PO numbers or received time. Heavy throttling (5/min).
- `skuvault_list_integrations`: List sales channel accounts. List the enabled sales-channel accounts (Amazon, ChannelAdvisor, Shopify...): Id, LongId, Name and Type. Severe throttling (1/min).

### Changes data (3)

- `skuvault_add_stock`: Add stock. WRITE: add quantity of a product to a warehouse location (a transaction in SkuVault's history; every call adds again, so do not retry blindly). The transaction reason must already exist in SkuVault. Serialized or lotted products need serial numbers / a scanned lot code. Moderate throttling (10/min).
- `skuvault_remove_stock`: Remove stock. WRITE: remove quantity of a product from a warehouse location (a transaction in SkuVault's history; every call removes again, so do not retry blindly). The transaction reason must already exist in SkuVault. Serialized products need serial numbers. Moderate throttling (10/min).
- `skuvault_set_stock_quantity`: Set stock quantity. WRITE: set the exact quantity of a product at one warehouse location, overwriting what is there (running it again with the same values changes nothing more). Use skuvault\_get\_inventory\_by\_location first to see the current quantity. Moderate throttling (10/min).

### Your UsefulAPI plan (4)

- `skuvault_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `skuvault_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SkuVault tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `skuvault_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SkuVault (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `skuvault_cancel_subscription`: Cancel the paid plan. Cancel every paid SkuVault subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run skuvault\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SkuVault in Claude or ChatGPT?

Check stock by warehouse and location. Review sales and inventory. Review purchase-order receiving. Record an inventory adjustment. See [what you can do](https://usefulapi.io/skuvault/#uses) for the details.

### Is this an official SkuVault product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SkuVault. The server calls the SkuVault API with your own SkuVault access, so it sees only the data that your account can see.

### How do I connect SkuVault to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SkuVault by UsefulAPI** and the URL `https://skuvault.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SkuVault tenant token** and **SkuVault user token**. Then turn on **SkuVault by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http skuvault https://skuvault.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/skuvault/#connect).

### How do I connect SkuVault to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SkuVault by UsefulAPI** and the URL `https://skuvault.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SkuVault tenant token** and **SkuVault user token**. Then install **SkuVault by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SkuVault MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SkuVault tenant token** and **SkuVault user token**. See [Before you connect](https://usefulapi.io/skuvault/#setup) for where to find them.

### Do I put my SkuVault key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SkuVault tenant token** and **SkuVault user token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SkuVault credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SkuVault API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SkuVault.

### Can the AI change my SkuVault data?

Yes, if you approve it. 3 of the 22 SkuVault tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`skuvault_usage_status` is free). They do not change the limits of the SkuVault API, which still apply. Each subscription covers this SkuVault server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `skuvault_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `skuvault_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `skuvault_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SkuVault tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `skuvault_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SkuVault MCP server page](https://usefulapi.io/skuvault/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
