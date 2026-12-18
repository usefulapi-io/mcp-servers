# Ordoro MCP server

> Read Ordoro orders, products, shipments, suppliers and purchase orders; tag and comment on orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ordoro).

- Server URL: https://ordoro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ordoro/

## Connect Ordoro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ordoro by UsefulAPI, URL https://ordoro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ordoro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fordoro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ordoro https://ordoro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ordoro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ordoro by UsefulAPI' https://ordoro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ordoro --url https://ordoro.usefulapi.io/mcp`, then `codex mcp login ordoro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ordoro by UsefulAPI, URL https://ordoro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ordoro by UsefulAPI, URL https://ordoro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ordoro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Ordoro → **Settings → Account Settings → API Keys** (the Ordoro API is on the Premium plan and above). Your key is used only to call the Ordoro API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many orders are waiting to be fulfilled right now?
- Which products are low on available stock?
- Show the tracking details for order 1042.
- Add a note to order 1-1042 saying the customer called about delivery.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this Ordoro server only.

## Tools (22)

### Read only (15)

- `ordoro_list_orders`: List orders. List orders across all sales channels, newest first by default. Filter by status (awaiting\_fulfillment, shipped, cancelled, dropshipment\_requested, all), free-text search, SKU, tag, warehouse, and created/updated/shipped date ranges. Returns { count, limit, offset, order: \[...\] } with lines, addresses, shipping\_info (tracking), tags and financials.
- `ordoro_get_order`: Get an order. Get one order by order number: status, lines (SKU, quantity, price), shipping/billing address, warehouse, shipping\_info (carrier, tracking number, ship date, cost), comments, tags, financials and dropship info.
- `ordoro_get_order_counts`: Get order counts by status. Count orders per status: all, awaiting\_fulfillment, shipped, unprinted\_shipped, cancelled, dropshipment\_requested. A quick fulfillment-backlog overview.
- `ordoro_get_order_tracking`: Get an order's shipment tracking. Get the shipment and tracking details of one order: carrier, shipping method, tracking number and tracking URL, ship date, estimated delivery, label cost, plus any return shipment and dropship info. Ordoro API: GET /v3/order/{order\_number} (shipping\_info).
- `ordoro_list_order_comments`: List an order's comments. List the comments (internal notes and the order's activity log) of one order, with user and date. Paginated: returns { count, limit, offset, comment: \[...\] }; use offset for the next page.
- `ordoro_list_order_tags`: List order tags. List the account's order tags (id, name, color). Use the id with ordoro\_add\_order\_tag / ordoro\_remove\_order\_tag.
- `ordoro_list_products`: List products and inventory. List products with inventory totals (total\_on\_hand, available\_on\_hand, total\_committed, total\_allocated, to\_be\_shipped, po\_total\_committed). Filter by search, active, low inventory, oversold, needs\_sync, warehouse, supplier, tag, kit status and updated date. Returns { count, limit, offset, products: \[...\] }.
- `ordoro_get_product`: Get a product with stock per warehouse. Get one product by SKU: price, cost, weight and dimensions, inventory totals, stock per warehouse (on hand, available, committed, location), suppliers, kit components and sales-channel links.
- `ordoro_list_warehouses`: List warehouses. List warehouses (ship-from locations) with id, name, address and whether each is the default.
- `ordoro_list_suppliers`: List suppliers. List suppliers and dropshippers with id, company name, address, contact email and dropship settings.
- `ordoro_get_supplier`: Get a supplier. Get one supplier by id, with address, contact details and dropship/PO settings.
- `ordoro_list_shippers`: List shipping carrier accounts. List the carrier accounts (shippers) connected to Ordoro: UPS, FedEx, USPS (Endicia/Pitney), DHL, Canada Post, Australia Post, Amazon, Sendle. Returns id, name, vendor, archive/created/updated dates and hidden shipping methods only (carrier credentials are never returned).
- `ordoro_list_purchase_orders`: List purchase orders. List purchase orders to suppliers with status (unsent, sent, partial, received, cancelled), supplier, lines and expected delivery. Filter by status, SKU, tag, search and updated date.
- `ordoro_get_purchase_order`: Get a purchase order. Get one purchase order by its PO id: supplier, warehouse, status, lines (SKU, quantity ordered/received, unit price), shipping/payment method and dates.
- `ordoro_list_return_orders`: List return orders (RMAs). List return orders (RMAs) with reference id, status, original order, lines and return label info.

### Changes data (3)

- `ordoro_add_order_comment`: Add a comment to an order. WRITE: add an internal comment to an order (visible to the team in Ordoro, not sent to the customer). Each call adds a new comment.
- `ordoro_add_order_tag`: Tag an order. WRITE: apply an existing order tag (by id, from ordoro\_list\_order\_tags) to an order, for example to put it on hold or route it. Returns the order's tags.
- `ordoro_remove_order_tag`: Remove a tag from an order. WRITE: remove a tag (by id) from an order. The tag itself stays defined.

### Your UsefulAPI plan (4)

- `ordoro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ordoro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ordoro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ordoro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ordoro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ordoro_cancel_subscription`: Cancel the paid plan. Cancel every paid Ordoro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ordoro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ordoro in Claude or ChatGPT?

See the fulfillment backlog. Find an order and its shipment tracking. Find products with low or oversold stock. Review purchase orders to suppliers. Review return orders (RMAs). Add or remove order tags, or add internal comments. See [what you can do](https://usefulapi.io/ordoro/#uses) for the details.

### Is this an official Ordoro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ordoro. The server calls the Ordoro API with your own Ordoro access, so it sees only the data that your account can see.

### How do I connect Ordoro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ordoro by UsefulAPI** and the URL `https://ordoro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client Secret**. Then turn on **Ordoro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ordoro https://ordoro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ordoro/#connect).

### How do I connect Ordoro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ordoro by UsefulAPI** and the URL `https://ordoro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client Secret**. Then install **Ordoro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ordoro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/ordoro/#setup) for where to find them.

### Do I put my Ordoro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ordoro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ordoro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ordoro.

### Can the AI change my Ordoro data?

Yes, if you approve it. 3 of the 18 Ordoro tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ordoro_usage_status` is free). They do not change the limits of the Ordoro API, which still apply. Each subscription covers this Ordoro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ordoro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ordoro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ordoro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ordoro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ordoro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ordoro MCP server page](https://usefulapi.io/ordoro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
