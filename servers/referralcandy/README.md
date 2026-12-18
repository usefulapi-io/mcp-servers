# ReferralCandy MCP server

> Read campaigns and rewards; enroll advocates, record purchases, update rewards in ReferralCandy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ReferralCandy).

- Server URL: https://referralcandy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/referralcandy/

## Connect ReferralCandy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ReferralCandy by UsefulAPI, URL https://referralcandy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ReferralCandy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Freferralcandy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http referralcandy https://referralcandy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install referralcandy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ReferralCandy by UsefulAPI' https://referralcandy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add referralcandy --url https://referralcandy.usefulapi.io/mcp`, then `codex mcp login referralcandy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ReferralCandy by UsefulAPI, URL https://referralcandy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ReferralCandy by UsefulAPI, URL https://referralcandy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://referralcandy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Access ID** and **API Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in ReferralCandy → **Account → Profile → API Tokens**. The secret signs every request. It is used only to call the ReferralCandy API for your account and is never shown to anyone. Reset the secret in ReferralCandy to stop access.

## Example requests

- Which of our referral campaigns are active, and what are their join links?
- List referred purchases from the last 30 days that are still in the review period.
- Enroll jane@example.com as an advocate and give me her referral link.
- Show the rewards that are still pending fulfilment.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ReferralCandy server only.

## Tools (18)

### Read only (7)

- `referralcandy_list_campaigns`: List referral campaigns. List the campaigns in the account with their IDs, names, join URLs and state (ACTIVE, PAUSED or STOPPED). Call this first: other tools take campaign IDs.
- `referralcandy_list_segments`: List static segments. List the static contact segments with their IDs. Dynamic segments are not included. Use a segment ID with the segment tools and referralcandy\_signup\_advocate.
- `referralcandy_list_contacts`: List contacts. Read contacts enrolled in a campaign, with purchase history and unsubscribe state. Page with id (lowest contact ID to start at) and limit (max 100).
- `referralcandy_get_referrer`: Get a customer's referrer. Look up who referred a customer, if anyone. Returns the referrer's email and the campaign ID, or null.
- `referralcandy_list_referrals`: List referred purchases. List referred purchases in a time window (UNIX seconds). Filter by the advocate's email or only those still in the review period. Recent referrals appear a few minutes after purchase.
- `referralcandy_list_rewards`: List rewards. List earned advocate rewards, first 200 matches. Filter by advocate email, status (pending\_fulfillment or delivered), type (cash, coupon, custom or none), campaign, or start after a reward ID.
- `referralcandy_list_reward_purchases`: List purchases behind a reward. List the referred purchases that a reward is based on.

### Changes data (7)

- `referralcandy_signup_advocate`: Enroll an advocate. Add a contact and try to enroll them in every campaign. Returns the advocate's referral link and sharing page for each enrolled campaign. Check enrollments: a contact can exist without any enrollment.
- `referralcandy_record_purchase`: Record a purchase. Register a completed order so ReferralCandy can detect referrals and reward advocates. order\_timestamp must be within 10 minutes of the buyer's visit to the purchase-complete page. Sending the same external\_reference\_id twice is deduplicated.
- `referralcandy_update_referral`: Mark a referred purchase as returned. Mark a referred customer's purchase as returned. The referral is disregarded and no reward is paid. By default the advocate is emailed.
- `referralcandy_add_segment_contact`: Add a contact to a segment. Add an existing contact to a static segment. The contact then enrolls in every campaign that targets the segment. The contact must already exist (use referralcandy\_signup\_advocate for a new one).
- `referralcandy_remove_segment_contact`: Remove a contact from a segment. Remove a contact from a static segment. The contact is unenrolled from campaigns that no longer match them.
- `referralcandy_send_invite`: Send the welcome invite. Send the welcome email to a contact who is enrolled in a campaign. No email is sent if the contact is not enrolled.
- `referralcandy_update_reward_status`: Set a reward's status. Set a custom reward to pending\_fulfillment or delivered, for example after you ship the reward. It can also move a delivered reward back to pending\_fulfillment.

### Your UsefulAPI plan (4)

- `referralcandy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `referralcandy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ReferralCandy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `referralcandy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ReferralCandy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `referralcandy_cancel_subscription`: Cancel the paid plan. Cancel every paid ReferralCandy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run referralcandy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ReferralCandy in Claude or ChatGPT?

Check active campaigns and their join links. Review referred purchases in the review period. Ship rewards and mark them delivered. Enroll an advocate and send the welcome invite. Record an order and check who referred a customer. See [what you can do](https://usefulapi.io/referralcandy/#uses) for the details.

### Is this an official ReferralCandy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ReferralCandy. The server calls the ReferralCandy API with your own ReferralCandy access, so it sees only the data that your account can see.

### How do I connect ReferralCandy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ReferralCandy by UsefulAPI** and the URL `https://referralcandy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API Access ID** and **API Secret Key**. Then turn on **ReferralCandy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http referralcandy https://referralcandy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/referralcandy/#connect).

### How do I connect ReferralCandy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ReferralCandy by UsefulAPI** and the URL `https://referralcandy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API Access ID** and **API Secret Key**. Then install **ReferralCandy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ReferralCandy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API Access ID** and **API Secret Key**. See [Before you connect](https://usefulapi.io/referralcandy/#setup) for where to find them.

### Do I put my ReferralCandy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Access ID** and **API Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ReferralCandy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ReferralCandy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ReferralCandy.

### Can the AI change my ReferralCandy data?

Yes, if you approve it. 7 of the 14 ReferralCandy tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`referralcandy_usage_status` is free). They do not change the limits of the ReferralCandy API, which still apply. Each subscription covers this ReferralCandy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `referralcandy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `referralcandy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `referralcandy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ReferralCandy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `referralcandy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ReferralCandy MCP server page](https://usefulapi.io/referralcandy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
