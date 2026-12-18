# Chainlink WMS MCP server

> Read products, stock, receipts and pickings; create and update products in Chainlink WMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Chainlink WMS).

- Server URL: https://chainlink-wms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/chainlink-wms/

## Connect Chainlink WMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Chainlink WMS by UsefulAPI, URL https://chainlink-wms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Chainlink%20WMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchainlink-wms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http chainlink-wms https://chainlink-wms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install chainlink-wms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Chainlink WMS by UsefulAPI' https://chainlink-wms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add chainlink-wms --url https://chainlink-wms.usefulapi.io/mcp`, then `codex mcp login chainlink-wms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Chainlink WMS by UsefulAPI, URL https://chainlink-wms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Chainlink WMS by UsefulAPI, URL https://chainlink-wms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://chainlink-wms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Chainlink WMS instance name**, **API client ID** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The instance name is the subdomain of your address: for **empresa.chainlink.mx**, enter **empresa**. Create the client in your Chainlink instance under **Configuración › Clientes API**; Chainlink shows the secret only once. Give it only the scopes you need (for example products:read, stocks:read). This server reads data and can create or update products. Companies that use their own domain are not supported yet.

## Example requests

- How much stock do we have of product ABC-100 across all warehouses?
- Which receipts were posted to the warehouse this week?
- Show the exit documents from the ERP that are still open.
- Which pickings and waves are running right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Chainlink WMS server only.

## Tools (26)

### Read only (20)

- `chainlinkwms_list_products`: List products. List products (catalog items) of the company. Filter by text, exact code, barcode or type.
- `chainlinkwms_get_product`: Get a product. Get one product by id.
- `chainlinkwms_list_product_categories`: List product categories. List product categories.
- `chainlinkwms_list_stock_levels`: List stock levels. Stock on hand per product, optionally for one warehouse. Good for 'how much do we have of X'.
- `chainlinkwms_list_stocks`: List stock records. List stock records by product, warehouse, bin, batch, serial and status.
- `chainlinkwms_list_warehouses`: List warehouses. List warehouses of the company.
- `chainlinkwms_list_warehouse_positions`: List warehouse positions. List storage positions (bins and locations) in the warehouses.
- `chainlinkwms_list_entry_documents`: List entry documents. List entry documents (incoming goods: purchase orders and receipts from the ERP).
- `chainlinkwms_get_entry_document`: Get an entry document. Get one entry document by id, with its lines.
- `chainlinkwms_list_receipts`: List receipts. List receipts (goods actually received into the warehouse).
- `chainlinkwms_get_receipt`: Get a receipt. Get one receipt by id.
- `chainlinkwms_list_exit_documents`: List exit documents. List exit documents (outgoing goods: sales orders and shipments for the ERP).
- `chainlinkwms_get_exit_document`: Get an exit document. Get one exit document by id, with its lines.
- `chainlinkwms_list_pickings`: List pickings. List pickings (goods picked for shipment).
- `chainlinkwms_get_picking`: Get a picking. Get one picking by id.
- `chainlinkwms_list_waves`: List waves. List picking waves (batches of orders picked together).
- `chainlinkwms_list_transfers`: List transfers. List stock transfers between warehouses (executed moves).
- `chainlinkwms_list_transfer_orders`: List transfer orders. List transfer orders (planned moves between warehouses).
- `chainlinkwms_list_clients`: List clients. List customers (clients) of the company.
- `chainlinkwms_list_providers`: List providers. List suppliers (providers) of the company.

### Changes data (2)

- `chainlinkwms_create_product`: Create a product. Create one product in the catalog (write). Needs name and item\_code (or sku). Chainlink WMS: POST /products, scope products:write.
- `chainlinkwms_update_product`: Update a product. Change fields of one product (write). Only the fields you pass change. Chainlink WMS: PATCH /products/{id}, scope products:write.

### Your UsefulAPI plan (4)

- `chainlinkwms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `chainlinkwms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Chainlink WMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `chainlinkwms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Chainlink WMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `chainlinkwms_cancel_subscription`: Cancel the paid plan. Cancel every paid Chainlink WMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run chainlinkwms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Chainlink WMS in Claude or ChatGPT?

Check how much stock of a product is on hand. Follow goods coming in and going out. Watch pickings and picking waves. Find where a product is stored. Create a product or update its fields. See [what you can do](https://usefulapi.io/chainlink-wms/#uses) for the details.

### Is this an official Chainlink WMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Chainlink WMS. The server calls the Chainlink WMS API with your own Chainlink WMS access, so it sees only the data that your account can see.

### How do I connect Chainlink WMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Chainlink WMS by UsefulAPI** and the URL `https://chainlink-wms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Chainlink WMS instance name**, **API client ID** and **API client secret**. Then turn on **Chainlink WMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http chainlink-wms https://chainlink-wms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/chainlink-wms/#connect).

### How do I connect Chainlink WMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Chainlink WMS by UsefulAPI** and the URL `https://chainlink-wms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Chainlink WMS instance name**, **API client ID** and **API client secret**. Then install **Chainlink WMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Chainlink WMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Chainlink WMS instance name**, **API client ID** and **API client secret**. See [Before you connect](https://usefulapi.io/chainlink-wms/#setup) for where to find them.

### Do I put my Chainlink WMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Chainlink WMS instance name**, **API client ID** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Chainlink WMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Chainlink WMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Chainlink WMS.

### Can the AI change my Chainlink WMS data?

Yes, if you approve it. 2 of the 22 Chainlink WMS tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`chainlinkwms_usage_status` is free). They do not change the limits of the Chainlink WMS API, which still apply. Each subscription covers this Chainlink WMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `chainlinkwms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `chainlinkwms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `chainlinkwms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Chainlink WMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `chainlinkwms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Chainlink WMS MCP server page](https://usefulapi.io/chainlink-wms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
