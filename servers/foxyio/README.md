# Foxy.io MCP server

> Read Foxy transactions, subscriptions, customers, carts and coupons; update customers and subs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Foxy.io).

- Server URL: https://foxyio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/foxyio/

## Connect Foxy.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Foxy.io by UsefulAPI, URL https://foxyio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Foxy.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffoxyio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http foxyio https://foxyio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install foxyio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Foxy.io by UsefulAPI' https://foxyio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add foxyio --url https://foxyio.usefulapi.io/mcp`, then `codex mcp login foxyio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Foxy.io by UsefulAPI, URL https://foxyio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Foxy.io by UsefulAPI, URL https://foxyio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://foxyio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client Secret** and **Refresh Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Self-serve all three in Foxy Admin → **Integrations** → **"Get Token" / API** (the refresh token lasts ~10 years). Your credentials are used only to exchange for a short-lived access token and call the API on your behalf, and to derive a private account id; they are never shown to anyone.

## Example requests

- Show the 20 latest orders in my store and when each was placed.
- Which customers have an active subscription in my store?
- List the carts in my store with the customer details included.
- What discount codes are currently set up in my store, and what are their rules?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Foxy.io server only.

## Tools (18)

### Read only (12)

- `foxy_get_api_home`: Get API home. Get the Foxy hAPI home document — its \_links / rels (including fx:store for the authenticated default store). Useful for HAL discovery.
- `foxy_get_default_store`: Get default store. Resolve and return the authenticated user's default store (and its id) by fetching the API home and following the fx:store link. Use this to discover the store\_id the list tools accept. Foxy hAPI: GET / then GET fx:store.
- `foxy_get_store`: Get store. Get a single store resource by id, including its settings and \_links to sub-collections.
- `foxy_list_transactions`: List transactions. List a store's transactions (orders), newest first. Returns a HAL collection embedding fx:transactions.
- `foxy_get_transaction`: Get transaction. Get a single transaction by id, optionally zooming related resources (items, customer, payments, applied\_taxes…).
- `foxy_list_subscriptions`: List subscriptions. List a store's subscriptions (recurring orders). Returns a HAL collection embedding fx:subscriptions.
- `foxy_get_subscription`: Get subscription. Get a single subscription by id, optionally zooming related resources.
- `foxy_list_customers`: List customers. List a store's customers. Returns a HAL collection embedding fx:customers.
- `foxy_get_customer`: Get customer. Get a single customer by id, optionally zooming related resources (default\_billing\_address, subscriptions…).
- `foxy_list_carts`: List carts. List a store's carts (in-progress / abandoned checkouts). Returns a HAL collection embedding fx:carts.
- `foxy_list_coupons`: List coupons. List a store's coupons (discount codes and their rules). Returns a HAL collection embedding fx:coupons.
- `foxy_list_items`: List transaction items. List the line items of a transaction (the products purchased). Returns a HAL collection embedding fx:items.

### Changes data (2)

- `foxy_update_customer`: Update customer. UPDATES a customer's profile fields (first\_name, last\_name, email). This MODIFIES live store data. Foxy hAPI: PATCH /customers/{id}. Provide only the fields you want to change.
- `foxy_update_subscription`: Update subscription. UPDATES a subscription — reschedule its next run (next\_transaction\_date), change its frequency, or activate/pause it (is\_active). This MODIFIES live store data and affects future billing. Foxy hAPI: PATCH /subscriptions/{id}. Provide only the fields you want to change.

### Your UsefulAPI plan (4)

- `foxy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `foxy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Foxy.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `foxy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Foxy.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `foxy_cancel_subscription`: Cancel the paid plan. Cancel every paid Foxy.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run foxy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Foxy.io in Claude or ChatGPT?

Review the latest orders and what was bought. Find customers with active subscriptions. Look at carts that were not finished. Check the discount codes and their rules. Pause, move or fix a subscription or customer. See [what you can do](https://usefulapi.io/foxyio/#uses) for the details.

### Is this an official Foxy.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Foxy.io. The server calls the Foxy.io API with your own Foxy.io access, so it sees only the data that your account can see.

### How do I connect Foxy.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Foxy.io by UsefulAPI** and the URL `https://foxyio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID**, **Client Secret** and **Refresh Token**. Then turn on **Foxy.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http foxyio https://foxyio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/foxyio/#connect).

### How do I connect Foxy.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Foxy.io by UsefulAPI** and the URL `https://foxyio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID**, **Client Secret** and **Refresh Token**. Then install **Foxy.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Foxy.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID**, **Client Secret** and **Refresh Token**. See [Before you connect](https://usefulapi.io/foxyio/#setup) for where to find them.

### Do I put my Foxy.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client Secret** and **Refresh Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Foxy.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Foxy.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Foxy.io.

### Can the AI change my Foxy.io data?

Yes, if you approve it. 2 of the 14 Foxy.io tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`foxy_usage_status` is free). They do not change the limits of the Foxy.io API, which still apply. Each subscription covers this Foxy.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `foxy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `foxy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `foxy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Foxy.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `foxy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Foxy.io MCP server page](https://usefulapi.io/foxyio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
