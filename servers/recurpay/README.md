# Recurpay MCP server

> Read subscriptions, subscribers and orders; manage renewals, billing skips and payment links. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Recurpay).

- Server URL: https://recurpay.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/recurpay/

## Connect Recurpay to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Recurpay by UsefulAPI, URL https://recurpay.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Recurpay%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frecurpay.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http recurpay https://recurpay.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install recurpay@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Recurpay by UsefulAPI' https://recurpay.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add recurpay --url https://recurpay.usefulapi.io/mcp`, then `codex mcp login recurpay`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Recurpay by UsefulAPI, URL https://recurpay.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Recurpay by UsefulAPI, URL https://recurpay.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://recurpay.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Recurpay store** and **Custom app access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a customer-created custom app for this one store: Settings → Integrations → Develop apps → Create new app ([guide](https://docs.recurpay.com/reference/building-a-custom-app)). This per-store route needs no vendor approval; it is not a Recurpay public app. Grant only needed read scopes; write-subscriptions/write-customers enable changes. The token is encrypted. Requested subscriber, subscription and order records reach your chosen AI client/LLM provider. Revoke the custom app/token in Recurpay to stop access; disconnect UsefulAPI to stop this connection. Immediate renewal can charge a saved payment method; payment-link creation notifies the subscriber. Both require explicit confirmation. No request is automatically replayed: check Recurpay after an uncertain write. Billing follows the store; token rotation normally retains it. Customer API access and vendor charges remain separate.

## Example requests

- Which subscriptions are halted because a renewal payment failed?
- Show me the active subscriptions on my monthly plan and when they bill next.
- Find the subscriber with the email jane@example.com and list her subscriptions and orders.
- Skip the next billing of subscription 41 and send the payment link for subscription 57.

## Pricing

- Free: $0 per Recurpay store, 50 tool calls / month
- Pro: $15/mo · $150/yr per Recurpay store, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Recurpay store, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Recurpay store, 1,000,000 tool calls / month

Each paid plan covers this Recurpay server only.

## Tools (22)

### Read only (12)

- `recurpay_get_access_scopes`: Get the token's API scopes. Show the API scopes of the custom app whose token is connected (read-/write- subscriptions, customers, orders, plans, payments, webhooks). Use it when a tool answers 403.
- `recurpay_list_subscriptions`: List subscriptions. List the store's subscriptions (status active/paused/halted/cancelled/draft, subscriber, plan policies, line items, next\_billing\_at). Filter by status, plan, subscriber email and dates. Use status=halted to find subscriptions whose renewal payment failed. Page with next\_page.
- `recurpay_get_subscription`: Get a subscription. Get one subscription with its subscriber, addresses, line items, discount codes, billing/delivery policy, payment method and billing dates.
- `recurpay_list_subscribers`: List subscribers. List the store's subscribers (customers with at least one subscription): name, email, phone, addresses, total spent. Filter by name, email and dates. Page with next\_page.
- `recurpay_get_subscriber`: Get a subscriber. Get one subscriber (customer) with contact data, addresses and total spent.
- `recurpay_list_orders`: List orders. List the orders generated by subscriptions (name, subscriber, status, totals). Filter by order name, subscriber email, subscription and dates. Page with next\_page.
- `recurpay_get_order`: Get an order. Get one order with its subscriber and line items.
- `recurpay_list_order_subscriptions`: List an order's subscriptions. List the subscriptions that belong to one order.
- `recurpay_list_plans`: List plans. List the subscription plans (selling plan groups) with their delivery/billing policies and discounts. Filter by plan title, product title/handle and dates. Page with next\_page.
- `recurpay_get_plan`: Get a plan. Get one plan with its selling plans (delivery policy, billing policy, anchors, discounts).
- `recurpay_list_plan_products`: List a plan's products. List the products attached to one plan, with the variants excluded from it.
- `recurpay_list_webhooks`: List webhooks. List the webhook subscriptions of the store (topic, address, status). Needs the read-webhooks scope.

### Changes data (6)

- `recurpay_cancel_customer_subscription`: Cancel a customer's subscription. WRITE: cancel one subscriber's subscription in Recurpay (status becomes cancelled; billing and deliveries stop). This is the merchant's action on a customer's subscription, not the cancellation of this MCP server's own plan. Only the merchant can re-activate it. Ask the user to confirm the subscription first.
- `recurpay_skip_next_billing`: Skip the next billing. WRITE: skip the subscription's next billing/delivery cycle (the next order is not generated). Ask the user to confirm the subscription first.
- `recurpay_renew_subscription`: Renew a subscription now. WRITE, MAY CHARGE THE CUSTOMER: renew the subscription now. Recurpay runs the billing cycle immediately, which can charge the subscriber's saved payment method and create an order. Use it e.g. to retry a halted subscription. Only call it when the user explicitly asks for it and set confirm=true. Repeated calls may repeat the charge or notification.
- `recurpay_send_payment_link`: Send a payment link to the subscriber. WRITE, CONTACTS THE CUSTOMER: generate a payment link for the subscription (renewal payment or payment-method update); Recurpay notifies the subscriber with it. Use it for halted subscriptions. Only call it when the user explicitly asks for it and set confirm=true. Repeated calls may repeat the charge or notification.
- `recurpay_update_subscriber`: Update a subscriber. WRITE: change a subscriber's contact data (email, first name, last name, phone). Only the fields you pass are sent. Ask the user to confirm the new values.
- `recurpay_update_subscription_coupon`: Add or remove a subscription coupon. WRITE: add or remove a discount code (coupon) on one subscription; it changes what the subscriber pays on the next billings. Ask the user to confirm.

### Your UsefulAPI plan (4)

- `recurpay_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `recurpay_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Recurpay tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `recurpay_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Recurpay (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `recurpay_cancel_subscription`: Cancel the paid plan. Cancel every paid Recurpay subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run recurpay\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Recurpay in Claude or ChatGPT?

Find failed renewals. Review a subscriber’s orders. Skip an agreed billing cycle. Retry an approved renewal. Send an agreed payment link. See [what you can do](https://usefulapi.io/recurpay/#uses) for the details.

### Is this an official Recurpay product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Recurpay. The server calls the Recurpay API with your own Recurpay access, so it sees only the data that your account can see.

### How do I connect Recurpay to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Recurpay by UsefulAPI** and the URL `https://recurpay.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Recurpay store** and **Custom app access token**. Then turn on **Recurpay by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http recurpay https://recurpay.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/recurpay/#connect).

### How do I connect Recurpay to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Recurpay by UsefulAPI** and the URL `https://recurpay.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Recurpay store** and **Custom app access token**. Then install **Recurpay by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Recurpay MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Recurpay store** and **Custom app access token**. See [Before you connect](https://usefulapi.io/recurpay/#setup) for where to find them.

### Do I put my Recurpay key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Recurpay store** and **Custom app access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Recurpay credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Recurpay API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Recurpay.

### Can the AI change my Recurpay data?

Yes, if you approve it. 6 of the 18 Recurpay tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`recurpay_usage_status` is free). They do not change the limits of the Recurpay API, which still apply. Each subscription covers this Recurpay server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `recurpay_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `recurpay_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `recurpay_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Recurpay tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `recurpay_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Recurpay MCP server page](https://usefulapi.io/recurpay/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
