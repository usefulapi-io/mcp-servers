# Awtomic MCP server

> Read Awtomic subscriptions, customers and billing attempts; pause, skip, reschedule, cancel. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Awtomic).

- Server URL: https://awtomic.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/awtomic/

## Connect Awtomic to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Awtomic by UsefulAPI, URL https://awtomic.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Awtomic%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fawtomic.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http awtomic https://awtomic.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install awtomic@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Awtomic by UsefulAPI' https://awtomic.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add awtomic --url https://awtomic.usefulapi.io/mcp`, then `codex mcp login awtomic`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Awtomic by UsefulAPI, URL https://awtomic.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Awtomic by UsefulAPI, URL https://awtomic.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://awtomic.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Awtomic API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the **Awtomic Subscriptions** app in your Shopify admin (app settings, API key). It lets this server read your subscription data and change subscriptions (pause, skip, reschedule, cancel) on your behalf. Your key is used only to call the Awtomic API for you; it is never shown to anyone.

## Example requests

- Which of my subscriptions have a failed billing attempt, and why did the last one fail?
- Show customer 6012345678901's subscriptions and their next billing dates.
- Skip the next order of subscription 1234567890 for that customer.
- List my selling plan groups and which are prepaid.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Awtomic server only.

## Tools (25)

### Read only (12)

- `awtomic_list_subscriptions`: List shop subscriptions. List the shop's subscription contracts (id, status, next billing date and more), 100 per page by default. Use reverse to read the newest first. Pass next\_cursor back as cursor for the next page.
- `awtomic_get_subscription`: Get subscription. One subscription contract with its lines (products, quantities, prices). Needs the customer id and the subscription id.
- `awtomic_list_customer_subscriptions`: List a customer's subscriptions. List one customer's subscriptions (id, status, next billing date). Set expand\_lines to include each subscription's lines; that makes the reply much larger.
- `awtomic_list_billing_attempts`: List billing attempts. A subscription's billing attempts: status (SUCCESS or FAILURE), error code and message, amount, currency and dates. Use it to see why a renewal failed.
- `awtomic_get_successful_billing_count`: Get successful billing count. How many billing attempts of a subscription succeeded, including those made before a migration from another subscription app.
- `awtomic_get_origin_order`: Get subscription origin order. The Shopify order that started a subscription (id, name, creation date).
- `awtomic_get_origin_order_fulfillments`: Get origin order fulfillments. Fulfillment status and the fulfillment orders (status, fulfill-at date) of a subscription's origin order.
- `awtomic_get_customer`: Get customer. A customer: name, email, phone, orders count, amount spent, customer-since date, Awtomic overrides and the ids of their subscription contracts.
- `awtomic_get_customer_addresses`: Get customer addresses. A customer's saved addresses and which one is the default.
- `awtomic_get_customer_payment_methods`: Get customer payment methods. A customer's payment methods on file: type (card, Shop Pay, PayPal), card brand, last digits, expiry and whether it was revoked. Never the full card number. Use it to spot expired cards before a renewal.
- `awtomic_list_selling_plan_groups`: List selling plan groups. The shop's selling plan groups (subscription plans): name, summary, options, position and whether it is a prepaid plan. Use the ids with awtomic\_get\_selling\_plan\_group.
- `awtomic_get_selling_plan_group`: Get selling plan group. One selling plan group with its selling plans (name, prepaid orders, gift support) and the products it applies to.

### Changes data (9)

- `awtomic_pause_subscription`: Pause subscription. WRITE: pause a subscription so it is not billed or shipped until it is reactivated (awtomic\_reactivate\_subscription). A subscription in dunning is taken out of dunning. Awtomic runs the shop's own automations for this event, so the customer may get an email or SMS and webhooks may fire. Awtomic pauses it on its side even if Shopify rejects the pause.
- `awtomic_reactivate_subscription`: Reactivate subscription. WRITE: reactivate a paused or cancelled subscription, so billing resumes. A cancelled prepaid subscription cannot be reactivated. Without next\_billing\_date Awtomic works it out from the subscription's interval; the customer is charged on that date. Awtomic runs the shop's own automations for this event, so the customer may get an email or SMS and webhooks may fire.
- `awtomic_skip_next_order`: Skip next order. WRITE: skip a subscription's next order. The subscription must be active; Awtomic moves the next billing date by one interval (each call skips one more order, so do not repeat it). The reply has skipEventId: pass it to awtomic\_undo\_skip to undo. Awtomic runs the shop's own automations for this event, so the customer may get an email or SMS and webhooks may fire.
- `awtomic_undo_skip`: Undo skip. WRITE: undo a skipped order, restoring the billing date from before the skip. Needs the skipEventId returned by awtomic\_skip\_next\_order; Awtomic refuses (409) when the skip can no longer be undone. POST /customers/{customerId}/subscriptions/{subscriptionId}/next-billing-date with eventType UNDO\_SKIP.
- `awtomic_set_next_billing_date`: Set next billing date. WRITE: change when a subscription is next billed. The date must be later than the end of today. A paused subscription is reactivated by this call, and one in dunning is taken out of dunning. The customer is charged on the new date.
- `awtomic_update_frequency`: Update subscription frequency. WRITE: change how often a subscription is billed and delivered, for example every 2 WEEK or every 1 MONTH. Changes every future order of that subscription.
- `awtomic_cancel_customer_subscription`: Cancel a customer's subscription. WRITE: cancel one shopper's subscription contract in Awtomic. Billing and shipping stop; a cancelled non-prepaid subscription can be brought back with awtomic\_reactivate\_subscription. This cancels the shop's customer subscription, not your usefulapi plan. Awtomic runs the shop's own automations for this event, so the customer may get an email or SMS and webhooks may fire. Awtomic cancels it on its side even if Shopify rejects the cancel. Only use it when the user explicitly asks to cancel this subscription, and confirm\_cancel must be true. A cancelled prepaid subscription cannot be reactivated.
- `awtomic_order_now`: Charge and order now. WRITE: bill the customer's saved payment method and create the subscription's next order immediately, instead of waiting for the billing date. THIS CHARGES THE CUSTOMER. Awtomic refuses (409 ORDER\_RECENTLY\_PLACED) if the latest billing attempt is pending or succeeded under 10 minutes ago. Set manual\_retry only to retry a failed billing attempt. Only use it when the user explicitly asks to place this order now, and confirm\_charge must be true. Awtomic runs the shop's own automations for this event, so the customer may get an email or SMS and webhooks may fire.
- `awtomic_send_payment_update_email`: Email customer to update payment method. WRITE: make Shopify email the customer a link to update their payment method for this subscription. This SENDS AN EMAIL TO THE CUSTOMER each time it is called. Use it for failed payments or expired cards, only when the user asks, and confirm\_send must be true.

### Your UsefulAPI plan (4)

- `awtomic_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `awtomic_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Awtomic tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `awtomic_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Awtomic (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `awtomic_cancel_subscription`: Cancel the paid plan. Cancel every paid Awtomic subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run awtomic\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Awtomic in Claude or ChatGPT?

Find subscriptions with failed billing. Review a customer's subscriptions and payment details. Check your selling plan groups. Pause, reactivate or cancel a subscription. Skip an order or change the billing date or frequency. Charge an order now or ask for a new payment method. See [what you can do](https://usefulapi.io/awtomic/#uses) for the details.

### Is this an official Awtomic product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Awtomic. The server calls the Awtomic API with your own Awtomic access, so it sees only the data that your account can see.

### How do I connect Awtomic to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Awtomic by UsefulAPI** and the URL `https://awtomic.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Awtomic API key**. Then turn on **Awtomic by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http awtomic https://awtomic.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/awtomic/#connect).

### How do I connect Awtomic to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Awtomic by UsefulAPI** and the URL `https://awtomic.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Awtomic API key**. Then install **Awtomic by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Awtomic MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Awtomic API key**. See [Before you connect](https://usefulapi.io/awtomic/#setup) for where to find it.

### Do I put my Awtomic key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Awtomic API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Awtomic credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Awtomic API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Awtomic.

### Can the AI change my Awtomic data?

Yes, if you approve it. 9 of the 21 Awtomic tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`awtomic_usage_status` is free). They do not change the limits of the Awtomic API, which still apply. Each subscription covers this Awtomic server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `awtomic_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `awtomic_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `awtomic_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Awtomic tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `awtomic_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Awtomic MCP server page](https://usefulapi.io/awtomic/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
