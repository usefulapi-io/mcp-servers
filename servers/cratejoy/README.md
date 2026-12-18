# Cratejoy MCP server

> Read Cratejoy subscriptions, customers, orders and shipments; skip or cancel subscriptions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cratejoy).

- Server URL: https://cratejoy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cratejoy/

## Connect Cratejoy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cratejoy by UsefulAPI, URL https://cratejoy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cratejoy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcratejoy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cratejoy https://cratejoy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cratejoy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cratejoy by UsefulAPI' https://cratejoy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cratejoy --url https://cratejoy.usefulapi.io/mcp`, then `codex mcp login cratejoy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cratejoy by UsefulAPI, URL https://cratejoy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cratejoy by UsefulAPI, URL https://cratejoy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cratejoy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cratejoy Client ID** and **Cratejoy Client Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A store admin creates them in the Cratejoy Seller Portal under **Settings → API → Generate a new Key**; the secret is shown only once, so copy both values. They are used only to call the Cratejoy API on your behalf and are never shown to anyone. You can revoke the key in Cratejoy at any time.

## Example requests

- How many active subscriptions do I have, and which ones are past due?
- Show last week's orders and their payment status.
- Which shipments are still unshipped?
- Skip the next renewal of subscription 12345678.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per store, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per store, 100,000 tool calls / month
- Max: $95/mo · $950/yr per store, 1,000,000 tool calls / month

Each paid plan covers this Cratejoy server only.

## Tools (22)

### Read only (14)

- `cratejoy_get_store_metadata`: Get store metadata. The store-level metadata record (id, store\_id, created\_at, updated\_at, data: free-form JSON attached to the store).
- `cratejoy_list_customers`: List customers. List customers (id, name, email, country, location, num\_orders, num\_subscriptions, subscription\_status, total\_revenue). Filter by email or name, or with `filters` (e.g. { 'addresses.city': 'Austin' }). Relationships: addresses, logs, carts, notes, orders, shipments, subscriptions.
- `cratejoy_get_customer`: Get customer. One customer by id, optionally with relationships (addresses, subscriptions, orders, shipments, notes...).
- `cratejoy_list_subscriptions`: List subscriptions. List subscriptions (id, status, autorenew, billing\_name, start\_date, end\_date, skipped\_date, is\_test, product\_billing\_id). Filter by status and end-date range, or with `filters` (e.g. { 'customer.email\_\_like': '%@example.com' }). Relationships: customer, billing, term, product, address, orders, shipments, logs.
- `cratejoy_get_subscription`: Get subscription. One subscription by id, optionally with relationships (customer, billing, term, product, address, orders, shipments, logs).
- `cratejoy_list_subscription_coupons`: List subscription coupons. Coupons applied to a subscription's next renewal (coupon\_id, code\_used, enabled, num\_renewals).
- `cratejoy_list_orders`: List orders. List orders (id, customer\_id, placed\_at, status, financial\_status, fulfillment\_status, is\_renewal, is\_gift, sub\_total, total, total\_shipping, total\_tax). Amounts are in cents. Filter by payment status and placed-at range, or with `filters`. Relationships: customer, products, coupons, bill\_address, ship\_address, fulfillments, transactions, subscriptions.
- `cratejoy_get_order`: Get order. One order by id, optionally with relationships (customer, products, coupons, addresses, fulfillments, transactions).
- `cratejoy_list_shipments`: List shipments. List shipments (id, customer\_id, status, created\_at, target\_at, shipped\_at, tracking\_number, is\_gift). Filter by status and creation range, or with `filters`. Relationships: customer, fulfillments, labels, ship\_address, subscriptions.
- `cratejoy_get_shipment`: Get shipment. One shipment by id, optionally with relationships (customer, fulfillments, labels, ship\_address, subscriptions).
- `cratejoy_list_products`: List products. List products (id, name, sku, slug, description, visible, listed, giftable, ship\_option, ship\_weight, has\_subscribers). Filter by type or with `filters` (e.g. { 'visible': true }). Relationships: billing, instances, variants, subscription\_types.
- `cratejoy_get_product`: Get product. One product by id, optionally with relationships.
- `cratejoy_list_transactions`: List transactions. List payment transactions (id, created\_at, result: authorized/captured/failed/refunded, total in cents, is\_test, order). Filter by result and creation range, or with `filters`.
- `cratejoy_get_transaction`: Get transaction. One payment transaction by id.

### Changes data (4)

- `cratejoy_skip_subscription_renewal`: Skip or unskip next renewal. WRITE: skip a subscriber's next renewal (action 'skip') or undo the skip (action 'unskip'). Requires confirm=true. Repeating the same action changes nothing more. This changes a merchant customer's subscription in Cratejoy; it is not this server's own billing.
- `cratejoy_cancel_customer_subscription`: Cancel a customer's subscription. WRITE: cancel a subscriber's subscription in Cratejoy (the customer stops receiving boxes and renewals). This cancels the merchant's customer subscription, NOT this server's Pro plan (use the \*\_cancel\_subscription tool for that). Requires confirm=true. A cancelled subscription can be restored with cratejoy\_reactivate\_subscription.
- `cratejoy_reactivate_subscription`: Reactivate a customer's subscription. WRITE: reactivate a cancelled subscription so it renews and charges the customer again. Requires confirm=true. Reactivating an active subscription changes nothing more.
- `cratejoy_retry_subscription_renewal`: Retry a failed renewal. WRITE: retry the renewal of a PAST-DUE subscription whose renewal failed within the last 30 days. This charges the customer's saved payment method. Requires confirm=true.

### Your UsefulAPI plan (4)

- `cratejoy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cratejoy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cratejoy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cratejoy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cratejoy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cratejoy_cancel_subscription`: Cancel the paid plan. Cancel every paid Cratejoy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cratejoy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cratejoy in Claude or ChatGPT?

Find active and past-due subscriptions. Review recent orders and their payment status. Find shipments that are not shipped yet. Check failed or refunded payments. Skip or unskip a subscriber's next renewal. Retry, cancel or reactivate a subscription. See [what you can do](https://usefulapi.io/cratejoy/#uses) for the details.

### Is this an official Cratejoy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cratejoy. The server calls the Cratejoy API with your own Cratejoy access, so it sees only the data that your account can see.

### How do I connect Cratejoy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cratejoy by UsefulAPI** and the URL `https://cratejoy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cratejoy Client ID** and **Cratejoy Client Secret Key**. Then turn on **Cratejoy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cratejoy https://cratejoy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cratejoy/#connect).

### How do I connect Cratejoy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cratejoy by UsefulAPI** and the URL `https://cratejoy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cratejoy Client ID** and **Cratejoy Client Secret Key**. Then install **Cratejoy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cratejoy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cratejoy Client ID** and **Cratejoy Client Secret Key**. See [Before you connect](https://usefulapi.io/cratejoy/#setup) for where to find them.

### Do I put my Cratejoy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cratejoy Client ID** and **Cratejoy Client Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cratejoy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cratejoy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cratejoy.

### Can the AI change my Cratejoy data?

Yes, if you approve it. 4 of the 18 Cratejoy tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cratejoy_usage_status` is free). They do not change the limits of the Cratejoy API, which still apply. Each subscription covers this Cratejoy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cratejoy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cratejoy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cratejoy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cratejoy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cratejoy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cratejoy MCP server page](https://usefulapi.io/cratejoy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
