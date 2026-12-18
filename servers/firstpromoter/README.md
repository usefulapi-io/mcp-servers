# FirstPromoter MCP server

> Read promoters, referrals, commissions and payouts; approve commissions in FirstPromoter. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FirstPromoter).

- Server URL: https://firstpromoter.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/firstpromoter/

## Connect FirstPromoter to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FirstPromoter by UsefulAPI, URL https://firstpromoter.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FirstPromoter%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffirstpromoter.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http firstpromoter https://firstpromoter.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install firstpromoter@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FirstPromoter by UsefulAPI' https://firstpromoter.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add firstpromoter --url https://firstpromoter.usefulapi.io/mcp`, then `codex mcp login firstpromoter`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FirstPromoter by UsefulAPI, URL https://firstpromoter.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FirstPromoter by UsefulAPI, URL https://firstpromoter.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://firstpromoter.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FirstPromoter API key** and **FirstPromoter account ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in FirstPromoter → **Settings → Integrations → Manage API Keys**. The account ID is shown in the same panel. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which promoters brought the most revenue this month?
- List the referrals that are still pending.
- Show the due payout totals for each campaign.
- Approve commissions 101, 102 and 103 so they can be paid out.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FirstPromoter server only.

## Tools (23)

### Read only (17)

- `firstpromoter_list_promoters`: List promoters. List the promoters (affiliates) in the account, with search and id filters.
- `firstpromoter_get_promoter`: Get promoter. Get one promoter's profile, campaigns and stats. Pass a numeric id, or set find\_by to look up by email, cust\_id, auth\_token, ref\_token or promo\_code.
- `firstpromoter_list_promoter_links`: List promoter referral links. List a promoter's referral links: the default link plus campaign and custom links.
- `firstpromoter_list_promoter_campaigns`: List promoter campaigns. List the promoter-campaign records: each promoter's enrollment in a campaign, with the ref token and coupon.
- `firstpromoter_list_referrals`: List referrals. List referrals (leads and customers) with filters for type, promoter, state and creation date.
- `firstpromoter_get_referral`: Get referral. Get one referral by its id, or by email, uid or username with find\_by.
- `firstpromoter_list_commissions`: List commissions. List commissions and rewards across the account, with a search text and id filter.
- `firstpromoter_list_payouts`: List payouts. List payouts, filtered by status, campaign, promoter or payments batch.
- `firstpromoter_get_payout_stats`: Get payout stats. Get payout totals grouped by paid period, status or payout method.
- `firstpromoter_get_due_payout_stats`: Get due payout stats. Get the totals of payouts that are due now, optionally for one status or campaign.
- `firstpromoter_list_promo_codes`: List promo codes. List promo codes on the account, optionally for one promoter campaign.
- `firstpromoter_get_promo_code`: Get promo code. Get one promo code with its reward and promoter campaign.
- `firstpromoter_get_batch_process`: Get batch process. Get the status, totals and errors of one batch process started by a bulk action (for example approving more than 5 commissions).
- `firstpromoter_report_overview`: Report: overview. Get account-wide metrics (clicks, referrals, customers, revenue, commissions) over a date range, grouped by time.
- `firstpromoter_report_campaigns`: Report: campaigns. Get metrics grouped by campaign over a date range.
- `firstpromoter_report_promoters`: Report: promoters. Get metrics grouped by promoter over a date range, with search.
- `firstpromoter_report_traffic_sources`: Report: traffic sources. Get metrics grouped by traffic source over a date range.

### Changes data (2)

- `firstpromoter_create_referral`: Create referral. Add a referral to a promoter campaign by email or uid (give at least one). Changes account data.
- `firstpromoter_approve_commissions`: Approve commissions. Approve pending commissions by id so they can be paid out. More than 5 ids run as an asynchronous batch: the reply has a batch id to check with firstpromoter\_get\_batch\_process.

### Your UsefulAPI plan (4)

- `firstpromoter_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `firstpromoter_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FirstPromoter tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `firstpromoter_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FirstPromoter (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `firstpromoter_cancel_subscription`: Cancel the paid plan. Cancel every paid FirstPromoter subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run firstpromoter\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FirstPromoter in Claude or ChatGPT?

Review promoter performance over a date range. Track referrals by state and date. Check the payouts that are due now. Approve commissions so they can be paid. Add a referral to a promoter campaign. See [what you can do](https://usefulapi.io/firstpromoter/#uses) for the details.

### Is this an official FirstPromoter product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FirstPromoter. The server calls the FirstPromoter API with your own FirstPromoter access, so it sees only the data that your account can see.

### How do I connect FirstPromoter to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FirstPromoter by UsefulAPI** and the URL `https://firstpromoter.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **FirstPromoter API key** and **FirstPromoter account ID**. Then turn on **FirstPromoter by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http firstpromoter https://firstpromoter.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/firstpromoter/#connect).

### How do I connect FirstPromoter to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FirstPromoter by UsefulAPI** and the URL `https://firstpromoter.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **FirstPromoter API key** and **FirstPromoter account ID**. Then install **FirstPromoter by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FirstPromoter MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **FirstPromoter API key** and **FirstPromoter account ID**. See [Before you connect](https://usefulapi.io/firstpromoter/#setup) for where to find them.

### Do I put my FirstPromoter key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FirstPromoter API key** and **FirstPromoter account ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FirstPromoter credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FirstPromoter API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FirstPromoter.

### Can the AI change my FirstPromoter data?

Yes, if you approve it. 2 of the 19 FirstPromoter tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`firstpromoter_usage_status` is free). They do not change the limits of the FirstPromoter API, which still apply. Each subscription covers this FirstPromoter server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `firstpromoter_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `firstpromoter_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `firstpromoter_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FirstPromoter tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `firstpromoter_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FirstPromoter MCP server page](https://usefulapi.io/firstpromoter/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
