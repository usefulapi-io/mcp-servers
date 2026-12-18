# Rivo MCP server

> Read customers, points, rewards and referrals; adjust points, rewards and favorites in Rivo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rivo).

- Server URL: https://rivo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rivo/

## Connect Rivo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rivo by UsefulAPI, URL https://rivo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rivo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frivo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rivo https://rivo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rivo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rivo by UsefulAPI' https://rivo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rivo --url https://rivo.usefulapi.io/mcp`, then `codex mcp login rivo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rivo by UsefulAPI, URL https://rivo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rivo by UsefulAPI, URL https://rivo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rivo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rivo REST API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Rivo → **Settings → Developer Toolkit → REST API keys** (Generate API Key). The Developer Toolkit needs the Rivo Plus plan. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customers have the most points, and what VIP tier are they in?
- Show me the rewards that were redeemed the most this month.
- List the referrals still pending and the customers who made them.
- Add 500 points to customer 6123456789 with the note 'Survey reward'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rivo server only.

## Tools (19)

### Read only (11)

- `rivo_get_shop`: Get shop details. Return the store's details (name, domain, currency and loyalty settings).
- `rivo_list_customers`: List customers. List the store's customers with their loyalty status, VIP tier and points balance. Filter by status or points range. Returns data and links.next\_since\_id.
- `rivo_get_customer`: Get a customer. Return one customer by Shopify customer ID or e-mail: loyalty status, VIP tier and points. Optional extra fields: next\_vip\_tier, lifetime\_earnings\_tally, completed\_earning\_rule\_ids, points\_breakdown.
- `rivo_list_points_events`: List points events. List points events (points earned or spent, adjustments, expiries). Filter by customer and applied date. Returns data and links.next\_since\_id.
- `rivo_list_points_redemptions`: List points redemptions. List points redemptions (a customer spends points on a reward and gets a discount code). Filter by customer, reward or discount code. Returns data and links.next\_since\_id.
- `rivo_get_points_redemption`: Get a points redemption. Return one points redemption by id: customer, reward, points spent and discount code.
- `rivo_list_rewards`: List rewards. List the store's loyalty rewards (points cost, value, enabled state, redemption count). Returns data and links.next\_since\_id.
- `rivo_get_reward`: Get a reward. Return one loyalty reward by id.
- `rivo_list_vip_tiers`: List VIP tiers. List the store's VIP tiers (name, threshold and perks).
- `rivo_list_referrals`: List referrals. List referrals (a referrer invites a friend; the referral completes or is blocked). Filter by status, customers or date. Returns data and links.next\_since\_id.
- `rivo_list_favorite_products`: List a customer's favourite products. List the products one customer saved as favourites. Merchant API: GET /v1/favorite\_products (customer\_id is a required query parameter).

### Changes data (4)

- `rivo_adjust_customer_points`: Add or remove customer points. WRITE: add or subtract points (and store credits) for one customer, as a manual points event. Positive numbers add, negative numbers subtract. The internal note is for the merchant; the external note is shown to the customer.
- `rivo_set_reward_enabled`: Enable or disable a reward. WRITE: turn one loyalty reward on or off for customers. Other reward settings stay as they are.
- `rivo_add_favorite_product`: Add a favourite product. WRITE: save a product (optionally a variant) to one customer's favourites.
- `rivo_remove_favorite_product`: Remove a favourite product. WRITE: remove a product from one customer's favourites.

### Your UsefulAPI plan (4)

- `rivo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rivo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rivo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rivo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rivo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rivo_cancel_subscription`: Cancel the paid plan. Cancel every paid Rivo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rivo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rivo in Claude or ChatGPT?

Find top loyalty members and their VIP tier. Review points activity and redemptions. Check reward use and pending referrals. Add or subtract a customer's points. Turn a reward on or off and manage favorites. See [what you can do](https://usefulapi.io/rivo/#uses) for the details.

### Is this an official Rivo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rivo. The server calls the Rivo API with your own Rivo access, so it sees only the data that your account can see.

### How do I connect Rivo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rivo by UsefulAPI** and the URL `https://rivo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rivo REST API key**. Then turn on **Rivo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rivo https://rivo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rivo/#connect).

### How do I connect Rivo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rivo by UsefulAPI** and the URL `https://rivo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rivo REST API key**. Then install **Rivo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rivo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rivo REST API key**. See [Before you connect](https://usefulapi.io/rivo/#setup) for where to find it.

### Do I put my Rivo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rivo REST API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rivo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rivo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rivo.

### Can the AI change my Rivo data?

Yes, if you approve it. 4 of the 15 Rivo tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rivo_usage_status` is free). They do not change the limits of the Rivo API, which still apply. Each subscription covers this Rivo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rivo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rivo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rivo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rivo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rivo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rivo MCP server page](https://usefulapi.io/rivo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
