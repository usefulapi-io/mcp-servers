# MarketTime MCP server

> Wholesale orders, customers, catalog and shipment tracking. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MarketTime).

- Server URL: https://markettime.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/markettime/

## Connect MarketTime to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MarketTime by UsefulAPI, URL https://markettime.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MarketTime%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmarkettime.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http markettime https://markettime.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install markettime@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MarketTime by UsefulAPI' https://markettime.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add markettime --url https://markettime.usefulapi.io/mcp`, then `codex mcp login markettime`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MarketTime by UsefulAPI, URL https://markettime.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MarketTime by UsefulAPI, URL https://markettime.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://markettime.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rep Group or Manufacturer ID** and **MarketTime API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Rep Group and Manufacturer users with an **Elite subscription** can generate a dedicated key under **Billing & Payment → API Key → Generate Key**. It is displayed only once. The ID is the one that starts with R (Rep Group, like R123) or M (Manufacturer, like M123). Requested wholesale customer, order, catalog and commission records pass to your chosen AI client and its LLM provider. When requested, tools can create a customer or add shipment/tracking information to an order; they do not charge cards or refund payments. Regenerate the key in MarketTime to stop vendor access. Billing follows the verified Rep Group or Manufacturer ID; rotating its key keeps that identity.

## Example requests

- Which orders came in this week and what is still unshipped?
- Show the lines of the latest order from Main Street Boutique.
- Which items are out of stock or low on inventory?
- Add the UPS tracking number 1Z999 to order 40213.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Rep Group or Manufacturer account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Rep Group or Manufacturer account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Rep Group or Manufacturer account, 1,000,000 tool calls / month

Each paid plan covers this MarketTime server only.

## Tools (22)

### Read only (16)

- `markettime_list_manufacturers`: List manufacturers. List the manufacturers (brands) connected to this account: id, name, email, city, category, connection date. Sort fields: name (default), manufacturerID, connectionDate, dateAdded, dateModified, city.
- `markettime_get_manufacturer`: Get manufacturer. One manufacturer's details by its id (like M123).
- `markettime_list_orders`: List orders. Search wholesale orders (for the newest first use sort\_field orderDate with sort\_direction desc). Convenience filters: status (the manufacturer's order status, e.g. NEW, SENT, SHIPPED), rep\_group\_status (Rep Group accounts only), po\_number, customer\_name (contains), manufacturer\_id, customer\_id, ordered\_from/ordered\_to (order date), modified\_since. Order lines are left out unless include\_details is true (they make replies large; use markettime\_list\_order\_details for the lines of one order). Card tokens are never returned.
- `markettime_list_order_details`: List order lines. List order lines (item, quantity, unit price) across orders or for one order (order\_id). Filters: order dates, statuses, manufacturer, PO number, unit price range.
- `markettime_get_order_changes_history`: Get order changes history. The audit trail of one order: who changed what and when (Rep Group accounts). POST /orders/{orderId}/orderChangesHistory/get (a read-only search).
- `markettime_list_order_shipments`: List order shipments. Shipment and tracking records of one order (tracking number, link, carrier, ship date, invoice).
- `markettime_list_customers`: List customers. List customers (retailers/buyers) with name, email, address, status (ACTIVE, INACTIVE, LEAD), customer number and salesperson. Filters: name (contains), state, status, modified\_since. The customers' own API keys are never returned.
- `markettime_get_customer`: Get customer. One customer's full record by id (like B123): addresses, contacts, ship-to locations, terms, pricing method. Their API key is never returned.
- `markettime_list_customer_contacts`: List customer contacts. The contact people of one customer (name, email, phone, title).
- `markettime_list_customer_ship_to_locations`: List customer ship-to locations. The ship-to locations of one customer (name, address, account number).
- `markettime_list_items`: List items. Search the product catalog: item number, name, prices, case quantity, stock, UPC, categories, images. Filters: name (contains), item\_number, manufacturer\_id, modified\_since.
- `markettime_get_item`: Get item. One catalog item by its numeric record id (the recordID/itemID in item lists).
- `markettime_list_item_inventory`: List item inventory. Stock levels per item: quantity available, quantity on the water, next available date, availability flag. Sort fields: itemNumber, nextAvailableDate, qtyAvailable, isAvailable.
- `markettime_list_item_pricing`: List item pricing. Pricing detail per item (unit price, retail price, price codes, discounts).
- `markettime_list_salespersons`: List salespersons. List the Rep Group's salespeople (name, abbreviation, status, ids). Rep Group accounts only.
- `markettime_list_commission_order_payments`: List commission order payments. Order payment and commission records (what was paid on which order, commission percent), Rep Group accounts only. Filters: order\_id, modified\_since, or custom filters (allowed fields: orderID, checkLogID, invoiceNumber, type, commissionPayDate, salespersonPaidID, dateAdded, dateModified). Card tokens and card data are never returned. Paged by page number.

### Changes data (2)

- `markettime_create_order_shipment`: Create order shipment. WRITE: add a shipment with tracking to an order (manufacturer accounts only). This creates a new shipment record each time it is called (it is not idempotent) and MarketTime may notify the customer of the tracking details; calling it twice makes a duplicate. Check markettime\_list\_order\_shipments first.
- `markettime_create_customer`: Create customer. WRITE: create a new customer (retailer) account record. It is not idempotent: calling it twice may create two customers, so search with markettime\_list\_customers by name first. Does not send an invitation by itself.

### Your UsefulAPI plan (4)

- `markettime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `markettime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MarketTime tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `markettime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MarketTime (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `markettime_cancel_subscription`: Cancel the paid plan. Cancel every paid MarketTime subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run markettime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MarketTime in Claude or ChatGPT?

Find wholesale orders. Review a customer account. Check catalog inventory and pricing. Record shipment tracking. Create a requested customer. See [what you can do](https://usefulapi.io/markettime/#uses) for the details.

### Is this an official MarketTime product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MarketTime. The server calls the MarketTime API with your own MarketTime access, so it sees only the data that your account can see.

### How do I connect MarketTime to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MarketTime by UsefulAPI** and the URL `https://markettime.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rep Group or Manufacturer ID** and **MarketTime API key**. Then turn on **MarketTime by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http markettime https://markettime.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/markettime/#connect).

### How do I connect MarketTime to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MarketTime by UsefulAPI** and the URL `https://markettime.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rep Group or Manufacturer ID** and **MarketTime API key**. Then install **MarketTime by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MarketTime MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rep Group or Manufacturer ID** and **MarketTime API key**. See [Before you connect](https://usefulapi.io/markettime/#setup) for where to find them.

### Do I put my MarketTime key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rep Group or Manufacturer ID** and **MarketTime API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MarketTime credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MarketTime API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MarketTime.

### Can the AI change my MarketTime data?

Yes, if you approve it. 2 of the 18 MarketTime tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`markettime_usage_status` is free). They do not change the limits of the MarketTime API, which still apply. Each subscription covers this MarketTime server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `markettime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `markettime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `markettime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MarketTime tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `markettime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MarketTime MCP server page](https://usefulapi.io/markettime/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
