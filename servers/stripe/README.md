# Stripe MCP server

> Read customers, payments, subscriptions, invoices and payouts in Stripe. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Stripe).

- Server URL: https://stripe.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/stripe/

## Connect Stripe to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Stripe by UsefulAPI, URL https://stripe.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Stripe%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstripe.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http stripe https://stripe.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install stripe@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Stripe by UsefulAPI' https://stripe.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add stripe --url https://stripe.usefulapi.io/mcp`, then `codex mcp login stripe`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Stripe by UsefulAPI, URL https://stripe.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Stripe by UsefulAPI, URL https://stripe.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://stripe.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Stripe restricted or secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a restricted key in the Stripe Dashboard under **API keys** and give it **read** access to the resources you want to query. Your key is used only to call the Stripe API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our customers paid an invoice late this month?
- What is our available balance, and when does the next payout arrive?
- Show every failed payment from last week with the decline reason.
- List the active subscriptions on the Pro price and their renewal dates.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Stripe server only.

## Tools (23)

### Read only (19)

- `stripe_get_account`: Get account. Return the Stripe account this key belongs to: id, business name, country, default currency and charges/payouts status.
- `stripe_get_balance`: Get balance. Return the account balance: available and pending amounts per currency. Amounts are in the smallest currency unit (cents).
- `stripe_list_customers`: List customers. List customers, newest first, optionally by exact email or creation day. Returns data and has\_more; pass the last id as starting\_after for the next page.
- `stripe_search_customers`: Search customers. Search customers with Stripe's query language, for example email:'ana@example.com' or name~'Acme'. Returns data, has\_more and next\_page.
- `stripe_get_customer`: Get customer. Return one customer: name, email, currency, default payment method, balance and metadata.
- `stripe_list_payment_intents`: List payment intents. List PaymentIntents (payment attempts), newest first. Filter by customer or creation day.
- `stripe_get_payment_intent`: Get payment intent. Return one PaymentIntent: amount, currency, status, payment method and last error.
- `stripe_list_charges`: List charges. List charges, newest first. Filter by customer, PaymentIntent or creation day.
- `stripe_get_charge`: Get charge. Return one charge: amount, refunded amount, status, paid and captured flags, failure details and receipt URL.
- `stripe_list_refunds`: List refunds. List refunds, newest first. Filter by charge or PaymentIntent. Read-only: this tool never creates a refund.
- `stripe_list_disputes`: List disputes. List disputes (chargebacks), newest first. Filter by charge or PaymentIntent.
- `stripe_list_subscriptions`: List subscriptions. List subscriptions. Filter by customer, price or status (default: all statuses except canceled).
- `stripe_get_subscription`: Get subscription. Return one subscription: status, current period, items with prices, trial end and cancel settings.
- `stripe_list_invoices`: List invoices. List invoices, newest first. Filter by customer, subscription or status.
- `stripe_get_invoice`: Get invoice. Return one invoice: totals, status, line items, due date, payment status and hosted invoice URL.
- `stripe_list_products`: List products. List products in the catalog, newest first. Filter by active flag.
- `stripe_list_prices`: List prices. List prices, newest first. Filter by product, active flag, type (one\_time or recurring) or currency.
- `stripe_list_payouts`: List payouts. List payouts to the bank account, newest first. Filter by status or creation day.
- `stripe_list_balance_transactions`: List balance transactions. List balance transactions (every movement of funds: charges, fees, refunds, payouts), newest first. Filter by payout, type, currency or day.

### Your UsefulAPI plan (4)

- `stripe_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `stripe_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Stripe tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `stripe_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Stripe (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `stripe_cancel_subscription`: Cancel the paid plan. Cancel every paid Stripe subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run stripe\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Stripe in Claude or ChatGPT?

Check the account and its balance. Review charges and their failure details. Look up a customer and their invoices. Review subscriptions and prices. Track disputes and refunds. Trace payouts and balance movements. See [what you can do](https://usefulapi.io/stripe/#uses) for the details.

### Is this an official Stripe product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Stripe. The server calls the Stripe API with your own Stripe access, so it sees only the data that your account can see.

### How do I connect Stripe to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Stripe by UsefulAPI** and the URL `https://stripe.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Stripe restricted or secret API key**. Then turn on **Stripe by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http stripe https://stripe.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/stripe/#connect).

### How do I connect Stripe to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Stripe by UsefulAPI** and the URL `https://stripe.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Stripe restricted or secret API key**. Then install **Stripe by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Stripe MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Stripe restricted or secret API key**. See [Before you connect](https://usefulapi.io/stripe/#setup) for where to find it.

### Do I put my Stripe key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Stripe restricted or secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Stripe credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Stripe API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Stripe.

### Can the AI change my Stripe data?

All 19 Stripe tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`stripe_usage_status` is free). They do not change the limits of the Stripe API, which still apply. Each subscription covers this Stripe server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `stripe_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `stripe_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `stripe_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Stripe tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `stripe_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Stripe MCP server page](https://usefulapi.io/stripe/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
