# Picqer MCP server

> Read products, stock, orders and picklists; pause and resume orders in Picqer. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Picqer).

- Server URL: https://picqer.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/picqer/

## Connect Picqer to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Picqer by UsefulAPI, URL https://picqer.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Picqer%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpicqer.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http picqer https://picqer.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install picqer@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Picqer by UsefulAPI' https://picqer.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add picqer --url https://picqer.usefulapi.io/mcp`, then `codex mcp login picqer`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Picqer by UsefulAPI, URL https://picqer.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Picqer by UsefulAPI, URL https://picqer.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://picqer.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Picqer subdomain** and **Picqer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your subdomain is the **yourcompany** part of yourcompany.picqer.com. Create the key in Picqer under **Settings → API keys**. Use a key made for this connection, so you can revoke it alone.

## Example requests

- Which orders are still waiting to be picked today?
- How much stock do we have of product 6531 in each warehouse?
- Pause order 30130012 because the delivery address is incomplete.
- Which purchase orders are still open with our main supplier?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Picqer server only.

## Tools (17)

### Read only (11)

- `picqer_list_products`: List products. List active products with name, product code, price, supplier and stock settings. Use search for a fuzzy match on name, code or barcode, or productcode for one exact product.
- `picqer_get_product`: Get a product. Get one product by id, with its prices, supplier and settings.
- `picqer_get_product_stock`: Get product stock. Get stock of one product per warehouse: stock, reserved, reserved by picklists or backorders, and free stock. Give idwarehouse to get the locations of one warehouse.
- `picqer_list_orders`: List orders. List orders with status, customer, delivery address and warehouses. Filter by status, customer, warehouse, tag, order number or date.
- `picqer_get_order`: Get an order. Get one order with its products, delivery and invoice address, notes and tags.
- `picqer_list_customers`: List customers. List customers with name, contact name, email and address. Search matches name, contact name, email and customer id.
- `picqer_get_customer`: Get a customer. Get one customer with its addresses and tags.
- `picqer_list_picklists`: List picklists. List picklists: the picking work per warehouse, with status, assigned user and products.
- `picqer_list_purchaseorders`: List purchase orders. List purchase orders to suppliers, with status (concept, purchased, received, cancelled), supplier and warehouse.
- `picqer_list_suppliers`: List suppliers. List suppliers with their contact and ordering details.
- `picqer_list_warehouses`: List warehouses. List the warehouses of the account, with their ids. Use these ids in the other tools.

### Changes data (2)

- `picqer_pause_order`: Pause an order. Pause an order that has status processing, with a reason (for example a wrong address). Its open picklists are paused too. Reverse with picqer\_resume\_order.
- `picqer_resume_order`: Resume an order. Resume a paused order: its status returns to processing and its picklists resume.

### Your UsefulAPI plan (4)

- `picqer_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `picqer_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Picqer tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `picqer_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Picqer (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `picqer_cancel_subscription`: Cancel the paid plan. Cancel every paid Picqer subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run picqer\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Picqer in Claude or ChatGPT?

Check the picking work for today. Check stock of a product per warehouse. Review orders and their products. Review open purchase orders. Pause or resume an order. See [what you can do](https://usefulapi.io/picqer/#uses) for the details.

### Is this an official Picqer product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Picqer. The server calls the Picqer API with your own Picqer access, so it sees only the data that your account can see.

### How do I connect Picqer to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Picqer by UsefulAPI** and the URL `https://picqer.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Picqer subdomain** and **Picqer API key**. Then turn on **Picqer by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http picqer https://picqer.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/picqer/#connect).

### How do I connect Picqer to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Picqer by UsefulAPI** and the URL `https://picqer.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Picqer subdomain** and **Picqer API key**. Then install **Picqer by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Picqer MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Picqer subdomain** and **Picqer API key**. See [Before you connect](https://usefulapi.io/picqer/#setup) for where to find them.

### Do I put my Picqer key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Picqer subdomain** and **Picqer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Picqer credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Picqer API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Picqer.

### Can the AI change my Picqer data?

Yes, if you approve it. 2 of the 13 Picqer tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`picqer_usage_status` is free). They do not change the limits of the Picqer API, which still apply. Each subscription covers this Picqer server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `picqer_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `picqer_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `picqer_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Picqer tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `picqer_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Picqer MCP server page](https://usefulapi.io/picqer/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
