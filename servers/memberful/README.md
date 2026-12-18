# Memberful MCP server

> Manage Memberful members, subscriptions, plans, passes and coupons via the GraphQL API. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Memberful).

- Server URL: https://memberful.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/memberful/

## Connect Memberful to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Memberful by UsefulAPI, URL https://memberful.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Memberful%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmemberful.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http memberful https://memberful.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install memberful@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Memberful by UsefulAPI' https://memberful.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add memberful --url https://memberful.usefulapi.io/mcp`, then `codex mcp login memberful`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Memberful by UsefulAPI, URL https://memberful.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Memberful by UsefulAPI, URL https://memberful.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://memberful.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Memberful API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Memberful → **Settings → Custom applications**. Your key is used only to call the GraphQL API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many active subscriptions do we have on each plan?
- List 50 members with their email addresses and subscription details.
- List 50 subscriptions with their status, plan, and expiration date.
- List our yearly membership prices and show how much each one costs.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Memberful server only.

## Tools (16)

### Read only (7)

- `memberful_get_member`: Get a member. Fetch one Memberful member by id: profile, Stripe customer id, unrestricted-access flag, total spend, metadata, address, and their subscriptions (each with plan). Memberful GraphQL: member(id).
- `memberful_list_members`: List members. List members (Relay connection): each edge has a cursor + node (profile, Stripe customer id, unrestricted-access flag, total spend, and their subscriptions). Paginate with `first` + `after` (pass the last edge's `cursor`); `first` defaults to 25 (max 1000). Set `activeOnly` to return only members with an ACTIVE membership state. For member-state filters beyond active, use memberful\_query. Memberful GraphQL: members connection.
- `memberful_get_subscription`: Get a subscription. Fetch one subscription by id: status, activated/expires/trial timestamps, plan, member, orders, coupon. Memberful GraphQL: subscription(id).
- `memberful_list_subscriptions`: List subscriptions. List subscriptions (Relay connection): each edge has a cursor + node (status, expires/created timestamps, plan, member). Paginate with `first` + `after` (pass the last edge's `cursor`); `first` defaults to 50. NOTE: this uses the top-level `subscriptions` connection, which is sourced from the community SDK — validate against a live account. Memberful GraphQL: subscriptions connection.
- `memberful_list_plans`: List plans. List all plans (Memberful dashboard 'Prices'): name, interval, price (cents), for-sale flag, plan group. Memberful GraphQL: plans.
- `memberful_list_passes`: List passes. List all passes (Memberful dashboard 'Plans' — the access groups a member subscribes to): id, name. Memberful GraphQL: passes.
- `memberful_query`: Run a GraphQL query (read-only). Escape hatch: run an arbitrary Memberful GraphQL QUERY (read-only) against your account's /api/graphql endpoint with optional variables. Mutations are REJECTED — use the dedicated write tools or memberful\_graphql for those. Useful for fields not covered by the curated read tools (e.g. member-state filters beyond active).

### Changes data (5)

- `memberful_create_member`: Create a member. MUTATES Memberful data: create a new member with an email (and optional full name). Memberful GraphQL: memberCreate(email, fullName).
- `memberful_update_member`: Update a member. MUTATES Memberful data: update a member's metadata (a JSON string; max 50 keys, 40-char keys, 500-char values). Only metadata is supported here; for other inline member fields use memberful\_graphql. Memberful GraphQL: memberUpdate(id, metadata).
- `memberful_change_subscription_expiration`: Change subscription expiration. MUTATES Memberful data: change WHEN a subscription expires (extend or shorten access). expiresAt is a Unix timestamp in SECONDS (Int). Memberful GraphQL: subscriptionChangeExpirationTime(id, expiresAt).
- `memberful_create_coupons`: Create coupons. MUTATES Memberful data: create one or more coupon codes for a discount. Provide the discount id (discountId) and the coupon code strings. Memberful GraphQL: createCoupons(discountId, coupons).
- `memberful_graphql`: Run a GraphQL operation (query or mutation). MUTATES Memberful data (potentially): escape hatch to run an arbitrary Memberful GraphQL operation — including any mutation — against your account's /api/graphql endpoint with optional variables. Prefer memberful\_query for read-only calls.

### Your UsefulAPI plan (4)

- `memberful_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `memberful_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Memberful tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `memberful_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Memberful (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `memberful_cancel_subscription`: Cancel the paid plan. Cancel every paid Memberful subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run memberful\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Memberful in Claude or ChatGPT?

Count active subscriptions per plan. Look up a member and their subscriptions. List our plans, prices and passes. Add a member or update their metadata. Extend or shorten a subscription's access. Create coupon codes for a discount. See [what you can do](https://usefulapi.io/memberful/#uses) for the details.

### Is this an official Memberful product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Memberful. The server calls the Memberful API with your own Memberful access, so it sees only the data that your account can see.

### How do I connect Memberful to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Memberful by UsefulAPI** and the URL `https://memberful.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Memberful API key**. Then turn on **Memberful by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http memberful https://memberful.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/memberful/#connect).

### How do I connect Memberful to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Memberful by UsefulAPI** and the URL `https://memberful.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Memberful API key**. Then install **Memberful by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Memberful MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Memberful API key**. See [Before you connect](https://usefulapi.io/memberful/#setup) for where to find it.

### Do I put my Memberful key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Memberful API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Memberful credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Memberful API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Memberful.

### Can the AI change my Memberful data?

Yes, if you approve it. 5 of the 12 Memberful tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`memberful_usage_status` is free). They do not change the limits of the Memberful API, which still apply. Each subscription covers this Memberful server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `memberful_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `memberful_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `memberful_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Memberful tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `memberful_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Memberful MCP server page](https://usefulapi.io/memberful/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
