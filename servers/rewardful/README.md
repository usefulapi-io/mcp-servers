# Rewardful MCP server

> Browse affiliates, referrals, commissions and payouts, and set up campaigns and affiliates. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rewardful).

- Server URL: https://rewardful.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rewardful/

## Connect Rewardful to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rewardful by UsefulAPI, URL https://rewardful.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rewardful%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frewardful.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rewardful https://rewardful.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rewardful@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rewardful by UsefulAPI' https://rewardful.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rewardful --url https://rewardful.usefulapi.io/mcp`, then `codex mcp login rewardful`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rewardful by UsefulAPI, URL https://rewardful.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rewardful by UsefulAPI, URL https://rewardful.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rewardful.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rewardful API Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Rewardful → **Company settings** ([app.getrewardful.com/company/edit](https://app.getrewardful.com/company/edit)), in the API section: copy the **API Secret**, not the public API Key used by the tracking snippet. Your secret is used only to call the Rewardful API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List my affiliates with their visitor, lead and conversion counts.
- How much commission is currently owed to my affiliates?
- Show my latest payouts and the amounts paid.
- What reward rules do my affiliate campaigns use?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rewardful server only.

## Tools (24)

### Read only (13)

- `rewardful_list_campaigns`: List campaigns. List the affiliate program's campaigns with their reward rules (percent or fixed commission, payout minimum, referral expiry) and totals (visitors, leads, conversions, affiliates).
- `rewardful_get_campaign`: Get one campaign. Fetch a single campaign by id.
- `rewardful_list_affiliates`: List affiliates. List affiliates, newest first, with visitors/leads/conversions. Filter by campaign, or look one up by email or Stripe customer id (returns zero or one). Expand campaign, links or commission\_stats for more detail.
- `rewardful_get_affiliate`: Get one affiliate. Fetch a single affiliate by id, including their campaign, links, coupon and visitor/lead/conversion counts.
- `rewardful_list_affiliate_links`: List affiliate links. List affiliate links (URL, token, visitors, leads, conversions, affiliate\_id), newest first.
- `rewardful_get_affiliate_link`: Get one affiliate link. Fetch a single affiliate link by id.
- `rewardful_list_affiliate_coupons`: List affiliate coupons. List affiliate coupon / promotion codes (token, Stripe id, leads, conversions, archived), optionally for one affiliate.
- `rewardful_get_affiliate_coupon`: Get one affiliate coupon. Fetch a single affiliate coupon by id.
- `rewardful_list_referrals`: List referrals. List referrals — visitors who arrived via an affiliate link — newest first, with their conversion state (visitor, lead, conversion), customer and link. Filter by affiliate, state, email, Stripe customer or an updated-at window.
- `rewardful_list_commissions`: List commissions. List commissions (rewards owed for referred customers' payments) newest first, with amount in cents, currency and state (pending, due, paid, voided). Filter by affiliate or state; expand the sale (with referral, customer and affiliate) or campaign.
- `rewardful_get_commission`: Get one commission. Fetch a single commission by id, with its campaign and the sale (charge, refund and tax amounts, referral, customer, affiliate) that earned it.
- `rewardful_list_payouts`: List payouts. List payouts — bundles of an affiliate's payable commissions — newest first, with amount, currency and state (pending, due, processing, paid). Filter by affiliate or state; expand affiliate or commissions.
- `rewardful_get_payout`: Get one payout. Fetch a single payout by id, with the affiliate and the commissions it bundles.

### Changes data (7)

- `rewardful_create_campaign`: Create a campaign. Create a new affiliate campaign with its reward rule. For reward\_type percent pass commission\_percent; for amount pass commission\_amount\_cents and commission\_amount\_currency.
- `rewardful_update_campaign`: Update a campaign. Change a campaign's name, URL, visibility, reward rule, payout minimum or coupon. Only the fields you pass change.
- `rewardful_create_affiliate`: Create an affiliate. Add an affiliate (or a customer referrer, by passing stripe\_customer\_id). Rewardful sends NO welcome email for API-created affiliates.
- `rewardful_update_affiliate`: Update an affiliate. Change an affiliate's name, email, payout emails, notifications, campaign (moves them) or state. Setting state to disabled stops tracking and earning; set it back to active to undo.
- `rewardful_create_affiliate_link`: Create an affiliate link. Give an affiliate an additional tracking link. A token is generated if omitted. Growth/Enterprise plans only.
- `rewardful_update_affiliate_link`: Change an affiliate link's token. Change the token of an existing affiliate link. WARNING: the old token stops tracking immediately — links already shared with it break. Prefer rewardful\_create\_affiliate\_link to add a second token.
- `rewardful_create_affiliate_coupon`: Create an affiliate coupon. Assign a coupon / promotion code to an affiliate so sales using it are credited to them. The code must match one defined in Stripe, and the affiliate's campaign must have a campaign coupon set in the dashboard.

### Your UsefulAPI plan (4)

- `rewardful_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rewardful_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rewardful tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rewardful_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rewardful (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rewardful_cancel_subscription`: Cancel the paid plan. Cancel every paid Rewardful subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rewardful\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rewardful in Claude or ChatGPT?

See how your affiliates perform. Find the commissions you still owe. Check payouts and the commissions in them. Trace referrals from visitor to conversion. Review, create or update campaign reward rules. Add or update an affiliate, add a link or coupon. See [what you can do](https://usefulapi.io/rewardful/#uses) for the details.

### Is this an official Rewardful product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rewardful. The server calls the Rewardful API with your own Rewardful access, so it sees only the data that your account can see.

### How do I connect Rewardful to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rewardful by UsefulAPI** and the URL `https://rewardful.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rewardful API Secret**. Then turn on **Rewardful by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rewardful https://rewardful.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rewardful/#connect).

### How do I connect Rewardful to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rewardful by UsefulAPI** and the URL `https://rewardful.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rewardful API Secret**. Then install **Rewardful by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rewardful MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rewardful API Secret**. See [Before you connect](https://usefulapi.io/rewardful/#setup) for where to find it.

### Do I put my Rewardful key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rewardful API Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rewardful credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rewardful API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rewardful.

### Can the AI change my Rewardful data?

Yes, if you approve it. 7 of the 20 Rewardful tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rewardful_usage_status` is free). They do not change the limits of the Rewardful API, which still apply. Each subscription covers this Rewardful server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rewardful_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rewardful_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rewardful_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rewardful tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rewardful_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rewardful MCP server page](https://usefulapi.io/rewardful/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
