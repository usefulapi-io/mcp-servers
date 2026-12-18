# Shift4Shop MCP server

> Read orders, payments, shipments, customers, products and stock in Shift4Shop. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shift4Shop).

- Server URL: https://shift4shop.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shift4shop/

## Connect Shift4Shop to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shift4Shop by UsefulAPI, URL https://shift4shop.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shift4Shop%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshift4shop.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shift4shop https://shift4shop.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shift4shop@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shift4Shop by UsefulAPI' https://shift4shop.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shift4shop --url https://shift4shop.usefulapi.io/mcp`, then `codex mcp login shift4shop`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shift4Shop by UsefulAPI, URL https://shift4shop.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shift4Shop by UsefulAPI, URL https://shift4shop.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shift4shop.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store Secure URL**, **App Private Key** and **Store Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a free developer account at **devportal.3dcart.com**, click **Add New** to create an app, give it read access to Orders, Customers, Products, Categories, OrderStatus and StoreSettings, and copy its **Private Key**. In your store admin, open **Modules → REST API** and add the app's Public Key. The app page in the Developer Portal then lists your store with its **Token**. The Secure URL is your store's secure address, for example **my-store.3dcartstores.com**. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which orders came in today, and what is their status?
- Find the order for jane@example.com and list its items and shipments.
- Which products are on sale, and how many are in stock?
- Show the customer record for jane@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shift4Shop server only.

## Tools (17)

### Read only (13)

- `shift4shop_list_orders`: List orders. List store orders, filterable by status, order (invoice) number, date range, last-update range or billing email. Use this first to find orders.
- `shift4shop_get_order`: Get an order. Get one order by its id (the invoice number), with customer, totals and status.
- `shift4shop_list_order_items`: List order items. List the line items of one order (products, quantities, prices).
- `shift4shop_list_order_shipments`: List order shipments. List the shipments recorded for one order, including tracking data.
- `shift4shop_list_order_transactions`: List order transactions. List the payment transactions recorded for one order.
- `shift4shop_list_order_statuses`: List order statuses. List the order statuses configured in the store (use their ids or names in shift4shop\_list\_orders).
- `shift4shop_list_customers`: List customers. List store customers, filterable by email, name, country, state, city, phone or last-update range.
- `shift4shop_get_customer`: Get a customer. Get one customer by id, with contact and billing details.
- `shift4shop_list_products`: List products. List catalog products, filterable by SKU, name, cost or price range, stock range and flags (hidden, on sale, not for sale).
- `shift4shop_get_product`: Get a product. Get one product by its catalog id, with price, stock and description.
- `shift4shop_list_categories`: List categories. List the store's product categories.
- `shift4shop_get_category`: Get a category. Get one product category by id.
- `shift4shop_get_store_settings`: Get store settings. Get the store's general settings (store name, currency and other configuration).

### Your UsefulAPI plan (4)

- `shift4shop_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shift4shop_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shift4Shop tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shift4shop_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shift4Shop (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shift4shop_cancel_subscription`: Cancel the paid plan. Cancel every paid Shift4Shop subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shift4shop\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shift4Shop in Claude or ChatGPT?

Check which orders came in today and their status. Trace an order through payment and shipping. Answer a customer's question about their orders. Check stock and sale prices before a promotion. Review the store's categories and settings. See [what you can do](https://usefulapi.io/shift4shop/#uses) for the details.

### Is this an official Shift4Shop product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shift4Shop. The server calls the Shift4Shop API with your own Shift4Shop access, so it sees only the data that your account can see.

### How do I connect Shift4Shop to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shift4Shop by UsefulAPI** and the URL `https://shift4shop.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store Secure URL**, **App Private Key** and **Store Token**. Then turn on **Shift4Shop by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shift4shop https://shift4shop.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shift4shop/#connect).

### How do I connect Shift4Shop to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shift4Shop by UsefulAPI** and the URL `https://shift4shop.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store Secure URL**, **App Private Key** and **Store Token**. Then install **Shift4Shop by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shift4Shop MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store Secure URL**, **App Private Key** and **Store Token**. See [Before you connect](https://usefulapi.io/shift4shop/#setup) for where to find them.

### Do I put my Shift4Shop key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store Secure URL**, **App Private Key** and **Store Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shift4Shop credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shift4Shop API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shift4Shop.

### Can the AI change my Shift4Shop data?

All 13 Shift4Shop tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shift4shop_usage_status` is free). They do not change the limits of the Shift4Shop API, which still apply. Each subscription covers this Shift4Shop server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shift4shop_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shift4shop_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shift4shop_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shift4Shop tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shift4shop_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shift4Shop MCP server page](https://usefulapi.io/shift4shop/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
