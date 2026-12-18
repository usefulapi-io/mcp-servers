# FinerWorks MCP server

> Read FinerWorks orders, inventory, catalog, prices and shipping quotes; never submits an order. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FinerWorks).

- Server URL: https://finerworks.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/finerworks/

## Connect FinerWorks to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FinerWorks by UsefulAPI, URL https://finerworks.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FinerWorks%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffinerworks.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http finerworks https://finerworks.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install finerworks@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FinerWorks by UsefulAPI' https://finerworks.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add finerworks --url https://finerworks.usefulapi.io/mcp`, then `codex mcp login finerworks`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FinerWorks by UsefulAPI, URL https://finerworks.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FinerWorks by UsefulAPI, URL https://finerworks.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://finerworks.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **web_api_key** and **app_key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Log in to your FinerWorks account (finerworks.com, My Account) and open the API credentials: both keys are shown there. The server only reads and quotes: it never submits, changes or deletes an order. Your keys are used only to call the FinerWorks API on your behalf; they are never shown to anyone.

## Example requests

- Which of my FinerWorks orders are still in production?
- Show the status of order PO 1042.
- How much would 3 prints of SKU AP6543P49875 cost, shipped to Austin, TX?
- List the products in my virtual inventory that are canvas prints.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this FinerWorks server only.

## Tools (23)

### Read only (19)

- `finerworks_get_account`: Get account. The FinerWorks account these API keys belong to: username, email, billing and business addresses, account credits, shipping preferences and app details. The API keys, payment profile and third-party connection secrets are never returned.
- `finerworks_list_orders`: List orders. List submitted print orders, newest first, with status, totals and dates. Filter by free text, production status, FinerWorks order ids, your own order POs (the order numbers from Shopify, Squarespace, etc.) or an order-date range.
- `finerworks_get_order`: Get order. One order in full: items, recipient, shipping method, status and totals. Needs the order GUID and the email address on the order.
- `finerworks_get_order_status`: Get order production status. The current production status of orders (in production, shipped, ...), looked up by your order PO numbers or FinerWorks order ids. An order that is not found returns nothing.
- `finerworks_list_order_status_definitions`: List order status definitions. All production statuses an order can have, with their ids. Use the id as the stable reference.
- `finerworks_list_pending_orders`: List pending orders. Orders saved but held in a pending status, not yet submitted for production (nothing is billed until submitted).
- `finerworks_list_virtual_inventory`: List virtual inventory. The reusable print products (SKUs) saved in the account's virtual inventory: title, SKU, product code, image and price details. Filter by text, SKU, product code or product type.
- `finerworks_get_product_details`: Get product details. Details and pricing for up to 25 virtual inventory SKUs at given quantities.
- `finerworks_get_prices`: Get prices. Price and price breakdown for up to 50 product codes or virtual inventory SKUs at given quantities. Nothing is ordered or billed.
- `finerworks_list_product_types`: List product types. The product types FinerWorks prints (fine art paper, canvas, wood, metal, cards, ...).
- `finerworks_list_media_types`: List media types. The papers and media FinerWorks prints on.
- `finerworks_list_style_types`: List style types. The print styles FinerWorks offers (for example gallery wrap or float mount).
- `finerworks_list_static_products`: List static products. Non-dynamic products, mostly accessories, that can be added to an order.
- `finerworks_list_frame_collections`: List frame collections. Frame collections (categories). Pass a collection id to list the frames in it; pass a product code to show only collections and frames compatible with that print product.
- `finerworks_get_frame`: Get frame details. Details of one frame by id (from finerworks\_list\_frame\_collections).
- `finerworks_list_mats`: List mats. The available mats (matting).
- `finerworks_list_glazing`: List glazing. The available glazing (glass and acrylic) options.
- `finerworks_get_shipping_options`: Get shipping options. Shipping options and rates for one prospective order: a recipient address plus the SKUs and quantities. Returns the shipping\_code values an order would need. Nothing is ordered or billed.
- `finerworks_validate_address`: Validate address. Check a recipient address and return FinerWorks' corrected version. Nothing is saved or ordered.

### Your UsefulAPI plan (4)

- `finerworks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `finerworks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FinerWorks tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `finerworks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FinerWorks (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `finerworks_cancel_subscription`: Cancel the paid plan. Cancel every paid FinerWorks subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run finerworks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FinerWorks in Claude or ChatGPT?

Check which orders are in production. Quote the price of prints. Get shipping options for a recipient. Browse your saved print products. Explore papers, frames, mats and glazing. See [what you can do](https://usefulapi.io/finerworks/#uses) for the details.

### Is this an official FinerWorks product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FinerWorks. The server calls the FinerWorks API with your own FinerWorks access, so it sees only the data that your account can see.

### How do I connect FinerWorks to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FinerWorks by UsefulAPI** and the URL `https://finerworks.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **web_api_key** and **app_key**. Then turn on **FinerWorks by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http finerworks https://finerworks.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/finerworks/#connect).

### How do I connect FinerWorks to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FinerWorks by UsefulAPI** and the URL `https://finerworks.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **web_api_key** and **app_key**. Then install **FinerWorks by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FinerWorks MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **web_api_key** and **app_key**. See [Before you connect](https://usefulapi.io/finerworks/#setup) for where to find them.

### Do I put my FinerWorks key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **web_api_key** and **app_key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FinerWorks credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FinerWorks API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FinerWorks.

### Can the AI change my FinerWorks data?

All 19 FinerWorks tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`finerworks_usage_status` is free). They do not change the limits of the FinerWorks API, which still apply. Each subscription covers this FinerWorks server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `finerworks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `finerworks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `finerworks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FinerWorks tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `finerworks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FinerWorks MCP server page](https://usefulapi.io/finerworks/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
