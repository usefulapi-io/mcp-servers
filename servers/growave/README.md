# Growave MCP server

> Read VIP tiers, rewards, reviews, questions and wishlists in Growave. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Growave).

- Server URL: https://growave.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/growave/

## Connect Growave to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Growave by UsefulAPI, URL https://growave.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Growave%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgrowave.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http growave https://growave.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install growave@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Growave by UsefulAPI' https://growave.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add growave --url https://growave.usefulapi.io/mcp`, then `codex mcp login growave`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Growave by UsefulAPI, URL https://growave.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Growave by UsefulAPI, URL https://growave.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://growave.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in Growave Admin → **Settings → API**. API 2.0 needs the Growave **Plus** plan. This server requests read scopes only and changes nothing in your shop. Customer names, emails and order-related data pass to your chosen AI client and its LLM provider.

## Example requests

- Which VIP tier is this customer in, and how far are they from the next one?
- Show the reviews with the lowest ratings for our top product this month.
- Which earning rules give the most points for a purchase right now?
- What is the average rating and star breakdown for product 123456789?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Growave server only.

## Tools (20)

### Read only (16)

- `growave_get_program_status`: Get loyalty program status. Show which Growave programs are enabled for the shop: points, referrals and VIP tiers. Good first call.
- `growave_list_tiers`: List VIP tiers. List the VIP tiers of the shop with the conditions and benefits of each tier.
- `growave_get_tier_progress`: Get customer tier progress. Show one customer's current VIP tier and progress toward the next tier.
- `growave_get_customer`: Get customer. Get one customer's Growave profile and loyalty details, looked up by Shopify customer ID, email or phone.
- `growave_get_active_rewards`: Get customer active rewards. List the rewards a customer can use now (discounts, free products, gift cards and similar).
- `growave_get_activity_history`: Get customer activity history. List a customer's points and reward activity, newest first, with optional paging and an order filter.
- `growave_get_punch_card_progress`: Get customer punch card progress. Show one customer's punch card progress.
- `growave_list_earning_rules`: List earning rules. List the actions that earn points or rewards (purchases, reviews, sign-ups, social follows and so on), per locale.
- `growave_list_spending_rules`: List spending rules. List the rewards that customers can redeem (discounts, free shipping, free products, gift cards), per locale.
- `growave_list_referral_sessions`: List referral sessions. List referral sessions with optional filters by referrer, referred customer, order or status.
- `growave_list_reviews`: List reviews. List product and shop reviews with filters for product, rating, text, photos, publication state and sort order.
- `growave_get_review_aggregates`: Get review aggregates. Get the average rating and review count of one product, with an optional star breakdown, photo count and reply count.
- `growave_can_create_review`: Check if a customer can review. Check whether a customer may leave a review for a product. Use it before drafting a review request.
- `growave_list_questions`: List product questions. List customer questions about products, with filters for product, publication state and sort order.
- `growave_list_wishlists`: List wishlists. List the wishlists of a customer, or of a shopper session.
- `growave_get_wishlist_items`: Get wishlist items. List the products in one wishlist, with paging. Pass the wishlist ID from growave\_list\_wishlists.

### Your UsefulAPI plan (4)

- `growave_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `growave_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Growave tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `growave_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Growave (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `growave_cancel_subscription`: Cancel the paid plan. Cancel every paid Growave subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run growave\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Growave in Claude or ChatGPT?

Check the VIP tier of a customer. Review loyalty rules and rewards. Read the reviews of one product. Review shopper questions about products. See what a customer has earned and saved. See [what you can do](https://usefulapi.io/growave/#uses) for the details.

### Is this an official Growave product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Growave. The server calls the Growave API with your own Growave access, so it sees only the data that your account can see.

### How do I connect Growave to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Growave by UsefulAPI** and the URL `https://growave.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key** and **API secret**. Then turn on **Growave by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http growave https://growave.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/growave/#connect).

### How do I connect Growave to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Growave by UsefulAPI** and the URL `https://growave.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key** and **API secret**. Then install **Growave by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Growave MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key** and **API secret**. See [Before you connect](https://usefulapi.io/growave/#setup) for where to find them.

### Do I put my Growave key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Growave credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Growave API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Growave.

### Can the AI change my Growave data?

All 16 Growave tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`growave_usage_status` is free). They do not change the limits of the Growave API, which still apply. Each subscription covers this Growave server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `growave_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `growave_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `growave_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Growave tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `growave_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Growave MCP server page](https://usefulapi.io/growave/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
