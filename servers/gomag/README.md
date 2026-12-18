# Gomag MCP server

> Read products, orders, customers, AWBs, offers, reviews and loyalty points in Gomag. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gomag).

- Server URL: https://gomag.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gomag/

## Connect Gomag to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gomag by UsefulAPI, URL https://gomag.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gomag%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgomag.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gomag https://gomag.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gomag@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gomag by UsefulAPI' https://gomag.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gomag --url https://gomag.usefulapi.io/mcp`, then `codex mcp login gomag`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gomag by UsefulAPI, URL https://gomag.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gomag by UsefulAPI, URL https://gomag.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gomag.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gomag API key** and **Gomag shop name**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both values come from your Gomag store admin (API access). Your key is used only to call the Gomag API on your behalf. The shop name is used to derive a private account id; neither value is ever shown to anyone.

## Example requests

- Which orders came in today, and what is their status?
- List the products that are out of stock in the Shoes category.
- Show the customers who ordered more than once this month.
- Which AWBs were created this week, and with which carrier?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Gomag server only.

## Tools (21)

### Read only (17)

- `gomag_list_products`: List products. List products in the shop with SKU, name, price, stock and category data. Filter by id, SKU, category, brand or last update.
- `gomag_list_categories`: List categories. List the product categories of the shop, with depth, position and whether each is active.
- `gomag_list_brands`: List brands. List the brands of the shop.
- `gomag_list_orders`: List orders. List orders with totals, status, payment, delivery, shipping and billing data and their line items. Filter by date range, order number, status ids, customer, AWB number or last update.
- `gomag_list_order_statuses`: List order statuses. List the order statuses of the shop with their ids. Use the ids as statusIds in gomag\_list\_orders.
- `gomag_list_awbs`: List AWBs. List the shipment AWBs (air waybills) of the shop.
- `gomag_list_awb_carriers`: List courier carriers. List the courier carriers configured in the shop, for shipment AWBs.
- `gomag_list_customers`: List customers. List customers with contact, company and address data. Filter by customer id, email, name, company or phone.
- `gomag_list_customer_ordered_products`: List products a customer ordered. List the products one customer has ordered.
- `gomag_list_wishlist`: List a customer's wishlist. List the favourite (wishlist) products of one customer.
- `gomag_list_offers`: List offers. List the offers (quotes) of the shop, with status and dates.
- `gomag_list_offer_items`: List items of an offer. List the products in one offer.
- `gomag_list_fidelity_points`: List loyalty points. List the loyalty (fidelity) points of all customers.
- `gomag_list_expiring_fidelity_points`: List expiring loyalty points. List the loyalty points that expire within a number of days.
- `gomag_list_reviews`: List product reviews. List customer reviews of the shop's products. Filter by review id, product SKU or minimum rating.
- `gomag_list_payment_methods`: List payment methods. List the payment methods enabled in the shop.
- `gomag_list_currencies`: List currencies. List the currencies the shop uses.

### Your UsefulAPI plan (4)

- `gomag_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gomag_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gomag tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gomag_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gomag (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gomag_cancel_subscription`: Cancel the paid plan. Cancel every paid Gomag subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gomag\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gomag in Claude or ChatGPT?

Check the orders and their status. Check the stock of products in a category. Review the shipment AWBs and the carriers. Look up what one customer ordered. Review offers and product reviews. Check loyalty points that expire soon. See [what you can do](https://usefulapi.io/gomag/#uses) for the details.

### Is this an official Gomag product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gomag. The server calls the Gomag API with your own Gomag access, so it sees only the data that your account can see.

### How do I connect Gomag to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gomag by UsefulAPI** and the URL `https://gomag.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gomag API key** and **Gomag shop name**. Then turn on **Gomag by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gomag https://gomag.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gomag/#connect).

### How do I connect Gomag to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gomag by UsefulAPI** and the URL `https://gomag.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gomag API key** and **Gomag shop name**. Then install **Gomag by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gomag MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gomag API key** and **Gomag shop name**. See [Before you connect](https://usefulapi.io/gomag/#setup) for where to find them.

### Do I put my Gomag key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gomag API key** and **Gomag shop name**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gomag credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gomag API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gomag.

### Can the AI change my Gomag data?

All 17 Gomag tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gomag_usage_status` is free). They do not change the limits of the Gomag API, which still apply. Each subscription covers this Gomag server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gomag_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gomag_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gomag_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gomag tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gomag_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gomag MCP server page](https://usefulapi.io/gomag/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
