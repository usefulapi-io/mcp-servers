# Joy Subscriptions MCP server

> Read subscriptions, failed payments and churn; pause, resume or skip orders in Joy Subscriptions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Joy Subscriptions).

- Server URL: https://joy-subscriptions.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/joy-subscriptions/

## Connect Joy Subscriptions to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Joy Subscriptions by UsefulAPI, URL https://joy-subscriptions.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Joy%20Subscriptions%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjoy-subscriptions.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http joy-subscriptions https://joy-subscriptions.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install joy-subscriptions@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Joy Subscriptions by UsefulAPI' https://joy-subscriptions.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add joy-subscriptions --url https://joy-subscriptions.usefulapi.io/mcp`, then `codex mcp login joy-subscriptions`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Joy Subscriptions by UsefulAPI, URL https://joy-subscriptions.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Joy Subscriptions by UsefulAPI, URL https://joy-subscriptions.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://joy-subscriptions.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Joy MCP API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Joy → **Settings → MCP, API and webhooks → MCP**: choose **Other**, then **API key**. Keys start with **joymcp_**. Joy requires its Starter plan or higher for MCP access.

## Example requests

- Which subscribers have a failed payment, and how much revenue is at risk?
- How did subscription revenue and churn change last month?
- Pause the subscription of a customer who asked for a break.
- Skip the next order for a subscriber.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Joy Subscriptions server only.

## Tools (22)

### Read only (15)

- `joysubscriptions_search_subscriptions`: Search subscriptions. Find subscriptions by customer name or email and status. Joy tool "search\_subscriptions". Key needs scope subscriptions.read.
- `joysubscriptions_get_subscription_details`: Get subscription details. Full details of one subscription: status, plan, frequency, next billing, products, discount, payment. Joy tool "get\_subscription\_details". Key needs scope subscriptions.read.
- `joysubscriptions_get_customer_subscriptions`: Get customer subscriptions. All subscriptions of one customer, newest first. Joy tool "get\_customer\_subscriptions". Key needs scope subscriptions.read.
- `joysubscriptions_list_plans`: List plans. Subscription plans and the products that have a subscription option. Joy tool "list\_plans". Key needs scope plans.read.
- `joysubscriptions_get_subscriber`: Get subscriber. One subscriber's profile and lifetime stats. Joy tool "get\_subscriber". Key needs scope subscribers.read.
- `joysubscriptions_get_upcoming_orders`: Get upcoming orders. Upcoming orders that are not billed yet, soonest first. Joy tool "get\_upcoming\_orders". Key needs scope orders.read.
- `joysubscriptions_list_recurring_orders`: List recurring orders. Recurring orders already billed, newest first. Joy tool "list\_recurring\_orders". Key needs scope orders.read.
- `joysubscriptions_get_failed_payments`: Get failed payments. Orders waiting for a billing retry and subscribers with an invalid payment method. Joy tool "get\_failed\_payments". Key needs scope orders.read.
- `joysubscriptions_get_dunning`: Get dunning. Payment recovery overview: pending retries and invalid payment methods. Joy tool "get\_dunning". Key needs scope orders.read.
- `joysubscriptions_get_analytics_performance`: Get analytics performance. Revenue, orders, AOV and recurring rate for a date range. Joy tool "get\_analytics\_performance". Key needs scope analytics.read.
- `joysubscriptions_get_churn`: Get churn. Churn rate, breakdown, churned MRR and daily trend. Joy tool "get\_churn". Key needs scope analytics.read.
- `joysubscriptions_get_retention_cohorts`: Get retention cohorts. Retention by signup month. Joy tool "get\_retention\_cohorts". Key needs scope analytics.read.
- `joysubscriptions_list_product_bundles`: List product bundles. Product bundles, newest first. Joy tool "list\_product\_bundles". Key needs scope perks.read.
- `joysubscriptions_list_subscription_boxes`: List subscription boxes. Subscription boxes with a summary of each. Joy tool "list\_subscription\_boxes". Key needs scope perks.read.
- `joysubscriptions_get_settings`: Get settings. App settings and the widget configuration. Joy tool "get\_settings". Key needs scope settings.read.

### Changes data (3)

- `joysubscriptions_pause_subscription`: Pause subscription. Pause an active subscription. Joy tool "pause\_subscription". Changes the live shop. Key needs scope subscriptions.actions.
- `joysubscriptions_resume_subscription`: Resume subscription. Resume a paused subscription. Joy tool "resume\_subscription". Changes the live shop. Key needs scope subscriptions.actions.
- `joysubscriptions_skip_next_order`: Skip next order. Skip the next scheduled order. Joy tool "skip\_next\_order". Changes the live shop. Key needs scope subscriptions.actions.

### Your UsefulAPI plan (4)

- `joysubscriptions_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `joysubscriptions_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Joy Subscriptions tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `joysubscriptions_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Joy Subscriptions (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `joysubscriptions_cancel_subscription`: Cancel the paid plan. Cancel every paid Joy Subscriptions subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run joysubscriptions\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Joy Subscriptions in Claude or ChatGPT?

Find subscribers with failed payments. Review subscription revenue and churn. Look up a subscriber and their subscriptions. Plan the upcoming orders. Pause, resume or skip a subscriber's order. See [what you can do](https://usefulapi.io/joy-subscriptions/#uses) for the details.

### Is this an official Joy Subscriptions product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Joy Subscriptions. The server calls the Joy Subscriptions API with your own Joy Subscriptions access, so it sees only the data that your account can see.

### How do I connect Joy Subscriptions to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Joy Subscriptions by UsefulAPI** and the URL `https://joy-subscriptions.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Joy MCP API key**. Then turn on **Joy Subscriptions by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http joy-subscriptions https://joy-subscriptions.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/joy-subscriptions/#connect).

### How do I connect Joy Subscriptions to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Joy Subscriptions by UsefulAPI** and the URL `https://joy-subscriptions.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Joy MCP API key**. Then install **Joy Subscriptions by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Joy Subscriptions MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Joy MCP API key**. See [Before you connect](https://usefulapi.io/joy-subscriptions/#setup) for where to find it.

### Do I put my Joy Subscriptions key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Joy MCP API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Joy Subscriptions credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Joy Subscriptions API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Joy Subscriptions.

### Can the AI change my Joy Subscriptions data?

Yes, if you approve it. 3 of the 18 Joy Subscriptions tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`joysubscriptions_usage_status` is free). They do not change the limits of the Joy Subscriptions API, which still apply. Each subscription covers this Joy Subscriptions server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `joysubscriptions_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `joysubscriptions_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `joysubscriptions_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Joy Subscriptions tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `joysubscriptions_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Joy Subscriptions MCP server page](https://usefulapi.io/joy-subscriptions/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
