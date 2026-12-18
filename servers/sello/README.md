# Sello MCP server

> Read orders, products, messages and sales stats; update orders and product stock in Sello. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sello).

- Server URL: https://sello.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sello/

## Connect Sello to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sello by UsefulAPI, URL https://sello.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sello%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsello.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sello https://sello.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sello@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sello by UsefulAPI' https://sello.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sello --url https://sello.usefulapi.io/mcp`, then `codex mcp login sello`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sello by UsefulAPI, URL https://sello.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sello by UsefulAPI, URL https://sello.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sello.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sello API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in Sello → **Account settings** (API keys). Your key is used only to call the Sello API on your behalf and to derive a private account id; it is never shown to anyone. Sello limits a key to 30 calls per minute.

## Example requests

- Which orders in Sello are paid but not yet delivered?
- Show the rows of order 13901393 and who bought them.
- Which products are low on stock in Sello?
- What was our turnover per marketplace over the last 30 days?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sello server only.

## Tools (25)

### Read only (19)

- `sello_get_account`: Get account. Show the Sello account: company, country, currency and invoice status.
- `sello_list_orders`: List orders. List recent orders with a limited set of fields (customer, status, total, paid/delivered flags). Use `sello_get_order` for rows. Optional local filter by `status_id`.
- `sello_get_order`: Get order. Get one order with all fields.
- `sello_list_order_rows`: List order rows. List the rows (products, quantity, price, tax) of one order.
- `sello_list_order_deliveries`: List order deliveries. List the deliveries (tracking) of one order.
- `sello_get_order_history`: Get order history. Show the change history of one order, 10 items per call.
- `sello_list_products`: List products. List products with a limited set of fields (name, SKU, stock, prices per integration). Use `sello_get_product` for all fields.
- `sello_get_product`: Get product. Get one product with all fields, by Sello id or by your SKU (private reference). Give exactly one.
- `sello_get_product_history`: Get product history. Show the change history of one product, 20 items per call.
- `sello_list_statuses`: List order statuses. List your order statuses (title, paid/delivered flags). Use the ids with `sello_update_order`.
- `sello_list_suppliers`: List suppliers. List your suppliers.
- `sello_list_integrations`: List integrations. List the marketplace and webshop integrations connected to the account (status, market, last order check). Tokens are removed.
- `sello_list_messages`: List messages. List the last 100 marketplace sync messages (errors, warnings). Sello deletes them after 14 days.
- `sello_count_unread_messages`: Count unread messages. Count unread sync messages.
- `sello_get_stats_summary`: Get stats summary. Show the sales summary of the account.
- `sello_get_daily_turnover`: Get daily turnover. Show turnover per day for the past 30 days, per integration id.
- `sello_get_monthly_turnover`: Get monthly turnover. Show turnover per month, per integration id.
- `sello_get_stock_worth`: Get stock worth. Show the worth of the stock.
- `sello_get_top_sellers`: Get top sellers. Show the best selling products.

### Changes data (2)

- `sello_update_order`: Update order. WRITE: change an order's status, notes or new-flag. Send only the fields to change. Get status ids from `sello_list_statuses`. A status change can trigger Sello automations (mail, stock).
- `sello_update_product_quantity`: Update product stock. WRITE: set the stock quantity of one product by Sello id or by your SKU (give exactly one). Sello then syncs the new quantity to all active marketplaces.

### Your UsefulAPI plan (4)

- `sello_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sello_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sello tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sello_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sello (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sello_cancel_subscription`: Cancel the paid plan. Cancel every paid Sello subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sello\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sello in Claude or ChatGPT?

Review today's orders. Check the sales numbers. Check the stock worth. Update the stock of a product. Update the status of an order. Check unread messages and errors. See [what you can do](https://usefulapi.io/sello/#uses) for the details.

### Is this an official Sello product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sello. The server calls the Sello API with your own Sello access, so it sees only the data that your account can see.

### How do I connect Sello to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sello by UsefulAPI** and the URL `https://sello.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sello API key**. Then turn on **Sello by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sello https://sello.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sello/#connect).

### How do I connect Sello to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sello by UsefulAPI** and the URL `https://sello.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sello API key**. Then install **Sello by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sello MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sello API key**. See [Before you connect](https://usefulapi.io/sello/#setup) for where to find it.

### Do I put my Sello key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sello API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sello credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sello API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sello.

### Can the AI change my Sello data?

Yes, if you approve it. 2 of the 21 Sello tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sello_usage_status` is free). They do not change the limits of the Sello API, which still apply. Each subscription covers this Sello server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sello_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sello_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sello_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sello tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sello_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sello MCP server page](https://usefulapi.io/sello/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
