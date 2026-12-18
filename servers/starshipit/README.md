# Starshipit MCP server

> Read Starshipit orders, tracking, rates and manifests; create and update unshipped orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Starshipit).

- Server URL: https://starshipit.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/starshipit/

## Connect Starshipit to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Starshipit by UsefulAPI, URL https://starshipit.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Starshipit%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstarshipit.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http starshipit https://starshipit.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install starshipit@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Starshipit by UsefulAPI' https://starshipit.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add starshipit --url https://starshipit.usefulapi.io/mcp`, then `codex mcp login starshipit`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Starshipit by UsefulAPI, URL https://starshipit.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Starshipit by UsefulAPI, URL https://starshipit.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://starshipit.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Starshipit API key** and **Starshipit subscription key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Starshipit under **Settings → API** (the API key is the StarShipIT-Api-Key, the subscription key is the Ocp-Apim-Subscription-Key; generate them there if they are empty). The keys are used only to call the Starshipit API on your behalf; they are never shown to anyone.

## Example requests

- Which orders are waiting to be shipped right now?
- Where is the parcel for order number 1042 right now?
- What are the shipping rates to Auckland for a 2kg parcel?
- Add the tag fragile to my unshipped order 1042.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Starshipit server only.

## Tools (23)

### Read only (16)

- `starshipit_list_unshipped_orders`: List unshipped orders. List unshipped (new, not yet printed) orders with full details: addresses, items, packages, carrier. By default only orders updated in the last 24 hours; use since\_order\_date / since\_last\_updated to look further back. ids\_only=true returns just the order ids.
- `starshipit_list_shipped_orders`: List shipped orders. List shipped orders (label printed) with tracking number, tracking status, carrier, manifest and shipped date. By default only orders updated in the last 24 hours; use since\_last\_updated to look further back. Label files are not returned.
- `starshipit_list_printed_orders`: List printed or unmanifested orders. List orders whose label was recently printed, or printed but not yet manifested, with tracking numbers.
- `starshipit_list_delivered_orders`: List delivered orders by reference. List delivered orders that carry a given order reference (the customer reference), with full order details.
- `starshipit_orders_summary`: Orders summary by status. A compact list of orders in one status (new, printed, shipped, archived) with contact, country, carrier, weight, manifest and dates, plus account-wide counts (unprinted, printed, shipped, archived, invalid addresses, returns). Supports filters and sorting.
- `starshipit_search_orders`: Search orders. Search orders by order number, tracking number, customer reference or recipient name (phrase), optionally limited to unshipped or shipped orders. Returns id, number, date, name, carrier, tracking number and country.
- `starshipit_get_order`: Get one order. One order by Starshipit order\_id or by the order\_number from the source platform. Use include to add sections (Items, Packages, Events, Metadatas, Shipping\_Price, ...). Status defaults to Unshipped in Starshipit, so pass status=Shipped or Printed for orders already printed. Label files are not returned. GET /api/orders?order\_id= or ?order\_number=.
- `starshipit_list_orders`: List orders with filters. List full order details for one status (Unshipped by default, or Shipped / Printed), narrowed by a filter such as `Order:::1419,Country:::Australia` and sorted. Heavier than the summary: use starshipit\_orders\_summary for overviews. Label files are not returned. GET /api/orders (no id).
- `starshipit_track_shipment`: Track a shipment. Tracking details for a shipped order, by tracking number or by order number: status, carrier, tracking URL, shipment date and the carrier's tracking events.
- `starshipit_get_rates`: Quote shipping rates. QUOTE ONLY: shipping rates (service name, code, price) for a destination and parcels from the couriers enabled in the account. Nothing is purchased, created or printed. The sender defaults to the account's pickup address. Needs at least one enabled courier.
- `starshipit_list_delivery_services`: List delivery services. QUOTE ONLY: the carrier delivery services available for a shipment (carrier, service name and code) and, with include\_pricing, their prices and service options. Nothing is purchased, created or printed.
- `starshipit_list_address_book`: List address book. List contacts in the account's address book (name, company, address, phone, email), sorted by a column.
- `starshipit_list_manifests`: List manifests. List manifests already submitted to carriers (newest first): number, date, carrier, package and consignment counts. Read only; manifesting is not available here.
- `starshipit_list_products`: List product catalogue. List Product Catalogue records (SKU, title, weight, dimensions, HS code, bin location, price), optionally searching by SKU or title.
- `starshipit_list_tags`: List order tags. List the account's user-defined order tags, optionally filtered by tag name.
- `starshipit_list_pickups`: List booked pickups. List courier pickups already booked for the account. Read only; booking a pickup is not available here.

### Changes data (3)

- `starshipit_create_order`: Create an unshipped order. WRITE: create ONE new UNSHIPPED order in Starshipit (order number, destination, optional items, parcels, sender). No label is printed, no shipment is booked and no postage is bought; staff still print the label in Starshipit. Not idempotent: creating the same order\_number twice may create a duplicate, so check with starshipit\_search\_orders first. Starshipit rules configured in the account (carrier selection, validation) may run on the new order.
- `starshipit_update_order`: Update an order's details. WRITE: change details of ONE UNSHIPPED order by order\_id (the order is read first and refused if it is already printed or shipped): addresses, shipping method/carrier/service, items, packages, reference or an internal note. This tool never sends status or manifest flags. It does not print a label or buy postage. Items/packages: include item\_id / package\_id (from starshipit\_get\_order with include=Items,Packages) to modify an existing line; a line without an id may be added. Nothing is deleted. Send only the fields you want to change.
- `starshipit_add_order_tags`: Add tags to an order. WRITE: add up to 10 tags to ONE UNSHIPPED order (read first; refused if printed or shipped) (a tag that does not exist yet is created). Tags are used for filtering and can drive the account's automation rules. Adding a tag the order already has changes nothing. Tags are not removed.

### Your UsefulAPI plan (4)

- `starshipit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `starshipit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Starshipit tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `starshipit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Starshipit (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `starshipit_cancel_subscription`: Cancel the paid plan. Cancel every paid Starshipit subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run starshipit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Starshipit in Claude or ChatGPT?

List orders waiting to be shipped. Find an order and track its parcel. Quote shipping rates for a parcel. Review shipped orders and submitted manifests. Create an order or change an unshipped one. Tag unshipped orders, for example as fragile. See [what you can do](https://usefulapi.io/starshipit/#uses) for the details.

### Is this an official Starshipit product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Starshipit. The server calls the Starshipit API with your own Starshipit access, so it sees only the data that your account can see.

### How do I connect Starshipit to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Starshipit by UsefulAPI** and the URL `https://starshipit.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Starshipit API key** and **Starshipit subscription key**. Then turn on **Starshipit by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http starshipit https://starshipit.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/starshipit/#connect).

### How do I connect Starshipit to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Starshipit by UsefulAPI** and the URL `https://starshipit.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Starshipit API key** and **Starshipit subscription key**. Then install **Starshipit by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Starshipit MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Starshipit API key** and **Starshipit subscription key**. See [Before you connect](https://usefulapi.io/starshipit/#setup) for where to find them.

### Do I put my Starshipit key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Starshipit API key** and **Starshipit subscription key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Starshipit credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Starshipit API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Starshipit.

### Can the AI change my Starshipit data?

Yes, if you approve it. 3 of the 19 Starshipit tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`starshipit_usage_status` is free). They do not change the limits of the Starshipit API, which still apply. Each subscription covers this Starshipit server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `starshipit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `starshipit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `starshipit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Starshipit tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `starshipit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Starshipit MCP server page](https://usefulapi.io/starshipit/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
