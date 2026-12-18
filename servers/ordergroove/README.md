# Ordergroove MCP server

> Read subscriptions and orders; move next order dates or skip a subscription's items in Ordergroove. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ordergroove).

- Server URL: https://ordergroove.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ordergroove/

## Connect Ordergroove to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ordergroove by UsefulAPI, URL https://ordergroove.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ordergroove%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fordergroove.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ordergroove https://ordergroove.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ordergroove@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ordergroove by UsefulAPI' https://ordergroove.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ordergroove --url https://ordergroove.usefulapi.io/mcp`, then `codex mcp login ordergroove`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ordergroove by UsefulAPI, URL https://ordergroove.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ordergroove by UsefulAPI, URL https://ordergroove.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ordergroove.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ordergroove API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Copy the API key from **RC3** (the Ordergroove admin). Use a key of the environment you choose below. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which subscriptions have their next order in the next 7 days?
- Show me the orders that failed to place this week.
- Move the next order of subscription 12345 to 2026-12-15.
- Which products are autoship enabled, and what are their prices?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ordergroove server only.

## Tools (16)

### Read only (10)

- `ordergroove_list_customers`: List customers. List customers of the merchant, with status, contact fields and price code. Filter by created or updated time.
- `ordergroove_get_customer`: Get a customer. Get one customer by merchant user id, including contact fields, locale and price code.
- `ordergroove_list_subscriptions`: List subscriptions. List subscriptions for the merchant, or for one customer. Filter by status, product, or created and updated time. Listing across customers needs the key's Bulk Operations permission.
- `ordergroove_get_subscription`: Get a subscription. Get one subscription by id, with its status, frequency, next order date and linked items.
- `ordergroove_list_orders`: List orders. List subscription orders, filtered by status, subscription, customer, place date, or created and updated time.
- `ordergroove_get_order`: Get an order. Get one subscription order by id: totals, status, place date, payment and shipping address ids.
- `ordergroove_list_items`: List order items. List the items (lines) of subscription orders, filtered by order, subscription, offer, product, status or place date.
- `ordergroove_list_products`: List products. List the merchant's subscription products, filtered by name, product type or status.
- `ordergroove_get_product`: Get a product. Get one product by its merchant product id, with its type, price and autoship settings.
- `ordergroove_list_cancellation_reasons`: List cancellation reasons. List the cancel reason codes the merchant uses, optionally for one application.

### Changes data (2)

- `ordergroove_change_next_order_date`: Change next order date. Move the next order of one subscription to a new date. The date must be in the future. Setting the same date again changes nothing.
- `ordergroove_skip_subscription_order`: Skip a subscription order. Remove the items of one subscription from one upcoming order, and create the next order for those items. Other subscriptions' items on that order still ship.

### Your UsefulAPI plan (4)

- `ordergroove_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ordergroove_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ordergroove tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ordergroove_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ordergroove (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ordergroove_cancel_subscription`: Cancel the paid plan. Cancel every paid Ordergroove subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ordergroove\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ordergroove in Claude or ChatGPT?

Find subscriptions by status. Check orders that failed to place. Review subscription products and autoship. Look up a customer and cancel reasons. Move the next order date of a subscription. Skip one subscription on an upcoming order. See [what you can do](https://usefulapi.io/ordergroove/#uses) for the details.

### Is this an official Ordergroove product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ordergroove. The server calls the Ordergroove API with your own Ordergroove access, so it sees only the data that your account can see.

### How do I connect Ordergroove to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ordergroove by UsefulAPI** and the URL `https://ordergroove.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ordergroove API key** and **Environment**. Then turn on **Ordergroove by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ordergroove https://ordergroove.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ordergroove/#connect).

### How do I connect Ordergroove to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ordergroove by UsefulAPI** and the URL `https://ordergroove.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ordergroove API key** and **Environment**. Then install **Ordergroove by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ordergroove MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ordergroove API key** and **Environment**. See [Before you connect](https://usefulapi.io/ordergroove/#setup) for where to find them.

### Do I put my Ordergroove key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ordergroove API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ordergroove credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ordergroove API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ordergroove.

### Can the AI change my Ordergroove data?

Yes, if you approve it. 2 of the 12 Ordergroove tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ordergroove_usage_status` is free). They do not change the limits of the Ordergroove API, which still apply. Each subscription covers this Ordergroove server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ordergroove_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ordergroove_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ordergroove_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ordergroove tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ordergroove_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ordergroove MCP server page](https://usefulapi.io/ordergroove/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
