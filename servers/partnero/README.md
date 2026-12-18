# Partnero MCP server

> Read partners, sales and commissions; create and update partners, and submit leads in Partnero. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Partnero).

- Server URL: https://partnero.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/partnero/

## Connect Partnero to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Partnero by UsefulAPI, URL https://partnero.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Partnero%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpartnero.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http partnero https://partnero.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install partnero@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Partnero by UsefulAPI' https://partnero.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add partnero --url https://partnero.usefulapi.io/mcp`, then `codex mcp login partnero`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Partnero by UsefulAPI, URL https://partnero.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Partnero by UsefulAPI, URL https://partnero.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://partnero.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Partnero API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Partnero → **Integration → API** (Create API key). Each key is scoped to one program. Your key is used only to call the Partnero API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which partners joined my affiliate program this month?
- Show the commissions that are still in review for partner partner\_123.
- Create a lead for jane@example.com and credit it to the partner with referral key ref\_123.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Partnero server only.

## Tools (24)

### Read only (17)

- `partnero_get_program`: Get program. Get the program this API key belongs to: name, type (affiliate or refer-a-friend), currency, cookie lifetime and portal settings.
- `partnero_get_program_overview`: Get program overview. Get program statistics: partners, sign-ups, sales, revenue, rewards, click-to-signup conversion and payout status breakdown.
- `partnero_list_partners`: List partners. List the program's partners (active, pending, archived) with approval state and custom fields, one page at a time.
- `partnero_search_partners`: Search partners. Find one partner by id, email or any referral key they own. Give at least one.
- `partnero_get_partner`: Get partner. Get one partner: status, approval, referral statistics (clicks, sign-ups, revenue, sales), commissions (paid, pending, not paid), tags and referral links.
- `partnero_list_referral_links`: List referral links. List a partner's referral links (default and additional domain links) with their keys and URLs.
- `partnero_list_customers`: List customers. List customers referred by partners, one page at a time. Filter by the referring partner's key or email.
- `partnero_search_customers`: Search customers. Find one customer by id or email. Give at least one.
- `partnero_get_customer`: Get customer. Get one referred customer: details, tags and the partner the customer is attributed to.
- `partnero_list_transactions`: List transactions. List sales transactions recorded for commission calculation, one page at a time. Filter by transaction key or the referring partner's key or email.
- `partnero_get_transaction`: Get transaction. Get one transaction by key, with the rewards (commissions) it created.
- `partnero_list_rewards`: List rewards. List partner commissions with their payout status (for example in\_review, available, paid). Filter by status, partner, customer or transaction.
- `partnero_get_reward`: Get reward. Get one partner commission by its reward id (rwd\_…, not the key), with its payout status.
- `partnero_list_leads`: List leads. List leads submitted by partners, with their status (submitted, converted, rejected).
- `partnero_list_payout_requests`: List payout requests. List partner payout requests across the program, newest first by default. Read only: approving or marking paid is not offered.
- `partnero_search_payout_requests`: Search payout requests. Find payout requests by partner (id, key or email), status or currency. Read only.
- `partnero_get_payout_request`: Get payout request. Get one payout request by its numeric id, with the requested amounts and status. Read only.

### Changes data (3)

- `partnero_create_partner`: Create partner. Create an affiliate partner in the program. If the program needs approval, the partner starts pending. Portal passwords are not set here: Partnero generates one.
- `partnero_update_partner`: Update partner. Change one partner's name, email, default referral key or tags. Tags: an empty list removes all tags; leave tags out to keep them. Passwords are not changed here.
- `partnero_create_lead`: Create lead. Submit one lead and credit it to a partner. Give the partner by id, referral key or email.

### Your UsefulAPI plan (4)

- `partnero_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `partnero_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Partnero tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `partnero_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Partnero (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `partnero_cancel_subscription`: Cancel the paid plan. Cancel every paid Partnero subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run partnero\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Partnero in Claude or ChatGPT?

Review program results and sign-up figures. Find an affiliate and list their referral links. Check commissions that are still in review. Open a sale and the commissions it created. Review payout requests without approving them. Add affiliates, update their details and submit leads. See [what you can do](https://usefulapi.io/partnero/#uses) for the details.

### Is this an official Partnero product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Partnero. The server calls the Partnero API with your own Partnero access, so it sees only the data that your account can see.

### How do I connect Partnero to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Partnero by UsefulAPI** and the URL `https://partnero.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Partnero API key**. Then turn on **Partnero by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http partnero https://partnero.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/partnero/#connect).

### How do I connect Partnero to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Partnero by UsefulAPI** and the URL `https://partnero.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Partnero API key**. Then install **Partnero by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Partnero MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Partnero API key**. See [Before you connect](https://usefulapi.io/partnero/#setup) for where to find it.

### Do I put my Partnero key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Partnero API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Partnero credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Partnero API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Partnero.

### Can the AI change my Partnero data?

Yes, if you approve it. 3 of the 20 Partnero tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`partnero_usage_status` is free). They do not change the limits of the Partnero API, which still apply. Each subscription covers this Partnero server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `partnero_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `partnero_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `partnero_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Partnero tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `partnero_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Partnero MCP server page](https://usefulapi.io/partnero/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
