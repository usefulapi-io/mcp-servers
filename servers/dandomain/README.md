# DanDomain MCP server

> Read products, orders, customers and shop settings; set order states in DanDomain. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DanDomain).

- Server URL: https://dandomain.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dandomain/

## Connect DanDomain to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DanDomain by UsefulAPI, URL https://dandomain.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DanDomain%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdandomain.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dandomain https://dandomain.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dandomain@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DanDomain by UsefulAPI' https://dandomain.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dandomain --url https://dandomain.usefulapi.io/mcp`, then `codex mcp login dandomain`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DanDomain by UsefulAPI, URL https://dandomain.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DanDomain by UsefulAPI, URL https://dandomain.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dandomain.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shop address** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In shop admin, open **Settings → API access** and copy the key of the user this server should act as. The address must answer on https, for example shop.example.dk. The key is sent only to your shop. DanDomain marks this API version as deprecated: it may stop working when the shop moves to the newer version.

## Example requests

- Which sites does our DanDomain shop run?
- Show the details of product 1001 on site 1.
- List the orders created between 1 and 7 November.
- Which order states can we set on an order?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this DanDomain server only.

## Tools (22)

### Read only (17)

- `dandomain_list_sites`: List sites. List the sites of the shop with their ids. Call this first: most other tools need a site id.
- `dandomain_get_company_info`: Get company info. Get the company details of the shop for one site.
- `dandomain_list_payment_methods`: List payment methods. List the payment methods that the shop offers on one site.
- `dandomain_list_shipping_methods`: List shipping methods. List the shipping methods that the shop offers on one site.
- `dandomain_list_order_states`: List order states. List the order states of the shop. Use the ids with dandomain\_set\_order\_state.
- `dandomain_get_product`: Get product. Get one product by its product number on one site.
- `dandomain_find_product_numbers`: Find product numbers by keyword. Find the product numbers whose name or text matches a keyword on one site. Then call dandomain\_get\_product.
- `dandomain_get_products_by_barcode`: Get products by barcode. Find the products that carry a barcode (EAN) on one site.
- `dandomain_list_product_categories`: List product categories. List the top categories of one site, or the categories below a category when categoryNumber is set.
- `dandomain_get_product_category`: Get product category. Get one product category by its category number on one site.
- `dandomain_list_products_in_category`: List products in category. List the products in one category on one site (basic data only).
- `dandomain_list_products_modified_on`: List products modified on a day. List the products that changed on one day (yyyy-MM-dd) on one site.
- `dandomain_get_order`: Get order. Get one order by its order id.
- `dandomain_list_orders_by_customer`: List orders by customer. List the orders of one customer number.
- `dandomain_list_orders_created_between`: List orders created between dates. List the orders created from start to end (both yyyy-MM-dd).
- `dandomain_get_customer`: Get customer. Get one customer by customer id. Contains personal data: use it only for the shop's own work.
- `dandomain_list_customer_groups`: List customer groups. List the customer groups of the shop.

### Changes data (1)

- `dandomain_set_order_state`: Set order state. Set the state of one order. Changes the live order: list the state ids first with dandomain\_list\_order\_states.

### Your UsefulAPI plan (4)

- `dandomain_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dandomain_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DanDomain tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dandomain_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DanDomain (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dandomain_cancel_subscription`: Cancel the paid plan. Cancel every paid DanDomain subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dandomain\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DanDomain in Claude or ChatGPT?

Find products by keyword and read their details. Browse product categories and the products in them. Find products by barcode or by the day they changed. Look up orders by date range or customer. Change the state of an order. Check payment and shipping methods for a site. See [what you can do](https://usefulapi.io/dandomain/#uses) for the details.

### Is this an official DanDomain product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DanDomain. The server calls the DanDomain API with your own DanDomain access, so it sees only the data that your account can see.

### How do I connect DanDomain to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DanDomain by UsefulAPI** and the URL `https://dandomain.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shop address** and **API key**. Then turn on **DanDomain by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dandomain https://dandomain.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dandomain/#connect).

### How do I connect DanDomain to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DanDomain by UsefulAPI** and the URL `https://dandomain.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shop address** and **API key**. Then install **DanDomain by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DanDomain MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shop address** and **API key**. See [Before you connect](https://usefulapi.io/dandomain/#setup) for where to find them.

### Do I put my DanDomain key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shop address** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DanDomain credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DanDomain API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DanDomain.

### Can the AI change my DanDomain data?

Yes, if you approve it. 1 of the 18 DanDomain tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dandomain_usage_status` is free). They do not change the limits of the DanDomain API, which still apply. Each subscription covers this DanDomain server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dandomain_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dandomain_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dandomain_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DanDomain tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dandomain_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DanDomain MCP server page](https://usefulapi.io/dandomain/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
