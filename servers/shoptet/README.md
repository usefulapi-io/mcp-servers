# Shoptet MCP server

> Read orders, products, customers, stock and sales reports; change order status in Shoptet. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shoptet).

- Server URL: https://shoptet.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shoptet/

## Connect Shoptet to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shoptet by UsefulAPI, URL https://shoptet.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shoptet%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshoptet.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shoptet https://shoptet.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shoptet@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shoptet by UsefulAPI' https://shoptet.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shoptet --url https://shoptet.usefulapi.io/mcp`, then `codex mcp login shoptet`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shoptet by UsefulAPI, URL https://shoptet.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shoptet by UsefulAPI, URL https://shoptet.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shoptet.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shoptet private API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in your e-shop administration: **Connections → Private API** (Shoptet Premium e-shops only). Shoptet shows the full token after you repeat your password. A token can read all of the e-shop's data, so keep it private; you can deactivate or delete it there at any time. Your token is used only to call the Shoptet API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which orders came in today, and which are still waiting to be sent?
- Find order 2026123456 and show its items and payment status.
- How many units of product ABC-123 are in stock?
- Show the sales for last month by order status.
- Set order 2026123456 to the shipped status.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shoptet server only.

## Tools (15)

### Read only (10)

- `shoptet_get_eshop`: Get e-shop information. Read the e-shop's contact information (name, URL, e-mail), template and settings. The same call login uses to check the token.
- `shoptet_list_orders`: List orders. List orders, newest first, with status, source, customer, payment and price (price.withVat is the total with VAT). Filter by creation or change time, status id, e-mail, customer guid, product code, or up to 50 order codes (order\_codes: other filters are then ignored). At most 50 per page.
- `shoptet_get_order`: Get an order. Read one order by its code: customer, billing and delivery addresses, items, shipping, payment, status and price.
- `shoptet_list_order_statuses`: List order statuses. List the order statuses of this e-shop with their ids. Use an id with shoptet\_list\_orders or shoptet\_update\_order\_status.
- `shoptet_list_products`: List products. List products with code, name, visibility, brand and category. Filter by product codes (comma-separated, at most 50; no other filter applies then), or by brand or change time. At most 1,000 per page.
- `shoptet_get_product`: Get a product. Read one product by its guid: names, codes, prices and stock. Sections such as images, variant parameters or categories come only when named in include.
- `shoptet_list_customers`: List customers. List registered customers, filtered by e-mail or change time. At most 1,000 per page.
- `shoptet_get_customer`: Get a customer. Read one registered customer by guid: name, company, e-mail, phone, group and addresses.
- `shoptet_list_stocks`: List stocks. List the stock locations of this e-shop with their ids (all of them, no paging).
- `shoptet_sales_report`: Sales report. Sales for a date range (at most 366 days), computed here from up to 1,000 orders in ONE call: per status, per source or per month, with the order count, paid orders, revenue (order price with VAT, in cents) and the average order, per currency, plus totals per currency. Every order counts whatever its status, so group by status to see cancelled or open orders apart. Rows: most revenue first (by status or source), date order (by month). Orders without a price are left out and counted in left\_out. The read covers the range plus one day on each side: complete is false when that window has more than 1,000 orders, so a busy range needs a shorter period. Shoptet: GET /api/orders (paged). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (1)

- `shoptet_update_order_status`: Change one order's status. Set the status of ONE order (by its code) and, optionally, its paid flag. Get status ids from shoptet\_list\_order\_statuses. A status set up to mark orders as paid can set the paid flag too, even when paid is omitted. Calling it again can send the status e-mail again. Any errors Shoptet returns (for example a failed invoice) come with the reply.

### Your UsefulAPI plan (4)

- `shoptet_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shoptet_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shoptet tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shoptet_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shoptet (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shoptet_cancel_subscription`: Cancel the paid plan. Cancel every paid Shoptet subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shoptet\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shoptet in Claude or ChatGPT?

Check today's new and waiting orders. Find a product and its stock. Review sales by status for a period. Look up a customer and their details. Move one order to a new status. See [what you can do](https://usefulapi.io/shoptet/#uses) for the details.

### Is this an official Shoptet product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shoptet. The server calls the Shoptet API with your own Shoptet access, so it sees only the data that your account can see.

### How do I connect Shoptet to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shoptet by UsefulAPI** and the URL `https://shoptet.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shoptet private API token**. Then turn on **Shoptet by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shoptet https://shoptet.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shoptet/#connect).

### How do I connect Shoptet to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shoptet by UsefulAPI** and the URL `https://shoptet.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shoptet private API token**. Then install **Shoptet by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shoptet MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shoptet private API token**. See [Before you connect](https://usefulapi.io/shoptet/#setup) for where to find it.

### Do I put my Shoptet key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shoptet private API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shoptet credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shoptet API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shoptet.

### Can the AI change my Shoptet data?

Yes, if you approve it. 1 of the 11 Shoptet tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shoptet_usage_status` is free). They do not change the limits of the Shoptet API, which still apply. Each subscription covers this Shoptet server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shoptet_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shoptet_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shoptet_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shoptet tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shoptet_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shoptet MCP server page](https://usefulapi.io/shoptet/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
