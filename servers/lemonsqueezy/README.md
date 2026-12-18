# Lemon Squeezy MCP server

> Stores, products, orders, subscriptions, license keys. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lemon Squeezy).

- Server URL: https://lemonsqueezy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lemonsqueezy/

## Connect Lemon Squeezy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lemon Squeezy by UsefulAPI, URL https://lemonsqueezy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lemon%20Squeezy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flemonsqueezy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lemonsqueezy https://lemonsqueezy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lemonsqueezy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lemon Squeezy by UsefulAPI' https://lemonsqueezy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lemonsqueezy --url https://lemonsqueezy.usefulapi.io/mcp`, then `codex mcp login lemonsqueezy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lemon Squeezy by UsefulAPI, URL https://lemonsqueezy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lemon Squeezy by UsefulAPI, URL https://lemonsqueezy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lemonsqueezy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lemon Squeezy API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Lemon Squeezy → **Settings → API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many orders are recorded for my store in total?
- Which subscriptions are currently active, and which are cancelled?
- Show me all orders from jane@acme.example.
- Which license keys have been issued for my main product?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Lemon Squeezy server only.

## Tools (26)

### Read only (16)

- `lemonsqueezy_get_user`: Get authenticated user. Get the currently authenticated user/account behind the API key. Good first call to confirm auth.
- `lemonsqueezy_list_stores`: List stores. List all stores in the account.
- `lemonsqueezy_get_store`: Get a store. Get a single store by id.
- `lemonsqueezy_list_products`: List products. List products, optionally filtered to one store. API: GET /products (filter\[store\_id\]).
- `lemonsqueezy_list_variants`: List variants. List variants (price/plan tiers), optionally filtered to one product. API: GET /variants (filter\[product\_id\]).
- `lemonsqueezy_list_prices`: List prices. List price models, optionally filtered to one variant. API: GET /prices (filter\[variant\_id\]).
- `lemonsqueezy_list_customers`: List customers. List customers, optionally filtered by store and/or email. API: GET /customers (filter\[store\_id\], filter\[email\]).
- `lemonsqueezy_get_customer`: Get a customer. Get a single customer by id.
- `lemonsqueezy_list_orders`: List orders. List orders, optionally filtered by store and/or buyer email. API: GET /orders (filter\[store\_id\], filter\[user\_email\]).
- `lemonsqueezy_get_order`: Get an order. Get a single order by id.
- `lemonsqueezy_subscription_report`: Subscription and MRR report. MRR, ARR and subscription health per product or variant, computed here in ONE call: paying subscriptions (active and past\_due) and their MRR (each price made monthly for its quantity), average MRR per subscription, past\_due and unpaid with the MRR at risk, trials and their MRR if they convert, paused, cancelled subscriptions still in their grace period and the MRR that ends with them, plus subscriptions created and expired in \[from, to\]. Tiered and usage-based prices have no fixed amount: counted in mrr\_unknown. Money in the store currency, one currency per report; test-mode subscriptions are left out. Products with the most MRR first. Reads at most 5,000 subscriptions and 5,000 prices; complete is false when there were more. API: GET /stores, GET /subscriptions, GET /prices. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `lemonsqueezy_list_subscriptions`: List subscriptions. List subscriptions with rich filtering by store, status, product, variant, customer, or buyer email. API: GET /subscriptions (filter\[store\_id\], filter\[status\], filter\[product\_id\], filter\[variant\_id\], filter\[customer\_id\], filter\[user\_email\]).
- `lemonsqueezy_get_subscription`: Get a subscription. Get a single subscription by id.
- `lemonsqueezy_list_subscription_invoices`: List subscription invoices. List subscription invoices, optionally filtered by store, status, or refunded flag. API: GET /subscription-invoices (filter\[store\_id\], filter\[status\], filter\[refunded\]).
- `lemonsqueezy_list_license_keys`: List license keys. List license keys, optionally filtered by store, order, or product. API: GET /license-keys (filter\[store\_id\], filter\[order\_id\], filter\[product\_id\]).
- `lemonsqueezy_list_discounts`: List discounts. List discounts, optionally filtered to one store. API: GET /discounts (filter\[store\_id\]).

### Changes data (6)

- `lemonsqueezy_create_checkout`: Create checkout. WRITE: Create a hosted checkout / payment link for a store + variant. Returns the created checkout including its `url` (the shareable payment link).
- `lemonsqueezy_update_subscription`: Update subscription. WRITE: Modify a LIVE subscription — change plan/tier (variant\_id), cancel, pause/unpause, or set the billing anchor. This affects a real customer's billing.
- `lemonsqueezy_cancel_customer_subscription`: Cancel subscription. WRITE: Cancel a LIVE subscription. It remains active until the end of the current billing period, then moves to `cancelled`. This affects a real customer.
- `lemonsqueezy_refund_order`: Refund an order. WRITE: Refund an order in full or in part, so money goes back to the buyer. Without confirm=true it only returns a preview (total, amount already refunded, amount still refundable) and refunds nothing. Ask the user before confirm=true. A fully refunded order is refused. API: GET /orders/{id}, then POST /orders/{id}/refund.
- `lemonsqueezy_activate_license_key`: Activate a license key. WRITE: Activate a license key on a new instance (one machine or install). Each confirmed call creates a new instance and uses one activation slot of the key. Without confirm=true it only returns a preview (key status, activation count and limit) and changes nothing. Ask the user before confirm=true, and only when the preview's can\_proceed is true. License API: POST /licenses/validate, then POST /licenses/activate.
- `lemonsqueezy_deactivate_license_key`: Deactivate a license key instance. WRITE: Deactivate one instance of a license key, which frees its activation slot. The software on that instance loses its activation. Without confirm=true it only returns a preview of the instance and changes nothing. Ask the user before confirm=true, and only when the preview's can\_proceed is true. License API: POST /licenses/validate, then POST /licenses/deactivate.

### Your UsefulAPI plan (4)

- `lemonsqueezy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lemonsqueezy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lemon Squeezy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lemonsqueezy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lemon Squeezy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lemonsqueezy_cancel_subscription`: Cancel the paid plan. Cancel every paid Lemon Squeezy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lemonsqueezy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lemon Squeezy in Claude or ChatGPT?

Find all orders from one buyer. Review active and cancelled subscriptions. Check subscription invoices by status or refund. Find the license keys of an order or product. Create a payment link for a product variant. Change, pause or cancel a subscription. See [what you can do](https://usefulapi.io/lemonsqueezy/#uses) for the details.

### Is this an official Lemon Squeezy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lemon Squeezy. The server calls the Lemon Squeezy API with your own Lemon Squeezy access, so it sees only the data that your account can see.

### How do I connect Lemon Squeezy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lemon Squeezy by UsefulAPI** and the URL `https://lemonsqueezy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lemon Squeezy API key**. Then turn on **Lemon Squeezy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lemonsqueezy https://lemonsqueezy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lemonsqueezy/#connect).

### How do I connect Lemon Squeezy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lemon Squeezy by UsefulAPI** and the URL `https://lemonsqueezy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lemon Squeezy API key**. Then install **Lemon Squeezy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lemon Squeezy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lemon Squeezy API key**. See [Before you connect](https://usefulapi.io/lemonsqueezy/#setup) for where to find it.

### Do I put my Lemon Squeezy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lemon Squeezy API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lemon Squeezy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lemon Squeezy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lemon Squeezy.

### Can the AI change my Lemon Squeezy data?

Yes, if you approve it. 6 of the 22 Lemon Squeezy tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lemonsqueezy_usage_status` is free). They do not change the limits of the Lemon Squeezy API, which still apply. Each subscription covers this Lemon Squeezy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lemonsqueezy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lemonsqueezy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lemonsqueezy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lemon Squeezy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lemonsqueezy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lemon Squeezy MCP server page](https://usefulapi.io/lemonsqueezy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
