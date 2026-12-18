# MyOnlineStore MCP server

> Read orders, articles, customers, discount codes and newsletter subscribers in MyOnlineStore. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MyOnlineStore).

- Server URL: https://myonlinestore.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/myonlinestore/

## Connect MyOnlineStore to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MyOnlineStore by UsefulAPI, URL https://myonlinestore.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MyOnlineStore%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmyonlinestore.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http myonlinestore https://myonlinestore.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install myonlinestore@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MyOnlineStore by UsefulAPI' https://myonlinestore.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add myonlinestore --url https://myonlinestore.usefulapi.io/mcp`, then `codex mcp login myonlinestore`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MyOnlineStore by UsefulAPI, URL https://myonlinestore.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MyOnlineStore by UsefulAPI, URL https://myonlinestore.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://myonlinestore.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MyOnlineStore store token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In your shop backend open **Settings → API → Add new token** and copy the token. It is used only to call the MyOnlineStore API for your shop, and to derive a private account id; it is never shown to anyone.

## Example requests

- How many orders did my shop get this week, and what is their total?
- Which articles are out of stock or changed in the last 7 days?
- Show me the discount codes that are still active.
- List the newsletter subscribers who signed up this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MyOnlineStore server only.

## Tools (24)

### Read only (20)

- `myonlinestore_get_store`: Get store details. Get the shop's own details: name, primary domain, currency, default and active languages, prices-include-tax setting and business models. Good first call to check the connection.
- `myonlinestore_list_shipping_methods`: List shipping methods. List the shipping methods the shop offers: display name, countries served, default flag and the free-shipping threshold.
- `myonlinestore_list_articles`: List articles. List the shop's articles (products) with name, SKU, price and stock. Filter by ids, uuids or created/changed dates.
- `myonlinestore_get_article`: Get an article. Get one article (product) by its id. Set use\_url\_id to true when the id is the one shown in the article page URL.
- `myonlinestore_count_articles`: Count articles. Count the shop's articles, optionally within a created or changed date range.
- `myonlinestore_list_categories`: List categories. List the shop's categories with title, parent, visibility and sort order. Set as\_tree to get the nested tree.
- `myonlinestore_get_category`: Get a category. Get one category by id: title, content, SEO fields, parent and sorting.
- `myonlinestore_list_category_articles`: List articles in a category. List the articles that belong to one category.
- `myonlinestore_list_customers`: List customers. List the shop's customers. Search with q (name, email or similar). Set embed to address to include addresses. GET /v1/customers. Contains personal data.
- `myonlinestore_get_customer`: Get a customer. Get one customer by id. Contains personal data.
- `myonlinestore_list_customer_addresses`: List a customer's addresses. List the saved addresses of one customer. Contains personal data.
- `myonlinestore_list_orders`: List orders. List orders with status, date, currency, discount code and payment status. Filter by order date, status, status change, customer email or customer id. GET /v1/orders. Contains personal data.
- `myonlinestore_get_order`: Get an order. Get one order by its order number: status, dates, currency, discount code, payment status and the price block. Contains personal data.
- `myonlinestore_count_orders`: Count orders. Count orders, optionally filtered by order date, status or status change.
- `myonlinestore_list_order_payments`: List an order's payments. List the payments recorded on one order.
- `myonlinestore_list_discount_codes`: List discount codes. List the shop's discount codes: the code, percentage or fixed discount, validity dates and active flag. Filter by active state or validity.
- `myonlinestore_get_discount_code`: Get a discount code. Get one discount code by its code text: discount values, validity dates, minimum order rules and single-use flag.
- `myonlinestore_list_newsletter_subscribers`: List newsletter subscribers. List newsletter subscribers with their activation state and dates. Filter by activation or created/changed dates. GET /v1/newsletter/subscribers. Contains personal data.
- `myonlinestore_get_newsletter_subscriber`: Get a newsletter subscriber. Get one newsletter subscriber by email address. Contains personal data.
- `myonlinestore_count_newsletter_subscribers`: Count newsletter subscribers. Count newsletter subscribers, optionally filtered by activation or created/changed dates.

### Your UsefulAPI plan (4)

- `myonlinestore_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `myonlinestore_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MyOnlineStore tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `myonlinestore_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MyOnlineStore (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `myonlinestore_cancel_subscription`: Cancel the paid plan. Cancel every paid MyOnlineStore subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run myonlinestore\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MyOnlineStore in Claude or ChatGPT?

Count orders for a period and their totals. Find articles that changed or have stock. Review the category tree and its articles. Check active discount codes. Count newsletter sign-ups in a period. Check the store and its shipping methods. See [what you can do](https://usefulapi.io/myonlinestore/#uses) for the details.

### Is this an official MyOnlineStore product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MyOnlineStore. The server calls the MyOnlineStore API with your own MyOnlineStore access, so it sees only the data that your account can see.

### How do I connect MyOnlineStore to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MyOnlineStore by UsefulAPI** and the URL `https://myonlinestore.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MyOnlineStore store token**. Then turn on **MyOnlineStore by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http myonlinestore https://myonlinestore.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/myonlinestore/#connect).

### How do I connect MyOnlineStore to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MyOnlineStore by UsefulAPI** and the URL `https://myonlinestore.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MyOnlineStore store token**. Then install **MyOnlineStore by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MyOnlineStore MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MyOnlineStore store token**. See [Before you connect](https://usefulapi.io/myonlinestore/#setup) for where to find it.

### Do I put my MyOnlineStore key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MyOnlineStore store token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MyOnlineStore credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MyOnlineStore API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MyOnlineStore.

### Can the AI change my MyOnlineStore data?

All 20 MyOnlineStore tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`myonlinestore_usage_status` is free). They do not change the limits of the MyOnlineStore API, which still apply. Each subscription covers this MyOnlineStore server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `myonlinestore_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `myonlinestore_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `myonlinestore_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MyOnlineStore tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `myonlinestore_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MyOnlineStore MCP server page](https://usefulapi.io/myonlinestore/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
