# Sumtracker MCP server

> Read products, stock levels, bundles, purchase orders, suppliers and warehouses in Sumtracker. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sumtracker).

- Server URL: https://sumtracker.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sumtracker/

## Connect Sumtracker to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sumtracker by UsefulAPI, URL https://sumtracker.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sumtracker%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsumtracker.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sumtracker https://sumtracker.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sumtracker@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sumtracker by UsefulAPI' https://sumtracker.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sumtracker --url https://sumtracker.usefulapi.io/mcp`, then `codex mcp login sumtracker`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sumtracker by UsefulAPI, URL https://sumtracker.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sumtracker by UsefulAPI, URL https://sumtracker.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sumtracker.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sumtracker API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an API key in your Sumtracker account, then paste it here. Your key is used only to call the Sumtracker API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which products are below their close-at-quantity at the Main warehouse?
- What stock do we have of TSHIRT-RED-M across all warehouses?
- Show the open purchase orders that are due to arrive this month.
- Which purchase orders are due to arrive this month, and from which suppliers?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sumtracker server only.

## Tools (17)

### Read only (13)

- `sumtracker_list_products`: List products. List products (SKUs) with name, variant, barcode, categories, bundle type and average landed cost. Good first call to find a SKU.
- `sumtracker_list_bundle_components`: List bundle components. List bundle lines: which component products make up each bundle product, and in what quantity.
- `sumtracker_list_stock_levels`: List stock levels. List stock per product and warehouse: in\_stock, incoming, available, booked and close\_at\_quantity. Use is\_below\_threshold=true to find low stock.
- `sumtracker_list_bundle_stock_levels`: List bundle stock levels. List the stock of bundle products per warehouse.
- `sumtracker_list_stock_adjustments`: List stock adjustments. List stock adjustment documents: number, warehouse, reason, adjustment type (SET, ADD or SUB), completion state and quantity.
- `sumtracker_list_stock_adjustment_lines`: List stock adjustment lines. List the product lines of one stock adjustment document.
- `sumtracker_list_purchase_orders`: List purchase orders. List purchase orders (document\_type orders) or stock transfers (document\_type stock-transfers): number, supplier, warehouse, status, dates and totals.
- `sumtracker_get_purchase_order`: Get purchase order. Get one purchase order or stock transfer by id.
- `sumtracker_list_purchase_order_lines`: List purchase order lines. List the product lines of one purchase order or stock transfer: quantity, cost, supplier SKU and due state.
- `sumtracker_list_suppliers`: List suppliers. List suppliers (contacts) with code, company, address, payment terms and currency.
- `sumtracker_get_supplier`: Get supplier. Get one supplier (contact) by id.
- `sumtracker_list_warehouses`: List warehouses. List warehouses with id, name, code and priority. Use the id in other filters.
- `sumtracker_list_taxes`: List taxes. List the tax rates configured in the account.

### Your UsefulAPI plan (4)

- `sumtracker_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sumtracker_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sumtracker tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sumtracker_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sumtracker (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sumtracker_cancel_subscription`: Cancel the paid plan. Cancel every paid Sumtracker subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sumtracker\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sumtracker in Claude or ChatGPT?

Find products below their close-at-quantity. Check the stock of one SKU in every warehouse. Track purchase orders and their due lines. Review stock changes made by adjustments. Check which components make up each bundle. Look up suppliers and their payment terms. See [what you can do](https://usefulapi.io/sumtracker/#uses) for the details.

### Is this an official Sumtracker product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sumtracker. The server calls the Sumtracker API with your own Sumtracker access, so it sees only the data that your account can see.

### How do I connect Sumtracker to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sumtracker by UsefulAPI** and the URL `https://sumtracker.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sumtracker API key**. Then turn on **Sumtracker by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sumtracker https://sumtracker.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sumtracker/#connect).

### How do I connect Sumtracker to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sumtracker by UsefulAPI** and the URL `https://sumtracker.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sumtracker API key**. Then install **Sumtracker by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sumtracker MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sumtracker API key**. See [Before you connect](https://usefulapi.io/sumtracker/#setup) for where to find it.

### Do I put my Sumtracker key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sumtracker API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sumtracker credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sumtracker API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sumtracker.

### Can the AI change my Sumtracker data?

All 13 Sumtracker tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sumtracker_usage_status` is free). They do not change the limits of the Sumtracker API, which still apply. Each subscription covers this Sumtracker server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sumtracker_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sumtracker_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sumtracker_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sumtracker tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sumtracker_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sumtracker MCP server page](https://usefulapi.io/sumtracker/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
