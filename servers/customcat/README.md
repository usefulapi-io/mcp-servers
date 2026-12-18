# CustomCat MCP server

> Browse the CustomCat catalog, your products and designs; check shipping; create and cancel orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CustomCat).

- Server URL: https://customcat.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/customcat/

## Connect CustomCat to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CustomCat by UsefulAPI, URL https://customcat.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CustomCat%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcustomcat.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http customcat https://customcat.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install customcat@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CustomCat by UsefulAPI' https://customcat.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add customcat --url https://customcat.usefulapi.io/mcp`, then `codex mcp login customcat`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CustomCat by UsefulAPI, URL https://customcat.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CustomCat by UsefulAPI, URL https://customcat.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://customcat.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CustomCat API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the CustomCat app (customcat-beta.mylocker.net) → **Settings**: CustomCat creates two keys, a **Read** key and a **Write** key. Use the Read key for look-ups only; use the Write key if you want the assistant to place or cancel orders (an order charges the payment method on your CustomCat account). Your key is used only to call the CustomCat API on your behalf; it is never shown to anyone.

## Example requests

- What is the status of order 101-102938 and has it shipped?
- List the products I set up in CustomCat and their variant SKUs.
- Is catalog SKU 39515 in stock, and what would shipping to Detroit cost?
- Place a sandbox test order for two of my Red / Large shirts to Joe Testing in Detroit.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CustomCat server only.

## Tools (16)

### Read only (10)

- `customcat_list_products`: List your products. List the products you set up in CustomCat (a design on one or more catalog items) with variants, SKUs, cost, price, stock flag and design images. Use the variant SKUs when placing an order for these products.
- `customcat_get_product`: Get one of your products. One of your CustomCat products by id (e.g. 22-2580581): variants, SKUs, cost, price, options, designs.
- `customcat_list_designs`: List your designs. List the designs uploaded to your CustomCat account: id, name, tags, image URLs, default product and last-updated time.
- `customcat_list_catalog_categories`: List catalog categories. The CustomCat catalog categories (Digisoft, Sublimation) and their subcategories (e.g. T-Shirts, Sweatshirts, Bags), to narrow customcat\_list\_catalog.
- `customcat_list_catalog`: List the blank-product catalog. Browse the full CustomCat catalog of printable blank products (the items you can order with your own artwork). Filter by category and subcategory from customcat\_list\_catalog\_categories. The reply carries the total in `total`.
- `customcat_get_catalog_product`: Get a catalog product. One catalog product by numeric id with its colors, sizes and SKUs.
- `customcat_get_catalog_sku`: Get a catalog SKU (stock check). One catalog SKU with its price and stock status. Use it before ordering: a SKU that is out of stock, discontinued or invalid makes the order fail.
- `customcat_list_shipping_methods`: List shipping methods. The shipping methods CustomCat offers for a destination country (ids and names). The method name is required when placing an order.
- `customcat_get_shipping_cost`: Get the shipping cost for items. Calculate the shipping cost of one shipping method for a destination and a list of catalog SKUs with quantities. Read-only quote: it places nothing. POST /shipping/{shipping\_id} (shipping\_id from customcat\_list\_shipping\_methods).
- `customcat_get_order_status`: Get order status. Status of an order by YOUR order id: order status (Pending, Verified, Shipped), per-item production status, shipments with tracking ids, totals and the ship-to address. Set sandbox=true to look up a sandbox test order.

### Changes data (2)

- `customcat_create_order`: Place an order. WRITE: place an order for CustomCat to print and ship. This CHARGES the payment method on file in your CustomCat account (product cost + shipping; a front+back print adds $5 per line item) unless sandbox=true, which only validates the order. A real order (sandbox=false) also needs confirm=true, set only after the user confirmed it. The order id is yours and must be new (a duplicate is rejected). Needs the Write API key. Check stock with customcat\_get\_catalog\_sku and the method name with customcat\_list\_shipping\_methods first, and confirm the details with the user before calling.
- `customcat_cancel_order`: Cancel an order. WRITE: cancel (delete) an order by YOUR order id. CustomCat can only cancel an order that has not gone into production; one already printed or shipped is refused. Needs the Write API key. Confirm with the user first.

### Your UsefulAPI plan (4)

- `customcat_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `customcat_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CustomCat tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `customcat_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CustomCat (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `customcat_cancel_subscription`: Cancel the paid plan. Cancel every paid CustomCat subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run customcat\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CustomCat in Claude or ChatGPT?

List our products, variants and designs. Browse the catalog of blank products. Check stock for a SKU and the shipping cost. Check an order's status and tracking. Place an order for printing and shipping. Cancel an order. See [what you can do](https://usefulapi.io/customcat/#uses) for the details.

### Is this an official CustomCat product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CustomCat. The server calls the CustomCat API with your own CustomCat access, so it sees only the data that your account can see.

### How do I connect CustomCat to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CustomCat by UsefulAPI** and the URL `https://customcat.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CustomCat API key**. Then turn on **CustomCat by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http customcat https://customcat.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/customcat/#connect).

### How do I connect CustomCat to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CustomCat by UsefulAPI** and the URL `https://customcat.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CustomCat API key**. Then install **CustomCat by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CustomCat MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CustomCat API key**. See [Before you connect](https://usefulapi.io/customcat/#setup) for where to find it.

### Do I put my CustomCat key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CustomCat API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CustomCat credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CustomCat API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CustomCat.

### Can the AI change my CustomCat data?

Yes, if you approve it. 2 of the 12 CustomCat tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`customcat_usage_status` is free). They do not change the limits of the CustomCat API, which still apply. Each subscription covers this CustomCat server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `customcat_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `customcat_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `customcat_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CustomCat tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `customcat_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CustomCat MCP server page](https://usefulapi.io/customcat/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
