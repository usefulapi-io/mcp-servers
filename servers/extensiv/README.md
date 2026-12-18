# Extensiv MCP server

> Read Extensiv warehouse records, create outbound orders and cancel eligible orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Extensiv).

- Server URL: https://extensiv.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/extensiv/

## Connect Extensiv to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Extensiv by UsefulAPI, URL https://extensiv.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Extensiv%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fextensiv.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http extensiv https://extensiv.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install extensiv@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Extensiv by UsefulAPI' https://extensiv.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add extensiv --url https://extensiv.usefulapi.io/mcp`, then `codex mcp login extensiv`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Extensiv by UsefulAPI, URL https://extensiv.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Extensiv by UsefulAPI, URL https://extensiv.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://extensiv.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret**, **tpl GUID** and **User Login ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your warehouse needs an API package and Support Portal access. Create an External REST/Developer credential under **Support → Manage Credentials**, or ask your Customer Success Manager if that page is unavailable. Prefer a key scoped to the intended customer; the API user’s ordinary permissions do not limit the API key. Requested warehouse and buyer records pass to your chosen AI client and its LLM provider. When requested, tools can submit outbound orders for picking and shipping or irreversibly cancel an eligible order, potentially with a cancellation fee. Revoke the API credential in Extensiv to stop vendor access. Billing follows the verified tpl GUID and User Login ID. UsefulAPI acts as your API service provider under the Extensiv confidentiality provision in our Terms.

## Example requests

- Which open orders does my warehouse have for customer 12?
- How much stock of SKU ABC-1 is available in each facility?
- Show the receivers that arrived this week, with their line items.
- Which purchase orders are still open for customer 12?
- Create an order for 3 x SKU ABC-1 for customer 12, shipped from facility 1 to our Chicago office.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per warehouse API user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per warehouse API user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per warehouse API user, 1,000,000 tool calls / month

Each paid plan covers this Extensiv server only.

## Tools (20)

### Read only (14)

- `extensiv_list_facilities`: List facilities. List the warehouse's facilities with their ids and properties (facility ids are needed for orders, stock details and receivers).
- `extensiv_list_carriers`: List carriers and services. List the carriers with their shipment services (modes) and billing codes, the values an order's routingInfo and billingCode must use.
- `extensiv_list_customers`: List customers. List the warehouse's customers (the companies whose goods it stores), with their customer ids.
- `extensiv_get_customer`: Get a customer. One customer by customer id: company info, contacts and settings.
- `extensiv_list_items`: List a customer's items. List the items (SKUs) of one customer, with item ids, descriptions and units. Filter with rql, for example `sku==ABC-1`.
- `extensiv_list_orders`: List orders. List outbound orders matching an RQL filter, for example `ReadOnly.CustomerIdentifier.id==1` or `readonly.processDate=gt=2026-10-01T00:00:00` (orders closed after that time). Use detail=OrderItems to include the line items. Orders carry the ship-to name, address and contact details (personal data).
- `extensiv_get_order`: Get an order. One order by its transaction id (the order id from extensiv\_list\_orders): status, ship-to, routing, and with detail=OrderItems the lines.
- `extensiv_list_stock_summaries`: List stock summaries. Inventory totals per item and facility (on hand, allocated, available). Filter with rql, for example `ItemId==123` or a customer filter.
- `extensiv_list_inventory`: List inventory details. Inventory detail lines (location, lot, quantities). Filter with rql, for example `itemIdentifier.sku==SF-Box-DG`.
- `extensiv_list_stock_details`: List stock details. All inventory of one customer in one facility, broken out by receive item (lot number, serial number and other track-by values). Both ids are required.
- `extensiv_list_receivers`: List receivers. List inbound receivers (receipts of goods), for example `ReadOnly.CustomerIdentifier.id==1`. Use detail=ReceiveItems for the lines.
- `extensiv_get_receiver`: Get a receiver. One receiver by its transaction id.
- `extensiv_list_receiver_items`: List a receiver's items. The line items of one receiver, with item details.
- `extensiv_list_purchase_orders`: List purchase orders. List inbound purchase orders per customer. Filter with rql, sort with sort.

### Changes data (2)

- `extensiv_create_order`: Create an order. WRITE: submit a new outbound order for a customer and facility (the warehouse will pick and ship it). Not idempotent: calling twice creates two orders, so check extensiv\_list\_orders for the reference\_num first. Needs ids from extensiv\_list\_customers, extensiv\_list\_facilities and SKUs from extensiv\_list\_items; billing\_code, carrier and mode are required by Extensiv and must come from extensiv\_list\_carriers.
- `extensiv_cancel_order`: Cancel an order. WRITE: cancel one order by transaction id, with a reason and an optional cancellation fee. This cannot be undone; the order must be in a state the warehouse can still cancel (otherwise Extensiv answers with an error). The tool first reads the order to get the ETag Extensiv requires (If-Match).

### Your UsefulAPI plan (4)

- `extensiv_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `extensiv_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Extensiv tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `extensiv_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Extensiv (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `extensiv_cancel_subscription`: Cancel the paid plan. Cancel every paid Extensiv subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run extensiv\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Extensiv in Claude or ChatGPT?

Review outbound orders. Check stock by facility. Inspect inbound receipts. Submit an outbound order. See [what you can do](https://usefulapi.io/extensiv/#uses) for the details.

### Is this an official Extensiv product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Extensiv. The server calls the Extensiv API with your own Extensiv access, so it sees only the data that your account can see.

### How do I connect Extensiv to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Extensiv by UsefulAPI** and the URL `https://extensiv.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID**, **Client secret**, **tpl GUID** and **User Login ID**. Then turn on **Extensiv by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http extensiv https://extensiv.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/extensiv/#connect).

### How do I connect Extensiv to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Extensiv by UsefulAPI** and the URL `https://extensiv.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID**, **Client secret**, **tpl GUID** and **User Login ID**. Then install **Extensiv by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Extensiv MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID**, **Client secret**, **tpl GUID** and **User Login ID**. See [Before you connect](https://usefulapi.io/extensiv/#setup) for where to find them.

### Do I put my Extensiv key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret**, **tpl GUID** and **User Login ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Extensiv credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Extensiv API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Extensiv.

### Can the AI change my Extensiv data?

Yes, if you approve it. 2 of the 16 Extensiv tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`extensiv_usage_status` is free). They do not change the limits of the Extensiv API, which still apply. Each subscription covers this Extensiv server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `extensiv_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `extensiv_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `extensiv_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Extensiv tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `extensiv_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Extensiv MCP server page](https://usefulapi.io/extensiv/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
