# Printful MCP server

> Browse the Printful catalog, orders, shipping quotes and stats, and create draft orders and mockups. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Printful).

- Server URL: https://printful.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/printful/

## Connect Printful to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Printful by UsefulAPI, URL https://printful.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Printful%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprintful.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http printful https://printful.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install printful@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Printful by UsefulAPI' https://printful.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add printful --url https://printful.usefulapi.io/mcp`, then `codex mcp login printful`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Printful by UsefulAPI, URL https://printful.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Printful by UsefulAPI, URL https://printful.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://printful.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Printful Private Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token at [developers.printful.com](https://developers.printful.com) → **Your tokens → Create**, with the scopes you need (`stores_list`, `orders`, `sync_products`, `file_library`…). Private Tokens **expire** and can't be refreshed — when yours lapses, create a new one and reconnect.

## Example requests

- Which of my orders are still pending, and what is each one's status?
- What were my sales, costs and profit over the last 3 months?
- Quote shipping for one mug using catalog variant ID 1234 to Texas.
- Which of my store's orders have shipped, with tracking numbers?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Printful server only.

## Tools (25)

### Read only (17)

- `printful_list_stores`: List stores. List the stores this token can reach (id, name, platform type). A cheap way to confirm the token works, and where to find the store\_id an ACCOUNT-level token needs.
- `printful_list_catalog_categories`: List catalog categories. List Printful's catalog categories (T-shirts, Mugs, Posters…) with their ids and parent ids — the filter for printful\_list\_catalog\_products.
- `printful_list_catalog_products`: List catalog products. List the blank products Printful can print on (id, title, brand, model, variant count, print-file placements), optionally filtered by category.
- `printful_get_catalog_product`: Get a catalog product. Fetch one catalog product with ALL its variants (size, color, variant\_id, price, stock). Use the variant\_id values when quoting shipping or building an order.
- `printful_get_catalog_variant`: Get a catalog variant. Fetch one catalog variant and its parent product.
- `printful_list_store_products`: List store products (Manual/API store). List the Sync Products in a Manual-order / API store. For a Shopify, Etsy, WooCommerce or other integrated store use printful\_list\_sync\_products instead.
- `printful_get_store_product`: Get a store product (Manual/API store). Fetch one product of a Manual-order / API store with all its Sync Variants — catalog variant, print files, retail price. For a Shopify, Etsy, WooCommerce or other integrated store use printful\_get\_sync\_product instead.
- `printful_list_sync_products`: List synced products (integrated store). List the products Printful has imported from an integrated store (Shopify, Etsy, WooCommerce…), with how many variants are synced. Filter by status=unsynced to find products that still need a design or catalog variant.
- `printful_get_sync_product`: Get a synced product (integrated store). Fetch one product imported from an integrated store (Shopify, Etsy, WooCommerce…) with all its Sync Variants — catalog variant, print files, retail price, sync status. Ids come from printful\_list\_sync\_products.
- `printful_list_orders`: List orders. List the store's orders, newest first, optionally by status (draft, pending, failed, canceled, inprocess, onhold, partial, fulfilled, archived).
- `printful_get_order`: Get an order. Fetch one order: status, recipient, items, costs, and shipments with carrier and tracking links — the answer to 'where is my order?'.
- `printful_calculate_shipping_rates`: Calculate shipping rates. Quote the shipping options (method id, name, rate, delivery-day estimate) for a set of items to an address. Only country\_code is required (plus state\_code for US/CA/AU). Changes nothing.
- `printful_estimate_order_costs`: Estimate order costs. Price an order WITHOUT creating it: item, print, shipping and tax costs, plus retail totals. Same item shape as printful\_create\_draft\_order. Changes nothing.
- `printful_get_file`: Get a file. Fetch one File Library entry — processing status (ok / waiting / failed), dimensions, DPI and preview URLs. Poll this after printful\_add\_file.
- `printful_get_printfiles`: Get printfile specs for a product. List the print areas (placements) and required print-file pixel sizes/DPI for each variant of a catalog product — what a design must match before mockups or orders. DTG is assumed unless technique is given.
- `printful_get_mockup_task`: Get a mockup task result. Check a mockup-generation task: status (pending / completed / failed) and, when done, the mockup image URLs per placement and variant.
- `printful_get_statistics`: Get store statistics. Sales, costs, profit and order-count reports for a period of at most 6 months.

### Changes data (4)

- `printful_create_draft_order`: Create a draft order. Create an order as a DRAFT — nothing is charged or produced. It must be confirmed later in the Printful dashboard, where the charge is shown. Each item needs one of variant\_id (+ files), sync\_variant\_id, external\_variant\_id, warehouse\_product\_variant\_id or product\_template\_id (+ variant\_id). Printful: POST /orders (never with confirm).
- `printful_update_draft_order`: Update a draft order. Change a DRAFT order (unsubmitted orders only) — send only the fields to change. CAUTION: if you send `items`, it replaces the list: existing items not included (by id or external\_id) are removed. The order stays a draft; nothing is charged. Printful: PUT /orders/{id} (never with confirm).
- `printful_add_file`: Add a file to the File Library. Add a print file to the File Library from a public URL (PNG/JPG recommended). If a file with the same URL already exists it is returned instead. Processing is async — poll printful\_get\_file until status is ok.
- `printful_create_mockup_task`: Create a mockup generation task. Start generating product mockups for a design on a catalog product — returns a task\_key; poll printful\_get\_mockup\_task for the images. Heavily rate-limited (about 10/min for established stores, 2/min for new ones).

### Your UsefulAPI plan (4)

- `printful_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `printful_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Printful tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `printful_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Printful (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `printful_cancel_subscription`: Cancel the paid plan. Cancel every paid Printful subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run printful\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Printful in Claude or ChatGPT?

Track your orders and their shipments. Review sales, costs and profit for a period. Browse the catalog and its variants. Quote shipping and estimate the cost of an order. Find synced products that still need a design. Upload a design, make mockups and a draft order. See [what you can do](https://usefulapi.io/printful/#uses) for the details.

### Is this an official Printful product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Printful. The server calls the Printful API with your own Printful access, so it sees only the data that your account can see.

### How do I connect Printful to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Printful by UsefulAPI** and the URL `https://printful.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Printful Private Token**. Then turn on **Printful by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http printful https://printful.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/printful/#connect).

### How do I connect Printful to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Printful by UsefulAPI** and the URL `https://printful.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Printful Private Token**. Then install **Printful by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Printful MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Printful Private Token**. See [Before you connect](https://usefulapi.io/printful/#setup) for where to find it.

### Do I put my Printful key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Printful Private Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Printful credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Printful API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Printful.

### Can the AI change my Printful data?

Yes, if you approve it. 4 of the 21 Printful tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`printful_usage_status` is free). They do not change the limits of the Printful API, which still apply. Each subscription covers this Printful server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `printful_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `printful_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `printful_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Printful tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `printful_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Printful MCP server page](https://usefulapi.io/printful/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
