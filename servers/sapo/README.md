# Sapo MCP server

> Read Sapo store products, orders, customers and stock levels; edit order notes and stock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sapo).

- Server URL: https://sapo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sapo/

## Connect Sapo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sapo by UsefulAPI, URL https://sapo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sapo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsapo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sapo https://sapo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sapo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sapo by UsefulAPI' https://sapo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sapo --url https://sapo.usefulapi.io/mcp`, then `codex mcp login sapo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sapo by UsefulAPI, URL https://sapo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sapo by UsefulAPI, URL https://sapo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sapo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sapo store**, **Private app API key** and **Private app API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a private app in the Sapo admin: **Cấu hình \> Ứng dụng riêng** (Private apps), grant it the read (and, if you want edits, write) permissions you need, and copy its API key and secret. The store name is the first part of yourstore.mysapo.net. Your credentials are used only to call the Sapo API on your behalf; they are never shown to anyone.

## Example requests

- How many orders came in this week and which ones are still unpaid?
- Which products are running low on stock at my main branch?
- Which customers were created since October 1, and how much has each spent?
- Add the tag "gift" to order 1234 and write a note for the packer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per store, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per store, 100,000 tool calls / month
- Max: $95/mo · $950/yr per store, 1,000,000 tool calls / month

Each paid plan covers this Sapo server only.

## Tools (24)

### Read only (18)

- `sapo_get_store`: Get store. The Sapo store this login belongs to: name, domain, currency, timezone, plan and other settings.
- `sapo_list_products`: List products. List products with their variants, prices, SKUs and images. Filter by name, vendor, type, collection or created/modified dates. Paged: pass next\_page as page.
- `sapo_count_products`: Count products. Number of products matching the filters.
- `sapo_get_product`: Get product. One product by id, with variants and images.
- `sapo_list_product_variants`: List product variants. The variants (size, color, SKU, barcode, price) of one product. Paged.
- `sapo_get_product_variant`: Get product variant. One product variant by id.
- `sapo_list_custom_collections`: List collections. List manual product collections (danh mục thủ công). Paged.
- `sapo_list_orders`: List orders. List orders with line items, customer, totals, payment and fulfillment status. Filter by status, tag, customer or dates. Paged: pass next\_page as page.
- `sapo_count_orders`: Count orders. Number of orders matching the filters.
- `sapo_get_order`: Get order. One order by id with line items, addresses, discounts, payment and shipping.
- `sapo_list_order_transactions`: List order transactions. The payment transactions recorded on one order.
- `sapo_list_customers`: List customers. List customers with contact details, addresses, order count and total spent. Paged.
- `sapo_count_customers`: Count customers. Total number of customers.
- `sapo_get_customer`: Get customer. One customer by id.
- `sapo_list_locations`: List locations. List branches, stores and warehouses (id, name, address, whether they track stock). Use the ids for stock levels. Paged.
- `sapo_list_inventory_items`: List inventory items. List inventory items (one per variant) by SKU/barcode search, variant or product ids. The id is what stock levels use as inventory\_item\_id. Paged.
- `sapo_list_inventory_levels`: List inventory levels. Stock per item and location: on\_hand, available, committed, incoming, reserved. Filter by inventory item or location ids, or by a minimum/maximum available quantity. Sapo documents no paging for this list, so narrow it with ids.
- `sapo_list_price_rules`: List price rules. List discount price rules (percentage, fixed amount, fixed price) with validity dates and usage counts. Paged.

### Changes data (2)

- `sapo_update_order`: Update order note or tags. WRITE: set the note and/or the tags of an order (Sapo only lets an order's items and quantities stay fixed after creation). The value REPLACES the existing note or tags: read the order first to keep what is there.
- `sapo_set_inventory_level`: Set stock quantity. WRITE: set the physical stock (on\_hand) of one inventory item at one location to an exact quantity, with a reason. This OVERWRITES the current number and is recorded as a stock adjustment: read the level first (sapo\_list\_inventory\_levels).

### Your UsefulAPI plan (4)

- `sapo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sapo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sapo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sapo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sapo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sapo_cancel_subscription`: Cancel the paid plan. Cancel every paid Sapo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sapo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sapo in Claude or ChatGPT?

Review orders and what is unpaid. Find products that are low on stock. Look up customers and how much they spent. Browse products, variants and discount rules. Change an order's note or tags, or set a stock quantity. See [what you can do](https://usefulapi.io/sapo/#uses) for the details.

### Is this an official Sapo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sapo. The server calls the Sapo API with your own Sapo access, so it sees only the data that your account can see.

### How do I connect Sapo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sapo by UsefulAPI** and the URL `https://sapo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sapo store**, **Private app API key** and **Private app API secret**. Then turn on **Sapo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sapo https://sapo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sapo/#connect).

### How do I connect Sapo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sapo by UsefulAPI** and the URL `https://sapo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sapo store**, **Private app API key** and **Private app API secret**. Then install **Sapo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sapo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sapo store**, **Private app API key** and **Private app API secret**. See [Before you connect](https://usefulapi.io/sapo/#setup) for where to find them.

### Do I put my Sapo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sapo store**, **Private app API key** and **Private app API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sapo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sapo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sapo.

### Can the AI change my Sapo data?

Yes, if you approve it. 2 of the 20 Sapo tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sapo_usage_status` is free). They do not change the limits of the Sapo API, which still apply. Each subscription covers this Sapo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sapo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sapo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sapo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sapo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sapo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sapo MCP server page](https://usefulapi.io/sapo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
