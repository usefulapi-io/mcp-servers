# ReferralHero MCP server

> Read ReferralHero campaigns, subscribers, referrals and rewards; add subscribers and points. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ReferralHero).

- Server URL: https://referralhero.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/referralhero/

## Connect ReferralHero to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ReferralHero by UsefulAPI, URL https://referralhero.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ReferralHero%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Freferralhero.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http referralhero https://referralhero.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install referralhero@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ReferralHero by UsefulAPI' https://referralhero.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add referralhero --url https://referralhero.usefulapi.io/mcp`, then `codex mcp login referralhero`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ReferralHero by UsefulAPI, URL https://referralhero.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ReferralHero by UsefulAPI, URL https://referralhero.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://referralhero.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ReferralHero API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in ReferralHero → **Account → API**. The token gives access to every campaign in the account. Your token is used only to call the ReferralHero API on your behalf; it is never shown to anyone.

## Example requests

- Show the top 20 on the leaderboard of my launch campaign.
- Which referral rewards are still pending and need to be sent?
- Who referred jane@example.com and how many of her referrals are confirmed?
- Add 50 bonus points to john@example.com in my contest campaign.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ReferralHero server only.

## Tools (32)

### Read only (13)

- `referralhero_list_campaigns`: List campaigns. List the active ReferralHero campaigns (lists) in the account: uuid, name, subscriber count and creation time. The uuid is needed by every other tool. 10 per page.
- `referralhero_get_leaderboard`: Get campaign leaderboard. The leaderboard of a campaign: its top subscribers (10 to 100) with referral counts, points and position.
- `referralhero_list_campaign_rewards`: List campaign rewards. The rewards configured for a campaign (title, description, referrals needed to win each). This is the reward setup, not who earned what: see referralhero\_list\_unlocked\_rewards for that.
- `referralhero_list_subscribers`: List subscribers. List the subscribers of a campaign, 50 per page, with referral code, referral link, points, position, people referred, status and referrer. Sort and filter by the extra fields.
- `referralhero_get_subscriber`: Get subscriber. One subscriber by id: contact data, referral code and link, points, position, referrals by level, status, fraud risk level, tags. Only verified subscribers are found.
- `referralhero_get_subscriber_by_email`: Find subscriber by email. Find one subscriber of a campaign by email. Only verified subscribers are found.
- `referralhero_get_subscriber_by_referral_code`: Find subscriber by referral code. Find the subscriber who owns a referral code (the mwr value in a referral link). Only verified subscribers are found.
- `referralhero_search_subscribers_by_name`: Search subscribers by name. Search subscribers by name across all campaigns of the account, 50 per page.
- `referralhero_list_referrals`: List a subscriber's referrals. The people a subscriber referred, 50 per page. scope: all (pending, unconfirmed and confirmed, default), level\_1\_confirmed, level\_2\_confirmed, level\_3\_confirmed (confirmed only, by referral level), level\_2\_all or level\_3\_all (every status at that level).
- `referralhero_list_unlocked_rewards`: List earned rewards (campaign-wide). Rewards unlocked by subscribers across a whole campaign: reward name, status (sent, resent, canceled, pending, flagged), value, subscriber email and id, coupon code, transaction. Filter by status to find rewards still to pay out.
- `referralhero_list_subscriber_rewards`: List a subscriber's rewards. Rewards one subscriber has unlocked, with status, value and coupon code. The reward id is what referralhero\_update\_reward\_status needs.
- `referralhero_list_coupon_groups`: List coupon groups. Coupon groups of a campaign (id, name, active flag, coupons with availability), 50 per page.
- `referralhero_get_coupon_group`: Get coupon group. One coupon group with all its coupons (code, available, sent\_at).

### Changes data (15)

- `referralhero_create_campaign`: Create campaign. WRITE: create a new ReferralHero campaign (list) with a name and a default referral URL. It adds a campaign and changes nothing existing.
- `referralhero_add_subscriber`: Add subscriber. WRITE: add a subscriber (or a referred person) to a campaign. Give the campaign's unique identifier (email, phone, wallet or custom id). By default ReferralHero sends the subscriber a confirmation (double opt-in) email and any welcome automation of the campaign: set double\_optin=false to suppress the confirmation email. Set referrer (a referral code or the referrer's email) to credit a referral.
- `referralhero_update_subscriber`: Update subscriber. WRITE: change fields of a subscriber (overwrites the given fields): name, contact identifiers, extra fields, points (contest campaigns), tags, address, referral status (qualified/unqualified). Only fields you pass change. Only verified subscribers can be updated.
- `referralhero_delete_subscriber`: Delete subscriber. WRITE, DESTRUCTIVE: permanently delete a subscriber from a campaign, with their referral standing. This cannot be undone.
- `referralhero_add_points`: Add points to a subscriber. WRITE: add points to an existing subscriber (not idempotent: each call adds again). May unlock point-based rewards. The subscriber is identified by the campaign's unique identifier.
- `referralhero_track_transaction`: Track a transaction. WRITE: record a purchase/transaction for a subscriber (amount required) so revenue-based rewards and reports count it (not idempotent unless a transaction\_id is reused). The subscriber is identified by the campaign's unique identifier.
- `referralhero_confirm_referral`: Confirm a referral. WRITE: confirm a verified referral when its third conversion event happens (campaigns whose goal tracks three events; otherwise ReferralHero returns an error). Confirming can unlock the referrer's rewards and send reward emails. Identify the referral by subscriber\_id, or by the campaign's unique identifier.
- `referralhero_track_conversion_event`: Track a referral conversion event. WRITE: report a conversion event for a referral (campaigns whose goal tracks two or three events). Updates the referral from pending to confirmed (two events) or unconfirmed (three). If the referral is unknown but a referrer is given, the referral is created. May unlock rewards.
- `referralhero_qualify_referral`: Mark referral qualified. WRITE: mark a referral as qualified, so it counts toward the referrer's rewards.
- `referralhero_unqualify_referral`: Mark referral unqualified. WRITE: mark a referral as unqualified (for example fraud or a refund), so it no longer counts toward the referrer's rewards.
- `referralhero_promote_subscriber`: Promote subscriber (winner). WRITE: promote a subscriber to the campaign's winners list (contests and giveaways). Only verified subscribers can be promoted; an already promoted subscriber returns an error.
- `referralhero_unlock_promoted_reward`: Trigger a manual reward. WRITE: unlock a promoted-winner or one-off reward for a subscriber. This delivers the reward and may email the subscriber and use coupon codes.
- `referralhero_update_reward_status`: Update reward status. WRITE: set the status of an unlocked reward to sent, resent or canceled. Marking sent/resent can trigger the reward delivery email to the subscriber. Get the reward\_id from referralhero\_list\_subscriber\_rewards or referralhero\_list\_unlocked\_rewards.
- `referralhero_create_coupon_group`: Create coupon group. WRITE: create a coupon group for a campaign, optionally with its first coupon codes. It only adds a group.
- `referralhero_add_coupons`: Add coupons to a group. WRITE: add coupon codes to an existing coupon group. It only adds codes.

### Your UsefulAPI plan (4)

- `referralhero_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `referralhero_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ReferralHero tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `referralhero_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ReferralHero (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `referralhero_cancel_subscription`: Cancel the paid plan. Cancel every paid ReferralHero subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run referralhero\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ReferralHero in Claude or ChatGPT?

Show the leaderboard of a campaign. Find a subscriber and see who they referred. Check which rewards are pending or sent. Add subscribers, points or purchases. Qualify referrals and update reward status. See [what you can do](https://usefulapi.io/referralhero/#uses) for the details.

### Is this an official ReferralHero product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ReferralHero. The server calls the ReferralHero API with your own ReferralHero access, so it sees only the data that your account can see.

### How do I connect ReferralHero to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ReferralHero by UsefulAPI** and the URL `https://referralhero.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ReferralHero API token**. Then turn on **ReferralHero by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http referralhero https://referralhero.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/referralhero/#connect).

### How do I connect ReferralHero to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ReferralHero by UsefulAPI** and the URL `https://referralhero.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ReferralHero API token**. Then install **ReferralHero by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ReferralHero MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ReferralHero API token**. See [Before you connect](https://usefulapi.io/referralhero/#setup) for where to find it.

### Do I put my ReferralHero key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ReferralHero API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ReferralHero credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ReferralHero API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ReferralHero.

### Can the AI change my ReferralHero data?

Yes, if you approve it. 15 of the 28 ReferralHero tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`referralhero_usage_status` is free). They do not change the limits of the ReferralHero API, which still apply. Each subscription covers this ReferralHero server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `referralhero_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `referralhero_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `referralhero_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ReferralHero tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `referralhero_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ReferralHero MCP server page](https://usefulapi.io/referralhero/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
