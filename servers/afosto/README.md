# Afosto MCP server

> Read orders, stock, deliveries, parcels and invoices in Afosto. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Afosto).

- Server URL: https://afosto.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/afosto/

## Connect Afosto to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Afosto by UsefulAPI, URL https://afosto.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Afosto%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fafosto.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http afosto https://afosto.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install afosto@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Afosto by UsefulAPI' https://afosto.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add afosto --url https://afosto.usefulapi.io/mcp`, then `codex mcp login afosto`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Afosto by UsefulAPI, URL https://afosto.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Afosto by UsefulAPI, URL https://afosto.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://afosto.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Afosto API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Afosto, go to **Settings → API** and create an API key. Your key is used only to call the Afosto API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me the orders from this week that are still open.
- What is the stock of SKU ABC-123 in each warehouse?
- Find the customer with this email and list their latest orders.
- Which parcels of delivery 4711 have a track-and-trace link?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Afosto server only.

## Tools (18)

### Read only (14)

- `afosto_list_orders`: List orders. List orders with status, totals, currency, ordered date and customer. Filter by exact order number(s) or customer email. Use pageInfo.endCursor as `after` for the next page.
- `afosto_get_order`: Get order. Get one order with its items, payments, deliveries, customer and channel. Use the Afosto order id (not the order number).
- `afosto_list_products`: List products by SKU. Look up products by their SKUs (up to 50 per call). Returns core catalogue fields.
- `afosto_get_product`: Get product. Get one product by its SKU, with core catalogue fields.
- `afosto_list_inventory`: List inventory. List stock lines with on-hand, available, reserved, committed and expected quantities. Filter by SKU and/or warehouse id.
- `afosto_list_warehouses`: List warehouses. List warehouses with their type and position counts.
- `afosto_list_locations`: List locations. List shop and warehouse locations with their names and timestamps.
- `afosto_list_contacts`: List contacts. List customer contacts with name, email and block status. Use pageInfo.endCursor as `after` for the next page.
- `afosto_get_contact`: Get contact. Get one customer contact by its Afosto id.
- `afosto_get_invoice`: Get invoice. Get one invoice with its number, totals, currency and PDF link.
- `afosto_list_payment_methods`: List payment methods. List the payment methods of this account, with enabled and manual flags.
- `afosto_get_delivery`: Get delivery. Get one delivery with its status, dates and parcels (with track-and-trace numbers).
- `afosto_list_parcels`: List parcels. List parcels, filtered by delivery id or track-and-trace number.
- `afosto_get_parcel`: Get parcel. Get one parcel with its status and track-and-trace link.

### Your UsefulAPI plan (4)

- `afosto_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `afosto_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Afosto tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `afosto_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Afosto (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `afosto_cancel_subscription`: Cancel the paid plan. Cancel every paid Afosto subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run afosto\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Afosto in Claude or ChatGPT?

Review orders and their deliveries. Check stock per warehouse for a SKU. Track the parcels of a delivery. Find a customer and their latest orders. Read an invoice and the payment methods. See [what you can do](https://usefulapi.io/afosto/#uses) for the details.

### Is this an official Afosto product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Afosto. The server calls the Afosto API with your own Afosto access, so it sees only the data that your account can see.

### How do I connect Afosto to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Afosto by UsefulAPI** and the URL `https://afosto.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Afosto API key**. Then turn on **Afosto by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http afosto https://afosto.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/afosto/#connect).

### How do I connect Afosto to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Afosto by UsefulAPI** and the URL `https://afosto.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Afosto API key**. Then install **Afosto by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Afosto MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Afosto API key**. See [Before you connect](https://usefulapi.io/afosto/#setup) for where to find it.

### Do I put my Afosto key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Afosto API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Afosto credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Afosto API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Afosto.

### Can the AI change my Afosto data?

All 14 Afosto tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`afosto_usage_status` is free). They do not change the limits of the Afosto API, which still apply. Each subscription covers this Afosto server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `afosto_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `afosto_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `afosto_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Afosto tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `afosto_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Afosto MCP server page](https://usefulapi.io/afosto/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
