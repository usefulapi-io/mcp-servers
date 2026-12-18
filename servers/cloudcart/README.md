# CloudCart MCP server

> Read products, orders, customers and discounts; update product text and publish flags in CloudCart. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CloudCart).

- Server URL: https://cloudcart.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cloudcart/

## Connect CloudCart to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CloudCart by UsefulAPI, URL https://cloudcart.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CloudCart%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcloudcart.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cloudcart https://cloudcart.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cloudcart@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CloudCart by UsefulAPI' https://cloudcart.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cloudcart --url https://cloudcart.usefulapi.io/mcp`, then `codex mcp login cloudcart`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CloudCart by UsefulAPI, URL https://cloudcart.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CloudCart by UsefulAPI, URL https://cloudcart.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cloudcart.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store name** and **CloudCart API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in your CloudCart admin under **Settings → API Keys**. The store needs API access on its plan. The key is used only to call the REST API on your behalf and to derive a private account id.

## Example requests

- Which products are out of stock or have fewer than 5 units left?
- Show the orders placed this week with their totals and status.
- Find the product with SKU CWS-TEE-M and show its variants with their stock.
- List the discounts that end this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CloudCart server only.

## Tools (16)

### Read only (11)

- `cloudcart_list_products`: List products. List store products with their name, flags (active, draft, digital, sale, new) and computed price range. Filter by name or by a variant SKU.
- `cloudcart_get_product`: Get a product. Get one product by id, optionally with its variants (SKU, price, stock).
- `cloudcart_get_variant`: Get a variant. Get one purchasable variant by id: its SKU, barcode, stock quantity, weight and options. To find a variant by SKU, use cloudcart\_list\_products with sku and include=variants.
- `cloudcart_list_categories`: List categories. List product categories with their names, slugs and sort order.
- `cloudcart_list_vendors`: List vendors. List vendors (brands) that products are assigned to.
- `cloudcart_list_orders`: List orders. List orders, newest first by default. Filter by order date range or by status id (see cloudcart\_list\_order\_statuses). Customer fields are read-only snapshots from checkout.
- `cloudcart_get_order`: Get an order. Get one order by its id (not the order number people see). Include products, totals, payment or shipping for detail.
- `cloudcart_list_order_statuses`: List order statuses. List the order status ids of this store. Use the id with cloudcart\_list\_orders.
- `cloudcart_list_customers`: List customers. List customers with name, email, company and marketing opt-in.
- `cloudcart_get_customer`: Get a customer. Get one customer by id.
- `cloudcart_list_discounts`: List discounts. List discounts and their type, value, and start and end dates.

### Changes data (1)

- `cloudcart_update_product`: Update a product. Change a product's name, description, sort order, or publish flags (active yes/no) on the live store. Only the fields you pass change.

### Your UsefulAPI plan (4)

- `cloudcart_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cloudcart_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CloudCart tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cloudcart_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CloudCart (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cloudcart_cancel_subscription`: Cancel the paid plan. Cancel every paid CloudCart subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cloudcart\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CloudCart in Claude or ChatGPT?

Find a product by SKU and check its stock. Review orders from a date range. Look up a customer and their marketing opt-in. Review discounts and their dates. Browse categories and vendors. Rename a product or change its publish flag. See [what you can do](https://usefulapi.io/cloudcart/#uses) for the details.

### Is this an official CloudCart product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CloudCart. The server calls the CloudCart API with your own CloudCart access, so it sees only the data that your account can see.

### How do I connect CloudCart to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CloudCart by UsefulAPI** and the URL `https://cloudcart.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store name** and **CloudCart API key**. Then turn on **CloudCart by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cloudcart https://cloudcart.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cloudcart/#connect).

### How do I connect CloudCart to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CloudCart by UsefulAPI** and the URL `https://cloudcart.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store name** and **CloudCart API key**. Then install **CloudCart by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CloudCart MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store name** and **CloudCart API key**. See [Before you connect](https://usefulapi.io/cloudcart/#setup) for where to find them.

### Do I put my CloudCart key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store name** and **CloudCart API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CloudCart credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CloudCart API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CloudCart.

### Can the AI change my CloudCart data?

Yes, if you approve it. 1 of the 12 CloudCart tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cloudcart_usage_status` is free). They do not change the limits of the CloudCart API, which still apply. Each subscription covers this CloudCart server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cloudcart_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cloudcart_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cloudcart_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CloudCart tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cloudcart_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CloudCart MCP server page](https://usefulapi.io/cloudcart/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
