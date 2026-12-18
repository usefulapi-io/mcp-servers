# Veeqo MCP server

> Read Veeqo orders, products, stock, warehouses, customers and POs; add notes, tag, set stock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Veeqo).

- Server URL: https://veeqo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/veeqo/

## Connect Veeqo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Veeqo by UsefulAPI, URL https://veeqo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Veeqo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fveeqo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http veeqo https://veeqo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install veeqo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Veeqo by UsefulAPI' https://veeqo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add veeqo --url https://veeqo.usefulapi.io/mcp`, then `codex mcp login veeqo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Veeqo by UsefulAPI, URL https://veeqo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Veeqo by UsefulAPI, URL https://veeqo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://veeqo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Veeqo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Veeqo → **Settings → Users** → your user → **Refresh API Key**. The key acts with that user's permissions; a dedicated user makes its activity easy to track. Your key is used only to call the Veeqo API on your behalf; it is never shown to anyone.

## Example requests

- How many orders came in today and which are still unshipped?
- Which products are running low on stock in my main warehouse?
- Show the tracking events for order 5012.
- Add a note to order 5012: customer asked for gift wrapping.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this Veeqo server only.

## Tools (26)

### Read only (19)

- `veeqo_get_company`: Get company. The Veeqo company this API key belongs to: id, name, product (e.g. veeqo-shipping), paying/trial state, address and company settings (currency, weight/dimension units, timezone). The employee list and billing internals are not returned.
- `veeqo_list_stores`: List stores (sales channels). List the sales channels (stores) connected to Veeqo — Amazon, eBay, Shopify, POS, etc. — with id, name, type and state. Use the ids to filter orders by store. Marketplace credentials and integration settings are never returned.
- `veeqo_list_warehouses`: List warehouses. List warehouses with address, phone and dispatch cut-off times. Use the ids for stock levels and warehouse filters.
- `veeqo_get_warehouse`: Get warehouse. One warehouse by id.
- `veeqo_list_orders`: List orders. List or search orders, newest first, with line items, customer, delivery address, store, allocations and shipments (tracking numbers). Filter by status, store, tag, free text, created/due date or update time.
- `veeqo_get_order`: Get order. One order by id: status, totals, line items (sellable ids, SKUs, quantities), customer and delivery address, store, notes, tags, allocations and shipments with tracking numbers.
- `veeqo_get_order_returns`: Get order returns. Returns (RMAs) recorded on an order for one of its sellables: return number, status, reason, returned line items and received quantities. Veeqo's reference requires the sellable id (an order line item's sellable.id).
- `veeqo_get_shipment_tracking`: Get shipment tracking. Tracking events (timestamp, status, description, location) for a shipment. Available when the label was bought in Veeqo. The shipment id is in an order's allocations\[\].shipment.
- `veeqo_list_products`: List products. List or search products with their sellables (variants): SKU, UPC, price, cost, and per-warehouse stock entries (physical, allocated, available).
- `veeqo_get_product`: Get product. One product by id with all sellables (variants), prices, weights, customs data and stock entries per warehouse.
- `veeqo_get_stock_entry`: Get stock level. Stock of one sellable (variant) in one warehouse: physical, allocated, available, incoming (purchase orders) and in-transit levels, bin location and the low-stock flag.
- `veeqo_list_customers`: List customers. List or search customers with email, phone, billing address and shipping addresses.
- `veeqo_get_customer`: Get customer. One customer by id with billing and shipping addresses and notes.
- `veeqo_list_suppliers`: List suppliers. List suppliers with address, sales/accounting contacts, currency, credit limit and open/completed purchase-order counts (bank details are not returned). Paid Veeqo plans only.
- `veeqo_get_supplier`: Get supplier. One supplier by id (bank details are not returned). Paid Veeqo plans only.
- `veeqo_list_purchase_orders`: List purchase orders. List or search purchase orders with supplier, destination warehouse and line items (ordered/received quantities, cost). Search-index backed, so a just-changed PO may be stale here — confirm with veeqo\_get\_purchase\_order. Paid Veeqo plans only.
- `veeqo_get_purchase_order`: Get purchase order. One purchase order by id with supplier, destination warehouse and every line item. Paid Veeqo plans only.
- `veeqo_list_tags`: List tags. All tags in the account (id, name, colour, how many records use it). Use the ids with veeqo\_tag\_orders.
- `veeqo_list_delivery_methods`: List delivery methods. List the delivery methods orders can use (id, name, cost).

### Changes data (3)

- `veeqo_set_stock_level`: Set stock level. WRITE: set the physical stock level of ONE sellable in ONE warehouse (a stock count correction), optionally its bin location. This overwrites the current on-hand quantity, and Veeqo may push the new available stock to the connected sales channels. The entry's infinite-stock setting is read first and kept as it is (this tool never changes it). Veeqo marks this endpoint 'Paid plan only'. GET then PUT /sellables/{sellable\_id}/warehouses/{warehouse\_id}/stock\_entry.
- `veeqo_add_order_note`: Add order note. WRITE: add an internal (employee) note to an order, e.g. 'Customer asked for gift wrap'. It is visible to your Veeqo team on the order; it is not emailed to the customer. Notes cannot be deleted through the API.
- `veeqo_tag_orders`: Tag orders. WRITE: apply existing tags (ids from veeqo\_list\_tags) to up to 50 orders. Tags can drive Veeqo automation rules and filters. Tagging an order that already has the tag changes nothing.

### Your UsefulAPI plan (4)

- `veeqo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `veeqo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Veeqo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `veeqo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Veeqo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `veeqo_cancel_subscription`: Cancel the paid plan. Cancel every paid Veeqo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run veeqo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Veeqo in Claude or ChatGPT?

Find orders that are not shipped yet. Find products that are running low on stock. Track an order's shipments and returns. Review purchase orders and what was received. Correct the stock level of a product. Add a note to an order or tag orders. See [what you can do](https://usefulapi.io/veeqo/#uses) for the details.

### Is this an official Veeqo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Veeqo. The server calls the Veeqo API with your own Veeqo access, so it sees only the data that your account can see.

### How do I connect Veeqo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Veeqo by UsefulAPI** and the URL `https://veeqo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Veeqo API key**. Then turn on **Veeqo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http veeqo https://veeqo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/veeqo/#connect).

### How do I connect Veeqo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Veeqo by UsefulAPI** and the URL `https://veeqo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Veeqo API key**. Then install **Veeqo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Veeqo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Veeqo API key**. See [Before you connect](https://usefulapi.io/veeqo/#setup) for where to find it.

### Do I put my Veeqo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Veeqo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Veeqo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Veeqo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Veeqo.

### Can the AI change my Veeqo data?

Yes, if you approve it. 3 of the 22 Veeqo tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`veeqo_usage_status` is free). They do not change the limits of the Veeqo API, which still apply. Each subscription covers this Veeqo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `veeqo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `veeqo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `veeqo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Veeqo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `veeqo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Veeqo MCP server page](https://usefulapi.io/veeqo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
