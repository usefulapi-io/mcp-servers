# Checkout.com MCP server

> Read Checkout.com payments, disputes, reports and payouts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Checkout.com).

- Server URL: https://checkoutcom.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/checkoutcom/

## Connect Checkout.com to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Checkout.com by UsefulAPI, URL https://checkoutcom.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Checkout.com%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcheckoutcom.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http checkoutcom https://checkoutcom.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install checkoutcom@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Checkout.com by UsefulAPI' https://checkoutcom.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add checkoutcom --url https://checkoutcom.usefulapi.io/mcp`, then `codex mcp login checkoutcom`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Checkout.com by UsefulAPI, URL https://checkoutcom.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Checkout.com by UsefulAPI, URL https://checkoutcom.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://checkoutcom.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Checkout.com API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Checkout.com → **Settings → API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show payments from the last 7 days and how many were declined.
- List all open chargebacks and their response deadlines.
- Find the payment with reference ORDER-1042 and show its history.
- Show payments from the last week with their amounts and currencies.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Checkout.com server only.

## Tools (22)

### Read only (12)

- `checkout_get_payment`: Get payment. Get the full details of a payment (or payment session) by its id, e.g. 'pay\_...'.
- `checkout_list_payments`: List payments by reference. List your business's payments that match a given reference. Checkout.com: GET /payments (query parameters). For richer filtering use checkout\_search\_payments.
- `checkout_search_payments`: Search payments. Search payments using flexible query filters (this is a READ — it queries, it does not mutate). Checkout.com: POST /payments/search. Pass a `query` filter object and/or paging fields.
- `checkout_get_payment_actions`: Get payment actions. List all the actions (authorization, capture, refund, void, etc.) associated with a payment, latest first.
- `checkout_get_payment_link`: Get payment link. Retrieve the details and status of a Payment Link by its id, e.g. 'pl\_...'.
- `checkout_get_customer`: Get customer. Get a customer's details (email, name, phone, saved instruments) by id 'cus\_...' or by email.
- `checkout_get_instrument`: Get instrument. Get the details of a saved payment instrument (tokenized card / bank account) by id 'src\_...'.
- `checkout_list_disputes`: List disputes. List disputes (chargebacks) against your business, most-recently-modified first, with optional filters.
- `checkout_get_dispute`: Get dispute. Get all the details of a single dispute (reason code, amount, deadline, evidence status) by id 'dsp\_...'.
- `checkout_list_reports`: List reports. List the reports available on your account (settlement, payments, etc.) and their details.
- `checkout_get_report`: Get report. Get the metadata of a specific report (including its downloadable files) by id 'rpt\_...'.
- `checkout_get_forex_rates`: Get forex rates. Get the indicative foreign-exchange rates Checkout.com uses (e.g. for card payouts).

### Changes data (6)

- `checkout_create_payment`: Create payment. CREATES a payment (request an authorization, or an immediate capture) — this MOVES MONEY: it charges a card / payment source. Checkout.com: POST /payments. Provide `amount` (minor units), `currency`, and a `source` object such as { type: 'token', token: 'tok\_...' }, { type: 'id', id: 'src\_...' } (a saved instrument), or { type: 'customer', id: 'cus\_...' }.
- `checkout_capture_payment`: Capture payment. CAPTURES a previously authorized payment — this MOVES MONEY: it settles the (full or partial) authorized amount.
- `checkout_refund_payment`: Refund payment. REFUNDS a captured payment — this MOVES MONEY BACK to the customer (full or partial).
- `checkout_void_payment`: Void payment. VOIDS (cancels) a payment that has been authorized but not yet captured — this releases the hold on the customer's funds.
- `checkout_create_payment_link`: Create payment link. CREATES a hosted Payment Link the customer can pay through — this sets up a way to COLLECT MONEY. Checkout.com: POST /payment-links. Returns a URL to share with the customer.
- `checkout_create_customer`: Create customer. CREATES a customer record (which saved instruments and future payments can be attached to). This ADDS data to your account.

### Your UsefulAPI plan (4)

- `checkoutcom_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `checkoutcom_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Checkout.com tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `checkoutcom_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Checkout.com (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `checkoutcom_cancel_subscription`: Cancel the paid plan. Cancel every paid Checkout.com subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run checkoutcom\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Checkout.com in Claude or ChatGPT?

Find a payment and read its history. Review payments from a period. Review open disputes and their deadlines. Capture, refund or void a payment. Create a payment link and check it. Find settlement and payment reports. See [what you can do](https://usefulapi.io/checkoutcom/#uses) for the details.

### Is this an official Checkout.com product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Checkout.com. The server calls the Checkout.com API with your own Checkout.com access, so it sees only the data that your account can see.

### How do I connect Checkout.com to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Checkout.com by UsefulAPI** and the URL `https://checkoutcom.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Checkout.com API key**. Then turn on **Checkout.com by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http checkoutcom https://checkoutcom.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/checkoutcom/#connect).

### How do I connect Checkout.com to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Checkout.com by UsefulAPI** and the URL `https://checkoutcom.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Checkout.com API key**. Then install **Checkout.com by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Checkout.com MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Checkout.com API key**. See [Before you connect](https://usefulapi.io/checkoutcom/#setup) for where to find it.

### Do I put my Checkout.com key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Checkout.com API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Checkout.com credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Checkout.com API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Checkout.com.

### Can the AI change my Checkout.com data?

Yes, if you approve it. 6 of the 18 Checkout.com tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`checkoutcom_usage_status` is free). They do not change the limits of the Checkout.com API, which still apply. Each subscription covers this Checkout.com server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `checkoutcom_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `checkoutcom_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `checkoutcom_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Checkout.com tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `checkoutcom_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Checkout.com MCP server page](https://usefulapi.io/checkoutcom/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
