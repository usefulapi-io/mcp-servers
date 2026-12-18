# MemberSpace MCP server

> Read plans, memberships, members, events, coupons and content views in MemberSpace. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MemberSpace).

- Server URL: https://memberspace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/memberspace/

## Connect MemberSpace to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MemberSpace by UsefulAPI, URL https://memberspace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MemberSpace%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmemberspace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http memberspace https://memberspace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install memberspace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MemberSpace by UsefulAPI' https://memberspace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add memberspace --url https://memberspace.usefulapi.io/mcp`, then `codex mcp login memberspace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MemberSpace by UsefulAPI, URL https://memberspace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MemberSpace by UsefulAPI, URL https://memberspace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://memberspace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MemberSpace Admin API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the MemberSpace admin backend under **API keys**. Keys start with **ms_admin_** and can be limited to read scopes. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- How many paid members does my site have, and how many joined this month?
- Which memberships expire in the next 30 days?
- Who redeemed the SPRING20 coupon, and on which plan?
- Show the latest sign-up events for member 1234.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MemberSpace server only.

## Tools (14)

### Read only (10)

- `memberspace_list_sites`: List sites. Get the site that this Admin API key can access: name, subdomain, domain, currency, locale, and member counts (active, free, paid). Good first call to confirm the connection.
- `memberspace_list_plans`: List plans. List the site's membership plans (enabled or disabled; archived plans are never returned), with their type (free, oneTimePayment, multiPayment, subscription), pricing and content.
- `memberspace_get_plan`: Get a plan. Get one membership plan by its numeric id, including pricing, expiration rules and status.
- `memberspace_list_memberships`: List memberships. List member enrollments on plans, filtered by plan, member, status, and created, renewal or expiry dates. Use it for active subscriber counts, churn and renewal forecasts.
- `memberspace_list_members`: List members. List people who signed up on the site, filtered by id, exact name or email, status, a custom signup field answer, or creation date. Returns profile fields, not payment data.
- `memberspace_list_member_events`: List member events. List activity events recorded for members (for example account created, plan added, plan changed, log in, email sent). Filter by member, event type and time.
- `memberspace_list_custom_fields`: List custom signup fields. List the site's custom signup field definitions (label, type, required flag, which plans show it) and their ids. Use the ids with memberspace\_list\_members.
- `memberspace_list_coupons`: List coupons. List the site's coupons: code, enabled flag, availability window, discount, plans limited to, and redemption counts. A code can match two coupons (one-time and subscription).
- `memberspace_list_coupon_redemptions`: List coupon redemptions. List the members who redeemed one coupon, with the membership and plan each redemption applied to.
- `memberspace_list_content_views`: List content views. List records of members who viewed Content Library items successfully, with the member, the content item and the time. Filter by member, item or time.

### Your UsefulAPI plan (4)

- `memberspace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `memberspace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MemberSpace tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `memberspace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MemberSpace (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `memberspace_cancel_subscription`: Cancel the paid plan. Cancel every paid MemberSpace subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run memberspace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MemberSpace in Claude or ChatGPT?

Count members and see memberships that expire soon. Find who redeemed a coupon. Find a member and read their activity. Review plans and their pricing. See which content members viewed. See [what you can do](https://usefulapi.io/memberspace/#uses) for the details.

### Is this an official MemberSpace product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MemberSpace. The server calls the MemberSpace API with your own MemberSpace access, so it sees only the data that your account can see.

### How do I connect MemberSpace to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MemberSpace by UsefulAPI** and the URL `https://memberspace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MemberSpace Admin API key**. Then turn on **MemberSpace by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http memberspace https://memberspace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/memberspace/#connect).

### How do I connect MemberSpace to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MemberSpace by UsefulAPI** and the URL `https://memberspace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MemberSpace Admin API key**. Then install **MemberSpace by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MemberSpace MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MemberSpace Admin API key**. See [Before you connect](https://usefulapi.io/memberspace/#setup) for where to find it.

### Do I put my MemberSpace key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MemberSpace Admin API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MemberSpace credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MemberSpace API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MemberSpace.

### Can the AI change my MemberSpace data?

All 10 MemberSpace tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`memberspace_usage_status` is free). They do not change the limits of the MemberSpace API, which still apply. Each subscription covers this MemberSpace server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `memberspace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `memberspace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `memberspace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MemberSpace tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `memberspace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MemberSpace MCP server page](https://usefulapi.io/memberspace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
