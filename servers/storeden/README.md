# Storeden MCP server

> Read orders, products, customers and stock; update order status, tags and stock in Storeden. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Storeden).

- Server URL: https://storeden.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/storeden/

## Connect Storeden to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Storeden by UsefulAPI, URL https://storeden.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Storeden%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstoreden.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http storeden https://storeden.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install storeden@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Storeden by UsefulAPI' https://storeden.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add storeden --url https://storeden.usefulapi.io/mcp`, then `codex mcp login storeden`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Storeden by UsefulAPI, URL https://storeden.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Storeden by UsefulAPI, URL https://storeden.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://storeden.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Storeden key** and **Storeden exchange**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in your Storeden back office under **Remote Access** (the application keys of your shop). Read-only keys work for everything except the update tools. Your keys are used only to call the Storeden API on your behalf; they are never shown to anyone.

## Example requests

- Which orders from the last 7 days are paid but not yet shipped?
- Show order 132\_56695c3c0a3be with the delivery address and items.
- Which products are out of stock right now?
- Mark order 132\_56695c3c0a3be as sent with courier BRT and tracking number 1234567.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Storeden server only.

## Tools (22)

### Read only (14)

- `storeden_get_connection_health`: Get API connection health. API usage of this shop's application keys: the daily call limit (throttle\_limit), calls used so far (current\_usage with errors and percentage), success/error ratios and the client IP Storeden sees. Use it to check the keys work and how much quota is left.
- `storeden_list_products`: List products. List the shop's products, paginated: code (SKU), price, final\_price (after discounts), status (1 enabled, 0 disabled), uid, plus the title unless you pick other nodes. Reply: total\_items, total\_pages, current\_page\_number, next\_page (number or null) and products. Use `nodes` to add fields (description, ean, tags, variants, gallery, update\_at ...) and the uid for storeden\_get\_product.
- `storeden_get_product`: Get product. One product with its full field set: sku, title, description, price, final\_price, status, stock\_count, categories, brand, tax profile, dimensions, weight, SEO, tags, update date. Add nodes categories\_name, brand\_name or gallery for names and images.
- `storeden_list_orders`: List orders. List orders (newest first is not guaranteed), page by page with limit + skip: orderID, total, orderDate, status (see storeden\_list\_order\_statuses) and the iso date. Filter by status, date window (since, or from + to), buyer email/name, tags, or exact order ids. Add nodes (billing.email, billing.fullname, short\_id, tags ...) for more columns. Then storeden\_get\_order for the full order. Reply: next\_skip (a number, or null when the last page was short).
- `storeden_get_order`: Get order. One order in full: billing and delivery addresses (names, email, phone, VAT), cart items with price and SKU, shipping and payment method and amounts, coupon, status, customer message, transaction id, dates and the customer id.
- `storeden_list_updated_orders`: List recently updated orders. Orders in which something happened (status change, payment, shipment) in a time window, each with its events. Pass include\_created to also list orders created in the window. Storeden allows only 5 calls per 60 seconds on this endpoint. Reply: count, the filter window and orders.
- `storeden_list_order_statuses`: List order statuses. All order status ids and labels, grouped (opened, processing, closed, aftersale). Use the ids to filter orders or change an order's status.
- `storeden_get_order_tracking`: Get order tracking. Shipping tracking of one order: tracking url, courier, tracking number and pickup date.
- `storeden_list_customers`: List customers. List customers (registered or guest), paginated: id, fullname, first/last name, email, created\_at, updated\_at, accept\_marketing, plus optional nodes. Filter by account type and by created/updated window (each window needs both ends). Reply: next\_page is a guess (a full page suggests more).
- `storeden_get_customer`: Get customer. One customer by id or by email: name, website, email, phone, mobile, address, city, zip, state, country, account type, userUID. Pass exactly one of id and email.
- `storeden_list_categories`: List categories. All shop categories (unordered): uid, name, parent uid (0 = root), description, SEO. Add include\_permalink for the storefront links.
- `storeden_get_category_tree`: Get category tree. The hierarchical category tree of the shop.
- `storeden_list_inventory`: List inventory. Stock of every product in one call (not paginated): sku, uid, quantity, unlimited, and for products with variants the child SKUs with quantity and superkey. Large shops return a large reply; for one product use storeden\_get\_product\_inventory.
- `storeden_get_product_inventory`: Get product inventory. Stock of one product: type (simple or with variants), count, unlimited and sku; for variants the quantities per child.

### Changes data (4)

- `storeden_update_order_status`: Update order status. WRITE: change an order's status (for example 2 Preparation, 3 Sent, 4 Delivered). Storeden may email the customer; `message` is included in that email for supported statuses. For status 3 (Sent) you can add courier, tracking number, tracking url and pickup\_date (a courier with a tracking number needs pickup\_date). Archiving/deleting (status 6) is not offered here.
- `storeden_add_order_tags`: Add tags to order. WRITE: add one or more tags to an order (existing tags stay).
- `storeden_set_inventory_quantity`: Set inventory quantity. WRITE: set the stock quantity of a product or variant to an absolute number (overwrites the current stock). Identify it by sku, or by uid. For a variant SKU set is\_child true. unlimited true/false switches unlimited selling (main products only).
- `storeden_adjust_inventory_quantity`: Adjust inventory quantity. WRITE: add a number to a SKU's current stock (a negative number removes stock). Not idempotent: calling it twice adds twice. For a variant SKU set is\_child true.

### Your UsefulAPI plan (4)

- `storeden_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `storeden_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Storeden tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `storeden_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Storeden (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `storeden_cancel_subscription`: Cancel the paid plan. Cancel every paid Storeden subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run storeden\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Storeden in Claude or ChatGPT?

Find paid orders that are not yet shipped. Check recent order changes and tracking. Find products that are out of stock. Mark an order as sent with tracking. Correct a stock count. See [what you can do](https://usefulapi.io/storeden/#uses) for the details.

### Is this an official Storeden product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Storeden. The server calls the Storeden API with your own Storeden access, so it sees only the data that your account can see.

### How do I connect Storeden to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Storeden by UsefulAPI** and the URL `https://storeden.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Storeden key** and **Storeden exchange**. Then turn on **Storeden by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http storeden https://storeden.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/storeden/#connect).

### How do I connect Storeden to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Storeden by UsefulAPI** and the URL `https://storeden.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Storeden key** and **Storeden exchange**. Then install **Storeden by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Storeden MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Storeden key** and **Storeden exchange**. See [Before you connect](https://usefulapi.io/storeden/#setup) for where to find them.

### Do I put my Storeden key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Storeden key** and **Storeden exchange**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Storeden credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Storeden API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Storeden.

### Can the AI change my Storeden data?

Yes, if you approve it. 4 of the 18 Storeden tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`storeden_usage_status` is free). They do not change the limits of the Storeden API, which still apply. Each subscription covers this Storeden server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `storeden_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `storeden_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `storeden_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Storeden tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `storeden_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Storeden MCP server page](https://usefulapi.io/storeden/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
