# Booqable MCP server

> Browse rental orders, customers, products and availability, and create bookings in Booqable. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Booqable).

- Server URL: https://booqable.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/booqable/

## Connect Booqable to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Booqable by UsefulAPI, URL https://booqable.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Booqable%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbooqable.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http booqable https://booqable.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install booqable@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Booqable by UsefulAPI' https://booqable.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add booqable --url https://booqable.usefulapi.io/mcp`, then `codex mcp login booqable`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Booqable by UsefulAPI, URL https://booqable.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Booqable by UsefulAPI, URL https://booqable.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://booqable.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company slug** and **Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The **company slug** is the subdomain of your Booqable URL: `acme` for `acme.booqable.com`. Create an **Access Token** in Booqable → **Settings → User settings → Authentication methods** (or open `https://<slug>.booqable.com/employees/current`). No API access? It is included only in the Grow and Scale plans. Your credentials are used only to call the Booqable API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which rental orders are going out this week and who are the customers?
- Is the 10x10 tent available this coming Saturday and Sunday?
- Show customers with a balance still due on their orders.
- Add an internal note to Jane Smith's latest order about her late pickup.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Booqable server only.

## Tools (31)

### Read only (17)

- `booqable_get_company`: Get the company. Fetch the Booqable account this token belongs to — name, currency, default timezone, address. A cheap way to confirm the slug and token work.
- `booqable_list_orders`: List orders. List rental orders. Filter by free-text search (order number, customer name/email/address, tags, custom fields), status, payment status, customer, or rental-period range.
- `booqable_get_order`: Get one order. Fetch one order with its totals, deposit and payment state, sideloading the customer and order lines by default (override with include, e.g. customer,lines,payments,documents,notes).
- `booqable_list_customers`: List customers. List customers, optionally searched by name/email or filtered by email, tag or archived state.
- `booqable_get_customer`: Get one customer. Fetch one customer with order count, revenue and balance due, sideloading their properties (addresses, phone, custom fields) by default.
- `booqable_list_collections`: List product collections. List storefront collections used to group rental products.
- `booqable_get_collection`: Get a product collection. Read one storefront collection using its ID from booqable\_list\_collections.
- `booqable_list_product_groups`: List product groups. List product groups — the catalogue entries (name, SKU, product type, tracking type, pricing). A group holds one or more bookable products (variations).
- `booqable_list_products`: List products. List bookable products (the variations inside product groups). Use a product id for availability checks and booking.
- `booqable_check_inventory_availability`: Check inventory availability. How many units of one or more products can be booked for an exact period at a location. Returns `available` and `plannable` (plannable can exceed available when shortage is allowed). Get location ids from booqable\_list\_locations.
- `booqable_get_availability_calendar`: Get a product's availability calendar. Day-by-day availability for one product over a month: status (available/partial/unavailable) and bookable quantity per day. Booqable: GET /api/4/availabilities with subject\_type=item.
- `booqable_list_plannings`: List plannings. List plannings — which product is booked on which order, how many, when, and how many are started (out) or stopped (returned). Filter by order, product, or reservation window.
- `booqable_rental_report`: Rental report. Rental report per item (product or bundle), computed from Booqable plannings: bookings, orders, units, unit-days rented inside the period, rental revenue of bookings that start in the period (order line prices), canceled bookings and stock shortages. Also the overdue returns (rentals past their return time with units still out, as of now at the shop) and the reserved bookings with a stock shortage (for a bundle: its component units). Sales items and services are left out. Booqable times are the shop's local time; from and to are local dates. The overdue and shortage lists show up to 25 rows each; rows\_left\_out counts the rest. complete is false when a read stopped early, the record count did not match, or the shop's time zone is unknown; counters show bookings with missing fields. Reads GET /companies/current and /plannings (100 per page, up to 50 pages for the period and 10 for overdue returns). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `booqable_list_documents`: List documents. List invoices, quotes and contracts, with totals and payment status. Filter by type, order, customer or status.
- `booqable_list_payments`: List payments. List payments (charges, authorizations and refunds) with amount, deposit, currency, provider and status. Filter by order, customer or payment type. Read only — this server never moves money.
- `booqable_list_locations`: List locations. List pickup/return locations (warehouses, stores) with address and pickup/delivery capability. Location ids are needed for availability checks and orders.
- `booqable_list_notes`: List notes. List internal notes attached to a customer, order, product or other record.

### Changes data (10)

- `booqable_create_customer`: Create a customer. Create a new customer.
- `booqable_update_customer`: Update a customer. Update a customer's name, email, legal type, tags, default discount or marketing consent. Only the fields you pass change.
- `booqable_create_order`: Create an order. Create an EMPTY order for a rental period (status new or draft). Then add products with booqable\_book\_product and reserve it with booqable\_transition\_order\_status. Locations default to the first active location.
- `booqable_update_order`: Update an order. Change an order's rental period, customer, locations or tags. Moving dates can cause a shortage: the call then fails with the shortage details, and a shortage \*warning\* can be accepted by retrying with confirm\_shortage: true.
- `booqable_book_product`: Book a product on an order. Add a quantity of a product to an order, allocating inventory (creates a planning and a line). By default adds to an existing planning for the same product if there is one. Booqable: POST /api/4/order\_fulfillments with a book\_product action.
- `booqable_transition_order_status`: Change an order's status. Move an order between statuses: new→draft, draft→reserved (reserves the items and assigns an order number), stopped→archived, or back to an earlier status with revert: true. Canceling is deliberately NOT offered (Booqable cannot un-cancel). started/stopped are reached by picking up/returning items, so they are only valid here with revert: true.
- `booqable_create_note`: Add a note. Attach an internal note to a customer, order, product or other record.
- `booqable_set_order_delivery_address`: Set an order's delivery address. Set or replace the delivery address of an order (and make it a delivery order). Without confirm: true it only previews: it returns the current and the proposed address and what would change, and saves nothing; show that to the user and call again with confirm: true. The address you pass is the whole new address (an omitted address2, region or name is cleared). Only an address that belongs to the order is changed in place; when the order uses the customer's saved address, a new address is added to the order and the customer's address stays unchanged. Returns the order read back after saving. For delivery instructions, add a note with booqable\_create\_note (owner\_type orders). Booqable: GET /api/4/orders/{id}?include=properties, PUT /api/4/properties/{id} or PUT /api/4/orders/{id} (properties\_attributes, fulfillment\_type, delivery\_address\_property\_id).
- `booqable_update_order_line`: Update an order line. Change one line of an order: quantity, title, extra information or price each. A higher quantity also raises the line's planning and can fail with a shortage; a shortage \*warning\* can be accepted with confirm\_shortage: true. Order totals are recalculated by Booqable. Find line ids with booqable\_get\_order (include lines). Returns the line read back. Booqable: GET and PUT /api/4/lines/{id}.
- `booqable_remove_order_line`: Remove an order line. Remove one line (a rental item or a custom charge) from an order. Booqable archives the line and recalculates the totals. Without confirm: true it only previews the line; show it to the user, then call again with confirm: true. Afterwards it reads back the line's planning, so you can see whether the item is still reserved. To lower a quantity instead, use booqable\_update\_order\_line.

### Your UsefulAPI plan (4)

- `booqable_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `booqable_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Booqable tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `booqable_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Booqable (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `booqable_cancel_subscription`: Cancel the paid plan. Cancel every paid Booqable subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run booqable\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Booqable in Claude or ChatGPT?

Review rental orders by status or rental period. Check if a product is available for a date. Look up, add or update a customer. Create a rental order or change an existing one. Check invoices, quotes and payments. Read or add internal notes on a record. See [what you can do](https://usefulapi.io/booqable/#uses) for the details.

### Is this an official Booqable product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Booqable. The server calls the Booqable API with your own Booqable access, so it sees only the data that your account can see.

### How do I connect Booqable to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Booqable by UsefulAPI** and the URL `https://booqable.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Company slug** and **Access Token**. Then turn on **Booqable by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http booqable https://booqable.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/booqable/#connect).

### How do I connect Booqable to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Booqable by UsefulAPI** and the URL `https://booqable.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Company slug** and **Access Token**. Then install **Booqable by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Booqable MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Company slug** and **Access Token**. See [Before you connect](https://usefulapi.io/booqable/#setup) for where to find them.

### Do I put my Booqable key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company slug** and **Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Booqable credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Booqable API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Booqable.

### Can the AI change my Booqable data?

Yes, if you approve it. 10 of the 27 Booqable tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`booqable_usage_status` is free). They do not change the limits of the Booqable API, which still apply. Each subscription covers this Booqable server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `booqable_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `booqable_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `booqable_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Booqable tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `booqable_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Booqable MCP server page](https://usefulapi.io/booqable/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
