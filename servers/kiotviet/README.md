# KiotViet MCP server

> Read KiotViet products, customers, invoices, orders and stock; create customers and orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by KiotViet).

- Server URL: https://kiotviet.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kiotviet/

## Connect KiotViet to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name KiotViet by UsefulAPI, URL https://kiotviet.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=KiotViet%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkiotviet.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kiotviet https://kiotviet.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kiotviet@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'KiotViet by UsefulAPI' https://kiotviet.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kiotviet --url https://kiotviet.usefulapi.io/mcp`, then `codex mcp login kiotviet`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name KiotViet by UsefulAPI, URL https://kiotviet.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name KiotViet by UsefulAPI, URL https://kiotviet.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kiotviet.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **KiotViet Client ID**, **KiotViet secret (Mã bảo mật)** and **Shop name (tên gian hàng)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In KiotViet, a shop administrator opens **Thiết lập → Cửa hàng → Kết nối API** (Settings, Store, API connection), verifies the contract phone number, generates the secret (Mã bảo mật), accepts the terms and ticks access to customer, invoice and order data. Copy the Client ID and secret from there. The shop name is the store name (tên gian hàng) you log in with, for example minhanhshop. They are used only to call the KiotViet API on your behalf; they are never shown to anyone.

## Example requests

- Which products are running low on stock at the Hanoi branch?
- Show today's invoices with their totals and payment status.
- Find the customer with phone number 0901234567 and list their latest orders.
- Create a sales order for customer 1024 with 3 units of product 5531 at 120000 each.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per store account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per store account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per store account, 1,000,000 tool calls / month

Each paid plan covers this KiotViet server only.

## Tools (34)

### Read only (27)

- `kiotviet_list_products`: List products. List products (code, barcode, name, category, base price, units, attributes). Optionally include stock per branch (include\_inventory) and price-book prices. Filter by name, category, branch, active flag or last change.
- `kiotviet_get_product`: Get product. One product by id: code, barcode, name, category, base price, units, attributes, images, stock per branch and price books.
- `kiotviet_get_product_by_code`: Get product by code. One product by its product code (SKU).
- `kiotviet_list_categories`: List categories. List product categories (id, name, parent, whether it has children). Set hierarchical to get the category tree.
- `kiotviet_get_category`: Get category. One product category by id (name, parent, children).
- `kiotviet_list_customers`: List customers. List customers (code, name, phone, email, address, debt, total invoiced, reward points, groups). Contains personal data of the shop's customers. Filter by code, name, phone, group or last change.
- `kiotviet_get_customer`: Get customer. One customer by id: contact data, debt, total invoiced, reward points, groups.
- `kiotviet_get_customer_by_code`: Get customer by code. One customer by customer code.
- `kiotviet_list_invoices`: List invoices. List sales invoices (code, date, branch, customer, total, amount paid, status, lines). Filter by branch, customer, status, order, purchase-date range or last change.
- `kiotviet_get_invoice`: Get invoice. One invoice by id with its lines, payments and delivery.
- `kiotviet_get_invoice_by_code`: Get invoice by code. One invoice by invoice code (for example HD000123).
- `kiotviet_list_orders`: List sales orders. List sales orders (code, date, branch, customer, total, status, lines, delivery). Filter by branch, customer, status, creation date (from) or last change (from/to).
- `kiotviet_get_order`: Get sales order. One sales order by id with its lines, payments and delivery.
- `kiotviet_get_order_by_code`: Get sales order by code. One sales order by order code (for example DH000123).
- `kiotviet_list_branches`: List branches. List the shop's branches (id, name, code, phone, address). Use the ids to filter other tools.
- `kiotviet_list_stock`: List stock on hand. Stock on hand and reserved quantity per product and branch. Filter by branch or last change.
- `kiotviet_list_suppliers`: List suppliers. List suppliers (code, name, phone, email, address, debt, total invoiced). Filter by code, name, phone or last change.
- `kiotviet_get_supplier`: Get supplier. One supplier by id.
- `kiotviet_list_purchase_orders`: List goods receipts. List goods receipts from suppliers (nhap hang: code, date, branch, supplier, total, lines). Filter by branch, status or purchase-date range.
- `kiotviet_get_purchase_order`: Get goods receipt. One goods receipt (nhap hang) by id with its lines.
- `kiotviet_list_supplier_orders`: List supplier orders. List orders placed with suppliers (dat hang nhap: code, date, branch, supplier, status, lines, amount paid). Filter by branch, status, supplier or product text.
- `kiotviet_list_returns`: List returns. List customer returns (code, date, branch, customer, invoice, return total, lines).
- `kiotviet_get_return`: Get return. One customer return by id with its lines.
- `kiotviet_list_cashflow`: List cash flow. List cash-book entries (receipts and payments: code, branch, method, partner, amount, date, status). Filter by branch, direction or date range.
- `kiotviet_list_users`: List users. List the shop's staff users (id, username, name, phone, email).
- `kiotviet_list_price_books`: List price books. List price books (bang gia: name, active flag, validity dates, branches, customer groups).
- `kiotviet_get_price_book`: Get price book prices. The product prices of one price book (product id, code, price), paged.

### Changes data (3)

- `kiotviet_create_product`: Create product. WRITE: create a product in the shop (name and category required). A code that already exists is refused. Always check the fields with the user first, and look the product up by code before creating it.
- `kiotviet_create_customer`: Create customer. WRITE: create a new customer in the shop (name required; code is generated by KiotViet if omitted). Always check with the user first, and look the customer up by phone before creating a duplicate.
- `kiotviet_create_order`: Create sales order. WRITE: create a sales order (an order, not an invoice: no invoice is made and no payment is recorded) with lines of existing products in a branch, for an existing customer or none. Always confirm the products, quantities and prices with the user first.

### Your UsefulAPI plan (4)

- `kiotviet_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kiotviet_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the KiotViet tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kiotviet_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for KiotViet (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kiotviet_cancel_subscription`: Cancel the paid plan. Cancel every paid KiotViet subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kiotviet\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with KiotViet in Claude or ChatGPT?

Check stock by branch. Review the day's sales. Look up a customer and their orders. Take a sales order. Add a new customer. Review supplier purchases. See [what you can do](https://usefulapi.io/kiotviet/#uses) for the details.

### Is this an official KiotViet product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by KiotViet. The server calls the KiotViet API with your own KiotViet access, so it sees only the data that your account can see.

### How do I connect KiotViet to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **KiotViet by UsefulAPI** and the URL `https://kiotviet.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **KiotViet Client ID**, **KiotViet secret (Mã bảo mật)** and **Shop name (tên gian hàng)**. Then turn on **KiotViet by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kiotviet https://kiotviet.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kiotviet/#connect).

### How do I connect KiotViet to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **KiotViet by UsefulAPI** and the URL `https://kiotviet.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **KiotViet Client ID**, **KiotViet secret (Mã bảo mật)** and **Shop name (tên gian hàng)**. Then install **KiotViet by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted KiotViet MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **KiotViet Client ID**, **KiotViet secret (Mã bảo mật)** and **Shop name (tên gian hàng)**. See [Before you connect](https://usefulapi.io/kiotviet/#setup) for where to find them.

### Do I put my KiotViet key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **KiotViet Client ID**, **KiotViet secret (Mã bảo mật)** and **Shop name (tên gian hàng)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my KiotViet credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the KiotViet API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in KiotViet.

### Can the AI change my KiotViet data?

Yes, if you approve it. 3 of the 30 KiotViet tools can create or change data. The other 27 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kiotviet_usage_status` is free). They do not change the limits of the KiotViet API, which still apply. Each subscription covers this KiotViet server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kiotviet_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kiotviet_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kiotviet_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a KiotViet tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kiotviet_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [KiotViet MCP server page](https://usefulapi.io/kiotviet/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
