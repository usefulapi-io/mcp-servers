# ready2order MCP server

> Read products, stock, bills, open orders and customers; set product stock in ready2order. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ready2order).

- Server URL: https://ready2order.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ready2order/

## Connect ready2order to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ready2order by UsefulAPI, URL https://ready2order.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ready2order%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fready2order.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ready2order https://ready2order.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ready2order@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ready2order by UsefulAPI' https://ready2order.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ready2order --url https://ready2order.usefulapi.io/mcp`, then `codex mcp login ready2order`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ready2order by UsefulAPI, URL https://ready2order.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ready2order by UsefulAPI, URL https://ready2order.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ready2order.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ready2order account token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

ready2order has no token button in the admin: register your own developer token at [api.ready2order.com](https://api.ready2order.com) (it is emailed to you), call `POST /v1/developerToken/grantAccessToken` with it, open the returned `grantAccessUri` and click **Approve** while logged in to your account: the page then shows the account token ([API docs, First Steps](https://ready2order.com/api/doc)). Revoke it any time in **Settings → API access**. Your token is used only to call the ready2order API on your behalf; it is never shown to anyone.

## Example requests

- What was my revenue yesterday, and which bills were the largest?
- Which products are below their reorder level?
- Show the open orders on each table right now.
- Set the stock of item number 4711 to 25.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ready2order server only.

## Tools (23)

### Read only (18)

- `ready2order_list_products`: List products. List products (articles) with name, item number, barcode, price, VAT, stock value, group and active flag. Filter by product group, name, item number, barcode or keywords, or by update time. Optional extras: group info, variations, price levels.
- `ready2order_get_product`: Get product. One product by id with all its fields (price, VAT, stock settings, group, type, images).
- `ready2order_get_product_stock`: Get product stock. Current stock, reorder level, safety stock and unit of one product.
- `ready2order_get_product_stock_by_item_number`: Get product stock by item number. Current stock, reorder level, safety stock and unit of the product with this item number (SKU).
- `ready2order_list_product_groups`: List product groups. List product groups (categories) with name, parent group, active flag and type. Use the ids to filter products.
- `ready2order_list_invoices`: List bills (invoices). List bills (receipts and invoices) newest first with number, total, VAT, tip, payment state, customer, table and user. Filter by date range, customer, table or a search text; optionally include line items, payments and discounts. Answers { invoices, count, offset, limit }.
- `ready2order_get_invoice`: Get bill (invoice). One bill by id with items, address, payments, discounts and the PDF link.
- `ready2order_count_invoices`: Count bills. Total number of bills in the account.
- `ready2order_list_open_orders`: List open orders. List the open (not yet billed) order lines, for example what is on each table: product, quantity, price, table and waiter. Optionally group by table or product.
- `ready2order_list_tables`: List tables. List tables with name, area and checkout mode.
- `ready2order_list_table_areas`: List table areas. List table areas (rooms, terraces) with name and active flag.
- `ready2order_list_customers`: List customers. List customers with number, name, company, VAT id, category, notes and invoice address (email, phone).
- `ready2order_get_customer`: Get customer. One customer by id with addresses.
- `ready2order_list_customer_categories`: List customer categories. List customer categories (groups).
- `ready2order_list_payment_methods`: List payment methods. List payment methods (cash, card, voucher...) with purpose and type.
- `ready2order_list_vat_rates`: List VAT rates. List the VAT rates of the account's country with value and code.
- `ready2order_list_discounts`: List discounts. List the configured discounts with value, unit and active flag.
- `ready2order_get_daily_report_status`: Get daily report status. Whether a daily report (cash-up day) is currently open.

### Changes data (1)

- `ready2order_update_product_stock`: Update product stock. WRITE: change the stock of one product. Give exactly one of stock (set the absolute quantity) or stock\_delta (add a positive or subtract a negative amount from the current quantity); reorder\_level and safety\_stock may be set too. Returns the new stock.

### Your UsefulAPI plan (4)

- `ready2order_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ready2order_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ready2order tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ready2order_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ready2order (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ready2order_cancel_subscription`: Cancel the paid plan. Cancel every paid ready2order subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ready2order\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ready2order in Claude or ChatGPT?

Check the stock of a product. Find products below their reorder level. Review the bills of a day. See what is open on each table. Look up a customer and their bills. Add a delivery to the stock. See [what you can do](https://usefulapi.io/ready2order/#uses) for the details.

### Is this an official ready2order product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ready2order. The server calls the ready2order API with your own ready2order access, so it sees only the data that your account can see.

### How do I connect ready2order to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ready2order by UsefulAPI** and the URL `https://ready2order.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ready2order account token**. Then turn on **ready2order by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ready2order https://ready2order.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ready2order/#connect).

### How do I connect ready2order to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ready2order by UsefulAPI** and the URL `https://ready2order.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ready2order account token**. Then install **ready2order by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ready2order MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ready2order account token**. See [Before you connect](https://usefulapi.io/ready2order/#setup) for where to find it.

### Do I put my ready2order key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ready2order account token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ready2order credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ready2order API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ready2order.

### Can the AI change my ready2order data?

Yes, if you approve it. 1 of the 19 ready2order tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ready2order_usage_status` is free). They do not change the limits of the ready2order API, which still apply. Each subscription covers this ready2order server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ready2order_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ready2order_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ready2order_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ready2order tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ready2order_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ready2order MCP server page](https://usefulapi.io/ready2order/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
