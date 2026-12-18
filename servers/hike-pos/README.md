# Hike POS MCP server

> Read sales, products, stock, customers and register closures; create customers in Hike. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hike POS).

- Server URL: https://hike-pos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hike-pos/

## Connect Hike POS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hike POS by UsefulAPI, URL https://hike-pos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hike%20POS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhike-pos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hike-pos https://hike-pos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hike-pos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hike POS by UsefulAPI' https://hike-pos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hike-pos --url https://hike-pos.usefulapi.io/mcp`, then `codex mcp login hike-pos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hike POS by UsefulAPI, URL https://hike-pos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hike POS by UsefulAPI, URL https://hike-pos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hike-pos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Hike POS app's client ID and secret, then sign in with your Hike POS account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create your own Hike app first. At **developer.hikeup.com**, sign up for a free Hike Developer Partner account (or sign in) and add a new app. Set the return URI to **https://hike-pos.usefulapi.io/callback**. If Hike asks for a scope, choose **all**. Save the app, then copy its App Id and App Secret into the fields here. Next, a store admin signs in to Hike and approves access. The secret is stored encrypted and is used only to sign you in and refresh your Hike access.

This server reads your products and stock, customers, sales, purchase orders, stock transfers, stocktakes, register closures, suppliers and outlets, and can create a new customer when you ask it to. It never deletes anything, changes prices or stock, or rings up sales. Customer records contain personal data. You can revoke access any time in Hike.

## Example requests

- What were yesterday's sales at each outlet?
- Which products are below their reorder level at the main outlet?
- Show the stock and price of SKU 1234 at every outlet.
- Which customers bought something in the last 30 days?
- Create a customer Jane Smith with email jane@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hike POS server only.

## Tools (35)

### Read only (30)

- `hike_get_store_settings`: Get store settings. Fetch the Hike store's settings: store id, trading name, time zone, culture, currency and currency symbol. A cheap way to confirm the connection.
- `hike_list_outlets`: List outlets. List the store's outlets (locations) with address, trading hours and registers. Outlet ids filter products, sales, purchase orders and stock. Hike: GET /outlets/get\_all (or /outlets/get\_all\_active).
- `hike_get_outlet`: Get an outlet. Fetch one outlet by id.
- `hike_list_registers`: List registers. List every register (till) of every outlet with its receipt settings, open/closed state and last closure time.
- `hike_list_users`: List users. List the store's staff users with roles, outlets and active state (their id is the servedBy on a sale).
- `hike_get_user`: Get a user. Fetch one staff user by id.
- `hike_list_products`: List products. List products with SKU, barcode, brand, tags, variants and, per outlet, price, cost and stock levels (on hand, to receive, reserved, available). Filter by SKU/barcode text, outlet or supplier.
- `hike_get_product`: Get a product. Fetch one product by id with its variants, tags, suppliers and per-outlet prices and stock.
- `hike_get_product_by_sku`: Get a product by SKU. Fetch one product by its exact SKU.
- `hike_get_product_outlet_stock`: Get a product's price and stock at an outlet. Fetch one product's price, cost, tax and stock (on hand, to receive, reserved, available, reorder level) at one outlet.
- `hike_list_brands`: List brands. List product brands.
- `hike_list_product_types`: List product types. List product types (categories) with their parent type.
- `hike_list_product_tags`: List product tags. List product tags.
- `hike_list_suppliers`: List suppliers. List suppliers with contact details.
- `hike_get_supplier`: Get a supplier. Fetch one supplier by id.
- `hike_list_customers`: List customers. List customers (name, email, phone, group, loyalty and credit balances, addresses, tags). Contains personal data.
- `hike_get_customer`: Get a customer. Fetch one customer by id. Contains personal data.
- `hike_list_customer_groups`: List customer groups. List customer groups (with their discount).
- `hike_list_sales`: List sales. List sales (invoices) with customer, outlet, register, totals, tax, payments and line items. Filter by outlet, customer, invoice date range or change date.
- `hike_get_sale`: Get a sale. Fetch one sale (invoice) by id with its line items and payments.
- `hike_list_purchase_orders`: List purchase orders. List purchase orders to suppliers. Filter by outlet or order date range.
- `hike_get_purchase_order`: Get a purchase order. Fetch one purchase order by id.
- `hike_list_transfers`: List stock transfers. List stock transfers between outlets. Filter by transfer date range.
- `hike_get_transfer`: Get a stock transfer. Fetch one stock transfer by id.
- `hike_list_stocktakes`: List stocktakes. List stocktakes (stock counts). Filter by outlet or stocktake date range.
- `hike_list_register_closures`: List register closures. List register closures (end-of-day till reports with counted and expected takings per payment type). Filter by outlet or closure date range.
- `hike_get_register_closure`: Get a register closure. Fetch one register closure by id.
- `hike_list_payment_types`: List payment types. List the store's payment types (cash, card, etc.).
- `hike_list_taxes`: List taxes. List the store's tax rates.
- `hike_get_gift_card_by_number`: Get a gift card by number. Look up a gift card by its card number: balance, status and expiry.

### Changes data (1)

- `hike_create_customer`: Create a customer. WRITE: create a NEW customer in Hike. It never updates or overwrites an existing customer (no id is sent), so check hike\_list\_customers first (filter by name, email or code) to avoid a duplicate. Needs at least a name, company name or email. Hike: POST /customers/createOrUpdate without an id.

### Your UsefulAPI plan (4)

- `hike_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hike_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hike POS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hike_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hike POS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hike_cancel_subscription`: Cancel the paid plan. Cancel every paid Hike POS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hike\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hike POS in Claude or ChatGPT?

Compare sales across outlets for a day. Find products below their reorder level. Check one SKU at every outlet. Review customers and their balances. Review stocktakes and register closures. Add a new customer after a duplicate check. See [what you can do](https://usefulapi.io/hike-pos/#uses) for the details.

### Is this an official Hike POS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hike POS. The server calls the Hike POS API with your own Hike POS access, so it sees only the data that your account can see.

### How do I connect Hike POS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hike POS by UsefulAPI** and the URL `https://hike-pos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Hike POS** app's client ID and secret, then sign in and approve the access. Then turn on **Hike POS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hike-pos https://hike-pos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hike-pos/#connect).

### How do I connect Hike POS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hike POS by UsefulAPI** and the URL `https://hike-pos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Hike POS** app's client ID and secret, then sign in and approve the access. Then install **Hike POS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hike POS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Hike POS API app (see [Before you connect](https://usefulapi.io/hike-pos/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Hike POS account with API access and your own Hike POS API app (its client ID and secret). See [Before you connect](https://usefulapi.io/hike-pos/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Hike POS app's client ID and secret, then sign in with your Hike POS account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hike POS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hike POS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Hike POS at any time.

### Can the AI change my Hike POS data?

Yes, if you approve it. 1 of the 31 Hike POS tools can create or change data. The other 30 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hike_usage_status` is free). They do not change the limits of the Hike POS API, which still apply. Each subscription covers this Hike POS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hike_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hike_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hike_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hike POS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hike_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hike POS MCP server page](https://usefulapi.io/hike-pos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
