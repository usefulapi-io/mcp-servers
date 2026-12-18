# Smile.io MCP server

> Look up loyalty customers, points history, rewards and VIP tiers, and add points or activities. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Smile.io).

- Server URL: https://smile-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smile-io/

## Connect Smile.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Smile.io by UsefulAPI, URL https://smile-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Smile.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmile-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smile-io https://smile-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smile-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Smile.io by UsefulAPI' https://smile-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smile-io --url https://smile-io.usefulapi.io/mcp`, then `codex mcp login smile-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Smile.io by UsefulAPI, URL https://smile-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Smile.io by UsefulAPI, URL https://smile-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smile-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smile.io merchant API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Smile Admin → **Settings → Developer tools → API keys**. Merchant API keys require Smile's **Plus or Enterprise** plan. Grant the read scopes you want (customer read is required), plus `points_transaction:write`, `activity:write` and `points_purchase:write` if you want the write tools. Your key is used only to call the Smile.io API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the 10 most recently joined loyalty members and their points balances.
- What rewards can customers redeem with their points?
- Show the points history for the customer with email jane.smith@example.com.
- Add 100 bonus points to jane.smith@example.com as a thank-you.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Smile.io server only.

## Tools (18)

### Read only (11)

- `smile_list_customers`: List customers. List loyalty-program customers, newest first, with their points balance, state and VIP tier id. Look a customer up by exact email, or filter by state or last-updated time. Cursor-paginated (metadata.next\_cursor).
- `smile_get_customer`: Get a customer. Fetch one customer by Smile customer ID: name, email, state, points\_balance, referral\_url, vip\_tier\_id, and optionally their VIP status with current and next tier.
- `smile_list_points_transactions`: List points transactions. List points transactions (every earn, spend and manual adjustment), newest first — e.g. a customer's full points history. Each has points\_change (+/-), a customer-visible description and a merchant internal\_note. Cursor-paginated.
- `smile_get_points_transaction`: Get a points transaction. Fetch one points transaction by ID.
- `smile_list_points_products`: List points products (ways to redeem). List points products — the rewards customers can buy with points. 'fixed' products cost points\_price; 'variable' products trade variable\_points\_step points for variable\_points\_step\_reward\_value, between variable\_points\_min and variable\_points\_max. Each embeds its reward. Page-numbered (page, page\_size); a page shorter than page\_size is the last.
- `smile_get_points_product`: Get a points product. Fetch one points product (a way to redeem points) by ID, including its reward.
- `smile_list_reward_fulfillments`: List reward fulfillments. List rewards that have been issued to customers — usually discount codes — with code, fulfillment\_status (pending/issued/cancelled/failed), usage\_status (used/unused/untracked), used\_at and expires\_at. Use customer\_id to answer 'what codes does this customer have?'. Cursor-paginated.
- `smile_list_earning_rules`: List earning rules (ways to earn). List the enabled earning rules — the ways customers earn points or rewards (placing an order, signing up, birthdays, custom activities), with reward, reward\_value, earning\_limit and any VIP-tier restriction. Cursor-paginated.
- `smile_list_vip_tiers`: List VIP tiers. List the VIP program's tiers, sorted by milestone (the threshold to reach each tier), optionally with each tier's perks and entry rewards.
- `smile_get_points_settings`: Get points settings. Fetch the points program's configuration, e.g. the points currency label ("Points", "Stars").
- `smile_get_referral_settings`: Get referral settings. Fetch the referral program's configuration: whether it is active, and the sender (advocate) and receiver (friend) rewards.

### Changes data (3)

- `smile_create_points_transaction`: Adjust a customer's points balance. WRITE: add or deduct points from a customer's balance (a manual adjustment, e.g. a goodwill credit or a correction). points\_change \> 0 adds, \< 0 deducts; Smile rejects a deduction that would make the balance negative. Undo by creating an opposite adjustment. `description` is shown to the customer; `internal_note` is merchant-only. To reward a customer for completing an action, prefer smile\_create\_activity. Requires the points\_transaction:write scope.
- `smile_create_activity`: Record a customer activity. WRITE: record that a customer performed an action (identified by an activity type token configured in Smile Admin, e.g. a custom 'newsletter signup' activity). Smile then asynchronously applies the store's earning rules and may issue points or rewards. Identify the customer by customer\_id OR customer\_email (exactly one). Pass distinct\_id (e.g. an order number) to make it idempotent — a second activity with the same token + distinct\_id is rejected. Custom activity types need Smile's Plus/Enterprise plan. Requires the activity:write scope.
- `smile_purchase_points_product`: Redeem a customer's points for a reward. WRITE — SPENDS THE CUSTOMER'S POINTS: redeem points on the customer's behalf by purchasing a points product; Smile deducts the points and issues the reward (the response's points\_purchase.reward\_fulfillment usually holds a discount code). Only do this when the customer asked for it. For a 'variable' product pass points\_to\_spend; leave it out for 'fixed' products. There is no API to cancel a redemption — a mistaken one can only be compensated with smile\_create\_points\_transaction. Requires the points\_purchase:write scope.

### Your UsefulAPI plan (4)

- `smile_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smile_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Smile.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smile_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Smile.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smile_cancel_subscription`: Cancel the paid plan. Cancel every paid Smile.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smile\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Smile.io in Claude or ChatGPT?

Look up a loyalty customer and their points history. Review rewards and the ways customers earn points. Check issued rewards and whether they were used. Review VIP tiers and the referral program. Adjust points, record activities or redeem rewards. See [what you can do](https://usefulapi.io/smile-io/#uses) for the details.

### Is this an official Smile.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Smile.io. The server calls the Smile.io API with your own Smile.io access, so it sees only the data that your account can see.

### How do I connect Smile.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Smile.io by UsefulAPI** and the URL `https://smile-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Smile.io merchant API key**. Then turn on **Smile.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smile-io https://smile-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smile-io/#connect).

### How do I connect Smile.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Smile.io by UsefulAPI** and the URL `https://smile-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Smile.io merchant API key**. Then install **Smile.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Smile.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Smile.io merchant API key**. See [Before you connect](https://usefulapi.io/smile-io/#setup) for where to find it.

### Do I put my Smile.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smile.io merchant API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Smile.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Smile.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Smile.io.

### Can the AI change my Smile.io data?

Yes, if you approve it. 3 of the 14 Smile.io tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smile_usage_status` is free). They do not change the limits of the Smile.io API, which still apply. Each subscription covers this Smile.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smile_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smile_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smile_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Smile.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smile_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Smile.io MCP server page](https://usefulapi.io/smile-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
