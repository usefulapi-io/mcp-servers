# Loop MCP server

> Read subscriptions, orders and customers; pause or resume subscriptions, skip orders in Loop. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Loop).

- Server URL: https://loop-subscriptions.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/loop-subscriptions/

## Connect Loop to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Loop by UsefulAPI, URL https://loop-subscriptions.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Loop%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Floop-subscriptions.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http loop-subscriptions https://loop-subscriptions.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install loop-subscriptions@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Loop by UsefulAPI' https://loop-subscriptions.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add loop-subscriptions --url https://loop-subscriptions.usefulapi.io/mcp`, then `codex mcp login loop-subscriptions`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Loop by UsefulAPI, URL https://loop-subscriptions.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Loop by UsefulAPI, URL https://loop-subscriptions.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://loop-subscriptions.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Loop store API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Loop app → **Settings → API tokens and webhooks** → Generate New Token (Loop's PRO plan). Give the token only the scopes the tools need. The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which subscriptions failed their last payment this week?
- Show me the upcoming orders for the next 14 days.
- Pause the subscription of customer 6123 for one month.
- What is the activity history of subscription 12345?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Loop server only.

## Tools (22)

### Read only (13)

- `loopsubscriptions_get_subscription`: Get subscription. Read one subscription: status, billing, delivery, products and next order.
- `loopsubscriptions_list_subscriptions`: List subscriptions. List subscriptions for the store, with optional filters and cursor paging. This list has a small per-store pool (3 requests per 3 s); use filters.
- `loopsubscriptions_list_customer_subscriptions`: List subscriptions for a customer. List the subscriptions of one customer, by Shopify customer id, with an optional status filter.
- `loopsubscriptions_find_subscriptions_by_email`: Find subscriptions by email. List the subscriptions of the customer with this email address. Use it when the Shopify customer id is unknown.
- `loopsubscriptions_list_order_schedule`: List upcoming orders. List the scheduled future orders of one subscription.
- `loopsubscriptions_list_order_history`: List past orders of a subscription. List the orders already placed for one subscription.
- `loopsubscriptions_list_activity_logs`: List subscription activity. List the activity log (changes and events) of one subscription, with cursor paging.
- `loopsubscriptions_get_customer`: Get customer. Read one customer by Shopify customer id: their subscriptions and loyalty account.
- `loopsubscriptions_list_customers`: List customers. List customers with their subscription count, with an optional email filter and cursor paging. This list has a small per-store pool (1 request per s).
- `loopsubscriptions_list_scheduled_orders`: List scheduled orders. List the subscription orders due for billing in a date range (operations view: what ships next). This list has a small per-store pool (2 requests per 3 s).
- `loopsubscriptions_list_past_orders`: List past orders. List subscription orders for the store, filtered by Shopify creation, billing or update time, with cursor paging. This list has a small per-store pool (2 requests per 3 s).
- `loopsubscriptions_list_products`: List products. List the store products and whether each one has a subscription selling plan. This list has a small per-store pool (6 requests per s).
- `loopsubscriptions_list_selling_plan_groups`: List selling plan groups. List the subscription selling plan groups of the store (the billing and delivery plans offered).

### Changes data (5)

- `loopsubscriptions_pause_subscription`: Pause subscription. Pause a subscription: no billing and no deliveries until it resumes. Pass pause\_duration to pause for a fixed time; omit it to pause until resumed.
- `loopsubscriptions_resume_subscription`: Resume subscription. Resume a paused subscription on its original schedule. This restarts billing and deliveries.
- `loopsubscriptions_skip_next_order`: Skip next order. Skip the next scheduled order of a subscription; later orders stay scheduled. This changes what the customer is charged and shipped.
- `loopsubscriptions_reactivate_subscription`: Reactivate subscription. Reactivate a cancelled subscription on its original schedule. This restarts billing.
- `loopsubscriptions_update_note`: Update subscription note. Replace the internal note on a subscription. The customer does not see it.

### Your UsefulAPI plan (4)

- `loopsubscriptions_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `loopsubscriptions_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Loop tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `loopsubscriptions_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Loop (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `loopsubscriptions_cancel_subscription`: Cancel the paid plan. Cancel every paid Loop subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run loopsubscriptions\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Loop in Claude or ChatGPT?

Find subscriptions and their next order. Review upcoming and past orders. Find a customer's subscriptions by email. Read the activity log of a subscription. Pause or resume a subscription, or skip its next order. See [what you can do](https://usefulapi.io/loop-subscriptions/#uses) for the details.

### Is this an official Loop product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Loop. The server calls the Loop API with your own Loop access, so it sees only the data that your account can see.

### How do I connect Loop to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Loop by UsefulAPI** and the URL `https://loop-subscriptions.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Loop store API token**. Then turn on **Loop by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http loop-subscriptions https://loop-subscriptions.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/loop-subscriptions/#connect).

### How do I connect Loop to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Loop by UsefulAPI** and the URL `https://loop-subscriptions.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Loop store API token**. Then install **Loop by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Loop MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Loop store API token**. See [Before you connect](https://usefulapi.io/loop-subscriptions/#setup) for where to find it.

### Do I put my Loop key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Loop store API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Loop credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Loop API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Loop.

### Can the AI change my Loop data?

Yes, if you approve it. 5 of the 18 Loop tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`loopsubscriptions_usage_status` is free). They do not change the limits of the Loop API, which still apply. Each subscription covers this Loop server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `loopsubscriptions_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `loopsubscriptions_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `loopsubscriptions_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Loop tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `loopsubscriptions_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Loop MCP server page](https://usefulapi.io/loop-subscriptions/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
