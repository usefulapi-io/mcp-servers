# Megaventory MCP server

> Read Megaventory products, stock, orders and partners; create clients, sales and purchase orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Megaventory).

- Server URL: https://megaventory.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/megaventory/

## Connect Megaventory to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Megaventory by UsefulAPI, URL https://megaventory.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Megaventory%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmegaventory.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http megaventory https://megaventory.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install megaventory@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Megaventory by UsefulAPI' https://megaventory.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add megaventory --url https://megaventory.usefulapi.io/mcp`, then `codex mcp login megaventory`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Megaventory by UsefulAPI, URL https://megaventory.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Megaventory by UsefulAPI, URL https://megaventory.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://megaventory.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Megaventory API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Megaventory: click your **profile icon → My Profile**, then the **key icon** to generate a key, and choose **Update**. The API is part of the paid Megaventory plans. The key acts with that user's permissions (a dedicated user makes its activity easy to track). It is used only to call the Megaventory API on your behalf, sent in the request body, and never shown to anyone.

## Example requests

- How much stock do we have of each product in the main warehouse?
- Which sales orders are still pending this month?
- Which purchase orders have we placed with our suppliers recently?
- Create a new client record for Acme Ltd with email buyer@acme.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Megaventory server only.

## Tools (24)

### Read only (17)

- `megaventory_get_current_user`: Get current user. The Megaventory user this API key belongs to (user name and whether they are an administrator). The key itself and the mobile PIN are never returned.
- `megaventory_list_products`: List products. Search the product catalog: SKU, description, category, prices (selling, purchase, unit cost), dimensions, main supplier, sellable/purchasable flags and more. Filter by id, exact SKU, category, main supplier or words in the description. Empty text fields are omitted.
- `megaventory_list_product_categories`: List product categories. List product categories (id, name, description). Use the ids to filter products.
- `megaventory_get_product_bom`: Get product bill of materials. The bill of materials (BOM) of a manufactured product: its raw materials (id, SKU, description, quantity per unit).
- `megaventory_list_product_bundles`: List product bundles. List product bundles (a bundle sells several products together). Filter by bundle id or SKU, or by a product the bundle includes.
- `megaventory_get_stock`: Get stock levels. Stock per product per inventory location: physical stock, on hand, on hold, not yet shipped (open sales orders), not yet received (open purchase orders / work orders) and the alert level. Filter by product ids, SKU, category, location or supplier, or show only products below their alert level.
- `megaventory_list_inventory_locations`: List inventory locations. List inventory locations (warehouses, shops, transit): id, abbreviation, name, address. Use the ids for stock filters and order locations.
- `megaventory_list_clients_suppliers`: List clients and suppliers. List clients and suppliers (one record type in Megaventory): id, type, name, addresses, phone, email, tax id, currency, payment terms and contacts. Filter by type or words in the name.
- `megaventory_list_product_suppliers`: List product supplier prices. Which suppliers sell which products: supplier SKU, description and purchase price per product-supplier pair.
- `megaventory_list_sales_orders`: List sales orders. List sales orders with client, dates, totals (subtotal, tax, discount, grand total), status and the order rows (SKU, quantity, shipped/invoiced quantity, unit price). Filter by order number or status.
- `megaventory_list_purchase_orders`: List purchase orders. List purchase orders with supplier, dates, totals, status and the order rows (SKU, quantity, received/invoiced quantity, unit price). Filter by order number, status or supplier.
- `megaventory_list_sales_quotes`: List sales quotes. List sales quotes with client, totals, status and rows. Filter by quote number or status.
- `megaventory_list_work_orders`: List work orders. List work (production) orders: finished product, quantity, location, status, priority and the materials allocated. Filter by work order number or status.
- `megaventory_list_documents`: List documents. List transaction documents of any type: shipments, invoices, receipts, credit notes, returns, adjustments and so on, with totals and status. Narrow by document type ids (megaventory\_list\_document\_types), document number or status.
- `megaventory_list_document_types`: List document types. List the document types of the account (sales order, purchase order, shipment, invoice and so on) with their ids and abbreviations.
- `megaventory_list_taxes`: List taxes. List the tax rates defined in the account (id, name, rate).
- `megaventory_list_currencies`: List currencies. List the currencies of the account (code, description, exchange rate to the default currency, default flag).

### Changes data (3)

- `megaventory_create_client_or_supplier`: Create client or supplier. WRITE: create a NEW client, supplier or both in Megaventory (Insert only: an existing record is never updated, nothing is deleted). Creating the same name twice creates two records, so search with megaventory\_list\_clients\_suppliers first.
- `megaventory_create_sales_order`: Create pending sales order. WRITE: create a NEW sales order for an existing client in the PENDING status. A pending order is only a draft document: it is not verified, nothing is shipped, invoiced or paid, and stock is not touched. Verifying, shipping and invoicing happen in Megaventory, not through this server.
- `megaventory_create_purchase_order`: Create pending purchase order. WRITE: create a NEW purchase order to an existing supplier in the PENDING status. A pending order is only a draft document: it is not verified or sent, nothing is received, invoiced or paid, and stock is not touched. Verifying and receiving happen in Megaventory, not through this server.

### Your UsefulAPI plan (4)

- `megaventory_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `megaventory_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Megaventory tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `megaventory_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Megaventory (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `megaventory_cancel_subscription`: Cancel the paid plan. Cancel every paid Megaventory subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run megaventory\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Megaventory in Claude or ChatGPT?

Check stock levels by inventory location. Review sales orders and quotes by status. Review purchase orders to your suppliers. Review product materials, supplier prices, bundles. Check work orders in production. Add a client or supplier, or draft an order. See [what you can do](https://usefulapi.io/megaventory/#uses) for the details.

### Is this an official Megaventory product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Megaventory. The server calls the Megaventory API with your own Megaventory access, so it sees only the data that your account can see.

### How do I connect Megaventory to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Megaventory by UsefulAPI** and the URL `https://megaventory.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Megaventory API key**. Then turn on **Megaventory by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http megaventory https://megaventory.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/megaventory/#connect).

### How do I connect Megaventory to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Megaventory by UsefulAPI** and the URL `https://megaventory.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Megaventory API key**. Then install **Megaventory by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Megaventory MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Megaventory API key**. See [Before you connect](https://usefulapi.io/megaventory/#setup) for where to find it.

### Do I put my Megaventory key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Megaventory API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Megaventory credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Megaventory API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Megaventory.

### Can the AI change my Megaventory data?

Yes, if you approve it. 3 of the 20 Megaventory tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`megaventory_usage_status` is free). They do not change the limits of the Megaventory API, which still apply. Each subscription covers this Megaventory server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `megaventory_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `megaventory_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `megaventory_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Megaventory tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `megaventory_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Megaventory MCP server page](https://usefulapi.io/megaventory/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
