# Shoprocket MCP server

> Orders, products, customers, store stats and discount codes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shoprocket).

- Server URL: https://shoprocket.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shoprocket/

## Connect Shoprocket to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shoprocket by UsefulAPI, URL https://shoprocket.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shoprocket%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshoprocket.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shoprocket https://shoprocket.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shoprocket@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shoprocket by UsefulAPI' https://shoprocket.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shoprocket --url https://shoprocket.usefulapi.io/mcp`, then `codex mcp login shoprocket`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shoprocket by UsefulAPI, URL https://shoprocket.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shoprocket by UsefulAPI, URL https://shoprocket.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shoprocket.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Shoprocket dashboard under **Settings → API keys**. Use the **secret** key (`sr_live_sk_…` for your live store, `sr_test_sk_…` for test data), not the publishable key. Requested store, order, customer and catalog data passes to your chosen AI client and its LLM provider. When requested, tools create or update products, categories and customers, create discount codes, and change order payment or fulfillment status. Status changes do not charge or refund a card, but can return stock; customer emails are sent only with send_email enabled. Revoke or regenerate this key in Shoprocket to stop vendor access. Billing follows the verified store ID, so rotating its key keeps that identity.

## Example requests

- Which orders are paid but not yet shipped?
- How did my store do last week compared with the week before?
- Which products have a stock quantity under 5?
- Mark order ord\_646e1f65ebcad629610675 as shipped without emailing the customer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Shoprocket store, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Shoprocket store, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Shoprocket store, 1,000,000 tool calls / month

Each paid plan covers this Shoprocket server only.

## Tools (30)

### Read only (18)

- `shoprocket_get_store`: Get store. The Shoprocket store this key belongs to: name, address, environment (test or live), paused state, currencies and languages, setup status. The store's API keys are never returned.
- `shoprocket_get_store_stats`: Get store stats. Sales statistics for a date range, compared with the previous period: orders, revenue, visitors, abandoned carts, conversion rate, average order value, a daily sales graph, regions, sources and popular products.
- `shoprocket_list_orders`: List orders. List or search orders with totals, customer, addresses, payment and fulfillment status, discounts, line items and shipping. Filter by payment status, fulfillment status, payment method, customer ids, amount range, sale/discount use or free text.
- `shoprocket_get_order`: Get order. One order by id (ord\_..., not the #number shown in the dashboard): totals, customer, billing and shipping address, payment and fulfillment status, discounts, line items and tracking.
- `shoprocket_list_products`: List products. List products with price, SKU, stock quantity, categories, images, variants (skus) and status. Search by text, filter by category slugs, product ids or slugs, and sort.
- `shoprocket_get_product`: Get product. One product by id (prod\_...): description, price, SKU, stock, dimensions, categories, media, variants (skus), add-ons.
- `shoprocket_list_categories`: List categories. List product categories with id, name and slug.
- `shoprocket_get_category`: Get category. One category by id (cat\_...); with expand\_products also the products in it.
- `shoprocket_list_customers`: List customers. List customers with name, email, phone, company, tax number, country and marketing opt-in.
- `shoprocket_get_customer`: Get customer. One customer by id (cus\_...).
- `shoprocket_list_discount_codes`: List discount codes. List discount codes with type, value, what they apply to, usage limit and count, minimum order, dates and status.
- `shoprocket_get_discount_code`: Get discount code. One discount code by id (ofr\_...).
- `shoprocket_list_automatic_discounts`: List automatic discounts. List automatic discounts (applied at checkout without a code) with type, value, conditions, dates and status.
- `shoprocket_list_sales`: List sale promotions. List sale promotions (price reductions on products) with type, value, what they apply to, dates and status.
- `shoprocket_list_shipping_methods`: List shipping methods. List the store's shipping methods and rates.
- `shoprocket_list_taxes`: List taxes. List the store's tax rules.
- `shoprocket_list_zones`: List shipping zones. List the store's shipping zones (the regions it ships to).
- `shoprocket_list_payment_methods`: List payment methods. List the store's payment gateways (Stripe, PayPal, manual...) and whether they are enabled. Gateway credentials are never returned.

### Changes data (8)

- `shoprocket_update_order_status`: Update order status. WRITE: change an order's payment status and/or fulfillment status (for example mark it shipped or paid). Shoprocket needs both values, so a value you leave out is read from the order first and kept. With send\_email true Shoprocket EMAILS THE CUSTOMER an order update (optionally with custom\_text); the default is no email. Cancelling can return the items to stock (release\_stock).
- `shoprocket_create_product`: Create product. WRITE: create a product in the store (visible to shoppers unless status is 0). A name and at least one category (name or slug) are required. Does not create duplicates by itself: calling twice creates two products. Variants and add-ons are not set by this tool.
- `shoprocket_update_product`: Update product. WRITE: change a product's fields (price, stock quantity, description, status...). Shoprocket requires the name on every update, so pass the current name to keep it. Only the fields you pass are sent.
- `shoprocket_create_category`: Create category. WRITE: create a product category (optionally assigning existing products). Calling twice with the same name may create a duplicate or be refused by Shoprocket.
- `shoprocket_update_category`: Update category. WRITE: rename a category, change its slug, or set the products in it. Only the fields you pass are sent.
- `shoprocket_create_customer`: Create customer. WRITE: add a customer record (it does not email the customer). marketing\_subscribed records newsletter consent: set it to true only if the customer actually opted in.
- `shoprocket_update_customer`: Update customer. WRITE: change a customer's email, name, phone, company, tax number or newsletter consent. Only the fields you pass are sent. Set marketing\_subscribed true only if the customer actually opted in.
- `shoprocket_create_discount_code`: Create discount code. WRITE: create a live discount code that shoppers can use at checkout and that reduces the store's revenue. Type fixed or percentage needs coupon\_value; free\_shipping does not. Use usage\_limit and dates to bound it. Calling twice creates two codes.

### Your UsefulAPI plan (4)

- `shoprocket_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shoprocket_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shoprocket tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shoprocket_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shoprocket (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shoprocket_cancel_subscription`: Cancel the paid plan. Cancel every paid Shoprocket subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shoprocket\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shoprocket in Claude or ChatGPT?

Review paid orders awaiting shipment. Review store performance. Update a requested order status. Create a checkout discount code. See [what you can do](https://usefulapi.io/shoprocket/#uses) for the details.

### Is this an official Shoprocket product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shoprocket. The server calls the Shoprocket API with your own Shoprocket access, so it sees only the data that your account can see.

### How do I connect Shoprocket to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shoprocket by UsefulAPI** and the URL `https://shoprocket.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store Secret Key**. Then turn on **Shoprocket by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shoprocket https://shoprocket.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shoprocket/#connect).

### How do I connect Shoprocket to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shoprocket by UsefulAPI** and the URL `https://shoprocket.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store Secret Key**. Then install **Shoprocket by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shoprocket MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store Secret Key**. See [Before you connect](https://usefulapi.io/shoprocket/#setup) for where to find it.

### Do I put my Shoprocket key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shoprocket credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shoprocket API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shoprocket.

### Can the AI change my Shoprocket data?

Yes, if you approve it. 8 of the 26 Shoprocket tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shoprocket_usage_status` is free). They do not change the limits of the Shoprocket API, which still apply. Each subscription covers this Shoprocket server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shoprocket_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shoprocket_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shoprocket_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shoprocket tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shoprocket_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shoprocket MCP server page](https://usefulapi.io/shoprocket/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
