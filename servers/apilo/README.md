# Apilo MCP server

> Read orders, shipments, products and stock; set order status, notes and stock quantity in Apilo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Apilo).

- Server URL: https://apilo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/apilo/

## Connect Apilo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Apilo by UsefulAPI, URL https://apilo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Apilo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fapilo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http apilo https://apilo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install apilo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Apilo by UsefulAPI' https://apilo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add apilo --url https://apilo.usefulapi.io/mcp`, then `codex mcp login apilo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Apilo by UsefulAPI, URL https://apilo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Apilo by UsefulAPI, URL https://apilo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://apilo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Apilo address**, **Client ID**, **Client Secret** and **Authorization code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Apilo open **Administracja -\> Klucze API Apilo -\> Nowa aplikacja** and create an application with the access you want to give. Apilo then shows the **instance address**, the **Client ID**, the **Client Secret** and a single-use **authorization code** (valid for 3 hours): paste them here right away. The connection works for 21 days (Apilo's access token lifetime); after that, connect again with a new code. Your details are used only to call your own Apilo account and are never shown to anyone; the Client Secret is not stored.

## Example requests

- Which orders came in today and are still unpaid?
- Show order AL231100017 with its items and delivery address.
- Which products have a stock quantity below 5?
- Add an internal note to order AL231100017: customer asked for a later delivery.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Apilo server only.

## Tools (21)

### Read only (14)

- `apilo_whoami`: Get API key info. The Apilo API key (application) this connection uses: client id, name and the date it is valid to.
- `apilo_get_map`: Get lookup table. Apilo's id lookup tables, each a list of { id, key, name, description }: `status` (order statuses, for apilo\_list\_orders and apilo\_update\_order\_status), `payment` (payment types), `carrier`, `carrier_account`, `platform` (sales channels and their accounts), `tag`, `document` (document types), `shipment_status`.
- `apilo_list_orders`: List orders. List or search orders (all connected marketplaces and shops), with items, customer address and totals. Filter by date, status, payment, sales channel, carrier, email or phone. Status, payment, carrier and platform ids come from apilo\_get\_map. Page with limit/offset (reply has totalCount and next\_offset).
- `apilo_get_order`: Get order. One order in full: status, payment, items (SKU, EAN, price, quantity), customer/delivery/invoice addresses, payments, notes, discounts, carrier and sales channel.
- `apilo_list_order_notes`: List order notes. The notes of an order (internal notes and customer messages), with type 1 = customer message, 2 = internal note.
- `apilo_list_order_documents`: List order documents. The documents attached to an order (invoices, receipts, labels).
- `apilo_list_order_shipments`: List order shipments. The shipments created for an order (Apilo id and carrier's id).
- `apilo_get_shipment`: Get order shipment. One shipment of an order with its details.
- `apilo_list_shipment_tracking`: List shipment tracking. Tracking status of shipments (status, status date and description, received date and days in transit), filtered by carrier account, post date, received date or status. Page with limit/offset (reply has totalCount and next\_offset).
- `apilo_list_products`: List products. List warehouse products with SKU, EAN, name, stock quantity, prices, tax and location. Filter by id, SKU, name, EAN or status.
- `apilo_get_product`: Get product. One warehouse product by Apilo id.
- `apilo_list_categories`: List categories. Product categories with id, name and parent ids.
- `apilo_list_locations`: List warehouse locations. Warehouse locations (shelves, bins) with id, name and code.
- `apilo_list_finance_documents`: List accounting documents. Accounting documents (invoices, receipts, corrections) with number, amounts, currency and dates. Filter by type and invoice date.

### Changes data (3)

- `apilo_update_order_status`: Update order status. WRITE: set an order's status (id from apilo\_get\_map status). Apilo may run its own automations on a status change (emails, marketplace updates, shipping). Setting the current status changes nothing.
- `apilo_add_order_note`: Add internal order note. WRITE: add an INTERNAL note to an order (never a message to the customer). Not idempotent: calling twice adds two notes.
- `apilo_set_product_stock`: Set product stock quantity. WRITE: set the stock quantity of one warehouse product to an absolute number (it replaces the current quantity, so read it with apilo\_get\_product first if unsure). Apilo may push the new quantity to connected marketplaces.

### Your UsefulAPI plan (4)

- `apilo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `apilo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Apilo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `apilo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Apilo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `apilo_cancel_subscription`: Cancel the paid plan. Cancel every paid Apilo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run apilo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Apilo in Claude or ChatGPT?

Review orders from a date range. Trace the shipments of an order. Check warehouse products and locations. Move an order to a new status. Set the stock quantity of a product. Check accounting documents. See [what you can do](https://usefulapi.io/apilo/#uses) for the details.

### Is this an official Apilo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Apilo. The server calls the Apilo API with your own Apilo access, so it sees only the data that your account can see.

### How do I connect Apilo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Apilo by UsefulAPI** and the URL `https://apilo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Apilo address**, **Client ID**, **Client Secret** and **Authorization code**. Then turn on **Apilo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http apilo https://apilo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/apilo/#connect).

### How do I connect Apilo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Apilo by UsefulAPI** and the URL `https://apilo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Apilo address**, **Client ID**, **Client Secret** and **Authorization code**. Then install **Apilo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Apilo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Apilo address**, **Client ID**, **Client Secret** and **Authorization code**. See [Before you connect](https://usefulapi.io/apilo/#setup) for where to find them.

### Do I put my Apilo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Apilo address**, **Client ID**, **Client Secret** and **Authorization code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Apilo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Apilo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Apilo.

### Can the AI change my Apilo data?

Yes, if you approve it. 3 of the 17 Apilo tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`apilo_usage_status` is free). They do not change the limits of the Apilo API, which still apply. Each subscription covers this Apilo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `apilo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `apilo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `apilo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Apilo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `apilo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Apilo MCP server page](https://usefulapi.io/apilo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
