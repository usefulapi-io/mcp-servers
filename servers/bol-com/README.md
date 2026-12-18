# bol.com MCP server

> Read bol orders, returns, offers and inventory; update an offer’s stock, price or sale status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by bol.com).

- Server URL: https://bol-com.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bol-com/

## Connect bol.com to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name bol.com by UsefulAPI, URL https://bol-com.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=bol.com%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbol-com.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bol-com https://bol-com.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bol-com@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'bol.com by UsefulAPI' https://bol-com.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bol-com --url https://bol-com.usefulapi.io/mcp`, then `codex mcp login bol-com`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name bol.com by UsefulAPI, URL https://bol-com.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name bol.com by UsefulAPI, URL https://bol-com.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bol-com.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create credentials specifically for UsefulAPI in the bol **Seller Dashboard**: Settings → Services → API settings → Client Credentials (add a technical contact first). This uses bol's documented client-credentials flow for unlisted integration providers; UsefulAPI is independent and is not a listed bol integration partner. Revoke these credentials there to stop vendor access. Reads orders, shipments, returns, offers, inventory and invoices; when requested, it can change an offer's price, stock, reference or on-sale status. Buyer information passes to your chosen AI client and its LLM provider. Billing is per client ID; creating a new client ID starts a new usage and billing identity.

## Example requests

- Which open bol orders do I still have to ship?
- Show my unhandled returns from the last weeks.
- Which of my offers are not for sale on bol, and why?
- What do my competitors charge for EAN 8718964000000?
- Put my offer 6ff736b5-cdd0-4150-8c67-78269ee986f5 on hold.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API client ID, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API client ID, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API client ID, 1,000,000 tool calls / month

Each paid plan covers this bol.com server only.

## Tools (22)

### Read only (17)

- `bol_list_orders`: List orders. List the seller's bol orders (50 per page), each with its order items, EANs, quantities, prices, fulfilment method and the buyer's shipment details (personal data). By default only OPEN orders fulfilled by the retailer (FBR). Use change\_interval\_minute or latest\_change\_date to poll for recent changes.
- `bol_get_order`: Get an order. One order by id: the order items (with their order item ids), prices, quantities, fulfilment, the buyer's shipment and billing details (personal data) and the latest delivery dates.
- `bol_list_shipments`: List shipments. List shipments up to 3 months old, newest first (50 per page): shipment id, date, the order items shipped and the transport (track and trace). Filter by order\_id OR fulfilment\_method (order\_id wins).
- `bol_get_shipment`: Get a shipment. One shipment by id: shipment date, order items, transport and track and trace details, the buyer's delivery address (personal data).
- `bol_list_returns`: List returns. List customer returns (RMA): return id, registration date, fulfilment method and the return items with their handling status. Set handled explicitly: true = handled returns (newest first), false = returns still to handle (oldest first); bol documents no default.
- `bol_get_return`: Get a return. One return by id: return items, reasons, handling results, the customer's details (personal data).
- `bol_list_offers`: List offers. List the seller's offers (Offers API v11): offer id, EAN, condition, price bundles, stock, fulfilment, on-hold flag and last-modified time. Filter by offer ids, EANs, your reference, for-sale state or last-modified time. Cursor paging: pass the previous reply's next\_cursor. GET /retailer/offers (v11).
- `bol_get_offer`: Get an offer. One offer by id (Offers API v11): condition, price bundles, stock, fulfilment, countries, product. GET /retailer/offers/{offer-id} (v11).
- `bol_get_offer_not_for_sale_reasons`: Why an offer is not for sale. The reasons an offer is not for sale per country (an offer that is for sale everywhere has none) (content, price, stock, shop status, selling rights, on hold, assortment policy), each with a code and description. GET /retailer/offers/{offer-id}/not-for-sale-reasons (v11).
- `bol_list_inventory`: List FBB inventory. Fulfilment by bol (FBB/LVB) inventory only, not your own stock (50 per page): EAN, title, regular and graded stock, and the stock level. Filter by EAN or title, stock level, stock type or a quantity range.
- `bol_list_invoices`: List invoices. List bol invoices (the seller's statements from bol), by default the past 4 weeks: invoice id, issue date, type, period and the media types it can be downloaded in. Pass both dates to look further back (max 31 days).
- `bol_get_invoice_specification`: Get an invoice specification. The transactions (sales, commissions, shipping, returns) behind one bol invoice, as JSON, up to 25,000 lines per page.
- `bol_get_commissions`: Calculate commissions. Calculate bol's commission for up to 100 products: for each EAN, a selling price and optionally a condition, returns the fixed amount, the percentage, total cost and any reductions. Read-only (a POST because of the request body).
- `bol_get_competing_offers`: Competing offers for an EAN. The offers on bol.com for one EAN from all retailers: price, condition, fulfilment, the best offer. Optionally only the best offer or one condition and country.
- `bol_get_performance_indicator`: Get a performance indicator. The seller's weekly measurements of one bol performance indicator (cancellations, fulfilment, phone availability, response time, case/item ratio, track and trace, returns, reviews) for an ISO year and week.
- `bol_get_sales_forecast`: Get a sales forecast. bol's sales forecast for one offer: expected sales on the whole bol.com platform for the next 1-12 weeks.
- `bol_get_process_status`: Get a process status. The status of an asynchronous bol process (a write that answered 202) by its process status id: PENDING, SUCCESS, FAILURE or TIMEOUT, with the error message on failure.

### Changes data (1)

- `bol_update_offer`: Update an offer. WRITE: change an existing offer on bol (Offers API v11 PATCH): put it on hold or back on sale, set your reference, replace its price bundles and/or its own stock. Only the fields you pass change. A price or stock change goes live on bol.com. Use bol\_list\_offers first to see the current values. PATCH /retailer/offers/{offer-id} (v11).

### Your UsefulAPI plan (4)

- `bol_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bol_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the bol.com tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bol_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for bol.com (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bol_cancel_subscription`: Cancel the paid plan. Cancel every paid bol.com subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bol\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with bol.com in Claude or ChatGPT?

Review open orders and their shipments. Investigate why an offer is not for sale. Update an offer after reviewing stock or prices. Reconcile a bol invoice with its transactions. See [what you can do](https://usefulapi.io/bol-com/#uses) for the details.

### Is this an official bol.com product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by bol.com. The server calls the bol.com API with your own bol.com access, so it sees only the data that your account can see.

### How do I connect bol.com to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **bol.com by UsefulAPI** and the URL `https://bol-com.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **bol.com by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bol-com https://bol-com.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bol-com/#connect).

### How do I connect bol.com to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **bol.com by UsefulAPI** and the URL `https://bol-com.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **bol.com by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted bol.com MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/bol-com/#setup) for where to find them.

### Do I put my bol.com key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my bol.com credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the bol.com API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in bol.com.

### Can the AI change my bol.com data?

Yes, if you approve it. 1 of the 18 bol.com tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bol_usage_status` is free). They do not change the limits of the bol.com API, which still apply. Each subscription covers this bol.com server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bol_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bol_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bol_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a bol.com tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bol_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [bol.com MCP server page](https://usefulapi.io/bol-com/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
