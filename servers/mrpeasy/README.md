# MRPeasy MCP server

> Read stock levels, customer and purchase orders, bills of materials and shipments in MRPeasy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MRPeasy).

- Server URL: https://mrpeasy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mrpeasy/

## Connect MRPeasy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MRPeasy by UsefulAPI, URL https://mrpeasy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MRPeasy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmrpeasy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mrpeasy https://mrpeasy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mrpeasy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MRPeasy by UsefulAPI' https://mrpeasy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mrpeasy --url https://mrpeasy.usefulapi.io/mcp`, then `codex mcp login mrpeasy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MRPeasy by UsefulAPI, URL https://mrpeasy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MRPeasy by UsefulAPI, URL https://mrpeasy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mrpeasy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MRPeasy API key** and **MRPeasy API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in MRPeasy → **Settings → Integration → API access**. The API needs the **Unlimited** plan. Your key and secret are used only to call MRPeasy on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which stock items are at or below their minimum quantity right now?
- Show me the open customer orders for next week and what is still not booked.
- List the purchase orders waiting for delivery from our top vendors.
- Which manufacturing orders are running late, and by how many days?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MRPeasy server only.

## Tools (27)

### Read only (23)

- `mrpeasy_list_sites`: List sites. List the sites (warehouses and production locations) in the MRPeasy account. Uses GET /sites.
- `mrpeasy_get_site`: Get a site. Get one site by id. Uses GET /sites/{site\_id}.
- `mrpeasy_list_customers`: List customers. List customers, with optional filters on code, title, contact details and creation date. Uses GET /customers.
- `mrpeasy_get_customer`: Get a customer. Get one customer by id. Uses GET /customers/{customer\_id}.
- `mrpeasy_list_customer_orders`: List customer orders. List customer orders (sales orders), with optional filters on code, customer, dates and product. Uses GET /customer-orders.
- `mrpeasy_get_customer_order`: Get a customer order. Get one customer order by id, with its lines. Uses GET /customer-orders/{customer\_order\_id}.
- `mrpeasy_list_sales_invoices`: List sales invoices. List sales invoices, with optional filters on code, customer, order and dates. Uses GET /invoices.
- `mrpeasy_get_sales_invoice`: Get a sales invoice. Get one sales invoice by id. Uses GET /invoices/{invoice\_id}.
- `mrpeasy_list_stock_items`: List stock items. List stock items (products, materials and semi-finished goods), with optional filters on code, title, group and barcode. Uses GET /items.
- `mrpeasy_get_stock_item`: Get a stock item. Get one stock item by product id, with its variations. Uses GET /items/{product\_id}.
- `mrpeasy_list_inventory`: List inventory. List on-hand inventory per stock item, as of a date (UNIX timestamp; default today). Uses GET /inventory.
- `mrpeasy_get_inventory_item`: Get inventory of a stock item. Get the on-hand inventory of one stock item by article id, optionally for one date and site. Uses GET /inventory/{article\_id}.
- `mrpeasy_list_critical_inventory`: List critical on-hand stock. List stock items on the critical on-hand report (stock at or below the minimum quantity set in MRPeasy). Uses GET /inventory/critical.
- `mrpeasy_list_boms`: List bills of materials. List bills of materials (BOMs), with optional filters on code, title and the product they make. Uses GET /boms.
- `mrpeasy_get_bom`: Get a bill of materials. Get one bill of materials by id, with its components. Uses GET /boms/{bom\_id}.
- `mrpeasy_list_manufacturing_orders`: List manufacturing orders. List manufacturing orders (production orders), with optional filters on code, product, customer order and dates. Uses GET /manufacturing-orders.
- `mrpeasy_get_manufacturing_order`: Get a manufacturing order. Get one manufacturing order by id, with its operations and parts. Uses GET /manufacturing-orders/{manufacturing\_order\_id}.
- `mrpeasy_list_purchase_orders`: List purchase orders. List purchase orders, with optional filters on code, vendor, dates and free text. Uses GET /purchase-orders.
- `mrpeasy_get_purchase_order`: Get a purchase order. Get one purchase order by id, with its lines. Uses GET /purchase-orders/{purchase\_order\_id}.
- `mrpeasy_list_vendors`: List vendors. List vendors (suppliers), with optional filters on code, name and contact details. Uses GET /vendors.
- `mrpeasy_get_vendor`: Get a vendor. Get one vendor by id. Uses GET /vendors/{vendor\_id}.
- `mrpeasy_list_shipments`: List shipments. List shipments, with optional filters on code, linked order, tracking number and dates. Uses GET /shipments.
- `mrpeasy_get_shipment`: Get a shipment. Get one shipment by id. Uses GET /shipments/{shipment\_id}.

### Your UsefulAPI plan (4)

- `mrpeasy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mrpeasy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MRPeasy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mrpeasy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MRPeasy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mrpeasy_cancel_subscription`: Cancel the paid plan. Cancel every paid MRPeasy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mrpeasy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MRPeasy in Claude or ChatGPT?

Spot stock at or below its minimum. Follow customer orders and sales invoices. Track purchase orders from vendors. Review manufacturing orders and their bills of materials. Trace shipments to their orders. See [what you can do](https://usefulapi.io/mrpeasy/#uses) for the details.

### Is this an official MRPeasy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MRPeasy. The server calls the MRPeasy API with your own MRPeasy access, so it sees only the data that your account can see.

### How do I connect MRPeasy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MRPeasy by UsefulAPI** and the URL `https://mrpeasy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MRPeasy API key** and **MRPeasy API secret**. Then turn on **MRPeasy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mrpeasy https://mrpeasy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mrpeasy/#connect).

### How do I connect MRPeasy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MRPeasy by UsefulAPI** and the URL `https://mrpeasy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MRPeasy API key** and **MRPeasy API secret**. Then install **MRPeasy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MRPeasy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MRPeasy API key** and **MRPeasy API secret**. See [Before you connect](https://usefulapi.io/mrpeasy/#setup) for where to find them.

### Do I put my MRPeasy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MRPeasy API key** and **MRPeasy API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MRPeasy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MRPeasy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MRPeasy.

### Can the AI change my MRPeasy data?

All 23 MRPeasy tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mrpeasy_usage_status` is free). They do not change the limits of the MRPeasy API, which still apply. Each subscription covers this MRPeasy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mrpeasy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mrpeasy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mrpeasy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MRPeasy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mrpeasy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MRPeasy MCP server page](https://usefulapi.io/mrpeasy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
