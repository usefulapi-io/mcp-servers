# Joy Loyalty MCP server

> Read customers, points, rewards, VIP tiers and referrals; award or deduct points in Joy Loyalty. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Joy Loyalty).

- Server URL: https://joy-loyalty.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/joy-loyalty/

## Connect Joy Loyalty to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Joy Loyalty by UsefulAPI, URL https://joy-loyalty.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Joy%20Loyalty%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjoy-loyalty.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http joy-loyalty https://joy-loyalty.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install joy-loyalty@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Joy Loyalty by UsefulAPI' https://joy-loyalty.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add joy-loyalty --url https://joy-loyalty.usefulapi.io/mcp`, then `codex mcp login joy-loyalty`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Joy Loyalty by UsefulAPI, URL https://joy-loyalty.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Joy Loyalty by UsefulAPI, URL https://joy-loyalty.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://joy-loyalty.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Joy App Key** and **Joy Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Joy → **Settings → Developers → Manage keys**. A read-only key (starts with `ro_`) works for reads; writes need the full secret key. Your keys are used only to call the Joy API for your shop.

## Example requests

- How many loyalty points does customer 8720295559390 have, and what tier are they in?
- List the customers who joined a VIP tier this month.
- Show the last 20 points transactions and the reason for each.
- Which referral rewards did we pay out this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Joy Loyalty server only.

## Tools (24)

### Read only (17)

- `joyloyalty_whoami`: Get shop info. Return safe information about the connected Shopify shop (name, plan, currency, timezone). A good first call.
- `joyloyalty_get_shop_settings`: Get shop settings. Return the loyalty shop settings (program switches and widget options).
- `joyloyalty_list_customers`: List customers. List loyalty customers with points, tier and order counts. Paginate with after/before.
- `joyloyalty_get_customer`: Get customer. Get one loyalty customer by Joy customer id: points, tier and activity.
- `joyloyalty_get_customer_by_shopify_id`: Get customer by Shopify id. Get one loyalty customer by their Shopify customer id.
- `joyloyalty_get_customer_points_earned`: Get customer earned points. Return the points one customer has earned in total.
- `joyloyalty_list_transactions`: List points transactions. List points transactions (earn, spend, manual adjustments) newest first by default. Paginate with after/before.
- `joyloyalty_get_transaction`: Get points transaction. Get one points transaction by id.
- `joyloyalty_list_earning_programs`: List earning programs. List earning programs (how customers earn points), with status and rules.
- `joyloyalty_get_program`: Get program. Get one earning or redemption program by id.
- `joyloyalty_list_redemption_programs`: List redemption programs. List redemption programs (how customers spend points on rewards).
- `joyloyalty_list_rewards`: List rewards. List customer rewards and their coupon codes, with status. Paginate with after/before.
- `joyloyalty_get_reward`: Get reward. Get one customer reward (coupon) by id.
- `joyloyalty_list_tiers`: List VIP tiers. List VIP tiers with point targets and member counts.
- `joyloyalty_get_tier`: Get VIP tier. Get one VIP tier by id, with its rewards.
- `joyloyalty_get_referral_analytics`: Get referral analytics. Return referral program totals for the shop.
- `joyloyalty_get_customer_referral_summary`: Get customer referral summary. Return one customer's referral totals (referrals made and rewards earned).

### Changes data (3)

- `joyloyalty_award_points`: Award points. WRITE: add points to a customer's balance (manual award). Changes live loyalty data and is not safe to repeat.
- `joyloyalty_deduct_points`: Deduct points. WRITE: remove points from a customer's balance. Changes live loyalty data and is not safe to repeat.
- `joyloyalty_refund_coupon`: Refund coupon. WRITE: refund a redeemed reward coupon so the customer gets their points back. Changes live loyalty data.

### Your UsefulAPI plan (4)

- `joyloyalty_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `joyloyalty_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Joy Loyalty tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `joyloyalty_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Joy Loyalty (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `joyloyalty_cancel_subscription`: Cancel the paid plan. Cancel every paid Joy Loyalty subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run joyloyalty\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Joy Loyalty in Claude or ChatGPT?

Check a customer's points and tier. Review points transactions. Review VIP tiers and referral totals. Award or deduct loyalty points. Refund a redeemed reward coupon. See [what you can do](https://usefulapi.io/joy-loyalty/#uses) for the details.

### Is this an official Joy Loyalty product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Joy Loyalty. The server calls the Joy Loyalty API with your own Joy Loyalty access, so it sees only the data that your account can see.

### How do I connect Joy Loyalty to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Joy Loyalty by UsefulAPI** and the URL `https://joy-loyalty.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Joy App Key** and **Joy Secret Key**. Then turn on **Joy Loyalty by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http joy-loyalty https://joy-loyalty.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/joy-loyalty/#connect).

### How do I connect Joy Loyalty to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Joy Loyalty by UsefulAPI** and the URL `https://joy-loyalty.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Joy App Key** and **Joy Secret Key**. Then install **Joy Loyalty by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Joy Loyalty MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Joy App Key** and **Joy Secret Key**. See [Before you connect](https://usefulapi.io/joy-loyalty/#setup) for where to find them.

### Do I put my Joy Loyalty key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Joy App Key** and **Joy Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Joy Loyalty credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Joy Loyalty API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Joy Loyalty.

### Can the AI change my Joy Loyalty data?

Yes, if you approve it. 3 of the 20 Joy Loyalty tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`joyloyalty_usage_status` is free). They do not change the limits of the Joy Loyalty API, which still apply. Each subscription covers this Joy Loyalty server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `joyloyalty_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `joyloyalty_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `joyloyalty_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Joy Loyalty tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `joyloyalty_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Joy Loyalty MCP server page](https://usefulapi.io/joy-loyalty/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
