# MoonClerk MCP server

> Read MoonClerk payment forms, customers (plans with subscriptions) and payments. Read-only. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MoonClerk).

- Server URL: https://moonclerk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/moonclerk/

## Connect MoonClerk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MoonClerk by UsefulAPI, URL https://moonclerk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MoonClerk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmoonclerk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http moonclerk https://moonclerk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install moonclerk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MoonClerk by UsefulAPI' https://moonclerk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add moonclerk --url https://moonclerk.usefulapi.io/mcp`, then `codex mcp login moonclerk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MoonClerk by UsefulAPI, URL https://moonclerk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MoonClerk by UsefulAPI, URL https://moonclerk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://moonclerk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MoonClerk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Get the key in MoonClerk under **Settings → API Key** ([app.moonclerk.com/settings/api-key](https://app.moonclerk.com/settings/api-key)). It gives read access to all customer and payment data of the account. Your key is used only to call the MoonClerk API on your behalf; it is never shown to anyone.

## Example requests

- Which MoonClerk plans are past due right now?
- List the payments that failed this month.
- Which subscriptions are due to bill next week?
- How much has each of my payment forms collected?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MoonClerk server only.

## Tools (10)

### Read only (6)

- `moonclerk_list_forms`: List payment forms. List the MoonClerk payment forms: id, title, currency, payment\_volume (cents), successful\_checkout\_count and created/updated times. Use the form ids to filter customers (plans) and payments. Read-only.
- `moonclerk_get_form`: Get payment form. One payment form by id: title, currency, payment volume and checkout count. Read-only.
- `moonclerk_list_customers`: List customers (plans). List MoonClerk customers, which the MoonClerk web app calls "Plans": each is one payer with their subscription (status, plan amount and interval, next payment date, trial and cancel dates), payment method (brand, last 4), coupon discount, custom form fields and the form they used. Filter by form, status (active, canceled, expired, past\_due, pending, unpaid), sign-up date range or next-payment date range, e.g. past\_due plans or renewals due this month. The payer's management link and checkout token are never returned. Read-only.
- `moonclerk_get_customer`: Get customer (plan). One MoonClerk customer (plan) by id with the full subscription, payment method, discount, checkout amounts (subtotal, fee, total, upfront amount, trial days) and custom field answers. The payer's management link and checkout token are never returned. Read-only.
- `moonclerk_list_payments`: List payments. List MoonClerk payments (charges): date, status (successful, refunded, failed), amount, Stripe fee and amount refunded in cents, currency, payer name and email, payment method, form, customer id (recurring payments only), coupon and custom fields. Filter by form, customer, status or charge-date range, e.g. failed payments this month or refunds for one plan. Amounts are in cents. Read-only.
- `moonclerk_get_payment`: Get payment. One MoonClerk payment by id with amounts (cents), Stripe fee, refunds, payer, payment method, Stripe references (charge, customer, invoice), coupon, custom fields and one-time checkout data. The checkout token is never returned. Read-only.

### Your UsefulAPI plan (4)

- `moonclerk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `moonclerk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MoonClerk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `moonclerk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MoonClerk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `moonclerk_cancel_subscription`: Cancel the paid plan. Cancel every paid MoonClerk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run moonclerk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MoonClerk in Claude or ChatGPT?

Find plans that are past due. List failed or refunded payments. See which subscriptions bill next week. Compare how much each payment form collected. Read one plan or payment in detail. See [what you can do](https://usefulapi.io/moonclerk/#uses) for the details.

### Is this an official MoonClerk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MoonClerk. The server calls the MoonClerk API with your own MoonClerk access, so it sees only the data that your account can see.

### How do I connect MoonClerk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MoonClerk by UsefulAPI** and the URL `https://moonclerk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MoonClerk API key**. Then turn on **MoonClerk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http moonclerk https://moonclerk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/moonclerk/#connect).

### How do I connect MoonClerk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MoonClerk by UsefulAPI** and the URL `https://moonclerk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MoonClerk API key**. Then install **MoonClerk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MoonClerk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MoonClerk API key**. See [Before you connect](https://usefulapi.io/moonclerk/#setup) for where to find it.

### Do I put my MoonClerk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MoonClerk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MoonClerk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MoonClerk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MoonClerk.

### Can the AI change my MoonClerk data?

All 6 MoonClerk tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`moonclerk_usage_status` is free). They do not change the limits of the MoonClerk API, which still apply. Each subscription covers this MoonClerk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `moonclerk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `moonclerk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `moonclerk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MoonClerk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `moonclerk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MoonClerk MCP server page](https://usefulapi.io/moonclerk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
