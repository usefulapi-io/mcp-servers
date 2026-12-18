# PlentyONE MCP server

> Review PlentyONE orders, items, stock and contacts; add comments and update order status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PlentyONE).

- Server URL: https://plentymarkets.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/plentymarkets/

## Connect PlentyONE to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PlentyONE by UsefulAPI, URL https://plentymarkets.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PlentyONE%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplentymarkets.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http plentymarkets https://plentymarkets.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install plentymarkets@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PlentyONE by UsefulAPI' https://plentymarkets.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add plentymarkets --url https://plentymarkets.usefulapi.io/mcp`, then `codex mcp login plentymarkets`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PlentyONE by UsefulAPI, URL https://plentymarkets.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PlentyONE by UsefulAPI, URL https://plentymarkets.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://plentymarkets.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Plenty ID**, **Back end user name** and **Back end user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The plenty ID is the number in your system's address: p**12345**.my.plentysystems.com. Create a dedicated back end user for this under **Setup » Settings » User » Accounts** and give it only the REST API and the user rights you want the assistant to have (orders, items, stock, contacts); every right the user has, the assistant has. The REST API needs the Expand contract or higher. Your login is stored encrypted and used only to call your system on your behalf; it is never shown to anyone.

## Example requests

- Which orders from the last 3 days are still unpaid?
- Show order 4711 with its addresses, payments and comments.
- Which variations have less than 5 pieces in stock in warehouse 1?
- Find the contact with the email anna@example.com and list her last orders.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per system and API user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per system and API user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per system and API user, 1,000,000 tool calls / month

Each paid plan covers this PlentyONE server only.

## Tools (22)

### Read only (16)

- `plentymarkets_list_orders`: List orders. List orders (sales orders, returns, credit notes ...) with filters. Newest first with sort\_by createdAt and sort\_order desc. Returns {page, totalsCount, isLastPage, entries\[\]}; each entry has the id, typeId (1 = sales order), statusId, plentyId, createdAt, amounts and the order items unless add\_order\_items is false.
- `plentymarkets_get_order`: Get an order. Get one order by id: status, amounts, dates, properties, order items, address relations. Add related data with `with` (addresses, comments, payments, documents, shippingPackages ...).
- `plentymarkets_get_order_status_history`: Get an order's status history. The status changes of an order: which status, when, and by which user.
- `plentymarkets_list_order_statuses`: List order statuses. The order statuses defined in the system (id and name per language), to translate a statusId. Optionally a range of status ids.
- `plentymarkets_list_order_referrers`: List order referrers. The order referrers (sales channels: shop, eBay, Amazon, ...) with their ids, for the referrer\_id filter of plentymarkets\_list\_orders.
- `plentymarkets_list_comments`: List comments. The comments (internal notes) on an order, an order item, a contact or a category.
- `plentymarkets_list_items`: List items. List items (the product containers) with filters. Prices, stock, barcodes and SKUs belong to the variations: use plentymarkets\_list\_variations for those. Returns {page, totalsCount, isLastPage, entries\[\]}.
- `plentymarkets_get_item`: Get an item. Get one item by id: flags, manufacturer, texts, condition, age rating and the item-level settings.
- `plentymarkets_list_variations`: List variations. Search variations (the sellable products: number, SKU, barcodes, prices, stock, categories). Filter by item, number, barcode, SKU, active flag, category, warehouse. Use `with` for the related data (variationSalesPrices, variationBarcodes, stock, variationCategories, images ...).
- `plentymarkets_list_categories`: List categories. List item categories (the category tree: id, parent, level, type, names with `with` details).
- `plentymarkets_list_manufacturers`: List manufacturers. List the manufacturers (brands) of the items: id, name, address data.
- `plentymarkets_list_sales_prices`: List sales price configurations. List the sales price configurations (price types such as retail or purchase price: id, type, names, which stores, countries and currencies they apply to). The prices of a variation: plentymarkets\_list\_variations with variationSalesPrices.
- `plentymarkets_list_stock`: List stock. List physical stock per variation and warehouse (physical stock, net stock, reserved, reorder level), optionally for one variation or changed since a date. Returns {page, totalsCount, isLastPage, entries\[\]}.
- `plentymarkets_list_warehouses`: List warehouses. List the warehouses (id, name, type, priority, address settings).
- `plentymarkets_list_contacts`: List contacts. List contacts (customers, suppliers, ...). Returns personal data of your customers (names, emails, addresses). Filter by email, name, number, type, postal code or town; `with` adds addresses, options (email, phone), accounts, orderSummary.
- `plentymarkets_get_contact`: Get a contact. Get one contact by id (customer personal data). Add addresses or accounts with `with` (the relations documented for this single-contact route).

### Changes data (2)

- `plentymarkets_add_comment`: Add a comment. WRITE: add an internal comment to an order, order item, contact, category or variation (an additive note, nothing is overwritten). By default the comment is NOT visible to the customer; only make it visible when the user explicitly asks.
- `plentymarkets_update_order_status`: Change an order's status. WRITE: move an order to another status. This can trigger the event procedures configured in the system (customer emails, stock bookings, documents, shipping), so confirm the target status with the user first (plentymarkets\_list\_order\_statuses has the ids). Only the status is sent.

### Your UsefulAPI plan (4)

- `plentymarkets_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `plentymarkets_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PlentyONE tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `plentymarkets_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PlentyONE (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `plentymarkets_cancel_subscription`: Cancel the paid plan. Cancel every paid PlentyONE subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run plentymarkets\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PlentyONE in Claude or ChatGPT?

Review unpaid orders. Find stock that needs attention. Review a customer’s orders. Add an internal order note. Change an order’s status. See [what you can do](https://usefulapi.io/plentymarkets/#uses) for the details.

### Is this an official PlentyONE product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PlentyONE. The server calls the PlentyONE API with your own PlentyONE access, so it sees only the data that your account can see.

### How do I connect PlentyONE to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PlentyONE by UsefulAPI** and the URL `https://plentymarkets.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Plenty ID**, **Back end user name** and **Back end user password**. Then turn on **PlentyONE by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http plentymarkets https://plentymarkets.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/plentymarkets/#connect).

### How do I connect PlentyONE to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PlentyONE by UsefulAPI** and the URL `https://plentymarkets.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Plenty ID**, **Back end user name** and **Back end user password**. Then install **PlentyONE by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PlentyONE MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Plenty ID**, **Back end user name** and **Back end user password**. See [Before you connect](https://usefulapi.io/plentymarkets/#setup) for where to find them.

### Do I put my PlentyONE key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Plenty ID**, **Back end user name** and **Back end user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PlentyONE credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PlentyONE API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PlentyONE.

### Can the AI change my PlentyONE data?

Yes, if you approve it. 2 of the 18 PlentyONE tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`plentymarkets_usage_status` is free). They do not change the limits of the PlentyONE API, which still apply. Each subscription covers this PlentyONE server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `plentymarkets_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `plentymarkets_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `plentymarkets_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PlentyONE tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `plentymarkets_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PlentyONE MCP server page](https://usefulapi.io/plentymarkets/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
