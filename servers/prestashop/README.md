# PrestaShop MCP server

> Read products, orders, customers and stock, and compute order value reports in PrestaShop. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PrestaShop).

- Server URL: https://prestashop.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/prestashop/

## Connect PrestaShop to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PrestaShop by UsefulAPI, URL https://prestashop.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PrestaShop%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprestashop.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http prestashop https://prestashop.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install prestashop@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PrestaShop by UsefulAPI' https://prestashop.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add prestashop --url https://prestashop.usefulapi.io/mcp`, then `codex mcp login prestashop`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PrestaShop by UsefulAPI, URL https://prestashop.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PrestaShop by UsefulAPI, URL https://prestashop.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://prestashop.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HTTPS PrestaShop shop URL** and **PrestaShop Webservice API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the HTTPS shop address you own, including its installation path if it is in a subdirectory (for example https://shop.example.com/store). Enable the Webservice in Advanced Parameters → Webservice, then create a key with GET access to products (required for login) and the other resources you want to use. The order value report also needs GET access to currencies. Webservice permissions apply to whole resources, so GET on customers permits access to the selected customer fields, including email. Your URL and key are used only to call your shop's API.

## Example requests

- Which products are active in my catalog, and what are their prices?
- List orders in a date range and show their current state IDs.
- What were our tax-inclusive order totals each month this year, by currency?
- Show me current stock quantities for each product combination.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PrestaShop server only.

## Tools (12)

### Read only (8)

- `prestashop_list_products`: List products. List products with catalog details and prices. This reads GET /api/products; enable read permission for products on the Webservice key.
- `prestashop_get_product`: Get a product. Get one product's catalog fields by ID. This reads GET /api/products/{id}.
- `prestashop_list_orders`: List orders. List orders with date, customer ID, current state ID, currency, reference and tax-inclusive order total. This reads GET /api/orders. The Webservice does not provide a reliable sort for orders on all versions, so rows across separate pages may overlap or shift while the shop changes.
- `prestashop_get_order`: Get an order. Get one order's summary by ID, including its current state ID, customer, currency and totals. This reads GET /api/orders/{id}.
- `prestashop_list_customers`: List customers. List customer names, email, account date and newsletter status. This reads GET /api/customers. PrestaShop permissions apply to the whole customers resource; a key with GET access can read the selected fields, including email.
- `prestashop_list_categories`: List categories. List product categories and their parent IDs. This reads GET /api/categories.
- `prestashop_list_stock`: List stock quantities. List stock rows with product, combination and quantity IDs. This reads GET /api/stock\_availables.
- `prestashop_order_value_report`: Order value report. Compute order counts and tax-inclusive order value by day or month, grouped by currency so currencies are never added together. This includes orders in every payment state and is not collected revenue. Reads GET /api/orders with a date\_add filter and bounded offset pages (maximum 2,020 orders), plus GET /api/currencies for each currency's ISO code and decimal precision. PrestaShop does not provide a reliable sort for orders on all versions, so any report that needs multiple pages is marked complete=false. Rows with invalid dates, totals, or missing currency metadata are left out; records can also change while pages are read. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `prestashop_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `prestashop_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PrestaShop tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `prestashop_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PrestaShop (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `prestashop_cancel_subscription`: Cancel the paid plan. Cancel every paid PrestaShop subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run prestashop\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PrestaShop in Claude or ChatGPT?

Check the catalog and product prices. Look up orders and their current states. Report order value by month and currency. Check stock quantities per product combination. Review customer accounts and newsletter status. See [what you can do](https://usefulapi.io/prestashop/#uses) for the details.

### Is this an official PrestaShop product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PrestaShop. The server calls the PrestaShop API with your own PrestaShop access, so it sees only the data that your account can see.

### How do I connect PrestaShop to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PrestaShop by UsefulAPI** and the URL `https://prestashop.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HTTPS PrestaShop shop URL** and **PrestaShop Webservice API key**. Then turn on **PrestaShop by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http prestashop https://prestashop.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/prestashop/#connect).

### How do I connect PrestaShop to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PrestaShop by UsefulAPI** and the URL `https://prestashop.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HTTPS PrestaShop shop URL** and **PrestaShop Webservice API key**. Then install **PrestaShop by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PrestaShop MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HTTPS PrestaShop shop URL** and **PrestaShop Webservice API key**. See [Before you connect](https://usefulapi.io/prestashop/#setup) for where to find them.

### Do I put my PrestaShop key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HTTPS PrestaShop shop URL** and **PrestaShop Webservice API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PrestaShop credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PrestaShop API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PrestaShop.

### Can the AI change my PrestaShop data?

All 8 PrestaShop tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`prestashop_usage_status` is free). They do not change the limits of the PrestaShop API, which still apply. Each subscription covers this PrestaShop server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `prestashop_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `prestashop_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `prestashop_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PrestaShop tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `prestashop_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PrestaShop MCP server page](https://usefulapi.io/prestashop/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
