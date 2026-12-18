# Shoprenter MCP server

> Read products, orders, customers and categories in Shoprenter. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shoprenter).

- Server URL: https://shoprenter.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shoprenter/

## Connect Shoprenter to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shoprenter by UsefulAPI, URL https://shoprenter.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shoprenter%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshoprenter.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shoprenter https://shoprenter.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shoprenter@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shoprenter by UsefulAPI' https://shoprenter.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shoprenter --url https://shoprenter.usefulapi.io/mcp`, then `codex mcp login shoprenter`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shoprenter by UsefulAPI, URL https://shoprenter.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shoprenter by UsefulAPI, URL https://shoprenter.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shoprenter.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shop name**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the client in your shop admin → **Settings → API Settings**, and grant it the read scopes you need (for example product, order and customer read). To change product prices, sale prices and texts, also grant product write. The **shop name** is the part before `.myshoprenter.hu` in your shop address. Your client secret is used only to call the Shoprenter API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which orders came in today, and what is their status?
- Show the products that are out of stock or switched off.
- List the customers who signed up this month.
- Which manufacturers do we sell, and how many products does each have?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shoprenter server only.

## Tools (22)

### Read only (15)

- `shoprenter_list_products`: List products. List products of the shop: sku, prices, stock flags, status and dates. Filter by sku or innerId (the shop's own number).
- `shoprenter_get_product`: Get product. Get one product by its id, with all its fields.
- `shoprenter_list_product_descriptions`: List product texts. List the texts of products, one row per product and shop language: name, short and long description, meta title, meta description, meta keywords. Filter by productId (the `id` of a product) and languageId. The row `id` is what shoprenter\_update\_product\_description needs.
- `shoprenter_list_product_specials`: List special (sale) prices. List the special (sale) prices of products: the NET sale price, its start and end (dateFrom, dateTo), priority, quantity limits, the product and the customer group (null = not limited to one group). A zero date (0000-00-00) means that side is open. Filter by productId (the `id` of a product) to get one product's specials. One product can have several. The row `id` is what shoprenter\_update\_product\_special needs.
- `shoprenter_list_categories`: List categories. List the product categories of the shop, with their status and parent.
- `shoprenter_get_category`: Get category. Get one category by its id.
- `shoprenter_list_manufacturers`: List manufacturers. List the manufacturers (brands) of the shop.
- `shoprenter_list_stock_statuses`: List stock statuses. List the stock status labels the shop shows for products (in stock, out of stock, and so on).
- `shoprenter_list_orders`: List orders. List orders of the shop, newest first by default. Filter by email, order status id, creation or update window (datetime 1990-01-01T00:00:00). Status names: shoprenter\_list\_order\_status\_descriptions; status changes and their comments: shoprenter\_list\_order\_histories.
- `shoprenter_get_order`: Get order. Get one order by its id, with totals, addresses, status and links to its items.
- `shoprenter_list_order_statuses`: List order statuses. List the order statuses the shop uses. A status has no name here: get the names from shoprenter\_list\_order\_status\_descriptions.
- `shoprenter_list_order_status_descriptions`: List order status names. List the names and colors of the order statuses, one row per status and language. Match a row's orderStatus.href to the orderStatus.href of an order or order history entry. Filter by orderStatusId (the `id` of an order status) or languageId.
- `shoprenter_list_order_histories`: List order history. List the status changes of orders: the date, the new status (orderStatus.href) and the comment of each change. The comment can hold text that the shop sent to the customer, such as a parcel tracking link. Filter by orderId (the `id` of an order) to get one order's history. Status names: shoprenter\_list\_order\_status\_descriptions.
- `shoprenter_list_customers`: List customers. List customers of the shop. Filter by email, innerId, or a creation or update window (datetime 1990-01-01T00:00:00).
- `shoprenter_get_customer`: Get customer. Get one customer by its id, with group, status and addresses.

### Changes data (3)

- `shoprenter_update_product_price`: Change a product's net price. WRITE: change the NET price (before VAT) of one product. Previews until confirm is true: show the current and new price to the user and ask before confirm true. Sends only the price (POST, other fields stay) and checks the product afterwards; a price that is already set sends nothing. A special (sale) price is separate and can still override the shown price: read it with shoprenter\_list\_product\_specials and change it with shoprenter\_update\_product\_special. Customer group prices can override it too. Needs the product.product:write scope on the shop's API client.
- `shoprenter_update_product_special`: Change a special (sale) price. WRITE: change an existing special (sale) price of a product: the NET sale price, the start date, the end date, or several of them. Get the special's `id` from shoprenter\_list\_product\_specials. Previews until confirm is true: show the current and new values to the user and ask before confirm true. Sends only the values that differ (POST, other fields stay) and checks the special afterwards; values that are already set send nothing. It does not create or delete a special, and it cannot remove a date (make that side open again): do that in the Shoprenter admin. Needs the product.product:write scope on the shop's API client.
- `shoprenter_update_product_description`: Change a product's texts. WRITE: change the texts of one product in one language: name, shortDescription, description (long description), metaTitle, metaDescription, metaKeywords. Get the description `id` from shoprenter\_list\_product\_descriptions. Previews until confirm is true: show the current and new texts to the user and ask before confirm true. Sends only the fields that differ (POST, other fields stay) and checks the texts afterwards. At most 20,000 characters per text and 30,000 per call. Needs the product.product:write scope on the shop's API client.

### Your UsefulAPI plan (4)

- `shoprenter_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shoprenter_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shoprenter tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shoprenter_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shoprenter (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shoprenter_cancel_subscription`: Cancel the paid plan. Cancel every paid Shoprenter subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shoprenter\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shoprenter in Claude or ChatGPT?

Check incoming orders and their status. Find products that are out of stock. Review new customers. Review the catalog structure. See [what you can do](https://usefulapi.io/shoprenter/#uses) for the details.

### Is this an official Shoprenter product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shoprenter. The server calls the Shoprenter API with your own Shoprenter access, so it sees only the data that your account can see.

### How do I connect Shoprenter to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shoprenter by UsefulAPI** and the URL `https://shoprenter.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shop name**, **Client ID** and **Client secret**. Then turn on **Shoprenter by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shoprenter https://shoprenter.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shoprenter/#connect).

### How do I connect Shoprenter to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shoprenter by UsefulAPI** and the URL `https://shoprenter.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shop name**, **Client ID** and **Client secret**. Then install **Shoprenter by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shoprenter MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shop name**, **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/shoprenter/#setup) for where to find them.

### Do I put my Shoprenter key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shop name**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shoprenter credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shoprenter API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shoprenter.

### Can the AI change my Shoprenter data?

Yes, if you approve it. 3 of the 18 Shoprenter tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shoprenter_usage_status` is free). They do not change the limits of the Shoprenter API, which still apply. Each subscription covers this Shoprenter server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shoprenter_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shoprenter_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shoprenter_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shoprenter tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shoprenter_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shoprenter MCP server page](https://usefulapi.io/shoprenter/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
