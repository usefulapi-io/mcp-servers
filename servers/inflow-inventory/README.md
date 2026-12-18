# inFlow Inventory MCP server

> Read products, stock, orders and vendors; adjust stock and update products in inFlow Inventory. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by inFlow Inventory).

- Server URL: https://inflow-inventory.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/inflow-inventory/

## Connect inFlow Inventory to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name inFlow Inventory by UsefulAPI, URL https://inflow-inventory.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=inFlow%20Inventory%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finflow-inventory.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http inflow-inventory https://inflow-inventory.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install inflow-inventory@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'inFlow Inventory by UsefulAPI' https://inflow-inventory.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add inflow-inventory --url https://inflow-inventory.usefulapi.io/mcp`, then `codex mcp login inflow-inventory`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name inFlow Inventory by UsefulAPI, URL https://inflow-inventory.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name inFlow Inventory by UsefulAPI, URL https://inflow-inventory.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://inflow-inventory.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **inFlow API key** and **inFlow companyId (GUID)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key on the inFlow **Integrations** page (an administrator account). The companyId is shown in the API keys section of that page. The key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which products are below their reorder level at the main warehouse?
- Show me the stock on hand for SKU-1042 across all locations.
- List the sales orders still waiting to ship and their customers.
- Create a stock adjustment that removes 3 damaged units of product X from the main location.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this inFlow Inventory server only.

## Tools (25)

### Read only (17)

- `inflow_list_products`: List products. List products (SKUs) in the inFlow company, with name, SKU, category, unit of measure and tracking flags. Use this first to find productId values.
- `inflow_get_product`: Get a product. Get one product by productId, including its costs, prices and tracking settings.
- `inflow_get_product_summary`: Get product stock summary. Get stock levels for one product: quantity on hand, on order, reserved and on transfer. Optionally limit to one location.
- `inflow_list_customers`: List customers. List customers in the inFlow company.
- `inflow_get_customer`: Get a customer. Get one customer by customerId, with addresses, balances and default settings.
- `inflow_list_vendors`: List vendors. List vendors (suppliers) in the inFlow company.
- `inflow_get_vendor`: Get a vendor. Get one vendor by vendorId, with addresses, balances and lead time.
- `inflow_list_sales_orders`: List sales orders. List sales orders (and quotes) in the inFlow company.
- `inflow_get_sales_order`: Get a sales order. Get one sales order by salesOrderId, with its lines, payment status and shipping state.
- `inflow_list_purchase_orders`: List purchase orders. List purchase orders (and purchase quotes) in the inFlow company.
- `inflow_get_purchase_order`: Get a purchase order. Get one purchase order by purchaseOrderId, with its lines, receiving and payment state.
- `inflow_list_locations`: List locations. List stock locations (warehouses) in the inFlow company.
- `inflow_list_categories`: List product categories. List product categories in the inFlow company.
- `inflow_list_adjustment_reasons`: List stock adjustment reasons. List the reasons that a stock adjustment can use (for example damage or count correction).
- `inflow_list_stock_adjustments`: List stock adjustments. List stock adjustments (manual inventory corrections) with their lines.
- `inflow_list_stock_transfers`: List stock transfers. List stock transfers between locations.
- `inflow_list_manufacturing_orders`: List manufacturing orders. List manufacturing orders (production runs) in the inFlow company.

### Changes data (4)

- `inflow_upsert_product`: Create or update a product. Create a product (omit productId: a new GUID is generated) or update one (pass productId). Omitted fields keep their value on update. Set timestamp from a read to block overwriting a newer edit.
- `inflow_upsert_customer`: Create or update a customer. Create a customer (omit customerId) or update one (pass customerId). Omitted fields keep their value on update.
- `inflow_upsert_vendor`: Create or update a vendor. Create a vendor (omit vendorId) or update one (pass vendorId). Omitted fields keep their value on update.
- `inflow_create_stock_adjustment`: Create a stock adjustment. Change stock levels: add or remove quantity per product at one location, with a reason. Each line quantity is in the product's standard unit. Changes inventory at once.

### Your UsefulAPI plan (4)

- `inflow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `inflow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the inFlow Inventory tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `inflow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for inFlow Inventory (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `inflow_cancel_subscription`: Cancel the paid plan. Cancel every paid inFlow Inventory subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run inflow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with inFlow Inventory in Claude or ChatGPT?

Check stock levels for a product. Review sales orders waiting to ship. Review purchase orders and their supplier. Correct stock after a count or damage. Update a product record. See [what you can do](https://usefulapi.io/inflow-inventory/#uses) for the details.

### Is this an official inFlow Inventory product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by inFlow Inventory. The server calls the inFlow Inventory API with your own inFlow Inventory access, so it sees only the data that your account can see.

### How do I connect inFlow Inventory to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **inFlow Inventory by UsefulAPI** and the URL `https://inflow-inventory.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **inFlow API key** and **inFlow companyId (GUID)**. Then turn on **inFlow Inventory by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http inflow-inventory https://inflow-inventory.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/inflow-inventory/#connect).

### How do I connect inFlow Inventory to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **inFlow Inventory by UsefulAPI** and the URL `https://inflow-inventory.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **inFlow API key** and **inFlow companyId (GUID)**. Then install **inFlow Inventory by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted inFlow Inventory MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **inFlow API key** and **inFlow companyId (GUID)**. See [Before you connect](https://usefulapi.io/inflow-inventory/#setup) for where to find them.

### Do I put my inFlow Inventory key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **inFlow API key** and **inFlow companyId (GUID)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my inFlow Inventory credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the inFlow Inventory API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in inFlow Inventory.

### Can the AI change my inFlow Inventory data?

Yes, if you approve it. 4 of the 21 inFlow Inventory tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`inflow_usage_status` is free). They do not change the limits of the inFlow Inventory API, which still apply. Each subscription covers this inFlow Inventory server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `inflow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `inflow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `inflow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a inFlow Inventory tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `inflow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [inFlow Inventory MCP server page](https://usefulapi.io/inflow-inventory/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
