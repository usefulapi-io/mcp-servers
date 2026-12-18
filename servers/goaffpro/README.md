# GoAffPro MCP server

> Read affiliates, orders, payouts and traffic; set affiliate status and add coupons in GoAffPro. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GoAffPro).

- Server URL: https://goaffpro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/goaffpro/

## Connect GoAffPro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GoAffPro by UsefulAPI, URL https://goaffpro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GoAffPro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgoaffpro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http goaffpro https://goaffpro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install goaffpro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GoAffPro by UsefulAPI' https://goaffpro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add goaffpro --url https://goaffpro.usefulapi.io/mcp`, then `codex mcp login goaffpro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GoAffPro by UsefulAPI, URL https://goaffpro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GoAffPro by UsefulAPI, URL https://goaffpro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://goaffpro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GoAffPro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the GoAffPro admin: **Settings → Advanced → API Keys → New API Key**. The key is used only to call the API for you and to derive a private account id.

## Example requests

- Which affiliates are waiting for approval in my GoAffPro program?
- Show the orders and commission of my top affiliate this month.
- How much do I owe each affiliate right now?
- List the payment requests that affiliates sent and are still open.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GoAffPro server only.

## Tools (19)

### Read only (13)

- `goaffpro_list_affiliates`: List affiliates. List the affiliates of the program with status, ref code, coupon, group and contact fields. GET /admin/affiliates. Answer: { affiliates: \[\] }.
- `goaffpro_search_affiliates`: Search affiliates. Search affiliates by a keyword in name, ref\_code, email or coupon. GET /admin/affiliates/search. Answer: a list of affiliates.
- `goaffpro_list_orders`: List orders. List orders that are tied to affiliates, with total, commission, status (approved or rejected) and the date. GET /admin/orders. Answer: { orders: \[\] }.
- `goaffpro_list_rewards`: List rewards. List rewards (bonuses) given to affiliates. GET /admin/rewards. Answer: { rewards: \[\] }.
- `goaffpro_list_payments`: List payments. List the payment history to affiliates (amount, method, date). GET /admin/payments. Answer: { payments: \[\] }.
- `goaffpro_list_payment_requests`: List payment requests. List payment requests that affiliates made from their dashboard. GET /admin/payments/requests. Answer: { PaymentRequests: \[\] }.
- `goaffpro_get_pending_payouts`: Get pending payouts. Show the amount due to each affiliate up to a date. GET /admin/payments/pending. Answer: { pending: \[{ affiliate\_id, amount }\], upto }.
- `goaffpro_list_transactions`: List transactions. List the transaction log (commission credits, payouts, balances) per affiliate. GET /admin/transactions. Answer: { transactions, count, limit, offset }.
- `goaffpro_list_traffic`: List affiliate traffic. List visits that affiliate links sent to the store (landing page, referrer, time). GET /admin/traffic. Answer: { traffic: \[\] }. Max limit 1000.
- `goaffpro_list_coupons`: List coupons. List the coupon codes that are assigned to affiliates. GET /admin/coupons. Answer: { coupons: \[\] }.
- `goaffpro_list_groups`: List affiliate groups. List affiliate groups and their commission settings. GET /admin/groups. Answer: { groups: \[\] }.
- `goaffpro_list_special_commissions`: List special commission rates. List the special commission rates set for products and collections. GET /admin/commissions. Answer: { commissions: \[\] }.
- `goaffpro_list_connections`: List affiliate-customer connections. List the links between affiliates and customers.

### Changes data (2)

- `goaffpro_set_affiliate_status`: Set affiliate status. WRITE: approve, reject or set to pending one affiliate. The affiliate may get an email from GoAffPro.
- `goaffpro_add_affiliate_coupon`: Add a coupon to an affiliate. WRITE: add a discount coupon code to one affiliate. This changes the store discounts. A repeat call can create a second coupon.

### Your UsefulAPI plan (4)

- `goaffpro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `goaffpro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GoAffPro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `goaffpro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GoAffPro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `goaffpro_cancel_subscription`: Cancel the paid plan. Cancel every paid GoAffPro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run goaffpro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GoAffPro in Claude or ChatGPT?

Review affiliates by status. Check affiliate sales and commission. Plan affiliate payouts. Review affiliate traffic and coupons. Set an affiliate's status. Add a coupon to an affiliate. See [what you can do](https://usefulapi.io/goaffpro/#uses) for the details.

### Is this an official GoAffPro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GoAffPro. The server calls the GoAffPro API with your own GoAffPro access, so it sees only the data that your account can see.

### How do I connect GoAffPro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GoAffPro by UsefulAPI** and the URL `https://goaffpro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GoAffPro API key**. Then turn on **GoAffPro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http goaffpro https://goaffpro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/goaffpro/#connect).

### How do I connect GoAffPro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GoAffPro by UsefulAPI** and the URL `https://goaffpro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GoAffPro API key**. Then install **GoAffPro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GoAffPro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GoAffPro API key**. See [Before you connect](https://usefulapi.io/goaffpro/#setup) for where to find it.

### Do I put my GoAffPro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GoAffPro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GoAffPro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GoAffPro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GoAffPro.

### Can the AI change my GoAffPro data?

Yes, if you approve it. 2 of the 15 GoAffPro tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`goaffpro_usage_status` is free). They do not change the limits of the GoAffPro API, which still apply. Each subscription covers this GoAffPro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `goaffpro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `goaffpro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `goaffpro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GoAffPro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `goaffpro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GoAffPro MCP server page](https://usefulapi.io/goaffpro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
