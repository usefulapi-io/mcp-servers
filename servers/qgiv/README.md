# Qgiv MCP server

> Read Qgiv (Bloomerang Fundraising) donations, refunds, recurring gifts, P2P registrations, events. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Qgiv).

- Server URL: https://qgiv.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/qgiv/

## Connect Qgiv to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Qgiv by UsefulAPI, URL https://qgiv.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Qgiv%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fqgiv.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http qgiv https://qgiv.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install qgiv@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Qgiv by UsefulAPI' https://qgiv.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add qgiv --url https://qgiv.usefulapi.io/mcp`, then `codex mcp login qgiv`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Qgiv by UsefulAPI, URL https://qgiv.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Qgiv by UsefulAPI, URL https://qgiv.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://qgiv.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qgiv API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Qgiv open **Data Tools \> API Access \> Create API Token** and select the forms it may read. The token is used only to call the Qgiv API on your behalf; it is never shown to anyone. Donor contact details are returned only when you ask for them.

## Example requests

- How much did we raise in donations last week?
- Show the most recent donations with amounts and funds.
- Which recurring gift schedules do we have right now?
- Were there any refunds this month and how much were they?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Qgiv server only.

## Tools (25)

### Read only (21)

- `qgiv_list_recent_transactions`: List recent transactions. The most recent donations/transactions (newest first as Qgiv returns them): id, status, date, amount, fee, net, donor name and id, form, recurring link, payment type and last four card digits, fund. Donor contact details are left out unless include\_contact is set; full card numbers are never returned.
- `qgiv_list_transactions_by_date`: List transactions by date range. Transactions between two dates (inclusive), at most 31 days per call, paged with offset/limit. Same fields as qgiv\_list\_recent\_transactions. Qgiv has no server-side paging, so a busy range is fetched whole and sliced; use a shorter range if it is too large.
- `qgiv_list_transactions_after_id`: List transactions after an id. Transactions with an id greater than the given one, sorted by id ascending and paged with limit; next\_after\_id is the cursor for the next call (use it as after\_id). Handy for syncing new gifts.
- `qgiv_get_transaction`: Get transaction. One transaction in full: donation lines, fund/restriction, dedication, custom-field answers, event packages, registrations, refunds. Contact details only with include\_contact; card data is reduced to the last four digits.
- `qgiv_list_recent_refunds`: List recent refunds. The most recent refunds (read-only): id, original transaction, refund and settle dates, amount, payment type, last four digits, fund.
- `qgiv_list_refunds_by_date`: List refunds by date range. Refunds between two dates (inclusive), at most 31 days per call, paged with offset/limit.
- `qgiv_get_refund`: Get refund. One refund in full by id (read-only; this server never issues refunds).
- `qgiv_list_recurring_schedules`: List recurring gift schedules. Recurring donation schedules (read-only): id, start/end date, next billing date, frequency, amount, state, donor name and id, plus Qgiv's 12-month forecast. Filter by status active, paused, expired or deleted. Paged with offset/limit.
- `qgiv_get_recurring_schedule`: Get recurring gift schedule. One recurring donation schedule by id (read-only; schedules cannot be changed here).
- `qgiv_list_statements`: List statements. Monthly fee/payout statements: id, date, amount contributed, fees, refunded, debited, credited and the summary totals (without the per-transaction rows; use qgiv\_get\_statement for those). Paged with offset/limit.
- `qgiv_get_latest_statements`: Get latest statements. The latest statement(s) for the organization or form, with summary totals (per-transaction rows left out).
- `qgiv_get_statement`: Get statement. One statement by id with its transaction rows (first 100 shown; donor names only).
- `qgiv_list_recent_registrations`: List recent P2P registrations. The most recent peer-to-peer (Hobnob) event registrations: id, category, registrant name, team, fundraising goal and amount raised. Contact details only with include\_contact.
- `qgiv_list_registrations_by_date`: List P2P registrations by date range. Peer-to-peer registrations between two dates (inclusive), at most 31 days per call, paged with offset/limit.
- `qgiv_get_registration`: Get P2P registration. One peer-to-peer registration in full (purchase history, team, totals, child registrations). Contact details only with include\_contact.
- `qgiv_list_events`: List events. Events (ticketed/auction events) on the forms the token covers: id, dates and the top-level settings. Set include\_details for packages, questions and promo codes. Notification e-mail addresses are never returned.
- `qgiv_list_pledges`: List pledge options. Pledge options configured on the form(s) (title, value, frequency, begin date, iterations, state), not donors' pledge records.
- `qgiv_get_pledge`: Get pledge option. One pledge option by id. POST /pledges/{id} (no package is sent, so nothing is changed).
- `qgiv_list_custom_fields`: List custom fields. Custom (additional-question) fields configured on the form(s): id, reference, title, input type, required flags, display flags.
- `qgiv_list_report_mappings`: List report mappings. Report mappings (accounting export mappings) on the form(s): id, identifier, mapping data, export service, type.
- `qgiv_get_report_mapping`: Get report mapping. One report mapping by id.

### Your UsefulAPI plan (4)

- `qgiv_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `qgiv_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Qgiv tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `qgiv_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Qgiv (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `qgiv_cancel_subscription`: Cancel the paid plan. Cancel every paid Qgiv subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run qgiv\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Qgiv in Claude or ChatGPT?

Add up donations for a date range. Check refunds and their size. Review recurring gift schedules. See peer-to-peer registrations and amounts raised. Check monthly fee and payout statements. List your events with packages and promo codes. See [what you can do](https://usefulapi.io/qgiv/#uses) for the details.

### Is this an official Qgiv product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Qgiv. The server calls the Qgiv API with your own Qgiv access, so it sees only the data that your account can see.

### How do I connect Qgiv to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Qgiv by UsefulAPI** and the URL `https://qgiv.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Qgiv API token**. Then turn on **Qgiv by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http qgiv https://qgiv.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/qgiv/#connect).

### How do I connect Qgiv to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Qgiv by UsefulAPI** and the URL `https://qgiv.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Qgiv API token**. Then install **Qgiv by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Qgiv MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Qgiv API token**. See [Before you connect](https://usefulapi.io/qgiv/#setup) for where to find it.

### Do I put my Qgiv key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qgiv API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Qgiv credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Qgiv API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Qgiv.

### Can the AI change my Qgiv data?

All 21 Qgiv tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`qgiv_usage_status` is free). They do not change the limits of the Qgiv API, which still apply. Each subscription covers this Qgiv server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `qgiv_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `qgiv_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `qgiv_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Qgiv tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `qgiv_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Qgiv MCP server page](https://usefulapi.io/qgiv/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
