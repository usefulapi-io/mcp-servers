# Unleashed Software MCP server

> Check products, stock on hand, customers, orders, invoices and quotes, and create records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Unleashed Software).

- Server URL: https://unleashed-software.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/unleashed-software/

## Connect Unleashed Software to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Unleashed Software by UsefulAPI, URL https://unleashed-software.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Unleashed%20Software%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Funleashed-software.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http unleashed-software https://unleashed-software.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install unleashed-software@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Unleashed Software by UsefulAPI' https://unleashed-software.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add unleashed-software --url https://unleashed-software.usefulapi.io/mcp`, then `codex mcp login unleashed-software`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Unleashed Software by UsefulAPI, URL https://unleashed-software.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Unleashed Software by UsefulAPI, URL https://unleashed-software.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://unleashed-software.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API ID** and **API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Unleashed → **Integration → Unleashed API Access** (API access needs a paid Unleashed subscription). Your API Key is only used to sign requests on your behalf — it is never sent to Unleashed or shown to anyone — and to derive a private account id.

## Example requests

- How much stock do we have on hand of each product in the main warehouse?
- Which sales orders are still open for Acme Ltd?
- List the purchase orders placed with suppliers in the last 30 days.
- Show invoices raised this month with their totals.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Unleashed Software server only.

## Tools (33)

### Read only (21)

- `unleashed_get_company`: Get the company. Fetch the Unleashed company these credentials belong to — name, base currency and default tax rate. A cheap way to confirm the API id, key and signature are right.
- `unleashed_list_products`: List products. List products, optionally searched by code/description or filtered by code prefix, group, brand, barcode or modification date.
- `unleashed_get_product`: Get one product. Fetch a single product by Guid — prices, units, stock alert levels, group, brand, supplier.
- `unleashed_list_bills_of_materials`: List Bills of Materials. List Bills of Materials (BOMs) with their component lines (product, quantity, wastage, cost), optionally for one assembled product.
- `unleashed_get_bill_of_materials`: Get one Bill of Materials. Fetch one Bill of Materials by Guid, with every component line.
- `unleashed_list_assemblies`: List assemblies. List assemblies (assembly orders) with product, quantity, status, warehouses and lines. Filter by number, status or dates.
- `unleashed_get_assembly`: Get one assembly. Fetch one assembly by Guid, with its lines.
- `unleashed_list_stock_on_hand`: List stock on hand. List stock on hand per product — QtyOnHand, AllocatedQty, AvailableQty, OnPurchase, AvgCost — optionally for one warehouse or as at a past date.
- `unleashed_get_product_stock`: Get a product's stock. Stock on hand for one product — totals, or broken down per warehouse with allWarehouses=true. The direct answer to 'how many do we have and where?'.
- `unleashed_list_customers`: List customers. List customers, optionally filtered by code or name prefix, currency or modification date.
- `unleashed_get_customer`: Get one customer. Fetch a single customer by Guid — contact details, addresses, currency, payment terms, credit limit.
- `unleashed_list_suppliers`: List suppliers. List suppliers, optionally filtered by code prefix, contact email prefix or modification date.
- `unleashed_list_warehouses`: List warehouses. List warehouses (code, name, default flag, address). Warehouse codes are what other tools filter by.
- `unleashed_list_product_groups`: List product groups. List product groups (name, Guid, parent group) — the category tree products are filed under.
- `unleashed_list_sales_orders`: List sales orders. List sales orders, filtered by status, customer, order number, warehouse or date range. Deleted orders are excluded unless asked for. Pages hold 10 orders by default (each order carries its lines); follow Pagination.NumberOfPages for the rest, and raise pageSize only when needed since Unleashed warns large pages can be slow.
- `unleashed_get_sales_order`: Get one sales order. Fetch a single sales order by Guid, with its lines, totals, customer and warehouse.
- `unleashed_list_purchase_orders`: List purchase orders. List purchase orders, filtered by status, supplier, order number, warehouse or date range.
- `unleashed_get_purchase_order`: Get one purchase order. Fetch a single purchase order by Guid, with its lines, supplier and totals.
- `unleashed_list_invoices`: List sales invoices. List sales invoices, filtered by status, customer, invoice number, sales order number or date range.
- `unleashed_list_sales_quotes`: List sales quotes. List sales quotes, filtered by status, customer, quote number or date range.
- `unleashed_list_stock_adjustments`: List stock adjustments. List stock adjustments (write-offs, recounts, corrections) with reason, status and lines, filtered by warehouse, product or date.

### Changes data (8)

- `unleashed_create_customer`: Create a customer. Create a new customer. CustomerCode must be unique and cannot be changed later.
- `unleashed_create_product`: Create a product. Create a new product. ProductCode must be unique.
- `unleashed_create_sales_order`: Create a parked sales order. Create a DRAFT sales order with status Parked (reserves no stock, posts nothing to accounting — a person places or completes it in Unleashed). Line totals, line tax, SubTotal, TaxTotal and Total are computed for you to satisfy Unleashed's validation (SubTotal = sum of line totals, TaxTotal = sum of line taxes, Total = SubTotal + TaxTotal).
- `unleashed_update_product`: Update a product. WRITE: change an existing product's description, product group or subgroup, default sell or purchase price, Xero sales / cost-of-goods / purchase accounts, purchase or sales tax code and rate, or default supplier (with its product code and price). Unleashed replaces the whole product on update, so this reads the product, keeps every other field as it is and changes only what you give. First call without confirm: a preview of each change (from, to) and a preview\_hash. Show it to the user; after approval call again with the same arguments, confirm: true and the preview\_hash. The product is then read back and checked. A product code cannot be changed through the Unleashed API (only in Unleashed).
- `unleashed_obsolete_product`: Mark a product obsolete. WRITE: mark a product obsolete (discontinued), for product-list clean-ups. Unleashed refuses it while the product has stock on hand or open transactions. First call without confirm: a preview with the product and its stock on hand, and a preview\_hash; after the user approves, call again with confirm: true and the preview\_hash. Read back after the change.
- `unleashed_update_bill_of_materials`: Update a Bill of Materials. WRITE: change the component lines of an existing Bill of Materials (add a component or change its quantity, wastage or expense account with set\_lines; remove components with remove\_product\_codes) or mark the whole BOM obsolete. Unleashed replaces the whole BOM on update, so this reads it, keeps every other line and setting, and changes only what you give. First call without confirm: a preview of the lines before and after and a preview\_hash; after the user approves, call again with confirm: true and the preview\_hash. Read back after the change.
- `unleashed_create_bill_of_materials`: Create a Bill of Materials. WRITE: create the Bill of Materials of an assembled product that has no active BOM yet, with its component lines. First call without confirm: a preview and a preview\_hash; after the user approves, call again with confirm: true and the preview\_hash. A product that already has an active BOM is refused (change that one with unleashed\_update\_bill\_of\_materials).
- `unleashed_create_assembly`: Create a parked assembly. WRITE: create an assembly (assembly order) for an assembled product, with status Parked (a preview is valid on the UTC day it was made): it moves no stock and posts nothing until a person completes it in Unleashed. Lines come from the product's Bill of Materials unless you give lines (then they replace the BOM lines for this assembly). If the BOM auto-assigns batch or serial numbers, Unleashed may assign them when the assembly is created. First call without confirm: a preview, any assembly of the same product and quantity from the last day (a possible duplicate), and a preview\_hash. After the user approves, call again with confirm: true and the preview\_hash (and allow\_duplicate: true when the preview listed possible duplicates and the user still wants a new one).

### Your UsefulAPI plan (4)

- `unleashed_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `unleashed_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Unleashed Software tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `unleashed_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Unleashed Software (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `unleashed_cancel_subscription`: Cancel the paid plan. Cancel every paid Unleashed Software subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run unleashed\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Unleashed Software in Claude or ChatGPT?

Check stock on hand by product and warehouse. Review open sales orders for a customer. Review purchase orders placed with suppliers. Check invoices, quotes and stock adjustments. Add a customer, a product or a draft sales order. See [what you can do](https://usefulapi.io/unleashed-software/#uses) for the details.

### Is this an official Unleashed Software product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Unleashed Software. The server calls the Unleashed Software API with your own Unleashed Software access, so it sees only the data that your account can see.

### How do I connect Unleashed Software to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Unleashed Software by UsefulAPI** and the URL `https://unleashed-software.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API ID** and **API Key**. Then turn on **Unleashed Software by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http unleashed-software https://unleashed-software.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/unleashed-software/#connect).

### How do I connect Unleashed Software to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Unleashed Software by UsefulAPI** and the URL `https://unleashed-software.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API ID** and **API Key**. Then install **Unleashed Software by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Unleashed Software MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API ID** and **API Key**. See [Before you connect](https://usefulapi.io/unleashed-software/#setup) for where to find them.

### Do I put my Unleashed Software key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API ID** and **API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Unleashed Software credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Unleashed Software API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Unleashed Software.

### Can the AI change my Unleashed Software data?

Yes, if you approve it. 8 of the 29 Unleashed Software tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`unleashed_usage_status` is free). They do not change the limits of the Unleashed Software API, which still apply. Each subscription covers this Unleashed Software server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `unleashed_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `unleashed_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `unleashed_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Unleashed Software tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `unleashed_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Unleashed Software MCP server page](https://usefulapi.io/unleashed-software/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
