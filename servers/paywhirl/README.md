# PayWhirl MCP server

> Read customers, subscriptions, invoices and charges; pause or cancel subscriptions in PayWhirl. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PayWhirl).

- Server URL: https://paywhirl.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/paywhirl/

## Connect PayWhirl to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PayWhirl by UsefulAPI, URL https://paywhirl.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PayWhirl%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpaywhirl.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http paywhirl https://paywhirl.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install paywhirl@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PayWhirl by UsefulAPI' https://paywhirl.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add paywhirl --url https://paywhirl.usefulapi.io/mcp`, then `codex mcp login paywhirl`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PayWhirl by UsefulAPI, URL https://paywhirl.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PayWhirl by UsefulAPI, URL https://paywhirl.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://paywhirl.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PayWhirl API key** and **PayWhirl API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in PayWhirl under **Settings & Account → Developer → API Keys**. API access needs a paid PayWhirl plan or an API unlock from PayWhirl. Your key and secret are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which subscriptions failed to renew this week, and which customers do they belong to?
- How much revenue did we book this month, and how many customers do we have?
- Pause the subscription of this customer while we fix their billing details.
- Show me the last five invoices for jane@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PayWhirl server only.

## Tools (22)

### Read only (13)

- `paywhirl_get_account`: Get account. Get the PayWhirl account that the API keys belong to: company, plan, currency, trial end and gateway. Good first call to confirm the connection.
- `paywhirl_get_stats`: Get account statistics. Get totals for the account: customers, invoices, and revenue today, this month and all time.
- `paywhirl_list_customers`: List customers. List customers, newest first by default. Filter with a keyword that matches first name, last name or email.
- `paywhirl_get_customer`: Get a customer. Get one customer by PayWhirl customer ID or by email address.
- `paywhirl_list_plans`: List plans. List subscription plans with price, billing interval, trial days and currency.
- `paywhirl_get_plan`: Get a plan. Get one plan by ID, including its billing amount, interval, setup fee and trial.
- `paywhirl_list_customer_subscriptions`: List a customer's subscriptions. List one customer's subscriptions, active by default. Use status 'all' to include canceled ones.
- `paywhirl_get_subscription`: Get a subscription. Get one subscription: status, plan, current billing period, trial and installments.
- `paywhirl_list_subscribers`: List subscribers. List subscriptions with the customer's name and email, the plan and the current period. Filter with a keyword.
- `paywhirl_list_invoices`: List invoices. List invoices. By default only upcoming ones: set all to true for past invoices too. Filter by customer, subscription or status such as Paid or Failed - Retrying.
- `paywhirl_get_invoice`: Get an invoice. Get one invoice: amount due, status, paid flag, attempts and the linked subscription and charge.
- `paywhirl_list_charges`: List charges. List payment charges, optionally for one customer. Shows amount, currency, gateway reference and description.
- `paywhirl_get_charge`: Get a charge. Get one charge by ID: amount, currency, status, gateway reference and description.

### Changes data (5)

- `paywhirl_create_customer`: Create a customer. Create a customer record. It does not charge anyone and does not start a subscription. The customer sets a password from the welcome email, so no password is sent here.
- `paywhirl_update_customer`: Update a customer. Change one customer's details. Send only the fields to change; the rest stay as they are. Does not change subscriptions or invoices.
- `paywhirl_pause_subscription`: Pause a subscription. Pause an active subscription. Billing stops until it is unpaused, and PayWhirl emails the customer. Pausing a paused subscription does nothing. Returns an error (HTTP 422) when there is no upcoming invoice to pause.
- `paywhirl_unpause_subscription`: Unpause a subscription. Resume a paused subscription so billing starts again, and later invoices charge the customer.
- `paywhirl_cancel_customer_subscription`: Cancel a subscription. Cancel one subscription by its ID. Billing for it stops. Other subscriptions of the customer are not changed. Find the ID with paywhirl\_list\_customer\_subscriptions.

### Your UsefulAPI plan (4)

- `paywhirl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `paywhirl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PayWhirl tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `paywhirl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PayWhirl (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `paywhirl_cancel_subscription`: Cancel the paid plan. Cancel every paid PayWhirl subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run paywhirl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PayWhirl in Claude or ChatGPT?

Find invoices of failed renewals. Review revenue and customer totals. Look up a customer's subscriptions and charges. Pause or resume a subscription. Create or update a customer record. See [what you can do](https://usefulapi.io/paywhirl/#uses) for the details.

### Is this an official PayWhirl product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PayWhirl. The server calls the PayWhirl API with your own PayWhirl access, so it sees only the data that your account can see.

### How do I connect PayWhirl to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PayWhirl by UsefulAPI** and the URL `https://paywhirl.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PayWhirl API key** and **PayWhirl API secret**. Then turn on **PayWhirl by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http paywhirl https://paywhirl.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/paywhirl/#connect).

### How do I connect PayWhirl to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PayWhirl by UsefulAPI** and the URL `https://paywhirl.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PayWhirl API key** and **PayWhirl API secret**. Then install **PayWhirl by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PayWhirl MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PayWhirl API key** and **PayWhirl API secret**. See [Before you connect](https://usefulapi.io/paywhirl/#setup) for where to find them.

### Do I put my PayWhirl key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PayWhirl API key** and **PayWhirl API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PayWhirl credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PayWhirl API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PayWhirl.

### Can the AI change my PayWhirl data?

Yes, if you approve it. 5 of the 18 PayWhirl tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`paywhirl_usage_status` is free). They do not change the limits of the PayWhirl API, which still apply. Each subscription covers this PayWhirl server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `paywhirl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `paywhirl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `paywhirl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PayWhirl tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `paywhirl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PayWhirl MCP server page](https://usefulapi.io/paywhirl/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
