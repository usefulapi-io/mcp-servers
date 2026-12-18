# Katana MRP MCP server

> Read stock, orders and products; create sales and manufacturing orders in Katana MRP. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Katana MRP).

- Server URL: https://katana-mrp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/katana-mrp/

## Connect Katana MRP to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Katana MRP by UsefulAPI, URL https://katana-mrp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Katana%20MRP%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkatana-mrp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http katana-mrp https://katana-mrp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install katana-mrp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Katana MRP by UsefulAPI' https://katana-mrp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add katana-mrp --url https://katana-mrp.usefulapi.io/mcp`, then `codex mcp login katana-mrp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Katana MRP by UsefulAPI, URL https://katana-mrp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Katana MRP by UsefulAPI, URL https://katana-mrp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://katana-mrp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Katana API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Katana, go to **Settings → API → API keys** and click **+ Add new API key**. API access needs a Professional plan or higher. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which products are below their reorder level, and which locations hold them?
- List the manufacturing orders that are still in progress and their deadlines.
- Which variants have negative stock right now?
- Create a sales order for 20 units of SKU ABC-100 for customer 4684002.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Katana MRP server only.

## Tools (27)

### Read only (20)

- `katana_list_products`: List products. List finished products (name, UoM, sellable/producible/purchasable flags, default supplier).
- `katana_get_product`: Get a product. Get one product by id, with its recipe-relevant fields.
- `katana_list_materials`: List materials. List raw materials (name, category, UoM, batch tracking, default supplier).
- `katana_get_material`: Get a material. Get one material by id.
- `katana_list_variants`: List variants. List variants (the stock-keeping level: SKU, sales and purchase price, product or material link).
- `katana_get_variant`: Get a variant. Get one variant by id, with SKU, prices and classification.
- `katana_list_sales_orders`: List sales orders. List sales orders, most recent first. Filter by order number, customer, location, status or creation window.
- `katana_get_sales_order`: Get a sales order. Get one sales order by id, with its rows and addresses.
- `katana_list_manufacturing_orders`: List manufacturing orders. List manufacturing orders (production jobs), most recent first.
- `katana_get_manufacturing_order`: Get a manufacturing order. Get one manufacturing order by id, with recipe and operation rows.
- `katana_list_purchase_orders`: List purchase orders. List purchase orders to suppliers, filterable by status, supplier, location or billing status.
- `katana_get_purchase_order`: Get a purchase order. Get one purchase order by id, with its rows.
- `katana_list_customers`: List customers. List customers (name, company, email, phone, currency).
- `katana_list_suppliers`: List suppliers. List suppliers (name, email, phone, addresses).
- `katana_list_inventory`: List stock levels. List current stock levels per variant and location (in stock, committed, expected).
- `katana_list_inventory_movements`: List inventory movements. List stock movements (what changed, when, and which order caused it).
- `katana_list_negative_stock`: List variants with negative stock. List variants whose stock balance went negative, with the date of the latest negative movement.
- `katana_list_stock_adjustments`: List stock adjustments. List stock adjustments (manual corrections to stock at a location).
- `katana_list_locations`: List locations. List locations (warehouses, factories, shops) with their flags for sales, manufacturing and purchasing.
- `katana_get_location`: Get a location. Get one location by id.

### Changes data (3)

- `katana_create_customer`: Create a customer. Create a customer record in Katana. Only `name` is required. This changes account data.
- `katana_create_sales_order`: Create a sales order. Create a sales order for an existing customer, with one or more rows (variant and quantity). The order and its rows are created together. This changes account data.
- `katana_create_manufacturing_order`: Create a manufacturing order. Create a manufacturing order (production job) for a producible variant at a location. Katana fills the recipe and operation rows from the product recipe. This changes account data.

### Your UsefulAPI plan (4)

- `katana_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `katana_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Katana MRP tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `katana_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Katana MRP (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `katana_cancel_subscription`: Cancel the paid plan. Cancel every paid Katana MRP subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run katana\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Katana MRP in Claude or ChatGPT?

Check stock levels and negative stock. Trace what changed a stock level. Track manufacturing orders in progress. Create a sales order for a customer. Create a manufacturing order. See [what you can do](https://usefulapi.io/katana-mrp/#uses) for the details.

### Is this an official Katana MRP product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Katana MRP. The server calls the Katana MRP API with your own Katana MRP access, so it sees only the data that your account can see.

### How do I connect Katana MRP to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Katana MRP by UsefulAPI** and the URL `https://katana-mrp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Katana API key**. Then turn on **Katana MRP by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http katana-mrp https://katana-mrp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/katana-mrp/#connect).

### How do I connect Katana MRP to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Katana MRP by UsefulAPI** and the URL `https://katana-mrp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Katana API key**. Then install **Katana MRP by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Katana MRP MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Katana API key**. See [Before you connect](https://usefulapi.io/katana-mrp/#setup) for where to find it.

### Do I put my Katana MRP key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Katana API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Katana MRP credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Katana MRP API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Katana MRP.

### Can the AI change my Katana MRP data?

Yes, if you approve it. 3 of the 23 Katana MRP tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`katana_usage_status` is free). They do not change the limits of the Katana MRP API, which still apply. Each subscription covers this Katana MRP server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `katana_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `katana_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `katana_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Katana MRP tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `katana_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Katana MRP MCP server page](https://usefulapi.io/katana-mrp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
