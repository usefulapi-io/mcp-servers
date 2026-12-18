# Twice Commerce MCP server

> Read orders, customers, catalog, stock and availability; add order comments in Twice Commerce. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Twice Commerce).

- Server URL: https://twice-commerce.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/twice-commerce/

## Connect Twice Commerce to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Twice Commerce by UsefulAPI, URL https://twice-commerce.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Twice%20Commerce%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftwice-commerce.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http twice-commerce https://twice-commerce.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install twice-commerce@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Twice Commerce by UsefulAPI' https://twice-commerce.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add twice-commerce --url https://twice-commerce.usefulapi.io/mcp`, then `codex mcp login twice-commerce`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Twice Commerce by UsefulAPI, URL https://twice-commerce.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Twice Commerce by UsefulAPI, URL https://twice-commerce.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://twice-commerce.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key, Authorization header (Basic …) or API key ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the TWICE admin under **Settings → Integrations & API → Create key**. Pick **Limited access** and give **Read** to the areas you want to ask about (Orders, Customers, Catalog/Products, Inventory, Locations/Stores). If TWICE shows an **API key ID**, an **API key secret** and an **Authorization header (Basic)**, paste the whole Authorization header (Basic …) into the first field, or the key ID into the first field and the secret into the second. If TWICE shows one API key, paste it into the first field and leave the second empty. The key is used only to call the API for you and to derive a private account id.

## Example requests

- Which rental orders start this week, and at which location?
- Is the cargo bike listing free from 5 to 9 November?
- Show me the orders and payments of the customer Anna Virtanen.
- Which stock items are at the Helsinki location, and in what condition?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Twice Commerce server only.

## Tools (24)

### Read only (19)

- `twicecommerce_get_merchant`: Get merchant profile. Get the merchant account: name, country, currency, timezone, languages, plan and enabled features. Good first call. With an older key ID + secret it also shows the key's scopes and rate limit. Admin API: GET /v1/admin/merchant (older API: GET /merchant and /key).
- `twicecommerce_list_service_locations`: List locations. List pickup and return locations (service locations; stores in the older API). Use the ids to filter orders and stock items. Admin API: GET /v1/admin/service-locations/ (older API: GET /stores, all stores; scope is not used).
- `twicecommerce_list_taxes`: List taxes. List the tax rates set up for the merchant. Admin API: GET /v1/admin/taxes/. Not available with an older key ID + secret.
- `twicecommerce_list_tags`: List tags. List tags used on inventory, catalog, customers or orders. Admin API: GET /v1/admin/tags. Not available with an older key ID + secret.
- `twicecommerce_list_orders`: List orders. List orders with status, customers, line items, totals and dates. Current API key: the API does not paginate this list, so the result is cut to `limit` rows (newest as returned by the API); the full count is in totalCount. Older key ID + secret: pages of up to 100 orders (follow nextPageToken with page\_token), filter by creation time with created\_after / created\_before; each order has startDate, endDate, state (booked, active, cancelled, completed) and items. Narrow either one with location\_ids. Admin API: GET /v1/admin/orders (older API: GET /orders).
- `twicecommerce_get_order`: Get an order. Get one order by id: status, customers, line items, stock items, comments, totals and pricing (older API: also the payment and deposit totals). Admin API: GET /v1/admin/orders/{orderId} (older API: GET /orders/{id}).
- `twicecommerce_get_order_payments`: Get order payments. List the payment transactions of one order (needs a key with the Payments area). Admin API: GET /v1/admin/orders/{orderId}/payments. Not available with an older key ID + secret.
- `twicecommerce_get_order_invoices`: Get order invoices. List the invoices of one order, optionally with the upcoming scheduled subscription invoices (needs a key with the Payments area). Admin API: GET /v1/admin/orders/{orderId}/invoices. Not available with an older key ID + secret.
- `twicecommerce_list_customers`: List customers. List customers, with an optional text search over name and email and paging. With an older key ID + secret: search is a free-text query, sort and page are not used, and pages follow nextPageToken (page\_token). Admin API: GET /v1/admin/customers (older API: GET /customers, /customers/search).
- `twicecommerce_get_customer`: Get a customer. Get one customer by id: contact details, addresses and type. Admin API: GET /v1/admin/customers/{customerId} (older API: GET /customers/{id}).
- `twicecommerce_get_customer_orders`: Get customer orders. List the orders of one customer. Admin API: GET /v1/admin/customers/{customerId}/orders. Not available with an older key ID + secret.
- `twicecommerce_list_catalog_items`: List catalog items. List catalog items (the listings customers rent, buy or subscribe to; products in the older API), with an optional name search and paging. With an older key ID + secret: each product shows limitations.visibleInListing, limitations.storeIds (visible stores), rentals and variants; name searches 500 products per call (all matches, size is not used; continue with page\_token = nextPageToken), sort and page are not used, and pages follow nextPageToken (page\_token). Admin API: GET /v1/admin/catalog/ (older API: GET /products).
- `twicecommerce_get_catalog_item`: Get a catalog item. Get one catalog item by id: name, status, variants, rules and pricing links (older API: visibility, rental settings and prices, variants with their SKU links). Admin API: GET /v1/admin/catalog/{id} (older API: GET /products/{id}).
- `twicecommerce_check_availability`: Check availability for a period. Check whether catalog items can be booked for a date-time window (before you create an order). Pass catalog\_item\_id for one item, or catalog\_item\_ids for up to 20 items in ONE call (use it to answer "which bikes are free on these dates": do not run several checks in parallel). Dates are ISO 8601 date-times with Z or an offset, for example 2026-11-05T09:00:00Z or 2026-11-05T09:00:00+08:00. Admin API: GET /v1/admin/availability/{catalogItemId}/period (one request per item). With an older key ID + secret the API has no availability call: the result is an ESTIMATE per store and variant of the units free for the WHOLE window (rental stock minus articles assigned to overlapping bookings and the peak of unassigned bookings), plus bookingRules / onlineBooking: the online booking rules the older API exposes (booking buffer, fixed start times with the allowed times, orders per start time, online channel and share). onlineBooking "refused" names the rule ("refused\_for\_pickup": only the booking buffer, which delivery orders do not use); "not\_confirmed" means no checked rule refuses it, but store opening hours and closed days are not in the older API and are never checked: say so to the user. Pass from in the shop's local offset when the merchant time zone cannot be read. There a list reads the stock and the orders once for all items (up to 20 requests plus one per item, plus automatic retries).
- `twicecommerce_list_discount_codes`: List discount codes. List discount codes with usage and validity, with paging. With an older key ID + secret: search matches the code in 500 codes per call (all matches, size is not used; continue with page\_token = nextPageToken), and pages follow nextPageToken (page\_token). Admin API: GET /v1/admin/discount-codes (older API: GET /discount-codes).
- `twicecommerce_list_stock_items`: List stock items. List stock items (the physical units, called articles in the API), with paging. Narrow by location ids (one location with an older key ID + secret, where each article shows stockStatus and allocation, and pages follow nextPageToken). Admin API: GET /v1/admin/articles/ (older API: GET /inventory-articles).
- `twicecommerce_get_stock_item`: Get a stock item. Get one stock item by id: SKU, condition, quantity, location and status. Admin API: GET /v1/admin/articles/{id} (older API: GET /inventory-articles/{id}).
- `twicecommerce_list_skus`: List SKUs. List SKUs (the product definitions that stock items belong to), with paging (pages follow nextPageToken with an older key ID + secret). Admin API: GET /v1/admin/skus (older API: GET /inventory-skus).
- `twicecommerce_get_sku`: Get a SKU. Get one SKU by id. Admin API: GET /v1/admin/skus/{skuId} (older API: GET /inventory-skus/{id}).

### Changes data (1)

- `twicecommerce_add_order_comment`: Add a comment to an order. WRITE: add a comment to an order (needs a key with Write access to Order details). Each call adds a new comment; do not repeat a call that succeeded. Not available with an older key ID + secret.

### Your UsefulAPI plan (4)

- `twicecommerce_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `twicecommerce_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Twice Commerce tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `twicecommerce_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Twice Commerce (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `twicecommerce_cancel_subscription`: Cancel the paid plan. Cancel every paid Twice Commerce subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run twicecommerce\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Twice Commerce in Claude or ChatGPT?

Review the orders that start this week. Check if an item can be booked for a period. Look up a customer and the orders. Check the payments and invoices of an order. See the stock at a location. Leave a comment on an order. See [what you can do](https://usefulapi.io/twice-commerce/#uses) for the details.

### Is this an official Twice Commerce product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Twice Commerce. The server calls the Twice Commerce API with your own Twice Commerce access, so it sees only the data that your account can see.

### How do I connect Twice Commerce to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Twice Commerce by UsefulAPI** and the URL `https://twice-commerce.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key, Authorization header (Basic …) or API key ID**. Then turn on **Twice Commerce by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http twice-commerce https://twice-commerce.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/twice-commerce/#connect).

### How do I connect Twice Commerce to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Twice Commerce by UsefulAPI** and the URL `https://twice-commerce.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key, Authorization header (Basic …) or API key ID**. Then install **Twice Commerce by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Twice Commerce MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key, Authorization header (Basic …) or API key ID**. See [Before you connect](https://usefulapi.io/twice-commerce/#setup) for where to find it.

### Do I put my Twice Commerce key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key, Authorization header (Basic …) or API key ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Twice Commerce credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Twice Commerce API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Twice Commerce.

### Can the AI change my Twice Commerce data?

Yes, if you approve it. 1 of the 20 Twice Commerce tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`twicecommerce_usage_status` is free). They do not change the limits of the Twice Commerce API, which still apply. Each subscription covers this Twice Commerce server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `twicecommerce_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `twicecommerce_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `twicecommerce_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Twice Commerce tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `twicecommerce_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Twice Commerce MCP server page](https://usefulapi.io/twice-commerce/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
