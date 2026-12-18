# Shopify MCP server

> Read products, orders and stock levels; set inventory quantities in Shopify. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shopify).

- Server URL: https://shopify.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shopify/

## Connect Shopify to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shopify by UsefulAPI, URL https://shopify.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shopify%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshopify.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shopify https://shopify.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shopify@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shopify by UsefulAPI' https://shopify.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shopify --url https://shopify.usefulapi.io/mcp`, then `codex mcp login shopify`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shopify by UsefulAPI, URL https://shopify.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shopify by UsefulAPI, URL https://shopify.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shopify.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store domain** and **Admin API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In your Shopify admin, open **Settings → Apps and sales channels → Develop apps**, create a custom app, select the Admin API scopes you need, install it and copy the Admin API access token (starts with shpat_). Shopify shows the token once. The store domain is the myshopify.com address, for example acme.myshopify.com. Your token is used only to call the Admin API on your behalf and to derive a private account id.

## Example requests

- Which products are low on stock at our main warehouse?
- Show me the orders from yesterday that are still unfulfilled.
- How many active products do we have from the vendor Acme?
- Set the available stock of this variant to 40, but only if it is still 12 now.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shopify server only.

## Tools (14)

### Read only (9)

- `shopify_get_shop`: Get store details. Return the store name, myshopify domain, currency, time zone, Shopify plan and primary domain. Good first call to confirm which store is connected. Admin API: shop.
- `shopify_list_products`: List products. List products with status, vendor, product type, total inventory and last update. Filter with Shopify search syntax, for example 'status:active'. Admin API: products.
- `shopify_get_product`: Get product. Return one product with its first 50 variants: SKU, price, stock quantity and inventory item id. Admin API: product(id).
- `shopify_count_products`: Count products. Count products that match a Shopify search query, for example 'status:active'. Counts above 10,000 are capped. Admin API: productsCount.
- `shopify_list_collections`: List collections. List product collections with handle and product count. Admin API: collections.
- `shopify_list_orders`: List orders. List orders with payment and fulfillment status and total price. No customer personal data is returned. Only the last 60 days unless the app has read\_all\_orders. Admin API: orders.
- `shopify_get_order`: Get order. Return one order with its payment and fulfillment status, cancellation details, total and first 50 line items (title, quantity, SKU). No customer personal data. Admin API: order(id).
- `shopify_list_locations`: List locations. List inventory locations with active state and whether they ship inventory. Set include\_inactive to also list deactivated locations. Admin API: locations.
- `shopify_get_inventory_levels`: Get inventory levels. List stock levels at one location: available, on hand, committed and incoming quantities per inventory item, with SKU. Read the current available quantity here before calling shopify\_set\_inventory\_quantity. Admin API: location(id).inventoryLevels.

### Changes data (1)

- `shopify_set_inventory_quantity`: Set inventory quantity. Set the available stock of one inventory item at one location. Changes the live stock in the store. current\_quantity is the available quantity you just read: the change applies only if the stock still has that value (compare-and-swap). Admin API: inventorySetQuantities.

### Your UsefulAPI plan (4)

- `shopify_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shopify_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shopify tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shopify_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shopify (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shopify_cancel_subscription`: Cancel the paid plan. Cancel every paid Shopify subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shopify\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shopify in Claude or ChatGPT?

Find products that are low on stock. Review orders that are not fulfilled yet. Count active products from one vendor. Set the stock of a variant only if it is unchanged. Browse the store and its collections. See [what you can do](https://usefulapi.io/shopify/#uses) for the details.

### Is this an official Shopify product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shopify. The server calls the Shopify API with your own Shopify access, so it sees only the data that your account can see.

### How do I connect Shopify to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shopify by UsefulAPI** and the URL `https://shopify.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store domain** and **Admin API access token**. Then turn on **Shopify by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shopify https://shopify.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shopify/#connect).

### How do I connect Shopify to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shopify by UsefulAPI** and the URL `https://shopify.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store domain** and **Admin API access token**. Then install **Shopify by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shopify MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store domain** and **Admin API access token**. See [Before you connect](https://usefulapi.io/shopify/#setup) for where to find them.

### Do I put my Shopify key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store domain** and **Admin API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shopify credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shopify API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shopify.

### Can the AI change my Shopify data?

Yes, if you approve it. 1 of the 10 Shopify tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shopify_usage_status` is free). They do not change the limits of the Shopify API, which still apply. Each subscription covers this Shopify server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shopify_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shopify_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shopify_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shopify tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shopify_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shopify MCP server page](https://usefulapi.io/shopify/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
