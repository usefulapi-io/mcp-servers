# Sell.app MCP server

> Read products, orders, disputes, license keys, coupons and store settings in Sell.app. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sell.app).

- Server URL: https://sell-app.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sell-app/

## Connect Sell.app to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sell.app by UsefulAPI, URL https://sell-app.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sell.app%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsell-app.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sell-app https://sell-app.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sell-app@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sell.app by UsefulAPI' https://sell-app.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sell-app --url https://sell-app.usefulapi.io/mcp`, then `codex mcp login sell-app`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sell.app by UsefulAPI, URL https://sell-app.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sell.app by UsefulAPI, URL https://sell-app.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sell-app.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sell.app secret API key** and **Store slug (from your storefront URL)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Sell.app → **API keys** with the **Products** ability (plus Orders, Coupons or Store if you want those tools). The store slug is the first part of your storefront URL, for example **my-store** in my-store.sell.app. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which of our products had the most sales this month?
- Show me the orders from the last page of results and their totals.
- Find the license key that customer@example.com bought and check its status.
- How much has the SUMMER25 coupon been used?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sell.app server only.

## Tools (15)

### Read only (11)

- `sellapp_list_products`: List products. List the store's products, 15 per page. Filter by visibility, drafts or whether a product has sales.
- `sellapp_get_product`: Get a product. Get one product by its numeric ID.
- `sellapp_list_orders`: List orders. List the store's orders, 15 per page. Results include customer and payment summaries without sensitive data.
- `sellapp_get_order`: Get an order. Get one order by its numeric ID, with totals in minor units, status timeline and line-item summaries.
- `sellapp_list_disputes`: List disputes. List the store's payment disputes (chargebacks), most recent first, 50 per page.
- `sellapp_list_license_keys`: List license keys. List license keys issued by the store, 15 per page. Filter by key text, customer email, product or order.
- `sellapp_get_license_key`: Get a license key. Get one license key by its numeric ID.
- `sellapp_list_coupons`: List coupons. List the store's coupon codes, 15 per page.
- `sellapp_get_coupon_usage`: Get coupon usage. Get the usage record of one coupon by its numeric ID.
- `sellapp_get_store_settings`: Get store settings. Get the store configuration and status flags. Secret analytics credentials appear only as configured yes/no values.
- `sellapp_get_permissions`: Get key permissions. Show which abilities and store permissions the API key has for this store.

### Your UsefulAPI plan (4)

- `sellapp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sellapp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sell.app tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sellapp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sell.app (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sellapp_cancel_subscription`: Cancel the paid plan. Cancel every paid Sell.app subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sellapp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sell.app in Claude or ChatGPT?

Find the license key a customer bought. Review recent orders and their totals. Check which products sell best. Track coupon use and payment disputes. Check store settings and key permissions. See [what you can do](https://usefulapi.io/sell-app/#uses) for the details.

### Is this an official Sell.app product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sell.app. The server calls the Sell.app API with your own Sell.app access, so it sees only the data that your account can see.

### How do I connect Sell.app to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sell.app by UsefulAPI** and the URL `https://sell-app.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sell.app secret API key** and **Store slug (from your storefront URL)**. Then turn on **Sell.app by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sell-app https://sell-app.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sell-app/#connect).

### How do I connect Sell.app to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sell.app by UsefulAPI** and the URL `https://sell-app.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sell.app secret API key** and **Store slug (from your storefront URL)**. Then install **Sell.app by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sell.app MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sell.app secret API key** and **Store slug (from your storefront URL)**. See [Before you connect](https://usefulapi.io/sell-app/#setup) for where to find them.

### Do I put my Sell.app key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sell.app secret API key** and **Store slug (from your storefront URL)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sell.app credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sell.app API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sell.app.

### Can the AI change my Sell.app data?

All 11 Sell.app tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sellapp_usage_status` is free). They do not change the limits of the Sell.app API, which still apply. Each subscription covers this Sell.app server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sellapp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sellapp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sellapp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sell.app tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sellapp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sell.app MCP server page](https://usefulapi.io/sell-app/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
