# MarginEdge MCP server

> Read restaurant orders, products, recipes, inventories and profit and loss reports in MarginEdge. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MarginEdge).

- Server URL: https://marginedge.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/marginedge/

## Connect MarginEdge to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MarginEdge by UsefulAPI, URL https://marginedge.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MarginEdge%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmarginedge.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http marginedge https://marginedge.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install marginedge@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MarginEdge by UsefulAPI' https://marginedge.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add marginedge --url https://marginedge.usefulapi.io/mcp`, then `codex mcp login marginedge`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MarginEdge by UsefulAPI, URL https://marginedge.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MarginEdge by UsefulAPI, URL https://marginedge.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://marginedge.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MarginEdge API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in MarginEdge → **Settings → Security → Create new API key**. You need the Admin or Franchisee Admin role for the restaurants you want to read. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which of our restaurants did we have the highest food cost for last month?
- List the orders from last week that are waiting for approval.
- Show the price history of our top five products this quarter.
- Which vendor items changed price in the last 30 days?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MarginEdge server only.

## Tools (30)

### Read only (26)

- `marginedge_list_restaurant_units`: List restaurants. List the restaurant units (name and id) this API key can access. Call this first: most other tools need a restaurant\_unit\_id from it.
- `marginedge_list_restaurant_unit_groups`: List restaurant groups. List paginated restaurant unit groups this key can access.
- `marginedge_list_restaurant_unit_group_categories`: List restaurant group categories. List paginated restaurant unit group categories this key can access.
- `marginedge_list_orders`: List orders. List key fields of orders for one restaurant. Filter by entry date (start\_date/end\_date), invoice date (invoice\_start\_date/invoice\_end\_date), or both, and optionally by order\_status. Paginated.
- `marginedge_get_order`: Get an order. Get the full detail of one order.
- `marginedge_list_products`: List products. List paginated products for one restaurant. Optionally include barcodes, or return only the products one barcode maps to.
- `marginedge_get_product_units`: Get product units. List the units of one product (by company\_concept\_product\_id) for one restaurant.
- `marginedge_get_product_price_history`: Get product price history. Get the price history of one product for one restaurant, optionally within a date range. Paginated.
- `marginedge_list_vendor_items_by_product`: List vendor items for a product. List the vendor items mapped to one product for one restaurant.
- `marginedge_list_categories`: List categories. List paginated product categories for one restaurant.
- `marginedge_list_vendors`: List vendors. List paginated vendors used by one restaurant.
- `marginedge_list_vendor_items`: List vendor items. List paginated vendor items of one vendor for one restaurant.
- `marginedge_list_vendor_item_packaging`: List vendor item packaging. List the packaging options of one vendor item.
- `marginedge_list_count_sheets`: List count sheets. List paginated inventory count sheets for one restaurant.
- `marginedge_get_count_sheet`: Get a count sheet. Get the detail of one count sheet.
- `marginedge_list_inventories`: List inventories. List paginated inventories for one restaurant, optionally filtered by date range, status or count sheet.
- `marginedge_get_inventory`: Get an inventory. Get the detail of one inventory.
- `marginedge_list_inventory_section_items`: List inventory section items. List paginated items of one section of an inventory.
- `marginedge_list_recipe_types`: List recipe types. List the recipe types of one restaurant.
- `marginedge_list_recipes`: List recipes. List paginated recipes of one restaurant. Filter by recipe id, inactive state, or plate cost out of bounds. With is\_inactive or is\_plate\_cost\_out\_of\_bounds, next\_page can be null before all matches are returned: page without those filters and apply them to the results if you need every match.
- `marginedge_list_recipe_ingredients`: List recipe ingredients. List paginated recipe ingredients, optionally for one recipe.
- `marginedge_list_recipe_conversions`: List recipe conversions. List paginated recipe unit conversions, optionally for one recipe.
- `marginedge_list_recipe_cost_histories`: List recipe cost histories. List paginated recipe cost history, optionally for one recipe and a date range.
- `marginedge_get_profit_and_loss_report`: Get profit and loss report. Get the profit and loss report for one restaurant or one restaurant group over a date range.
- `marginedge_get_sales_report`: Get sales report. Get the sales report for one restaurant or one restaurant group over a date range.
- `marginedge_get_new_item_review`: Get new item review. List items awaiting or past review for one restaurant (scope: unit, company or concept). Paginated.

### Your UsefulAPI plan (4)

- `marginedge_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `marginedge_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MarginEdge tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `marginedge_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MarginEdge (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `marginedge_cancel_subscription`: Cancel the paid plan. Cancel every paid MarginEdge subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run marginedge\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MarginEdge in Claude or ChatGPT?

Compare profit and loss across restaurants. Review orders waiting for approval. Track product and vendor item prices. Check an inventory count. Review recipe cost history. See [what you can do](https://usefulapi.io/marginedge/#uses) for the details.

### Is this an official MarginEdge product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MarginEdge. The server calls the MarginEdge API with your own MarginEdge access, so it sees only the data that your account can see.

### How do I connect MarginEdge to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MarginEdge by UsefulAPI** and the URL `https://marginedge.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MarginEdge API key**. Then turn on **MarginEdge by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http marginedge https://marginedge.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/marginedge/#connect).

### How do I connect MarginEdge to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MarginEdge by UsefulAPI** and the URL `https://marginedge.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MarginEdge API key**. Then install **MarginEdge by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MarginEdge MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MarginEdge API key**. See [Before you connect](https://usefulapi.io/marginedge/#setup) for where to find it.

### Do I put my MarginEdge key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MarginEdge API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MarginEdge credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MarginEdge API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MarginEdge.

### Can the AI change my MarginEdge data?

All 26 MarginEdge tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`marginedge_usage_status` is free). They do not change the limits of the MarginEdge API, which still apply. Each subscription covers this MarginEdge server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `marginedge_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `marginedge_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `marginedge_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MarginEdge tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `marginedge_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MarginEdge MCP server page](https://usefulapi.io/marginedge/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
