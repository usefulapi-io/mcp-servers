# eCellar MCP server

> Read orders, customers, club and stock; add tracking, mark shipped and adjust stock in eCellar. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by eCellar).

- Server URL: https://ecellar.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ecellar/

## Connect eCellar to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name eCellar by UsefulAPI, URL https://ecellar.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=eCellar%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fecellar.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ecellar https://ecellar.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ecellar@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'eCellar by UsefulAPI' https://ecellar.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ecellar --url https://ecellar.usefulapi.io/mcp`, then `codex mcp login ecellar`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name eCellar by UsefulAPI, URL https://ecellar.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name eCellar by UsefulAPI, URL https://ecellar.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ecellar.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eXchange username** and **eXchange password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

eCellar issues these API credentials on request: contact eCellar support (the eXchange REST API, see exchange.ecellar-api.com/v1/docs). They are sent as HTTP Basic auth to exchange.ecellar-api.com only. Ask for a user with only the access you want to give. Your login is stored encrypted and used only to call the eCellar API on your behalf; it is never shown to anyone.

## Example requests

- Which club members signed up in the last 30 days, and which tier did each join?
- List this week's unshipped web orders with their shipping states.
- How many bottles of each SKU are available at the Tasting Room right now?
- Add UPS tracking number 1Z999 to order 4521 and mark it shipped today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this eCellar server only.

## Tools (23)

### Read only (15)

- `ecellar_get_reference_data`: Get reference data. Lookup lists of the winery's eCellar account: brands = brands (brand\_key + name); locations = locations (location\_id, name, timezone); customer\_types = customer types; customer\_sources = customer sources; customer\_tags = customer tags; order\_tags = order tags (tag groups and tags); reservation\_types = reservation types; terminals = POS terminals; billing\_statuses = billing statuses (enum values for the orders filter billing\_statuses); purchase\_statuses = order statuses (enum values for the orders filter purchase\_statuses); purchase\_sources = order sources (Web, POS, club, phone...); carriers = carriers (enum values for ecellar\_add\_order\_tracking carrier\_enum); payment\_types = payment types; card\_types = card types; note\_types = customer note types; product\_availabilities = product availabilities; product\_statuses = product statuses; reservation\_statuses = reservation statuses; fulfillment\_companies = fulfillment companies; state\_codes = state codes; country\_codes = country codes. Use brands first: the brand\_key values filter orders, club tiers, events and reservations.
- `ecellar_search_customers`: Search customers. Customers (club members and buyers) with contact details, type, source, tags, email consent and default addresses. Personal data: use only what the task needs. POST /customers. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_addresses`: Search customer addresses. Customer billing and shipping addresses. POST /addresses. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_notes`: Search customer notes. Notes on customer records (type, text, dates). POST /notes. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_orders`: Search orders. Orders (web, POS, club and phone) with totals, status, billing and shipping details, and their lines, payments, tracking records and tags. Statuses are the enum values from ecellar\_get\_reference\_data purchase\_statuses / billing\_statuses. Contains customer personal data. POST /orders. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_order_lines`: Search order lines. Order lines (product, SKU, quantity, price, discount, tax) across orders. POST /orders/lines. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_order_payments`: Search order payments. Order payments (amount, type, billing status, dates, card brand, last digits and expiry; no card numbers). POST /orders/payments. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_order_trackings`: Search order tracking records. Carrier tracking records of orders (carrier, tracking number, shipped and delivered dates). POST /orders/trackings. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_products`: Search products. Products (wines and merchandise): name, SKU, price, vintage-related fields, categories and inventory SKUs. POST /products. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_product_categories`: Search product categories. Product categories (tree: parent\_category\_id, category\_id, name). POST /products/categories. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_get_inventory_counts`: Get inventory counts. Current inventory per SKU and location: on\_hand, on\_hold, invoiced and available. Filter by SKUs and/or locations (ids or names from ecellar\_get\_reference\_data locations); with no filter every SKU and location is returned.
- `ecellar_search_club_subscriptions`: Search club subscriptions. Wine club subscriptions of customers: tier, signup/cancel/hold dates, billing and shipping address, card brand, last digits and expiry (no card numbers). POST /subscriptions. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_club_tiers`: Search club tiers. Wine club tiers (id, name, description, brand). POST /club/tiers. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_club_events`: Search club events. Club events / shipments (name, date, ship group, tier, pickup location, product totals, remix window). POST /club/events. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).
- `ecellar_search_reservations`: Search reservations. Tasting-room and experience reservations (party, times, status, host, notes, contact phone and email). POST /reservations. Date filters: ISO date or date-time (e.g. 2026-01-31 or 2026-01-31T14:00:00Z; a date means 00:00 UTC).

### Changes data (4)

- `ecellar_mark_order_shipped`: Mark order shipped. WRITE: set the shipped date and status of ONE order, to be used when ALL its packages have shipped. eCellar refuses it unless the order status is EXPORTED, HOLD\_SHIP, SHIPPED, TO\_PICKUP or UNSHIPPED, the date is not before the order date, and the date matches the latest tracking ship date. Check the order and its tracking records first.
- `ecellar_mark_order_delivered`: Mark order delivered. WRITE: set the delivered date and status of ONE order, to be used when ALL its packages were delivered. eCellar refuses it unless the order status is DELIVERED or SHIPPED and the date matches the latest tracking delivered date.
- `ecellar_add_order_tracking`: Add order tracking record. WRITE: add a carrier tracking record (carrier + tracking number, optional shipped/delivered dates) to ONE order. Adds a record each call; a duplicate tracking number on the same order is refused by eCellar. Get carrier\_enum from ecellar\_get\_reference\_data carriers.
- `ecellar_adjust_inventory_count`: Adjust inventory count. WRITE: change the on-hand count of ONE SKU at ONE location by a signed amount (+12 adds, -3 removes; it is a delta, not a new total, so repeating it repeats the change). Pass location\_id or location\_name; eCellar refuses an unknown or ambiguous location, a SKU that is not at that location, or a result below zero. Check ecellar\_get\_inventory\_counts first.

### Your UsefulAPI plan (4)

- `ecellar_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ecellar_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the eCellar tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ecellar_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for eCellar (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ecellar_cancel_subscription`: Cancel the paid plan. Cancel every paid eCellar subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ecellar\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with eCellar in Claude or ChatGPT?

Check club members and their tiers. Plan the next club shipment. Review web orders waiting to ship. Check stock per product at each location. Add tracking and mark an order shipped. Correct a stock count at one location. See [what you can do](https://usefulapi.io/ecellar/#uses) for the details.

### Is this an official eCellar product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by eCellar. The server calls the eCellar API with your own eCellar access, so it sees only the data that your account can see.

### How do I connect eCellar to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **eCellar by UsefulAPI** and the URL `https://ecellar.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **eXchange username** and **eXchange password**. Then turn on **eCellar by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ecellar https://ecellar.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ecellar/#connect).

### How do I connect eCellar to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **eCellar by UsefulAPI** and the URL `https://ecellar.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **eXchange username** and **eXchange password**. Then install **eCellar by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted eCellar MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **eXchange username** and **eXchange password**. See [Before you connect](https://usefulapi.io/ecellar/#setup) for where to find them.

### Do I put my eCellar key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eXchange username** and **eXchange password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my eCellar credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the eCellar API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in eCellar.

### Can the AI change my eCellar data?

Yes, if you approve it. 4 of the 19 eCellar tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ecellar_usage_status` is free). They do not change the limits of the eCellar API, which still apply. Each subscription covers this eCellar server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ecellar_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ecellar_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ecellar_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a eCellar tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ecellar_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [eCellar MCP server page](https://usefulapi.io/ecellar/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
