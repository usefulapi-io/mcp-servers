# Fundraise Up MCP server

> Read campaigns, donations, recurring plans and supporters in Fundraise Up. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fundraise Up).

- Server URL: https://fundraise-up.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fundraise-up/

## Connect Fundraise Up to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fundraise Up by UsefulAPI, URL https://fundraise-up.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fundraise%20Up%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffundraise-up.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fundraise-up https://fundraise-up.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fundraise-up@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fundraise Up by UsefulAPI' https://fundraise-up.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fundraise-up --url https://fundraise-up.usefulapi.io/mcp`, then `codex mcp login fundraise-up`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fundraise Up by UsefulAPI, URL https://fundraise-up.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fundraise Up by UsefulAPI, URL https://fundraise-up.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fundraise-up.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fundraise Up live API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Fundraise Up → **Settings → API keys** (an Organization Administrator can create keys). Give it **read** permission for Donations at least. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which campaigns are live right now, and how much has each raised?
- List the donations from the last 7 days with their campaign and designation.
- Show the recurring plans that were cancelled this month and their reasons.
- Find the supporter record for this donor and list their donations.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fundraise Up server only.

## Tools (19)

### Read only (15)

- `fundraiseup_list_campaigns`: List campaigns. List fundraising campaigns (name, status, type, currency, designations, frequencies). Filter by parent or subaccount id, or by designation.
- `fundraiseup_get_campaign`: Get a campaign. Get one campaign with its settings, content blocks, media, designations and frequencies.
- `fundraiseup_list_donations`: List donations. List one-time and recurring-installment donations, newest first: amount, currency, status, campaign, designation, supporter, payment times.
- `fundraiseup_get_donation`: Get a donation. Get one donation with its amounts, fees, status, campaign, designation, supporter, payment and recurring-plan links.
- `fundraiseup_list_recurring_plans`: List recurring plans. List recurring donation plans: amount, frequency, status, next installment date, cancellation details, supporter and campaign.
- `fundraiseup_get_recurring_plan`: Get a recurring plan. Get one recurring plan with its amount, frequency, status, cancellation reason and supporter.
- `fundraiseup_list_supporters`: List supporters. List donor (supporter) records with contact details and supporter-level fields, as shown in the Fundraise Up Supporters view.
- `fundraiseup_get_supporter`: Get a supporter. Get one supporter (donor) record with contact details and supporter-level fields.
- `fundraiseup_list_events`: List events. List account events (audit log): changes to donations, recurring plans and supporters, with the type and the affected object. Use it to see what changed and when.
- `fundraiseup_list_fundraisers`: List fundraisers. List peer-to-peer fundraiser records (the individual supporter pages that raise money for a campaign).
- `fundraiseup_get_fundraiser`: Get a fundraiser. Get one fundraiser record.
- `fundraiseup_list_designations`: List designations. List designations (the funds or purposes donors choose). Filter by campaign id.
- `fundraiseup_get_designation`: Get a designation. Get one designation with its name, code and status.
- `fundraiseup_list_subaccounts`: List subaccounts. List subaccounts under the account of the API key. Use their ids to filter campaigns.
- `fundraiseup_get_subaccount`: Get a subaccount. Get one subaccount record.

### Your UsefulAPI plan (4)

- `fundraiseup_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fundraiseup_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fundraise Up tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fundraiseup_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fundraise Up (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fundraiseup_cancel_subscription`: Cancel the paid plan. Cancel every paid Fundraise Up subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fundraiseup\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fundraise Up in Claude or ChatGPT?

Check which campaigns are live. List recent donations by campaign. Find cancelled recurring plans and reasons. Read a supporter record. See what changed in the account. See [what you can do](https://usefulapi.io/fundraise-up/#uses) for the details.

### Is this an official Fundraise Up product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fundraise Up. The server calls the Fundraise Up API with your own Fundraise Up access, so it sees only the data that your account can see.

### How do I connect Fundraise Up to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fundraise Up by UsefulAPI** and the URL `https://fundraise-up.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fundraise Up live API key**. Then turn on **Fundraise Up by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fundraise-up https://fundraise-up.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fundraise-up/#connect).

### How do I connect Fundraise Up to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fundraise Up by UsefulAPI** and the URL `https://fundraise-up.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fundraise Up live API key**. Then install **Fundraise Up by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fundraise Up MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fundraise Up live API key**. See [Before you connect](https://usefulapi.io/fundraise-up/#setup) for where to find it.

### Do I put my Fundraise Up key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fundraise Up live API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fundraise Up credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fundraise Up API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fundraise Up.

### Can the AI change my Fundraise Up data?

All 15 Fundraise Up tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fundraiseup_usage_status` is free). They do not change the limits of the Fundraise Up API, which still apply. Each subscription covers this Fundraise Up server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fundraiseup_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fundraiseup_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fundraiseup_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fundraise Up tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fundraiseup_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fundraise Up MCP server page](https://usefulapi.io/fundraise-up/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
