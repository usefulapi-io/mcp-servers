# Tapfiliate MCP server

> Read affiliates, conversions and commissions; create affiliates; approve commissions in Tapfiliate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tapfiliate).

- Server URL: https://tapfiliate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tapfiliate/

## Connect Tapfiliate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tapfiliate by UsefulAPI, URL https://tapfiliate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tapfiliate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftapfiliate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tapfiliate https://tapfiliate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tapfiliate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tapfiliate by UsefulAPI' https://tapfiliate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tapfiliate --url https://tapfiliate.usefulapi.io/mcp`, then `codex mcp login tapfiliate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tapfiliate by UsefulAPI, URL https://tapfiliate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tapfiliate by UsefulAPI, URL https://tapfiliate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tapfiliate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tapfiliate API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Tapfiliate → **Profile Settings**, at the bottom of the page. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which affiliates earned the most commission this month?
- List the conversions from the last 7 days that are still pending.
- Show the open balance of affiliate 12345 in each currency.
- Approve commission 987654 so it can be paid out.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tapfiliate server only.

## Tools (29)

### Read only (19)

- `tapfiliate_list_programs`: List programs. List the affiliate programs in the account (id, title, currency, cookie time, recurring, status). Good first call.
- `tapfiliate_get_program`: Get program. Get one affiliate program with its settings and commission types.
- `tapfiliate_list_program_affiliates`: List affiliates in a program. List the affiliates enrolled in one program, with approval state and referral link.
- `tapfiliate_list_affiliates`: List affiliates. List affiliates across the account, filtered by click, email, referral code, parent or group.
- `tapfiliate_get_affiliate`: Get affiliate. Get one affiliate with contact details, group, parent and custom fields.
- `tapfiliate_get_affiliate_balances`: Get affiliate balances. Get one affiliate's open balance per currency, for example {USD, EUR}.
- `tapfiliate_list_affiliate_payments`: List affiliate payments. List the payments made to one affiliate.
- `tapfiliate_list_affiliate_groups`: List affiliate groups. List the affiliate groups (id, title, affiliate count).
- `tapfiliate_list_conversions`: List conversions. List conversions (sales or sign-ups credited to affiliates), filtered by program, affiliate, external id, pending state and dates.
- `tapfiliate_get_conversion`: Get conversion. Get one conversion with its commissions, affiliate, customer and program.
- `tapfiliate_list_commissions`: List commissions. List commissions by affiliate, approval status or paid state. The API gives no guaranteed order, so a full walk can miss or repeat items.
- `tapfiliate_get_commission`: Get commission. Get one commission with amount, type, approval state and payout.
- `tapfiliate_list_customers`: List customers. List referred customers, filtered by program, customer id, affiliate and dates.
- `tapfiliate_get_customer`: Get customer. Get one referred customer with status, affiliate and program.
- `tapfiliate_list_clicks`: List clicks. List tracked link clicks, filtered by program, affiliate and dates. Limit 900 per minute per key.
- `tapfiliate_get_click`: Get click details. Get one click with device, country, affiliate, program and link. Needs the click-report feature on the account plan (otherwise 403). A click created through the API appears only after background processing.
- `tapfiliate_list_balances`: List balances. List the open balance of every affiliate. Limit 10 per minute per key.
- `tapfiliate_list_payments`: List payments. List the payments made to affiliates in the account.
- `tapfiliate_get_payment`: Get payment. Get one payment with its amount, currency, status and affiliate.

### Changes data (6)

- `tapfiliate_create_affiliate`: Create affiliate. Create an affiliate in the account. Creates a new partner record: check for an existing email first.
- `tapfiliate_create_customer`: Create customer. Record a referred customer (a trial, lead or new customer) against an affiliate. Creates a record: avoid duplicates.
- `tapfiliate_create_conversion`: Create conversion. Record a sale (conversion) credited to an affiliate, which creates commissions. Creates money-related records: check for an existing external\_id first.
- `tapfiliate_set_affiliate_group`: Set affiliate group. Move one affiliate into an affiliate group. Replaces the current group.
- `tapfiliate_approve_commission`: Approve commission. Mark one commission as approved, so it can be paid.
- `tapfiliate_disapprove_commission`: Disapprove commission. Remove the approval from one commission, so it is not paid. Can stop a pending payout.

### Your UsefulAPI plan (4)

- `tapfiliate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tapfiliate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tapfiliate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tapfiliate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tapfiliate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tapfiliate_cancel_subscription`: Cancel the paid plan. Cancel every paid Tapfiliate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tapfiliate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tapfiliate in Claude or ChatGPT?

Check affiliates and their open balances. Review pending commissions. Approve or hold a commission before payout. Record a referred sale only once. Move an affiliate to another group. See [what you can do](https://usefulapi.io/tapfiliate/#uses) for the details.

### Is this an official Tapfiliate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tapfiliate. The server calls the Tapfiliate API with your own Tapfiliate access, so it sees only the data that your account can see.

### How do I connect Tapfiliate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tapfiliate by UsefulAPI** and the URL `https://tapfiliate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tapfiliate API key**. Then turn on **Tapfiliate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tapfiliate https://tapfiliate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tapfiliate/#connect).

### How do I connect Tapfiliate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tapfiliate by UsefulAPI** and the URL `https://tapfiliate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tapfiliate API key**. Then install **Tapfiliate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tapfiliate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tapfiliate API key**. See [Before you connect](https://usefulapi.io/tapfiliate/#setup) for where to find it.

### Do I put my Tapfiliate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tapfiliate API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tapfiliate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tapfiliate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tapfiliate.

### Can the AI change my Tapfiliate data?

Yes, if you approve it. 6 of the 25 Tapfiliate tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tapfiliate_usage_status` is free). They do not change the limits of the Tapfiliate API, which still apply. Each subscription covers this Tapfiliate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tapfiliate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tapfiliate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tapfiliate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tapfiliate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tapfiliate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tapfiliate MCP server page](https://usefulapi.io/tapfiliate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
