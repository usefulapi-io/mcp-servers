# Seal Subscriptions MCP server

> Manage Seal Subscriptions on Shopify: subscriptions, billing attempts, items, discounts, rules. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Seal Subscriptions).

- Server URL: https://seal-subscriptions.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/seal-subscriptions/

## Connect Seal Subscriptions to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Seal Subscriptions by UsefulAPI, URL https://seal-subscriptions.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Seal%20Subscriptions%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fseal-subscriptions.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http seal-subscriptions https://seal-subscriptions.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install seal-subscriptions@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Seal Subscriptions by UsefulAPI' https://seal-subscriptions.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add seal-subscriptions --url https://seal-subscriptions.usefulapi.io/mcp`, then `codex mcp login seal-subscriptions`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Seal Subscriptions by UsefulAPI, URL https://seal-subscriptions.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Seal Subscriptions by UsefulAPI, URL https://seal-subscriptions.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://seal-subscriptions.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Seal Subscriptions API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your Shopify admin → **Apps → Seal Subscriptions → Settings → General Settings → API**. Use the **API token**, not the API secret. The token belongs to one shop and can manage its subscriptions; your token is used only to call the Seal Subscriptions API on your behalf and is never shown to anyone.

## Example requests

- Which subscriptions are scheduled to be charged tomorrow?
- Show the subscriptions of john@example.com and their next billing dates.
- Skip the next billing attempt of subscription 568185.
- Which of my subscriptions have failed charges this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Seal Subscriptions server only.

## Tools (32)

### Read only (7)

- `sealsubscriptions_list_subscriptions`: List subscriptions. List or search the shop's subscriptions (up to 50 per page; pass next\_cursor as cursor for the next page): status, customer, interval, total value, shipping address and card brand/last digits. Search by customer email, first or last name; filter by status; optionally include the items and the billing attempts of each.
- `sealsubscriptions_list_subscriptions_by_billing_date`: List subscriptions by billing date. Subscriptions that have at least one billing attempt scheduled between two UTC date-times: the way to see what will be charged tomorrow or this week. Each subscription carries a cursor; pass the last one's cursor as `cursor` to get the next page.
- `sealsubscriptions_get_subscription`: Get subscription. One subscription with everything Seal knows: customer, shipping and billing address, status, intervals, delivery method, items with discounts, billing attempts (with status and error messages), fulfillment orders, invoices, tags and the activity log. Private customer links are removed.
- `sealsubscriptions_list_subscription_rules`: List subscription rules. List the subscription rules (plans) of the shop: name, payment type, the products and variants they apply to and their selling plans.
- `sealsubscriptions_get_subscription_rule`: Get subscription rule. One subscription rule by id, with its products, variants and selling plans.
- `sealsubscriptions_list_selling_plans`: List selling plans. Read a subscription rule's complete selling plans, including initial/fixed and recurring pricing policies, cycle thresholds, billing and delivery intervals. Returns Seal's original field names and values. Read only: Seal's public API does not support editing these policies or reading/creating/updating automated interval-change rules; configure those in the Seal app. Does not change existing contracts.
- `sealsubscriptions_list_webhooks`: List webhooks. List the webhooks registered for this shop through the API (topic and address).

### Changes data (21)

- `sealsubscriptions_pause_subscription`: Pause subscription. WRITE: Pause an active subscription: no further charges or shipments until it is resumed. Undo with sealsubscriptions\_resume\_subscription. PUT /subscription action=pause.
- `sealsubscriptions_resume_subscription`: Resume subscription. WRITE: Resume a paused subscription so charges and shipments continue on the schedule. PUT /subscription action=resume.
- `sealsubscriptions_reactivate_subscription`: Reactivate subscription. WRITE: Reactivate a cancelled subscription (the effect is the same as resume; use this for cancelled ones). Charges restart on the schedule, so the customer may be billed. PUT /subscription action=reactivate.
- `sealsubscriptions_cancel_customer_subscription`: Cancel subscription. WRITE: Cancel a subscription now: all future charges and shipments stop and the customer may get Seal's cancellation email. It can be brought back with sealsubscriptions\_reactivate\_subscription. For a later cancellation use sealsubscriptions\_schedule\_cancellation. PUT /subscription action=cancel.
- `sealsubscriptions_schedule_cancellation`: Schedule subscription cancellation. WRITE: Schedule the cancellation of a subscription for a future date and time (it stays active until then).
- `sealsubscriptions_add_items`: Add items to subscription. WRITE: Add products to a subscription. Prices are in the subscription's currency and change what the customer pays on the next charge. An item with one\_time=true is removed after the next renewal. PUT /subscription action=add\_items.
- `sealsubscriptions_edit_items`: Edit subscription items. WRITE: Change existing items of a subscription: variant, quantity (\> 0), price (\>= 0), SKU, one-time flag, properties. Changes what the customer pays on the next charge. PUT /subscription action=edit\_items.
- `sealsubscriptions_remove_items`: Remove items from subscription. WRITE: Remove items from a subscription by item id. The customer stops receiving and paying for them. PUT /subscription action=remove\_items.
- `sealsubscriptions_edit_subscription`: Edit subscription. WRITE: Edit a subscription's schedule and details: delivery and billing interval (a billing interval longer than the delivery interval makes it prepaid), min/max number of payments, note attributes (an empty list removes them), delivery method and price, and the shipping address. Only the fields you pass change. To change items use the item tools. PUT /subscription action=edit.
- `sealsubscriptions_reschedule_billing_attempt`: Reschedule billing attempt. WRITE: Move a billing attempt that has not been processed yet to another date and time. With reset\_schedule=true the later attempts are rebuilt from the new date. PUT /subscription-billing-attempt action=reschedule.
- `sealsubscriptions_skip_billing_attempt`: Skip billing attempt. WRITE: Skip one upcoming billing attempt so the customer is not charged for that cycle. Undo with sealsubscriptions\_unskip\_billing\_attempt. PUT /subscription-billing-attempt action=skip.
- `sealsubscriptions_unskip_billing_attempt`: Unskip billing attempt. WRITE: Bring back a skipped billing attempt, so it is charged on its date again. PUT /subscription-billing-attempt action=unskip.
- `sealsubscriptions_delete_billing_attempt`: Delete billing attempt. WRITE: Delete a billing attempt that has not been processed. Seal keeps 65 days of attempts scheduled, so a deleted one is recreated within hours unless the schedule is moved first (see sealsubscriptions\_reschedule\_billing\_attempt).
- `sealsubscriptions_reschedule_fulfillment_order`: Reschedule fulfillment order. WRITE: Move a fulfillment order of a prepaid subscription to another date and time. PUT /subscription-fulfillment-order action=reschedule.
- `sealsubscriptions_create_charge_now`: Charge subscription now. WRITE: CHARGES THE CUSTOMER'S PAYMENT METHOD IMMEDIATELY for the next billing attempt of the subscription and creates a Shopify order; it does not wait for the scheduled date. Only call it when the user clearly asked for an immediate charge. With reset\_schedule=true the later attempts are rebuilt from today.
- `sealsubscriptions_process_charge`: Process a specific charge. WRITE: CHARGES THE CUSTOMER'S PAYMENT METHOD NOW for one specific billing attempt (for example a failed or upcoming one) and creates a Shopify order. Only call it when the user clearly asked for that charge.
- `sealsubscriptions_apply_discount_code`: Apply discount code. WRITE: Apply a Shopify discount code to an auto-charging subscription (not to recurring-invoice subscriptions); it lowers what the customer pays on the next charges. PUT /subscription-discount-code action=apply.
- `sealsubscriptions_remove_discount_code`: Remove discount code. WRITE: Remove a discount code from a subscription. Use the discount code id from the subscription's items\[\].discount\_codes\[\].id (a uuid), not the code text.
- `sealsubscriptions_send_payment_method_update_email`: Email customer to update payment method. WRITE: SENDS AN EMAIL TO THE CUSTOMER of the subscription with a link to update their payment method (for example after failed charges). Only call it when the user clearly asked to contact the customer. PUT /subscription action=send\_payment\_method\_update\_email.
- `sealsubscriptions_edit_subscription_rule`: Edit subscription rule. WRITE: Edit a subscription rule: its name, the plan selector label (`options`, e.g. "Deliver every") and the products it applies to. Cannot edit selling-plan pricing, billing intervals or automated interval-change rules; use the Seal app for those settings. product\_variants REPLACES all products and variants linked to the rule: to add some without removing the others use sealsubscriptions\_append\_rule\_product\_variants.
- `sealsubscriptions_append_rule_product_variants`: Add products to subscription rule. WRITE: Add products or variants to a subscription rule without touching the ones already linked.

### Your UsefulAPI plan (4)

- `sealsubscriptions_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sealsubscriptions_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Seal Subscriptions tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sealsubscriptions_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Seal Subscriptions (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sealsubscriptions_cancel_subscription`: Cancel the paid plan. Cancel every paid Seal Subscriptions subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sealsubscriptions\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Seal Subscriptions in Claude or ChatGPT?

See which subscriptions will be charged soon. Find a customer's subscriptions and failed charges. Skip, bring back or move a billing attempt. Pause, resume, cancel or reactivate a subscription. Add, change or remove items of a subscription. Email a customer to update the payment method. See [what you can do](https://usefulapi.io/seal-subscriptions/#uses) for the details.

### Is this an official Seal Subscriptions product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Seal Subscriptions. The server calls the Seal Subscriptions API with your own Seal Subscriptions access, so it sees only the data that your account can see.

### How do I connect Seal Subscriptions to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Seal Subscriptions by UsefulAPI** and the URL `https://seal-subscriptions.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Seal Subscriptions API token**. Then turn on **Seal Subscriptions by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http seal-subscriptions https://seal-subscriptions.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/seal-subscriptions/#connect).

### How do I connect Seal Subscriptions to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Seal Subscriptions by UsefulAPI** and the URL `https://seal-subscriptions.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Seal Subscriptions API token**. Then install **Seal Subscriptions by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Seal Subscriptions MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Seal Subscriptions API token**. See [Before you connect](https://usefulapi.io/seal-subscriptions/#setup) for where to find it.

### Do I put my Seal Subscriptions key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Seal Subscriptions API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Seal Subscriptions credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Seal Subscriptions API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Seal Subscriptions.

### Can the AI change my Seal Subscriptions data?

Yes, if you approve it. 21 of the 28 Seal Subscriptions tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sealsubscriptions_usage_status` is free). They do not change the limits of the Seal Subscriptions API, which still apply. Each subscription covers this Seal Subscriptions server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sealsubscriptions_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sealsubscriptions_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sealsubscriptions_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Seal Subscriptions tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sealsubscriptions_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Seal Subscriptions MCP server page](https://usefulapi.io/seal-subscriptions/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
