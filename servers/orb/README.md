# Orb MCP server

> Read Orb customers, subscriptions, invoices, usage and costs; create or update customers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Orb).

- Server URL: https://orb.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/orb/

## Connect Orb to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Orb by UsefulAPI, URL https://orb.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Orb%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Forb.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http orb https://orb.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install orb@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Orb by UsefulAPI' https://orb.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add orb --url https://orb.usefulapi.io/mcp`, then `codex mcp login orb`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Orb by UsefulAPI, URL https://orb.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Orb by UsefulAPI, URL https://orb.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://orb.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Orb API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Orb web app → **Settings → Developers → API keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show usage for subscription ID sub-1042 over the last 30 days.
- List all unpaid invoices and which customers they belong to.
- Preview the next invoice for subscription ID sub-1042.
- Create a new customer called Northwind Traders with the email billing@northwind.example.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Orb server only.

## Tools (30)

### Read only (24)

- `orb_ping`: Ping / auth check. Health and auth check — verifies the API key works.
- `orb_list_customers`: List customers. List customers in the Orb account.
- `orb_get_customer`: Get customer. Fetch a single customer by Orb customer id.
- `orb_get_customer_by_external_id`: Get customer by external id. Fetch a single customer by your external customer id.
- `orb_get_customer_costs`: Get customer costs. Get costs incurred by a customer over a timeframe.
- `orb_get_customer_credits`: Get customer credit balances. Get a customer's credit balances by currency.
- `orb_get_customer_credits_ledger`: Get customer credit ledger. Get the append-only credit ledger for a customer.
- `orb_list_plans`: List plans. List plans configured in the Orb account.
- `orb_get_plan`: Get plan. Fetch a single plan by id.
- `orb_list_subscriptions`: List subscriptions. List subscriptions, optionally filtered by customer or status.
- `orb_get_subscription`: Get subscription. Fetch a single subscription by id.
- `orb_get_subscription_costs`: Get subscription costs. Get costs for a subscription over a timeframe.
- `orb_get_subscription_usage`: Get subscription usage. Get metered usage for a subscription over a timeframe.
- `orb_get_subscription_schedule`: Get subscription schedule. Get the plan-change schedule for a subscription.
- `orb_list_invoices`: List invoices. List invoices, optionally filtered by customer, subscription, or status.
- `orb_get_invoice`: Get invoice. Fetch a single invoice by id.
- `orb_get_upcoming_invoice`: Get upcoming invoice. Preview the upcoming (draft) invoice for a subscription.
- `orb_list_items`: List items. List items (the things you bill for).
- `orb_get_item`: Get item. Fetch a single item by id.
- `orb_list_prices`: List prices. List prices configured in the Orb account.
- `orb_get_price`: Get price. Fetch a single price by id.
- `orb_list_metrics`: List billable metrics. List billable metrics configured in the Orb account.
- `orb_list_coupons`: List coupons. List coupons in the Orb account.
- `orb_list_alerts`: List alerts. List usage/spend alerts, optionally filtered by customer or subscription.

### Changes data (2)

- `orb_create_customer`: Create customer. Creates a new customer in Orb (additive). Requires name and a valid email.
- `orb_update_customer`: Update customer. Updates an existing customer's details (reversible). Only provided fields are changed.

### Your UsefulAPI plan (4)

- `orb_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `orb_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Orb tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `orb_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Orb (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `orb_cancel_subscription`: Cancel the paid plan. Cancel every paid Orb subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run orb\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Orb in Claude or ChatGPT?

Check the metered usage of a subscription. Find unpaid invoices and their customers. Preview the next invoice of a subscription. See the costs of a customer or subscription. Check a customer's credit balance and ledger. Create a customer or update their details. See [what you can do](https://usefulapi.io/orb/#uses) for the details.

### Is this an official Orb product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Orb. The server calls the Orb API with your own Orb access, so it sees only the data that your account can see.

### How do I connect Orb to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Orb by UsefulAPI** and the URL `https://orb.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Orb API key**. Then turn on **Orb by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http orb https://orb.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/orb/#connect).

### How do I connect Orb to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Orb by UsefulAPI** and the URL `https://orb.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Orb API key**. Then install **Orb by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Orb MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Orb API key**. See [Before you connect](https://usefulapi.io/orb/#setup) for where to find it.

### Do I put my Orb key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Orb API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Orb credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Orb API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Orb.

### Can the AI change my Orb data?

Yes, if you approve it. 2 of the 26 Orb tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`orb_usage_status` is free). They do not change the limits of the Orb API, which still apply. Each subscription covers this Orb server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `orb_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `orb_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `orb_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Orb tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `orb_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Orb MCP server page](https://usefulapi.io/orb/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
