# Decimal POS MCP server

> Read products, customers, orders, invoices, vendor bills and sale history in Decimal POS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Decimal POS).

- Server URL: https://decimal-pos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/decimal-pos/

## Connect Decimal POS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Decimal POS by UsefulAPI, URL https://decimal-pos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Decimal%20POS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdecimal-pos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http decimal-pos https://decimal-pos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install decimal-pos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Decimal POS by UsefulAPI' https://decimal-pos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add decimal-pos --url https://decimal-pos.usefulapi.io/mcp`, then `codex mcp login decimal-pos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Decimal POS by UsefulAPI, URL https://decimal-pos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Decimal POS by UsefulAPI, URL https://decimal-pos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://decimal-pos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Decimal POS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it or copy it in the Decimal POS back office, in the **API Keys** section. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What is the price and stock of the product with code 012345678905?
- Show me the order with external id 10432 and its invoice.
- List the vendor bills from invoice dates in October 2026.
- How many units of item 012345678905 sold on ticket 10432?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Decimal POS server only.

## Tools (26)

### Read only (22)

- `decimalpos_list_products`: List products. List products (item catalog: code, description, price, stock) sorted by product id. Costs 1 credit per request. Use lastMod for incremental sync. Requires the product:get scope.
- `decimalpos_get_product`: Get product by id. Get one product by its numeric id. Costs 1 credit. Unit price = price ÷ priceQty. Requires product:get.
- `decimalpos_get_product_by_code`: Get product by code. Get one product by its SKU or item code (UPC). Costs 1 credit. Requires product:get.
- `decimalpos_list_customers`: List customers. List all customers, sorted by last change. Needs customer:get with all access (a sensitive scope; an own-access key gets 403). Costs 1 credit per request. Personal data: request only what the task needs.
- `decimalpos_get_customer`: Get customer by id. Get one customer by id (name, contact, address). Costs 1 credit. Requires customer:get.
- `decimalpos_find_customer_by_phone`: Find customer by phone. Find one customer by phone number (10 digits). Costs 1 credit. Requires customer:get.
- `decimalpos_get_order`: Get order by id. Get one order by its internal id, with items and payment. Free. Only orders created with this key.
- `decimalpos_get_order_by_external_id`: Get order by external id. Get one order by the external order id your system set. Free. Only orders created with this key.
- `decimalpos_get_invoice`: Get invoice by id. Get one invoice by its id, with lines, taxes and payments. Free. Only invoices of orders created with this key.
- `decimalpos_get_invoice_for_order`: Get invoice for order. Get the invoice of one order by the order's internal id. Free.
- `decimalpos_get_invoice_by_external_order_id`: Get invoice by external order id. Get the invoice of one order by the external order id your system set. Free.
- `decimalpos_get_invoice_by_external_invoice_id`: Get invoice by external invoice id. Get one invoice by the external invoice id your system set. Free.
- `decimalpos_list_sale_permissions`: List items open for sale history. List the item codes this key may query for sale history (GET /permissionlist). Free. Needs the store owner's sale-record grant; an empty list returns 403.
- `decimalpos_list_sale_records`: List sale records for one item. List invoice lines that sold one item in a date window (max 31 days). Costs 0.1 credit per row. The itemCode must be on the permission list. Sale lines carry no ticket total.
- `decimalpos_get_ticket_item_quantity`: Get quantity sold on one ticket. Get how many units of one item were sold on one ticket (net of returns). Costs 1 credit. A missing ticket or line returns quantity 0.
- `decimalpos_list_vendors`: List vendors. List suppliers, ordered by vendor code. Costs 1 credit per request. Needs the vendor:get scope with all access.
- `decimalpos_get_vendor`: Get vendor by code. Get one vendor by its vendor code, with address, contact and payment terms. Costs 1 credit.
- `decimalpos_list_vendor_products`: List vendor products. List one vendor's catalog: item numbers, pack sizes and prices (pricedPer Case or Each). Costs 1 credit per request. Paginated: send cursor back unchanged.
- `decimalpos_list_bills`: List vendor bills. List vendor bills (purchase invoices) with items; credit memos included. Free. Only bills created with this key. Send the same filters with every cursor.
- `decimalpos_get_bill`: Get vendor bill by id. Get one vendor bill by id, with items, amounts paid and balance. Free. Only bills created with this key.
- `decimalpos_find_bills_by_invoice_number`: Find vendor bills by invoice number. Find every bill with one vendor's invoice number. Free. Returns all matches; 404 when none.
- `decimalpos_list_payment_terms`: List payment terms. List every payment terms code the store defined (for example NET30), in one page. Costs 1 credit.

### Your UsefulAPI plan (4)

- `decimalpos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `decimalpos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Decimal POS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `decimalpos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Decimal POS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `decimalpos_cancel_subscription`: Cancel the paid plan. Cancel every paid Decimal POS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run decimalpos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Decimal POS in Claude or ChatGPT?

Check the price and stock of an item by its code. Find a customer by phone number. Trace a web order to its invoice. Count the units of an item sold on one ticket. Review the sales of one item over a date window. Check a supplier bill by its invoice number. See [what you can do](https://usefulapi.io/decimal-pos/#uses) for the details.

### Is this an official Decimal POS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Decimal POS. The server calls the Decimal POS API with your own Decimal POS access, so it sees only the data that your account can see.

### How do I connect Decimal POS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Decimal POS by UsefulAPI** and the URL `https://decimal-pos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Decimal POS API key**. Then turn on **Decimal POS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http decimal-pos https://decimal-pos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/decimal-pos/#connect).

### How do I connect Decimal POS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Decimal POS by UsefulAPI** and the URL `https://decimal-pos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Decimal POS API key**. Then install **Decimal POS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Decimal POS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Decimal POS API key**. See [Before you connect](https://usefulapi.io/decimal-pos/#setup) for where to find it.

### Do I put my Decimal POS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Decimal POS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Decimal POS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Decimal POS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Decimal POS.

### Can the AI change my Decimal POS data?

All 22 Decimal POS tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`decimalpos_usage_status` is free). They do not change the limits of the Decimal POS API, which still apply. Each subscription covers this Decimal POS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `decimalpos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `decimalpos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `decimalpos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Decimal POS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `decimalpos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Decimal POS MCP server page](https://usefulapi.io/decimal-pos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
