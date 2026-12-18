# Clubfit Software MCP server

> Read members, attendance, visits, payments, prospects and debt collection in Clubfit Software. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clubfit Software).

- Server URL: https://clubfit-software.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clubfit-software/

## Connect Clubfit Software to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clubfit Software by UsefulAPI, URL https://clubfit-software.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clubfit%20Software%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclubfit-software.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clubfit-software https://clubfit-software.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clubfit-software@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clubfit Software by UsefulAPI' https://clubfit-software.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clubfit-software --url https://clubfit-software.usefulapi.io/mcp`, then `codex mcp login clubfit-software`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clubfit Software by UsefulAPI, URL https://clubfit-software.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clubfit Software by UsefulAPI, URL https://clubfit-software.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clubfit-software.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clubfit API username**, **Clubfit API password** and **Club API key (x-api-key)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Clubfit issues these after you contact Clubfit support. Each club has its own API key. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- How many members joined this month, and how many are on a payment issue?
- Which prospects are on a trial right now, and who is their sales person?
- List the member payments from last week with their payment types.
- Which members visited the club yesterday?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clubfit Software server only.

## Tools (12)

### Read only (8)

- `clubfit_list_members`: List members. List club members with their contact details, membership and status. Filter by membership start date, last update date or status.
- `clubfit_list_class_attendance`: List class attendance. List group class bookings and attendance from a date, for members and prospects. Includes bookings and attendances for members who were not booked in. Excludes creche, PT and visit records.
- `clubfit_list_visits`: List member visits. List member visits (door or scan entries) from a date and time. Excludes creche, PT and class visits.
- `clubfit_list_payment_history`: List member payments. List member payment transactions with payment type, description, fee breakdown and any refund.
- `clubfit_list_pos_transactions`: List POS transactions. List member point-of-sale transactions with the staff member, line items, totals and payments.
- `clubfit_list_prospects`: List prospects. List prospects (enquiries, tours and trials) with contact details, trial dates, source and sales person. Filter by last status update date or status.
- `clubfit_list_disbursements`: List gym disbursements. List disbursement payments made to the club, with the payment date, amount, department and breakdown.
- `clubfit_list_debt_collection`: List debt collection. List members sent to debt collection, with the amount, the date sent and the member's contact details.

### Your UsefulAPI plan (4)

- `clubfit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clubfit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clubfit Software tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clubfit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clubfit Software (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clubfit_cancel_subscription`: Cancel the paid plan. Cancel every paid Clubfit Software subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clubfit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clubfit Software in Claude or ChatGPT?

Review new members and their payment history. Follow prospects on a trial. Check class attendance and visits from a date. Compare point-of-sale sales with disbursements. Review members sent to debt collection. See [what you can do](https://usefulapi.io/clubfit-software/#uses) for the details.

### Is this an official Clubfit Software product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clubfit Software. The server calls the Clubfit Software API with your own Clubfit Software access, so it sees only the data that your account can see.

### How do I connect Clubfit Software to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clubfit Software by UsefulAPI** and the URL `https://clubfit-software.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Clubfit API username**, **Clubfit API password** and **Club API key (x-api-key)**. Then turn on **Clubfit Software by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clubfit-software https://clubfit-software.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clubfit-software/#connect).

### How do I connect Clubfit Software to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clubfit Software by UsefulAPI** and the URL `https://clubfit-software.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Clubfit API username**, **Clubfit API password** and **Club API key (x-api-key)**. Then install **Clubfit Software by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clubfit Software MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Clubfit API username**, **Clubfit API password** and **Club API key (x-api-key)**. See [Before you connect](https://usefulapi.io/clubfit-software/#setup) for where to find them.

### Do I put my Clubfit Software key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clubfit API username**, **Clubfit API password** and **Club API key (x-api-key)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clubfit Software credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clubfit Software API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clubfit Software.

### Can the AI change my Clubfit Software data?

All 8 Clubfit Software tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clubfit_usage_status` is free). They do not change the limits of the Clubfit Software API, which still apply. Each subscription covers this Clubfit Software server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clubfit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clubfit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clubfit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clubfit Software tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clubfit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clubfit Software MCP server page](https://usefulapi.io/clubfit-software/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
