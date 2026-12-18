# Friendbuy MCP server

> Read referral analytics, loyalty balances and coupons, and record purchases in Friendbuy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Friendbuy).

- Server URL: https://friendbuy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/friendbuy/

## Connect Friendbuy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Friendbuy by UsefulAPI, URL https://friendbuy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Friendbuy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffriendbuy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http friendbuy https://friendbuy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install friendbuy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Friendbuy by UsefulAPI' https://friendbuy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add friendbuy --url https://friendbuy.usefulapi.io/mcp`, then `codex mcp login friendbuy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Friendbuy by UsefulAPI, URL https://friendbuy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Friendbuy by UsefulAPI, URL https://friendbuy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://friendbuy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Friendbuy access key** and **Friendbuy secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Friendbuy support issues the key pair for your merchant account. It is used only to get a short-lived Bearer token from Friendbuy's Merchant API on your behalf; it is never shown to anyone.

## Example requests

- How many referral shares did we get last week, and which campaign sent the most?
- Show purchases attributed to referrals in November, with their order totals.
- What is this customer's loyalty balance in points?
- Check whether the referral code EMMA-10 is still active.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Friendbuy server only.

## Tools (30)

### Read only (20)

- `friendbuy_list_shares`: List advocate shares. List referral shares sent by advocates in a date range, optionally by campaign, advocate or channel.
- `friendbuy_list_clicks`: List valid referral clicks. List valid referral-link clicks in a date range, optionally by campaign or channel.
- `friendbuy_list_account_signups`: List referral sign-ups. List account sign-ups that came from a referral in a date range, filterable by campaign, customer or email.
- `friendbuy_list_purchases`: List referral purchases. List purchases attributed to a referral in a date range, filterable by campaign, customer or email.
- `friendbuy_list_widget_views`: List widget views. List widget views in a date range, filterable by campaign, widget name or widget type.
- `friendbuy_list_email_captures`: List email captures. List emails captured by a widget in a date range, filterable by campaign, capture type or email.
- `friendbuy_get_email_metrics`: Get email metrics. Get referral email metrics for whole days in a timezone, optionally with a daily series.
- `friendbuy_list_distributed_advocate_rewards`: List advocate rewards. List advocate rewards distributed in a date range, filterable by campaign or advocate.
- `friendbuy_list_distributed_friend_incentives`: List friend incentives. List friend incentives distributed in a date range, filterable by campaign or friend.
- `friendbuy_list_referral_rewards`: List referral rewards. List referral rewards in a date range, filterable by campaign or advocate.
- `friendbuy_list_loyalty_ledger_heads`: List loyalty ledger heads. List every customer's loyalty balance head for one currency.
- `friendbuy_get_customer`: Get a customer. Get a Friendbuy customer record by your customer id.
- `friendbuy_get_member_tier`: Get a member tier. Get the loyalty member tier of a customer by your customer id.
- `friendbuy_get_ledger_balance`: Get a loyalty balance. Get a customer's loyalty balance in one currency, by Friendbuy customer id (your customer id).
- `friendbuy_get_custom_ledger_balance`: Get a loyalty balance by custom id. Get a loyalty balance by your custom customer id, for shoppers without a Friendbuy customer record.
- `friendbuy_list_ledger_entries`: List loyalty ledger entries. List a customer's loyalty ledger entries in one currency, from a timestamp onward.
- `friendbuy_get_user_data`: Get stored personal data. Get the personal data Friendbuy holds for one shopper, by email or your customer id (at least one).
- `friendbuy_get_referral_status`: Check a referral code. Check a referral, product-sharing or influencer code: its campaign type and status. Case and punctuation are ignored.
- `friendbuy_list_coupons`: List reward coupons. List reward coupons a customer received or redeemed, by customer id or email (at least one).
- `friendbuy_list_redemption_options`: List redemption options. List the active loyalty redemption options configured in the Friendbuy dashboard.

### Changes data (6)

- `friendbuy_track_purchase`: Record a purchase. Record a purchase event, so a referral or reward can be attributed to it. Changes Friendbuy data.
- `friendbuy_track_account_signup`: Record an account sign-up. Record an account sign-up event, so a referral can be credited for it. Changes Friendbuy data.
- `friendbuy_track_custom_event`: Record a custom event. Record a custom event of a type you define, such as a newsletter sign-up. Changes Friendbuy data.
- `friendbuy_upsert_customer`: Add a customer record. Add a customer to Friendbuy's records, with profile fields. Changes Friendbuy data.
- `friendbuy_create_personal_referral_link`: Create a personal referral link. Create, or get the existing, personal referral link for an advocate in a campaign.
- `friendbuy_send_share_email`: Send a referral share email. Send a campaign's referral share email from an advocate to up to 10 friends. Each advocate may send 10 shares a day. Sends email to third parties.

### Your UsefulAPI plan (4)

- `friendbuy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `friendbuy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Friendbuy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `friendbuy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Friendbuy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `friendbuy_cancel_subscription`: Cancel the paid plan. Cancel every paid Friendbuy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run friendbuy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Friendbuy in Claude or ChatGPT?

Review referral performance by campaign. Trace purchases and rewards back to referrals. Check a customer's loyalty balance and coupons. Confirm that a referral code is active. Record a purchase for a referral. See [what you can do](https://usefulapi.io/friendbuy/#uses) for the details.

### Is this an official Friendbuy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Friendbuy. The server calls the Friendbuy API with your own Friendbuy access, so it sees only the data that your account can see.

### How do I connect Friendbuy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Friendbuy by UsefulAPI** and the URL `https://friendbuy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Friendbuy access key** and **Friendbuy secret key**. Then turn on **Friendbuy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http friendbuy https://friendbuy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/friendbuy/#connect).

### How do I connect Friendbuy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Friendbuy by UsefulAPI** and the URL `https://friendbuy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Friendbuy access key** and **Friendbuy secret key**. Then install **Friendbuy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Friendbuy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Friendbuy access key** and **Friendbuy secret key**. See [Before you connect](https://usefulapi.io/friendbuy/#setup) for where to find them.

### Do I put my Friendbuy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Friendbuy access key** and **Friendbuy secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Friendbuy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Friendbuy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Friendbuy.

### Can the AI change my Friendbuy data?

Yes, if you approve it. 6 of the 26 Friendbuy tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`friendbuy_usage_status` is free). They do not change the limits of the Friendbuy API, which still apply. Each subscription covers this Friendbuy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `friendbuy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `friendbuy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `friendbuy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Friendbuy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `friendbuy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Friendbuy MCP server page](https://usefulapi.io/friendbuy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
