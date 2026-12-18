# Stamped MCP server

> Read Stamped Loyalty 2.0 customers, products, orders, rewards and activity. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Stamped).

- Server URL: https://stamped.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/stamped/

## Connect Stamped to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Stamped by UsefulAPI, URL https://stamped.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Stamped%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstamped.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http stamped https://stamped.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install stamped@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Stamped by UsefulAPI' https://stamped.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add stamped --url https://stamped.usefulapi.io/mcp`, then `codex mcp login stamped`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Stamped by UsefulAPI, URL https://stamped.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Stamped by UsefulAPI, URL https://stamped.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://stamped.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store hash (shop id)** and **Private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use an **API-enabled Loyalty 2.0 subscription**. In Stamped open **Settings → Loyalty Integrations → API Keys**, copy the numeric Shop ID/Store Hash, and create a dedicated private key with **+ Add API Key**. This initial release has 11 read-only tools; legacy V2 review tools are unavailable. Requested customer contacts, addresses, orders and loyalty information pass to your chosen AI client and its LLM provider; API keys are not sent to the LLM. Coupon codes are masked. No review publishing, shopper replies, points adjustments, redemptions or other business writes are exposed. Requests are never automatically retried. Revoke the dedicated key in Stamped to stop access; the shop ID supplies the usage/billing identity. Vendor API access and subscription charges are separate.

## Example requests

- Which customers have the highest loyalty points balances?
- Find the Stamped order linked to platform order ORD-9.
- Show the latest earned or redeemed rewards with coupon codes masked.
- List products tagged as summer.

## Pricing

- Free: $0 per Stamped shop, 50 tool calls / month
- Pro: $15/mo · $150/yr per Stamped shop, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Stamped shop, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Stamped shop, 1,000,000 tool calls / month

Each paid plan covers this Stamped server only.

## Tools (15)

### Read only (11)

- `stamped_list_customers`: List customers. Filter and list customer records (email, name, tags, addresses, loyalty activity summary such as points and VIP tier). All filters are optional. V3 API: only for shops on the Stamped Loyalty 2.0 dashboard.
- `stamped_get_customer`: Get customer. One customer record by Stamped customer id (customerId from stamped\_list\_customers). V3 API.
- `stamped_lookup_customer`: Look up customer. Find one customer by email or by a platform id (give exactly one). V3 API.
- `stamped_list_products`: List products. Filter and list the product catalog Stamped holds (title, vendor, type, handle, status, tags). All filters are optional. V3 API.
- `stamped_get_product`: Get product. One product by Stamped product id (productId from stamped\_list\_products). V3 API.
- `stamped_lookup_product`: Look up product. Find one product by a platform id (give exactly one). V3 API.
- `stamped_list_orders`: List orders. List order records Stamped holds (customer id, currency, line items and cart states, discounts applied, dates). Paged; Stamped documents no filters for this list, use stamped\_lookup\_order for one order. V3 API.
- `stamped_get_order`: Get order. One order by Stamped order id (orderId from stamped\_list\_orders). V3 API.
- `stamped_lookup_order`: Look up order. Find one order by a platform order id (give exactly one). V3 API.
- `stamped_list_loyalty_rewards`: List loyalty rewards. Loyalty program report: the rewards customers earned or redeemed (title, type, value, status, expiry, customer id, and the coupon code MASKED: only the last 4 characters are shown, codes shorter than 10 characters are fully hidden, and coupon\_code\_masked is true in the reply). Read-only audit view; nothing is redeemed or voided. V3 API (Loyalty 2.0).
- `stamped_list_loyalty_activities`: List loyalty activities. Loyalty program report: the points ledger of activities (rule, points credited/debited, event, order id and order breakdown, customer id). Read-only audit view; no points are changed. V3 API (Loyalty 2.0).

### Your UsefulAPI plan (4)

- `stamped_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `stamped_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Stamped tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `stamped_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Stamped (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `stamped_cancel_subscription`: Cancel the paid plan. Cancel every paid Stamped subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run stamped\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Stamped in Claude or ChatGPT?

Find a loyalty customer. Review catalog records. Locate a platform order. Audit loyalty activity. See [what you can do](https://usefulapi.io/stamped/#uses) for the details.

### Is this an official Stamped product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Stamped. The server calls the Stamped API with your own Stamped access, so it sees only the data that your account can see.

### How do I connect Stamped to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Stamped by UsefulAPI** and the URL `https://stamped.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store hash (shop id)** and **Private API key**. Then turn on **Stamped by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http stamped https://stamped.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/stamped/#connect).

### How do I connect Stamped to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Stamped by UsefulAPI** and the URL `https://stamped.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store hash (shop id)** and **Private API key**. Then install **Stamped by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Stamped MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store hash (shop id)** and **Private API key**. See [Before you connect](https://usefulapi.io/stamped/#setup) for where to find them.

### Do I put my Stamped key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store hash (shop id)** and **Private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Stamped credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Stamped API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Stamped.

### Can the AI change my Stamped data?

All 11 Stamped tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`stamped_usage_status` is free). They do not change the limits of the Stamped API, which still apply. Each subscription covers this Stamped server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `stamped_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `stamped_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `stamped_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Stamped tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `stamped_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Stamped MCP server page](https://usefulapi.io/stamped/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
