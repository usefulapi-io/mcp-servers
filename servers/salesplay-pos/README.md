# SalesPlay POS MCP server

> Read products, stock, receipts and customers; set stock and create products in SalesPlay POS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SalesPlay POS).

- Server URL: https://salesplay-pos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/salesplay-pos/

## Connect SalesPlay POS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SalesPlay POS by UsefulAPI, URL https://salesplay-pos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SalesPlay%20POS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsalesplay-pos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http salesplay-pos https://salesplay-pos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install salesplay-pos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SalesPlay POS by UsefulAPI' https://salesplay-pos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add salesplay-pos --url https://salesplay-pos.usefulapi.io/mcp`, then `codex mcp login salesplay-pos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SalesPlay POS by UsefulAPI, URL https://salesplay-pos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SalesPlay POS by UsefulAPI, URL https://salesplay-pos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://salesplay-pos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SalesPlay personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SalesPlay Back Office → **Integrations → Access Token** → Generate Token. The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which products are running low on stock in our main shop?
- List the receipts from yesterday and their payment types.
- Show yesterday's orders for shop 2.
- Add a new customer named Ada Lovelace with her e-mail address.
- Set the stock of product SKU-1042 in shop 2 to 25 units.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SalesPlay POS server only.

## Tools (30)

### Read only (23)

- `salesplay_get_merchant`: Get merchant account. Get the merchant account the access token belongs to. Good first call to confirm the connection.
- `salesplay_list_shops`: List shops. List the shops (outlets) of the merchant, with their details. SalesPlay API: GET /shops (filters in the request body).
- `salesplay_list_pos_devices`: List POS devices. List POS devices (tills) and the shop each one belongs to. SalesPlay API: GET /pos\_devices (filters in the request body).
- `salesplay_list_employees`: List employees. List employees (staff accounts) of the merchant. SalesPlay API: GET /employee (filters in the request body).
- `salesplay_list_products`: List products. List products with their codes, names, prices per shop, costs and stock settings. SalesPlay API: GET /products (filters in the request body).
- `salesplay_list_categories`: List categories. List product categories. SalesPlay API: GET /category (filters in the request body).
- `salesplay_list_sub_categories`: List sub-categories. List product sub-categories and the category each belongs to. SalesPlay API: GET /sub\_category (filters in the request body).
- `salesplay_list_measurements`: List measurements. List measurement units used for products (for example pieces, kilograms). SalesPlay API: GET /measurements (filters in the request body).
- `salesplay_list_taxes`: List taxes. List tax rules: names, rates, calculation methods and the shops they apply to. SalesPlay API: GET /taxes (filters in the request body).
- `salesplay_list_payment_types`: List payment types. List payment types (for example cash or card) configured for the merchant. SalesPlay API: GET /payment\_types (filters in the request body).
- `salesplay_list_order_types`: List order types. List order types (for example dine-in or takeaway). SalesPlay API: GET /order\_types (filters in the request body).
- `salesplay_list_modifiers`: List modifiers. List product modifier groups and their modifiers. SalesPlay API: GET /modifiers (filters in the request body).
- `salesplay_list_customers`: List customers. List customers with their contact details and tax numbers. SalesPlay API: GET /customers (filters in the request body).
- `salesplay_list_suppliers`: List suppliers. List suppliers with their contact details. SalesPlay API: GET /suppliers (filters in the request body).
- `salesplay_list_receipts`: List receipts. List sales receipts (each carries its order reference) in a date range, optionally by shop, or by receipt number. Pass created\_at\_min and created\_at\_max (created\_at\_max at most about one day after now), or receipt\_numbers. Page with limit and the returned cursor. SalesPlay API: GET /receipts (filters in the request body).
- `salesplay_list_void_receipts`: List voided receipts. List voided receipts in a date range, optionally by shop, or by receipt number. Pass created\_at\_min and created\_at\_max (created\_at\_max at most about one day after now), or receipt\_numbers. Page with limit and the returned cursor. SalesPlay API: GET /void\_receipts (filters in the request body).
- `salesplay_list_credit_notes`: List credit notes and refunds. List credit notes and refunds in a date range, optionally by shop, or by receipt number. Pass created\_at\_min and created\_at\_max (created\_at\_max at most about one day after now), or receipt\_numbers. Page with limit and the returned cursor. SalesPlay API: GET /credit\_note\_and\_refund (filters in the request body).
- `salesplay_list_orders`: List orders. List orders in a date range, optionally by shop or order number. created\_at\_min and created\_at\_max are required by SalesPlay (created\_at\_max at most about one day after now). Page with limit and the returned cursor. SalesPlay API: GET /orders (filters in the request body).
- `salesplay_list_online_order_status`: List online order status. List the status of online orders received from sales channels, by system unique id. SalesPlay API: GET /online\_order\_status (filters in the request body).
- `salesplay_list_shifts`: List shifts. List cash-desk shifts, optionally by shift id or POS device. SalesPlay API: GET /shifts (filters in the request body).
- `salesplay_list_inventory`: List inventory levels. List stock levels per product in one or more shops. shop\_ids is required. SalesPlay API: GET /inventory (filters in the request body).
- `salesplay_list_grn`: List goods received notes. List goods received notes (GRNs): stock received from suppliers. SalesPlay API: GET /grn (filters in the request body).
- `salesplay_list_purchase_orders`: List purchase orders. List purchase orders sent to suppliers. SalesPlay API: GET /purchase\_orders (filters in the request body).

### Changes data (3)

- `salesplay_create_customer`: Create a customer. Create a customer record. Only first\_name is required. Creates a new record each call.
- `salesplay_create_product`: Create a product. Create a product with its cost and its price in each listed shop. Stock tracking and flags default to off. Creates a new product each call.
- `salesplay_update_inventory`: Set inventory levels. Set the stock quantity of products in shops. Each item sets the absolute in\_stock value, so repeating the call gives the same result.

### Your UsefulAPI plan (4)

- `salesplay_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `salesplay_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SalesPlay POS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `salesplay_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SalesPlay POS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `salesplay_cancel_subscription`: Cancel the paid plan. Cancel every paid SalesPlay POS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run salesplay\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SalesPlay POS in Claude or ChatGPT?

Find products low on stock. Review the receipts of a shop. Add a product to the listed shops. Set the stock of a product in a shop. See [what you can do](https://usefulapi.io/salesplay-pos/#uses) for the details.

### Is this an official SalesPlay POS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SalesPlay POS. The server calls the SalesPlay POS API with your own SalesPlay POS access, so it sees only the data that your account can see.

### How do I connect SalesPlay POS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SalesPlay POS by UsefulAPI** and the URL `https://salesplay-pos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SalesPlay personal access token**. Then turn on **SalesPlay POS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http salesplay-pos https://salesplay-pos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/salesplay-pos/#connect).

### How do I connect SalesPlay POS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SalesPlay POS by UsefulAPI** and the URL `https://salesplay-pos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SalesPlay personal access token**. Then install **SalesPlay POS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SalesPlay POS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SalesPlay personal access token**. See [Before you connect](https://usefulapi.io/salesplay-pos/#setup) for where to find it.

### Do I put my SalesPlay POS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SalesPlay personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SalesPlay POS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SalesPlay POS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SalesPlay POS.

### Can the AI change my SalesPlay POS data?

Yes, if you approve it. 3 of the 26 SalesPlay POS tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`salesplay_usage_status` is free). They do not change the limits of the SalesPlay POS API, which still apply. Each subscription covers this SalesPlay POS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `salesplay_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `salesplay_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `salesplay_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SalesPlay POS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `salesplay_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SalesPlay POS MCP server page](https://usefulapi.io/salesplay-pos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
