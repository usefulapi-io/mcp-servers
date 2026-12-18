# ShippyPro MCP server

> Quote carrier rates, buy and void labels, track parcels and read orders in ShippyPro. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ShippyPro).

- Server URL: https://shippypro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shippypro/

## Connect ShippyPro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ShippyPro by UsefulAPI, URL https://shippypro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ShippyPro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshippypro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shippypro https://shippypro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shippypro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ShippyPro by UsefulAPI' https://shippypro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shippypro --url https://shippypro.usefulapi.io/mcp`, then `codex mcp login shippypro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ShippyPro by UsefulAPI, URL https://shippypro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ShippyPro by UsefulAPI, URL https://shippypro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shippypro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShippyPro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in ShippyPro → **Settings → API** ([shippypro.com/panel/apikeys.html](https://www.shippypro.com/panel/apikeys.html)). Your ShippyPro plan must include API access: ShippyPro lists full API access on its Enterprise plan. Your key is used only to call the ShippyPro API on your behalf; it is never shown to anyone. Buying a label costs money: the assistant is told to ask you first, but you stay responsible for what it buys with this key.

## Example requests

- Where is the parcel with tracking code 1Z999AA10123456784 now?
- Which orders are still pending in ShippyPro and not shipped yet?
- Compare the rates of my carriers for a 2 kg parcel from Milan to Paris.
- Show the shipments report for last week and the returns in the same period.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ShippyPro server only.

## Tools (26)

### Read only (18)

- `shippypro_ping`: Check connection. Check that the ShippyPro API answers and accepts the connected API key.
- `shippypro_list_carriers`: List carriers. List the carrier connections of the account: carrier name, CarrierID (needed by rates, shipping and pickups), service, label and the list of services. Carrier credentials are never requested.
- `shippypro_get_carrier_options`: Get carrier options. The options a carrier connection supports (for example Saturday delivery, signature), with their parameters and prices. Give a recipient address to also get its pick-up/drop-off point options. Pass chosen options as carrier\_options to rates and shipping.
- `shippypro_list_carrier_package_types`: List carrier package types. The predefined package types per carrier (name, dimensions and the numeric value used as a parcel's package).
- `shippypro_list_marketplaces`: List marketplaces. The sales channels (marketplaces, shops) connected to the account, with their MarketplaceID and label.
- `shippypro_get_rates`: Get shipping rates. Quote the rates of the connected carriers for one shipment: carrier, CarrierID, service, price, delivery days and per-carrier errors. A quote only: nothing is bought. Use the result's carrier, service and CarrierID with shippypro\_ship. Shipping rules of the account apply.
- `shippypro_check_address`: Check address. Validate a delivery address with a carrier (GLS Italy, TNT Italy) or by geocoding, and return messages, suggestions, a corrected address and an accuracy score (95, 75, 60 or 40). Use carrier\_name "Generic" to skip carrier-side validation.
- `shippypro_is_residential_address`: Is residential address. Tell whether an address is a home (residential) address. Use a validated, well-formed address.
- `shippypro_get_dropoff_points`: Find drop-off points. Find the nearest pick-up and drop-off (PUDO) points of the connected carriers around a city/zip/country or a latitude/longitude. Give either city, zip and country together, or lat and lng.
- `shippypro_get_tracking`: Get tracking. Current tracking status of a shipment by tracking number: carrier, status code (1 info received, 2 in transit, 3 out for delivery, 4 missed delivery, 5 exception, 6 delivered), extended status code, estimated delivery and tracking events. ShippyPro advises webhooks, not this call, for bulk tracking.
- `shippypro_get_order`: Get order. One order or shipment by its ShippyPro OrderID: your TransactionID, carrier, tracking number and link, status and label URLs.
- `shippypro_get_label_url`: Get label URL. The label URL(s), tracking number, carrier and status of a shipped order. The base64 label data is not returned, only the URLs. LabelURL is an empty list when the order is in error, a string for one label, a list for several.
- `shippypro_list_pending_orders`: List pending orders. Orders imported into ShippyPro that are not shipped yet (items, address, marketplace, status). Filter by order date or your TransactionID. The list is cut to `limit` records.
- `shippypro_list_shipped_orders`: List shipped orders. Orders with a generated label in a date range (addresses, carrier, service, tracking code, status, label URL). Filter by carrier, status, TransactionID or OrderIDs. Use it to check whether a label already exists before shipping again. The list is cut to `limit` records.
- `shippypro_get_shipments_report`: Shipments report. Shipments and returns generated in a date range, with addresses, parcels, carrier, tracking and costs. Optional items and deleted orders. The list is cut to `limit` records.
- `shippypro_get_returns_report`: Returns report. Returns created in a date range: status, reason, date and the original outbound order. The list is cut to `limit` records.
- `shippypro_get_detailed_pricing`: Get detailed pricing. The estimated price breakdown (zone, weight range, tariff components) of an existing order. Only for carriers without live rates, with zones and prices configured in the account.
- `shippypro_list_pickups`: List pickups. Scheduled carrier pickups: carrier, date, time windows, address, ConfirmationID and orders. Without a filter, all scheduled pickups are returned.

### Changes data (4)

- `shippypro_ship`: Buy a shipping label. WRITE, COSTS MONEY: creates a shipment and buys its shipping label from the chosen carrier; the carrier charge is billed to the user's ShippyPro/carrier account and the order counts toward the ShippyPro plan. Only call it after the user confirmed the carrier, service, price (from shippypro\_get\_rates), addresses and parcels. It is NOT retried. If the call fails or times out, first check shippypro\_list\_shipped\_orders (by transaction\_id) before trying again, or a second label may be bought. A label is reversed only with shippypro\_void\_shipments, which not every carrier supports and which may not refund. Returns NewOrderID, label URL(s) and tracking.
- `shippypro_void_shipments`: Void shipments. WRITE, hard to undo: cancels (voids) previously created shipments in ShippyPro so their labels are no longer valid. Not every carrier supports voiding, and a refund is not guaranteed; for carriers without void support cancel at the carrier's site. A void cannot be undone and the label cannot be reused. Voiding one parcel of a progressive multiparcel group closes the whole group. Confirm the OrderIDs with the user first.
- `shippypro_delete_pending_order`: Delete pending order. WRITE, destructive: deletes an order that is not shipped yet from ShippyPro. A shipped order cannot be deleted this way (void it). Confirm with the user first. Needs your TransactionID and, for API orders, the APIOrdersID of the marketplace (see shippypro\_list\_marketplaces).
- `shippypro_cancel_pickup`: Cancel pickup. WRITE, destructive: cancels a scheduled carrier pickup. Get carrier, CarrierID, ConfirmationID and the pickup time from shippypro\_list\_pickups. Confirm with the user first.

### Your UsefulAPI plan (4)

- `shippypro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shippypro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ShippyPro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shippypro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ShippyPro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shippypro_cancel_subscription`: Cancel the paid plan. Cancel every paid ShippyPro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shippypro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ShippyPro in Claude or ChatGPT?

Compare carrier rates for one parcel. Check a delivery address before shipping. Track a parcel and look up its order. Review pending orders and shipment reports. Buy a label after you confirm the quote. Cancel a pickup or void a label. See [what you can do](https://usefulapi.io/shippypro/#uses) for the details.

### Is this an official ShippyPro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ShippyPro. The server calls the ShippyPro API with your own ShippyPro access, so it sees only the data that your account can see.

### How do I connect ShippyPro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ShippyPro by UsefulAPI** and the URL `https://shippypro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ShippyPro API key**. Then turn on **ShippyPro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shippypro https://shippypro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shippypro/#connect).

### How do I connect ShippyPro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ShippyPro by UsefulAPI** and the URL `https://shippypro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ShippyPro API key**. Then install **ShippyPro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ShippyPro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ShippyPro API key**. See [Before you connect](https://usefulapi.io/shippypro/#setup) for where to find it.

### Do I put my ShippyPro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShippyPro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ShippyPro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ShippyPro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ShippyPro.

### Can the AI change my ShippyPro data?

Yes, if you approve it. 4 of the 22 ShippyPro tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shippypro_usage_status` is free). They do not change the limits of the ShippyPro API, which still apply. Each subscription covers this ShippyPro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shippypro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shippypro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shippypro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ShippyPro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shippypro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ShippyPro MCP server page](https://usefulapi.io/shippypro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
