# EasyStore MCP server

> Read EasyStore orders, products and customers; manage stock, fulfillments and customer records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by EasyStore).

- Server URL: https://easystore.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/easystore/

## Connect EasyStore to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name EasyStore by UsefulAPI, URL https://easystore.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EasyStore%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feasystore.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http easystore https://easystore.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install easystore@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'EasyStore by UsefulAPI' https://easystore.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add easystore --url https://easystore.usefulapi.io/mcp`, then `codex mcp login easystore`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name EasyStore by UsefulAPI, URL https://easystore.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name EasyStore by UsefulAPI, URL https://easystore.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://easystore.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your EasyStore account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Reads orders, products, variants, inventory, fulfillments, customers, locations and content pages, blogs and articles. When requested, it can adjust stock, update variants/customers, create customers/fulfillments and cancel orders. It does not charge payments or issue refunds. Customer information passes to your chosen AI client and its LLM provider. Reconnecting a store replaces older AI connections because EasyStore rotates the store token. Uninstall UsefulAPI in EasyStore to revoke access and delete its stored grants. A rejected store token closes the connection even if the uninstall notification is missed; disabling the app may require reconnecting. Connections without a successful store API call for 30 days are removed; reconnect to restore access. Billing is per store.

## Example requests

- Which orders are paid but not yet fulfilled?
- How much stock do I have left of the red hoodie at each location?
- Find the customer with email jane@example.com and show her recent orders.
- Mark order 2308671 as shipped with tracking number EN813659438MY.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per store, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per store, 100,000 tool calls / month
- Max: $95/mo · $950/yr per store, 1,000,000 tool calls / month

Each paid plan covers this EasyStore server only.

## Tools (34)

### Read only (22)

- `easystore_get_store`: Get store. The store behind this access token: name, contact emails, easystore domain, plan, locale, country, time zone, currencies and locations. Needs no API access scope.
- `easystore_list_locations`: List locations. The store's stock and pickup locations (warehouses, outlets) with address, phone, is\_primary and pickup settings. Use the ids for inventory levels. Needs read\_locations.
- `easystore_list_products`: List products. List products with variants, prices, SKUs, stock, images and collections. Filter by collection, SKU, published status or dates. Needs read\_products.
- `easystore_get_product`: Get product. One product by id with its variants, options, images and collections. Needs read\_products.
- `easystore_list_product_variants`: List product variants. The variants of one product (price, SKU, barcode, stock, weight, enabled flag). Needs read\_products.
- `easystore_list_collections`: List collections. List product collections. Needs read\_products.
- `easystore_get_collection`: Get collection. One collection by id. Needs read\_products.
- `easystore_list_inventory_levels`: List inventory levels. Stock per variant per location: available (inventory\_quantity), committed, incoming and reserved. Pass variant\_ids or location\_ids (at least one is required). Needs read\_products.
- `easystore_list_orders`: List orders. List orders from every sales channel with customer, items, totals, payment and fulfillment status. Filter by payment or fulfillment status, customer, or dates (store time zone). Needs read\_orders.
- `easystore_get_order`: Get order. One order by id. Ask for extra sections with fields: items, addresses, transactions, fulfillments, refunds, taxes, customer, shipping\_fees, discounts, points, cancellation, note\_attributes. Needs read\_orders.
- `easystore_list_order_fulfillments`: List order fulfillments. The fulfillments (shipments with tracking details and status) of one order. Needs read\_fulfillments.
- `easystore_list_order_transactions`: List order transactions. The payment transactions of one order (gateway, amount, status). Needs read\_orders.
- `easystore_list_checkouts`: List checkouts. List checkouts (carts in progress or abandoned). Cart tokens are not returned. Needs read\_orders.
- `easystore_list_customers`: List customers. List customers with contact details, order count, total spent, groups and store credit. Search by name or email with query. Needs read\_customers.
- `easystore_search_customers`: Search customers. Find customers by exact email, phone number or customer code. Pass at least one. Needs read\_customers.
- `easystore_get_customer`: Get customer. One customer by id. Add fields=points,membership for loyalty data. Needs read\_customers.
- `easystore_list_customer_addresses`: List customer addresses. The saved addresses of one customer. Needs read\_customers.
- `easystore_get_customer_points`: Get customer points. The loyalty points balance of one customer. Needs read\_customers.
- `easystore_list_customer_groups`: List customer groups. List customer groups (for example VIP). Needs read\_customers.
- `easystore_list_pages`: List pages. List the store's content pages. Needs read\_content.
- `easystore_list_blogs`: List blogs. List the store's blogs. Needs read\_content.
- `easystore_list_articles`: List blog articles. List blog articles. Needs read\_content.

### Changes data (8)

- `easystore_set_inventory_level`: Set inventory level. WRITE. Set the stock of one variant at one location to an exact number (quantity 0 or more). Omit location\_id for the primary location. Overwrites the current quantity; use easystore\_adjust\_inventory\_level for a relative change. Needs write\_products.
- `easystore_adjust_inventory_level`: Adjust inventory level. WRITE. Add to or remove from the stock of one variant at one location by a relative amount (positive adds, negative removes; 0 is rejected). Not idempotent: repeating it changes the stock again. Omit location\_id for the primary location. Needs write\_products.
- `easystore_update_variant`: Update variant. WRITE. Change one variant's price, compare-at price, cost price, SKU, barcode or enabled flag. Only the fields you pass change. To change stock use the inventory tools. Needs write\_products.
- `easystore_cancel_order`: Cancel order. WRITE, hard to undo. Cancel an order, with an optional reason. Confirm the order id and number with the user first. Needs write\_orders.
- `easystore_create_fulfillment`: Create fulfillment. WRITE. Mark an order (or some of its line items) as shipped, with tracking details. Not idempotent: calling it twice creates two fulfillments. With notify\_customer true the customer is emailed. Needs write\_fulfillments.
- `easystore_create_customer`: Create customer. WRITE. Create a customer. Pass at least one of first\_name, last\_name, email or phone. Not idempotent. Needs write\_customers.
- `easystore_update_customer`: Update customer. WRITE. Change fields of an existing customer; only the fields you pass change. Needs write\_customers.
- `easystore_update_product`: Update product. WRITE. Change a product's title, description (the short SEO description), body\_html (the full description; replaces it), tags (replaces the whole tag list), brands, vendors, taxable or shipping\_required. Prices, SKUs and stock are per variant: use easystore\_update\_variant and the inventory tools. Images, collections and publishing are not changed. First call without confirm: a preview of each field's current and new value and a preview\_hash; show it to the user, and after they approve call again with the same fields, confirm: true and the preview\_hash. The tool then sends only the changed fields and reads the product back: verified false lists fields that did not take the new value, and unexpected\_changes lists any other field EasyStore changed. Sales channels: EasyStore sends product changes to connected channels such as Shopee when the channel is set to overwrite listings on every change; with the stock-only setting, or to force a re-sync, use 'Sync again' on the product page in EasyStore (the API has no sync call). Needs write\_products.

### Your UsefulAPI plan (4)

- `easystore_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `easystore_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the EasyStore tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `easystore_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for EasyStore (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `easystore_cancel_subscription`: Cancel the paid plan. Cancel every paid EasyStore subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run easystore\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with EasyStore in Claude or ChatGPT?

Review paid orders waiting to ship. Check variant stock across locations. Reconcile stock after a physical count. Find a customer and review recent orders. See [what you can do](https://usefulapi.io/easystore/#uses) for the details.

### Is this an official EasyStore product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by EasyStore. The server calls the EasyStore API with your own EasyStore access, so it sees only the data that your account can see.

### How do I connect EasyStore to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **EasyStore by UsefulAPI** and the URL `https://easystore.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **EasyStore** login page: sign in and approve the access. Then turn on **EasyStore by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http easystore https://easystore.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/easystore/#connect).

### How do I connect EasyStore to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **EasyStore by UsefulAPI** and the URL `https://easystore.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **EasyStore** login page: sign in and approve the access. Then install **EasyStore by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted EasyStore MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An EasyStore account. You sign in to EasyStore and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your EasyStore account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my EasyStore credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the EasyStore API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in EasyStore at any time.

### Can the AI change my EasyStore data?

Yes, if you approve it. 8 of the 30 EasyStore tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`easystore_usage_status` is free). They do not change the limits of the EasyStore API, which still apply. Each subscription covers this EasyStore server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `easystore_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `easystore_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `easystore_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a EasyStore tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `easystore_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [EasyStore MCP server page](https://usefulapi.io/easystore/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
