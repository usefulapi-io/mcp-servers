# Pin Payments MCP server

> Read Pin Payments charges, refunds, balances, transfers and subscriptions without moving money. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pin Payments).

- Server URL: https://pin-payments.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pin-payments/

## Connect Pin Payments to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pin Payments by UsefulAPI, URL https://pin-payments.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pin%20Payments%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpin-payments.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pin-payments https://pin-payments.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pin-payments@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pin Payments by UsefulAPI' https://pin-payments.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pin-payments --url https://pin-payments.usefulapi.io/mcp`, then `codex mcp login pin-payments`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pin Payments by UsefulAPI, URL https://pin-payments.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pin Payments by UsefulAPI, URL https://pin-payments.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pin-payments.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Pin Payments secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in the Pin Payments dashboard under **Settings → API Keys**. Live and test each have their own keys: choose the matching environment. Pin Payments has no read-only API key: the secret key can create charges, refunds and bank transfers if misused, although this server only sends GET requests. Payment and customer records you request pass to your chosen AI client and its LLM provider. Revoke or replace the key in Pin Payments to stop vendor access. Billing is per secret key and environment; rotating the key starts a new usage and billing identity.

## Example requests

- Which charges failed last week?
- What are my available and pending balances?
- Show my latest deposits and their amounts.
- Which disputes still need attention?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key and environment, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key and environment, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key and environment, 1,000,000 tool calls / month

Each paid plan covers this Pin Payments server only.

## Tools (39)

### Read only (35)

- `pinpayments_get_balance`: Get balance. The current Pin Payments account balance: available (ready to transfer) and pending (available plus estimated funds from charges that have not settled yet), per currency, in the currency's base unit (cents for AUD).
- `pinpayments_list_charges`: List charges. List charges (card payments), 25 per page: amount (in the currency's base unit, e.g. cents for AUD), currency, description, payer email, status\_message/success, total\_fees, merchant\_entitlement, amount\_refunded, captured, settlement transfers, chargebacks flag, metadata. The card is shown only as scheme and last four digits.
- `pinpayments_search_charges`: Search charges. Search charges by free text (description, email, metadata, cardholder name, currency, exact amount in the currency's base unit, exact charge/card/refund/customer token) and/or a created-date range.
- `pinpayments_get_charge`: Get charge. One charge by token (ch\_...), with fees, refunds total, settlement transfer state and chargeback flag.
- `pinpayments_list_charge_refunds`: List refunds of a charge. All refunds issued against one charge.
- `pinpayments_list_refunds`: List refunds. List all refunds, 25 per page: amount (in the currency's base unit), currency, charge token, status\_message, error\_message, created\_at.
- `pinpayments_get_refund`: Get refund. One refund by token (rf\_...).
- `pinpayments_list_authorisations`: List authorisations. List card authorisations (held funds, not yet captured; they expire after seven days) with amount, amount\_captured, amount\_remaining and expired flags.
- `pinpayments_get_authorisation`: Get authorisation. One authorisation by token (auth\_...).
- `pinpayments_list_customers`: List customers. List stored customers, 25 per page: token, email, first\_name, last\_name, phone\_number, company, notes and the primary card as scheme and last four digits.
- `pinpayments_get_customer`: Get customer. One customer by token (cus\_...).
- `pinpayments_list_customer_charges`: List a customer's charges. Charges made by one customer.
- `pinpayments_list_customer_cards`: List a customer's cards. Cards stored for one customer, each shown only as scheme, last four digits and issuing country (no token, expiry or address).
- `pinpayments_list_customer_subscriptions`: List a customer's subscriptions. Subscriptions of one customer: state, plan, next billing date, active interval, cancellation time.
- `pinpayments_list_deposits`: List deposits. List deposits made to the account (amount, currency, bank narration, available\_at).
- `pinpayments_get_deposit`: Get deposit. One deposit by token (dpo\_...).
- `pinpayments_list_transfers`: List transfers. List transfers (payouts to bank accounts), 25 per page: status, amount, debits/credits, paid\_at, reference, line item count, bank account (masked) and recipient.
- `pinpayments_search_transfers`: Search transfers. Search transfers by token, description, amount or recipient details and/or a created-date range.
- `pinpayments_get_transfer`: Get transfer. One transfer by token (tfer\_...).
- `pinpayments_list_transfer_line_items`: List transfer line items. The ledger line items that make up one transfer (charge entitlements, fees, refunds, chargebacks).
- `pinpayments_list_recipients`: List recipients. List transfer recipients (name, email, masked bank account).
- `pinpayments_get_recipient`: Get recipient. One recipient by token (rp\_...).
- `pinpayments_list_recipient_transfers`: List a recipient's transfers. Transfers paid to one recipient.
- `pinpayments_list_disputes`: List disputes. List chargeback disputes: category, status, amount, the disputed charge, evidence\_required\_by and the relevant evidence types.
- `pinpayments_search_disputes`: Search disputes. Search disputes by status or exact charge token, optionally filtered by status.
- `pinpayments_get_dispute`: Get dispute. One dispute by token (dis\_...).
- `pinpayments_get_dispute_activity`: Get dispute activity. The activity feed of one dispute (status changes, ledger entries such as chargeback fees and recoveries).
- `pinpayments_list_plans`: List plans. List subscription plans: name, amount, currency, interval, trial and setup amounts, subscription counts by state.
- `pinpayments_get_plan`: Get plan. One plan by token (plan\_...).
- `pinpayments_list_plan_subscriptions`: List a plan's subscriptions. Subscriptions to one plan.
- `pinpayments_list_subscriptions`: List subscriptions. List all subscriptions: state (trial, active, cancelling, cancelled), plan, customer, next\_billing\_date, active interval, cancelled\_at.
- `pinpayments_get_subscription`: Get subscription. One subscription by token (sub\_...).
- `pinpayments_get_subscription_ledger`: Get subscription ledger. The ledger entries (credits and debits) of one subscription.
- `pinpayments_list_events`: List events. The account's event log (charge.captured, refund.created, dispute.updated, ...), each with the affected record (cards masked).
- `pinpayments_get_event`: Get event. One event by token (evt\_...).

### Your UsefulAPI plan (4)

- `pinpayments_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pinpayments_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pin Payments tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pinpayments_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pin Payments (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pinpayments_cancel_subscription`: Cancel the paid plan. Cancel every paid Pin Payments subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pinpayments\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pin Payments in Claude or ChatGPT?

Review charges and their refunds. Check available and pending balances. Reconcile a transfer with its ledger entries. Review disputes and their activity. Inspect a subscription and its ledger. See [what you can do](https://usefulapi.io/pin-payments/#uses) for the details.

### Is this an official Pin Payments product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pin Payments. The server calls the Pin Payments API with your own Pin Payments access, so it sees only the data that your account can see.

### How do I connect Pin Payments to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pin Payments by UsefulAPI** and the URL `https://pin-payments.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment** and **Pin Payments secret API key**. Then turn on **Pin Payments by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pin-payments https://pin-payments.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pin-payments/#connect).

### How do I connect Pin Payments to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pin Payments by UsefulAPI** and the URL `https://pin-payments.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment** and **Pin Payments secret API key**. Then install **Pin Payments by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pin Payments MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment** and **Pin Payments secret API key**. See [Before you connect](https://usefulapi.io/pin-payments/#setup) for where to find them.

### Do I put my Pin Payments key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Pin Payments secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pin Payments credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pin Payments API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pin Payments.

### Can the AI change my Pin Payments data?

All 35 Pin Payments tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pinpayments_usage_status` is free). They do not change the limits of the Pin Payments API, which still apply. Each subscription covers this Pin Payments server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pinpayments_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pinpayments_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pinpayments_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pin Payments tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pinpayments_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pin Payments MCP server page](https://usefulapi.io/pin-payments/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
