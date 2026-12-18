# Skio MCP server

> Read subscriptions, orders and customers; pause, resume, cancel or move next billing dates in Skio. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Skio).

- Server URL: https://skio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/skio/

## Connect Skio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Skio by UsefulAPI, URL https://skio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Skio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fskio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http skio https://skio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install skio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Skio by UsefulAPI' https://skio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add skio --url https://skio.usefulapi.io/mcp`, then `codex mcp login skio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Skio by UsefulAPI, URL https://skio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Skio by UsefulAPI, URL https://skio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://skio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Skio store API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Skio → **API & Integrations → API**. Generate a token there and copy it at once: Skio shows it only once. The token is used only to call the Skio API for your store and to derive a private account id; it is never shown to anyone.

## Example requests

- Which subscriptions are paused right now, and when do they restart?
- Show the next billing date and products for the subscription of jane@example.com.
- Skip the next order for this subscription and tell me the new billing date.
- How much loyalty credit does this customer have?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Skio server only.

## Tools (17)

### Read only (7)

- `skio_list_subscriptions`: List subscriptions. List subscriptions in the store, newest first, with status, next billing date, the customer and the product lines. Filter by status (for example ACTIVE or PAUSED) or by customer email. Skio GraphQL: Subscriptions.
- `skio_get_subscription`: Get a subscription. Get one subscription by its Skio ID: status, status context (for example a temporary pause), next billing date, cancellation date, the customer and the product lines. Skio GraphQL: SubscriptionByPk.
- `skio_list_orders`: List orders. List orders in the store, newest first, including checkout orders and recurring orders. Pass subscription\_id to see the orders of one subscription. Skio GraphQL: Orders.
- `skio_list_customers`: List customers. List customers of the store, newest first. Filter by email (case-insensitive). Skio GraphQL: StorefrontUsers.
- `skio_get_customer_credit_balance`: Get customer credit balance. Get the loyalty credit balance of one customer. Give at least one of email, the Shopify customer ID (platform\_id) or the Skio customer ID (storefront\_user\_id). Skio GraphQL: getCustomerCreditBalance.
- `skio_list_products`: List products. List products in the store, newest first, with title, slug and status. Skio GraphQL: Products.
- `skio_get_product`: Get a product. Get one product by its Skio ID, with its variants, prices and stock flags. Skio GraphQL: ProductByPk.

### Changes data (6)

- `skio_pause_subscription`: Pause a subscription. Pause an ACTIVE subscription. Without skip\_option the pause lasts until it is resumed. With skip\_option the pause is temporary and billing restarts after the given time. Stops billing while paused. Skio GraphQL: pauseSubscription.
- `skio_resume_subscription`: Resume a subscription. Resume a PAUSED subscription, or end a temporary pause (is\_temporary\_pause true). The subscription becomes ACTIVE again in Skio and on Shopify. Skio GraphQL: unpauseSubscription.
- `skio_skip_next_order`: Skip the next order. Move the next billing date of a subscription forward by one billing interval, or by skip\_option. Each call moves the date again, so do not repeat it by mistake. Skio GraphQL: skipSubscription.
- `skio_cancel_customer_subscription`: Cancel a subscription. Cancel a subscription in Skio and on Shopify and clear its next billing date. By default the customer gets the cancellation notice. permanently\_cancel true means it can never be reactivated. Skio GraphQL: cancelSubscription.
- `skio_reactivate_subscription`: Reactivate a subscription. Reactivate a cancelled subscription and set its next billing date. No order is placed. Give new\_billing\_date as an ISO date (at most 5 years ahead); omit it to keep the current date when that is still in the future, or to use today. Skio GraphQL: reactivateSubscription.
- `skio_update_subscription_note`: Update a subscription note. Replace the internal note of a subscription, in Skio and on Shopify. Send an empty note to clear it. The customer gets no notification. Skio GraphQL: updateSubscriptionNote.

### Your UsefulAPI plan (4)

- `skio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `skio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Skio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `skio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Skio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `skio_cancel_subscription`: Cancel the paid plan. Cancel every paid Skio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run skio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Skio in Claude or ChatGPT?

Find subscriptions by status or customer. Review orders and products. Look up a customer and loyalty credit. Pause or resume a subscription. Skip a billing date or update a note. Cancel or reactivate a subscription. See [what you can do](https://usefulapi.io/skio/#uses) for the details.

### Is this an official Skio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Skio. The server calls the Skio API with your own Skio access, so it sees only the data that your account can see.

### How do I connect Skio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Skio by UsefulAPI** and the URL `https://skio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Skio store API token**. Then turn on **Skio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http skio https://skio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/skio/#connect).

### How do I connect Skio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Skio by UsefulAPI** and the URL `https://skio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Skio store API token**. Then install **Skio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Skio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Skio store API token**. See [Before you connect](https://usefulapi.io/skio/#setup) for where to find it.

### Do I put my Skio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Skio store API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Skio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Skio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Skio.

### Can the AI change my Skio data?

Yes, if you approve it. 6 of the 13 Skio tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`skio_usage_status` is free). They do not change the limits of the Skio API, which still apply. Each subscription covers this Skio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `skio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `skio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `skio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Skio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `skio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Skio MCP server page](https://usefulapi.io/skio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
