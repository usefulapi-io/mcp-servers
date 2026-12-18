# BigCommerce MCP server

> Read orders, products, customers and shipments; set a product price or order status in BigCommerce. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BigCommerce).

- Server URL: https://bigcommerce.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bigcommerce/

## Connect BigCommerce to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BigCommerce by UsefulAPI, URL https://bigcommerce.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BigCommerce%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbigcommerce.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bigcommerce https://bigcommerce.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bigcommerce@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BigCommerce by UsefulAPI' https://bigcommerce.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bigcommerce --url https://bigcommerce.usefulapi.io/mcp`, then `codex mcp login bigcommerce`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BigCommerce by UsefulAPI, URL https://bigcommerce.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BigCommerce by UsefulAPI, URL https://bigcommerce.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bigcommerce.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store hash** and **API account access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In BigCommerce, open **Settings → API → Store-level API accounts** and create an account with read scopes (Products, Orders, Customers, Store Information). The store hash is the code in the API path **https://api.bigcommerce.com/stores/\<store_hash\>/...**. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which orders came in yesterday, and which of them are still awaiting fulfillment?
- Show the products that are hidden in the catalog and the categories they belong to.
- Set the price of product 42 to 19.99.
- Mark order 1138 as shipped.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BigCommerce server only.

## Tools (16)

### Read only (10)

- `bigcommerce_get_store`: Get store information. Get the connected store's name, domain, secure URL, plan, currency, timezone and status. Good first call to confirm which store is connected.
- `bigcommerce_list_products`: List products. List catalog products with price, stock and visibility. Filter by name, SKU, keyword, visibility or ids.
- `bigcommerce_get_product`: Get a product. Get one catalog product by id, including price, sale price, inventory and visibility.
- `bigcommerce_list_categories`: List categories. List catalog categories with their parent, visibility and URL. Use parent\_id to walk the tree.
- `bigcommerce_list_orders`: List orders. List orders, newest first by default, filtered by date, status, customer or email. Returns customer names and addresses.
- `bigcommerce_get_order`: Get an order. Get one order by id: totals, status, billing and shipping addresses, and payment status.
- `bigcommerce_list_order_products`: List products in an order. List the line items of one order: product, variant, quantity, price and discounts.
- `bigcommerce_list_order_shipments`: List shipments of an order. List the shipments of one order: carrier, tracking number and shipped items.
- `bigcommerce_list_order_statuses`: List order statuses. List the order statuses of the store with their ids. Use the id with bigcommerce\_list\_orders or bigcommerce\_update\_order\_status.
- `bigcommerce_list_customers`: List customers. List store customers with name, email, company, phone and customer group. Returns personal data: use only for the store's own customer work.

### Changes data (2)

- `bigcommerce_update_order_status`: Update an order status. Change the status of one order (for example to shipped or refunded). This changes live store data and may email the shopper.
- `bigcommerce_update_product_price`: Update a product price. Set the base price of one catalog product. This changes the live price shown to shoppers. Other fields are not touched.

### Your UsefulAPI plan (4)

- `bigcommerce_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bigcommerce_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BigCommerce tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bigcommerce_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BigCommerce (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bigcommerce_cancel_subscription`: Cancel the paid plan. Cancel every paid BigCommerce subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bigcommerce\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BigCommerce in Claude or ChatGPT?

Check the orders of a day and their shipments. Find hidden products in the catalog. Read the line items and payment status of one order. Find a customer and list their orders. Update the price of a product. Mark an order as shipped. See [what you can do](https://usefulapi.io/bigcommerce/#uses) for the details.

### Is this an official BigCommerce product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BigCommerce. The server calls the BigCommerce API with your own BigCommerce access, so it sees only the data that your account can see.

### How do I connect BigCommerce to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BigCommerce by UsefulAPI** and the URL `https://bigcommerce.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store hash** and **API account access token**. Then turn on **BigCommerce by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bigcommerce https://bigcommerce.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bigcommerce/#connect).

### How do I connect BigCommerce to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BigCommerce by UsefulAPI** and the URL `https://bigcommerce.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store hash** and **API account access token**. Then install **BigCommerce by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BigCommerce MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store hash** and **API account access token**. See [Before you connect](https://usefulapi.io/bigcommerce/#setup) for where to find them.

### Do I put my BigCommerce key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store hash** and **API account access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BigCommerce credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BigCommerce API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BigCommerce.

### Can the AI change my BigCommerce data?

Yes, if you approve it. 2 of the 12 BigCommerce tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bigcommerce_usage_status` is free). They do not change the limits of the BigCommerce API, which still apply. Each subscription covers this BigCommerce server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bigcommerce_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bigcommerce_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bigcommerce_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BigCommerce tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bigcommerce_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BigCommerce MCP server page](https://usefulapi.io/bigcommerce/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
