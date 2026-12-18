# Brother POS MCP server

> Read products, sales, customers and loyalty; update customers and adjust stock in Brother POS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Brother POS).

- Server URL: https://brother-pos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/brother-pos/

## Connect Brother POS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Brother POS by UsefulAPI, URL https://brother-pos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Brother%20POS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbrother-pos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http brother-pos https://brother-pos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install brother-pos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Brother POS by UsefulAPI' https://brother-pos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add brother-pos --url https://brother-pos.usefulapi.io/mcp`, then `codex mcp login brother-pos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Brother POS by UsefulAPI, URL https://brother-pos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Brother POS by UsefulAPI, URL https://brother-pos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://brother-pos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Brother POS store name** and **Developer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The store name is the part before **.brotherpos.ca**. Create the key in Brother POS → **Store Settings → Sales & Integrations → Developer API → Manage API keys**. Keys start with `bpos_`. Your key is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- Which products are low on stock, and what is on order from suppliers?
- Show me yesterday's sales and the top-selling products by revenue.
- Find the customer with loyalty card LC-0042 and list their last five sales.
- Record a count of 12 units for product 34 as a stock correction.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Brother POS server only.

## Tools (24)

### Read only (17)

- `brotherpos_list_products`: List products. List active products with prices, stock levels, categories and brand. Filter by search text, category slug, exact brand name or updated\_since.
- `brotherpos_get_product`: Get a product. Get one product by id, with stock, prices and variations.
- `brotherpos_list_categories`: List categories. List product categories with their slugs. Not paginated.
- `brotherpos_list_brands`: List brands. List product brands. Not paginated.
- `brotherpos_list_customers`: List customers. List customers, most recently updated first, with loyalty tier and points, visit count and spend. Search by name, email, phone, customer code or loyalty card.
- `brotherpos_get_customer`: Get a customer. Get one customer by id.
- `brotherpos_find_customer_by_code`: Find a customer by code. Find one customer by customer code (format C#####).
- `brotherpos_find_customer_by_card`: Find a customer by loyalty card. Find one customer by loyalty card number.
- `brotherpos_get_customer_recent_sales`: Get a customer's recent sales. Get a customer's last 5 completed sales and the grams bought today.
- `brotherpos_list_sales`: List sales. List sales, newest first. Defaults to today. period, or start\_date with end\_date (store timezone), set the date window. A search or status=pending ignores the window.
- `brotherpos_get_sale`: Get a sale. Get one sale with its line items and payment method.
- `brotherpos_list_purchase_orders`: List purchase orders. List purchase orders with their lines, newest first. Filter by status, supplier, updated\_since or with\_variance (short, over or unexpected lines).
- `brotherpos_get_purchase_order`: Get a purchase order. Get one purchase order with its lines and received quantities.
- `brotherpos_list_stock_adjustments`: List stock adjustments. List the stock adjustment ledger: receipts, counts, spoilage, damage and corrections, by creation time.
- `brotherpos_list_loyalty_tiers`: List loyalty tiers. List active loyalty tiers with their spend and visit thresholds and benefits. Not paginated.
- `brotherpos_list_loyalty_rewards`: List loyalty rewards. List the loyalty rewards the store offers.
- `brotherpos_get_customer_available_rewards`: Get a customer's available rewards. List the loyalty rewards one customer can redeem now, with their points and tier.

### Changes data (3)

- `brotherpos_create_customer`: Create a customer. Create a customer. If a customer with the same phone or email exists, nothing is created and the existing record returns (duplicate: true) unless force\_create is true.
- `brotherpos_update_customer`: Update a customer. Update a customer's contact or loyalty-card fields. Only the fields you send change.
- `brotherpos_adjust_stock`: Adjust stock. Record one stock movement for a product: receive or count with a quantity, or an inventory count (counted\_quantity). Removals are negative (spoilage, damage and check\_out must not be positive).

### Your UsefulAPI plan (4)

- `brotherpos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `brotherpos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Brother POS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `brotherpos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Brother POS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `brotherpos_cancel_subscription`: Cancel the paid plan. Cancel every paid Brother POS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run brotherpos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Brother POS in Claude or ChatGPT?

Find low stock and open purchase orders. Review the sales of a day. Look up a loyalty customer. Record a stock count. Create or update a customer. See [what you can do](https://usefulapi.io/brother-pos/#uses) for the details.

### Is this an official Brother POS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Brother POS. The server calls the Brother POS API with your own Brother POS access, so it sees only the data that your account can see.

### How do I connect Brother POS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Brother POS by UsefulAPI** and the URL `https://brother-pos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Brother POS store name** and **Developer API key**. Then turn on **Brother POS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http brother-pos https://brother-pos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/brother-pos/#connect).

### How do I connect Brother POS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Brother POS by UsefulAPI** and the URL `https://brother-pos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Brother POS store name** and **Developer API key**. Then install **Brother POS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Brother POS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Brother POS store name** and **Developer API key**. See [Before you connect](https://usefulapi.io/brother-pos/#setup) for where to find them.

### Do I put my Brother POS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Brother POS store name** and **Developer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Brother POS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Brother POS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Brother POS.

### Can the AI change my Brother POS data?

Yes, if you approve it. 3 of the 20 Brother POS tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`brotherpos_usage_status` is free). They do not change the limits of the Brother POS API, which still apply. Each subscription covers this Brother POS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `brotherpos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `brotherpos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `brotherpos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Brother POS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `brotherpos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Brother POS MCP server page](https://usefulapi.io/brother-pos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
