# Mintsoft MCP server

> Read orders, products, stock, ASNs and returns; add order comments and tags in Mintsoft. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mintsoft).

- Server URL: https://mintsoft.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mintsoft/

## Connect Mintsoft to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mintsoft by UsefulAPI, URL https://mintsoft.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mintsoft%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmintsoft.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mintsoft https://mintsoft.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mintsoft@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mintsoft by UsefulAPI' https://mintsoft.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mintsoft --url https://mintsoft.usefulapi.io/mcp`, then `codex mcp login mintsoft`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mintsoft by UsefulAPI, URL https://mintsoft.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mintsoft by UsefulAPI, URL https://mintsoft.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mintsoft.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mintsoft static API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Set a Mintsoft password, create a key with POST /api/Auth, then ask Mintsoft support to make it static (a default key expires after 24 hours). Your key is used only to call the API for you and to derive a private account id.

## Example requests

- Which orders are still waiting to be despatched, oldest first?
- How much stock of SKU ABC-123 do we hold in each warehouse?
- Find the order with tracking number 1Z999 and show its shipments.
- List the inbound ASNs that are not booked in yet.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mintsoft server only.

## Tools (26)

### Read only (20)

- `mintsoft_list_clients`: List clients. List clients (the customers of a 3PL warehouse).
- `mintsoft_list_warehouses`: List warehouses. List warehouses with their ids. Use the ids for stock and order filters.
- `mintsoft_list_courier_services`: List courier services. List courier services with ids (for the order filter CourierServiceId).
- `mintsoft_list_order_statuses`: List order statuses. List order statuses with ids (for the order filter OrderStatusId).
- `mintsoft_list_asn_statuses`: List ASN statuses. List ASN (inbound shipment) statuses with ids.
- `mintsoft_list_orders`: List orders. List orders, newest first unless sort\_oldest\_first. Filter by status, client, warehouse, courier service, dates and tags. Use a 0 id for 'all'.
- `mintsoft_search_orders`: Search orders. Find orders by order number, tracking number or external order reference. Returns up to 10 orders, newest first.
- `mintsoft_get_order`: Get an order. Get one order by its Mintsoft order id, with address, status, courier and items.
- `mintsoft_get_order_comments`: Get order comments. List the comments on an order.
- `mintsoft_get_order_shipments`: Get order shipments. List the shipments of an order (courier, tracking numbers, parcels).
- `mintsoft_list_products`: List products. List products (SKUs), 100 per page.
- `mintsoft_search_products`: Search products. Search products by SKU or name.
- `mintsoft_get_product`: Get a product. Get one product by its Mintsoft product id.
- `mintsoft_get_stock_levels`: Get stock levels. Get stock levels, optionally for one warehouse, product or SKU, with a breakdown by batch, serial or best-before date.
- `mintsoft_get_product_inventory`: Get product inventory records. Get the inventory records (locations and quantities) of one product.
- `mintsoft_list_stock_movements`: List stock movements. List the stock movements in one warehouse, optionally for one product or since a date.
- `mintsoft_list_asns`: List ASNs. List ASNs (advance shipping notices: inbound stock).
- `mintsoft_get_asn`: Get an ASN. Get one ASN by id, with items and status.
- `mintsoft_list_returns`: List returns. List customer returns.
- `mintsoft_get_return`: Get a return. Get one return by id.

### Changes data (2)

- `mintsoft_add_order_comment`: Add an order comment. WRITE: add a comment to an order. Each call adds one more comment (not idempotent). Set admin true for an internal admin comment.
- `mintsoft_add_order_tag`: Add an order tag. WRITE: add a tag to an order. Adding a tag that exists is safe to repeat.

### Your UsefulAPI plan (4)

- `mintsoft_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mintsoft_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mintsoft tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mintsoft_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mintsoft (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mintsoft_cancel_subscription`: Cancel the paid plan. Cancel every paid Mintsoft subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mintsoft\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mintsoft in Claude or ChatGPT?

Track an order. Check stock levels. Review stock movements. Check inbound deliveries. Review returns. Flag an order for the team. See [what you can do](https://usefulapi.io/mintsoft/#uses) for the details.

### Is this an official Mintsoft product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mintsoft. The server calls the Mintsoft API with your own Mintsoft access, so it sees only the data that your account can see.

### How do I connect Mintsoft to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mintsoft by UsefulAPI** and the URL `https://mintsoft.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mintsoft static API key**. Then turn on **Mintsoft by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mintsoft https://mintsoft.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mintsoft/#connect).

### How do I connect Mintsoft to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mintsoft by UsefulAPI** and the URL `https://mintsoft.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mintsoft static API key**. Then install **Mintsoft by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mintsoft MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mintsoft static API key**. See [Before you connect](https://usefulapi.io/mintsoft/#setup) for where to find it.

### Do I put my Mintsoft key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mintsoft static API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mintsoft credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mintsoft API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mintsoft.

### Can the AI change my Mintsoft data?

Yes, if you approve it. 2 of the 22 Mintsoft tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mintsoft_usage_status` is free). They do not change the limits of the Mintsoft API, which still apply. Each subscription covers this Mintsoft server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mintsoft_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mintsoft_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mintsoft_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mintsoft tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mintsoft_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mintsoft MCP server page](https://usefulapi.io/mintsoft/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
