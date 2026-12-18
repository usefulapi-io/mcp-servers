# Ecwid MCP server

> Read store products, orders, customers, categories and coupons; adjust inventory and update orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ecwid).

- Server URL: https://ecwid.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ecwid/

## Connect Ecwid to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ecwid by UsefulAPI, URL https://ecwid.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ecwid%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fecwid.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ecwid https://ecwid.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ecwid@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ecwid by UsefulAPI' https://ecwid.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ecwid --url https://ecwid.usefulapi.io/mcp`, then `codex mcp login ecwid`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ecwid by UsefulAPI, URL https://ecwid.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ecwid by UsefulAPI, URL https://ecwid.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ecwid.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ecwid Store ID** and **Secret token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Ecwid Control Panel → **Apps → Develop apps / My apps**: the **Store ID** (a number) and the app's **secret token** (looks like `secret_xxxxx`). Your credentials are used only to call the API on your behalf and to derive a private store id; they are never shown to anyone.

## Example requests

- Which orders came in this week and what is the total?
- Which products in my store are out of stock right now?
- Search my store for a product called 'canvas tote bag'.
- List all active discount coupons in my store.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ecwid server only.

## Tools (18)

### Read only (10)

- `ecwid_get_store_profile`: Get store profile. Get the store's profile — general info (store id, name, currency), company details, and settings.
- `ecwid_search_products`: Search products. Search / list the store's products with optional filters (keyword, SKU, category, stock, price range) and sorting. Returns a paged collection ({total, count, offset, limit, items}).
- `ecwid_get_product`: Get product. Get a single product by its id, including price, stock, options, images, and category assignments.
- `ecwid_search_orders`: Search orders. Search / list the store's orders with optional filters (keyword, customer email/id, payment & fulfillment status, coupon, created-date range). Returns a paged collection.
- `ecwid_get_order`: Get order. Get a single order by its order number, including line items, totals, customer, and payment/fulfillment status.
- `ecwid_search_customers`: Search customers. Search / list the store's customers with optional filters (keyword, email, name, customer group). Returns a paged collection.
- `ecwid_get_customer`: Get customer. Get a single customer by id, including contact details, addresses, and customer group.
- `ecwid_list_categories`: List categories. List the store's product categories, optionally scoped to a parent category and including hidden ones. Returns a paged collection.
- `ecwid_get_category`: Get category. Get a single category by id, including its name, parent, product ids, and images.
- `ecwid_list_discount_coupons`: List discount coupons. List the store's discount coupons with optional filters (coupon code, discount type, availability). Returns a paged collection.

### Changes data (4)

- `ecwid_adjust_product_inventory`: Adjust product inventory. ADJUSTS a product's in-stock quantity by a delta — this MODIFIES live store data. Positive increases stock, negative decreases it. Ecwid REST: PUT /products/{productId}/inventory with JSON body {quantityDelta}. Returns {updateCount, warning?}.
- `ecwid_update_order`: Update order. UPDATES an order — its payment status, fulfillment status, and/or tracking number. This MODIFIES live store data and may trigger customer notifications. Ecwid REST: PUT /orders/{orderNumber}. Provide only the fields you want to change. Returns {updateCount}.
- `ecwid_update_product`: Update product. WRITE: UPDATES a product's name, SKU, price, compare-at price, enabled flag or description. This MODIFIES live store data — ask the user before calling with confirm=true. With confirm=false (default) it only previews the current and requested values. Ecwid REST: PUT /products/{productId}?returnItem=true with only the given fields. Returns {status, updateCount, item}.
- `ecwid_upload_product_image`: Upload product image. WRITE: SETS a product's main image from a public HTTPS image link. This MODIFIES live store data — ask the user before calling with confirm=true. With confirm=false (default) it only previews the product. Ecwid fetches the link itself; no file bytes are sent. Ecwid REST: POST /products/{productId}/image?externalUrl=. Returns {status, image\_id}.

### Your UsefulAPI plan (4)

- `ecwid_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ecwid_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ecwid tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ecwid_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ecwid (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ecwid_cancel_subscription`: Cancel the paid plan. Cancel every paid Ecwid subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ecwid\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ecwid in Claude or ChatGPT?

Review the orders of a period. Find products that are out of stock. Adjust the stock of a product. Update an order's status or tracking number. Look up a customer and their orders. Check your discount coupons. See [what you can do](https://usefulapi.io/ecwid/#uses) for the details.

### Is this an official Ecwid product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ecwid. The server calls the Ecwid API with your own Ecwid access, so it sees only the data that your account can see.

### How do I connect Ecwid to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ecwid by UsefulAPI** and the URL `https://ecwid.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ecwid Store ID** and **Secret token**. Then turn on **Ecwid by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ecwid https://ecwid.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ecwid/#connect).

### How do I connect Ecwid to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ecwid by UsefulAPI** and the URL `https://ecwid.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ecwid Store ID** and **Secret token**. Then install **Ecwid by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ecwid MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ecwid Store ID** and **Secret token**. See [Before you connect](https://usefulapi.io/ecwid/#setup) for where to find them.

### Do I put my Ecwid key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ecwid Store ID** and **Secret token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ecwid credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ecwid API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ecwid.

### Can the AI change my Ecwid data?

Yes, if you approve it. 4 of the 14 Ecwid tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ecwid_usage_status` is free). They do not change the limits of the Ecwid API, which still apply. Each subscription covers this Ecwid server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ecwid_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ecwid_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ecwid_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ecwid tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ecwid_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ecwid MCP server page](https://usefulapi.io/ecwid/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
