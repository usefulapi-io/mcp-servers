# SparkLayer MCP server

> Read customers, prices, stock and orders, and update customers and stock in SparkLayer. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SparkLayer).

- Server URL: https://sparklayer.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sparklayer/

## Connect SparkLayer to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SparkLayer by UsefulAPI, URL https://sparklayer.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SparkLayer%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsparklayer.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sparklayer https://sparklayer.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sparklayer@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SparkLayer by UsefulAPI' https://sparklayer.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sparklayer --url https://sparklayer.usefulapi.io/mcp`, then `codex mcp login sparklayer`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SparkLayer by UsefulAPI, URL https://sparklayer.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SparkLayer by UsefulAPI, URL https://sparklayer.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sparklayer.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Site ID**, **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in SparkLayer Dashboard → **Settings → API** (API access needs the Pro or Enterprise plan). Choose **Test** only for a key made in test mode. The client secret is shown once. Your credentials are used only to call the SparkLayer API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which wholesale customers placed an order this week, and what did they buy?
- Show the price list and the B2B price for SKU ABC-123 in each price list.
- Which SKUs are low on stock in the Main warehouse?
- What discounts apply to the 'Trade' customer group right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SparkLayer server only.

## Tools (29)

### Read only (23)

- `sparklayer_list_customer_roles`: List customer roles. List the customer roles of the site. Good first call before creating or updating customers.
- `sparklayer_get_customer`: Get a customer. Get one customer by SparkLayer id, platform id or email: group, role, price lists, status and default addresses.
- `sparklayer_list_customer_addresses`: List a customer's addresses. List the delivery and billing addresses of one customer.
- `sparklayer_list_shopping_lists`: List shopping lists. List the shopping lists of one customer, optionally for one section.
- `sparklayer_list_companies`: List companies. List the B2B companies of the site, with search and a sales-agent filter. Paged: use page and page\_size.
- `sparklayer_get_company`: Get a company. Get one company by SparkLayer id, platform id or integration id, with its settings.
- `sparklayer_list_company_sections`: List a company's sections. List the sections (sub-accounts, buying departments) of one company.
- `sparklayer_list_customer_groups`: List customer groups. List every customer group of the site, with its parent group.
- `sparklayer_list_discounts`: List discounts. List the discounts of the site that are not deleted: rules, priorities and the customer groups they apply to.
- `sparklayer_get_discount`: Get a discount. Get one discount by its UUID, with its rules and customer groups.
- `sparklayer_list_global_settings`: List global settings. List the global settings of the site as key and value pairs (for example minimum order rules).
- `sparklayer_get_cart`: Get a cart. Get one cart by its UUID: line items, addresses, totals and status.
- `sparklayer_list_shipping_methods`: List shipping methods. List the shipping methods of the site, with their locations, groups and price bands.
- `sparklayer_list_price_lists`: List price lists. List the price lists of the site (custom, platform or integration), with currency and adjustment rules. Paged: use page and page\_size.
- `sparklayer_get_price_list`: Get a price list. Get one price list by its slug: currency, source and adjustment rules.
- `sparklayer_list_price_list_prices`: List prices in a price list. List the prices stored on one price list (one entry per SKU and quantity break), in pages. Prices that the list's rules derive are not included. Returns total and the rows at offset; use offset to page through a long list.
- `sparklayer_get_sku_prices`: Get prices for a SKU. Get the prices of one product SKU in every price list that holds it.
- `sparklayer_list_purchases`: List purchases. List orders, quotes and carts of the site, with filters for status, customer and last-updated dates. Paged by limit and offset: stop when a page has fewer results than limit.
- `sparklayer_get_purchase`: Get a purchase. Get one purchase (order, quote or cart) by one of its identifiers: lines, addresses, totals and status.
- `sparklayer_get_store_currency`: Get the store currency. Get the currency code of the store.
- `sparklayer_get_stock_levels`: Get stock levels for SKUs. Read the stock levels of up to many SKUs, in all stock locations or in the given ones. Uses POST only to send the SKU list; it changes nothing.
- `sparklayer_list_stock_locations`: List stock locations. List the stock locations (warehouses, shops) of the site.
- `sparklayer_get_sync_status`: Get a sync status. Get the last full and partial sync times, success flag and error count of one integration and data type.

### Changes data (2)

- `sparklayer_upsert_customer`: Create or update a customer. WRITE: create a customer, or replace an existing one. The body must hold the identifier from the URL (external\_id for platform, email for email, id for a SparkLayer UUID) and the required fields external\_id, email, first\_name, last\_name, status, group and role. Replacing a customer can change its prices and access.
- `sparklayer_update_stock_levels`: Update stock levels. WRITE: set the stock level of SKUs in stock locations. Each level replaces the current value, so a repeat call with the same values changes nothing more.

### Your UsefulAPI plan (4)

- `sparklayer_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sparklayer_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SparkLayer tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sparklayer_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SparkLayer (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sparklayer_cancel_subscription`: Cancel the paid plan. Cancel every paid SparkLayer subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sparklayer\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SparkLayer in Claude or ChatGPT?

Review a wholesale customer and a B2B company. Compare one SKU's prices across price lists. Check stock levels by stock location. Review orders, quotes and carts. Create or update a wholesale customer. Set stock levels for SKUs. See [what you can do](https://usefulapi.io/sparklayer/#uses) for the details.

### Is this an official SparkLayer product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SparkLayer. The server calls the SparkLayer API with your own SparkLayer access, so it sees only the data that your account can see.

### How do I connect SparkLayer to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SparkLayer by UsefulAPI** and the URL `https://sparklayer.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Site ID**, **Client ID**, **Client secret** and **Environment**. Then turn on **SparkLayer by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sparklayer https://sparklayer.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sparklayer/#connect).

### How do I connect SparkLayer to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SparkLayer by UsefulAPI** and the URL `https://sparklayer.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Site ID**, **Client ID**, **Client secret** and **Environment**. Then install **SparkLayer by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SparkLayer MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Site ID**, **Client ID**, **Client secret** and **Environment**. See [Before you connect](https://usefulapi.io/sparklayer/#setup) for where to find them.

### Do I put my SparkLayer key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Site ID**, **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SparkLayer credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SparkLayer API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SparkLayer.

### Can the AI change my SparkLayer data?

Yes, if you approve it. 2 of the 25 SparkLayer tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sparklayer_usage_status` is free). They do not change the limits of the SparkLayer API, which still apply. Each subscription covers this SparkLayer server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sparklayer_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sparklayer_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sparklayer_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SparkLayer tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sparklayer_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SparkLayer MCP server page](https://usefulapi.io/sparklayer/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
