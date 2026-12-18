# TenantCloud MCP server

> Read properties, payments, balances and maintenance, and create or update tasks in TenantCloud. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TenantCloud).

- Server URL: https://tenantcloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tenantcloud/

## Connect TenantCloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TenantCloud by UsefulAPI, URL https://tenantcloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TenantCloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftenantcloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tenantcloud https://tenantcloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tenantcloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TenantCloud by UsefulAPI' https://tenantcloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tenantcloud --url https://tenantcloud.usefulapi.io/mcp`, then `codex mcp login tenantcloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TenantCloud by UsefulAPI, URL https://tenantcloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TenantCloud by UsefulAPI, URL https://tenantcloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tenantcloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TenantCloud Personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in TenantCloud → **Settings → API → Personal access tokens**. Create a token with the full-access scope. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my properties have outstanding balances, and how much is owed?
- Show the maintenance requests that are still open, sorted by priority.
- List the payments received this month and whether they are reconciled.
- Create a task to check the boiler at unit 12 next Monday at 9am.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TenantCloud server only.

## Tools (22)

### Read only (16)

- `tenantcloud_list_properties`: List properties. List the rental properties on the account with their name, address, currency and counts. Start here to find property ids.
- `tenantcloud_get_property`: Get a property. Get one property by id, with its attributes and any related records you include.
- `tenantcloud_list_transactions`: List transactions. List accounting transactions (charges, fees and other ledger entries) with date, amount, currency, status and linked property, unit and client.
- `tenantcloud_get_transaction`: Get a transaction. Get one accounting transaction by id.
- `tenantcloud_list_payments`: List payments. List payments received or made (amount, currency, date, refund flag, reconciliation status) with the linked client, property and unit.
- `tenantcloud_get_payment`: Get a payment. Get one payment by id.
- `tenantcloud_list_balances`: List outstanding balances. List outstanding balances per client, property, unit or lease, so you see who owes what. Sort by 'outstanding' or '-outstanding'.
- `tenantcloud_list_transaction_accounts`: List transaction accounts. List the chart of accounts used by transactions (income and expense accounts, with their section).
- `tenantcloud_list_tasks`: List tasks. List to-do tasks (title, text, reminder date, resolved state) with the property, unit and assignee.
- `tenantcloud_get_task`: Get a task. Get one task by id.
- `tenantcloud_list_maintenance_requests`: List maintenance requests. List maintenance requests (repair tickets) with their status, priority, property, unit, client and assignee.
- `tenantcloud_get_maintenance_request`: Get a maintenance request. Get one maintenance request by id, with its details and any related records you include.
- `tenantcloud_list_messages`: List messages. List messenger messages between the account and its tenants and owners. Pass sort to order them.
- `tenantcloud_get_message`: Get a message. Get one messenger message by id, with its sender and thread links you include.
- `tenantcloud_list_inspection_items`: List inspection items. List property inspection items (findings with status and type) for a unit or the whole account.
- `tenantcloud_get_inspection_item`: Get an inspection item. Get one inspection item by id.

### Changes data (2)

- `tenantcloud_create_task`: Create a task. Create a to-do task on the account, optionally linked to a unit and with a reminder date. Writes one new task record.
- `tenantcloud_update_task`: Update a task. Change a task's title, text, reminder date or resolved state. Only the fields you pass change. Repeating the same update gives the same result.

### Your UsefulAPI plan (4)

- `tenantcloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tenantcloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TenantCloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tenantcloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TenantCloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tenantcloud_cancel_subscription`: Cancel the paid plan. Cancel every paid TenantCloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tenantcloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TenantCloud in Claude or ChatGPT?

Find outstanding balances per property. Review maintenance requests. Check payments and their reconciliation. Add a task for a unit and track it. See [what you can do](https://usefulapi.io/tenantcloud/#uses) for the details.

### Is this an official TenantCloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TenantCloud. The server calls the TenantCloud API with your own TenantCloud access, so it sees only the data that your account can see.

### How do I connect TenantCloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TenantCloud by UsefulAPI** and the URL `https://tenantcloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TenantCloud Personal access token**. Then turn on **TenantCloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tenantcloud https://tenantcloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tenantcloud/#connect).

### How do I connect TenantCloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TenantCloud by UsefulAPI** and the URL `https://tenantcloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TenantCloud Personal access token**. Then install **TenantCloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TenantCloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TenantCloud Personal access token**. See [Before you connect](https://usefulapi.io/tenantcloud/#setup) for where to find it.

### Do I put my TenantCloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TenantCloud Personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TenantCloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TenantCloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TenantCloud.

### Can the AI change my TenantCloud data?

Yes, if you approve it. 2 of the 18 TenantCloud tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tenantcloud_usage_status` is free). They do not change the limits of the TenantCloud API, which still apply. Each subscription covers this TenantCloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tenantcloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tenantcloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tenantcloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TenantCloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tenantcloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TenantCloud MCP server page](https://usefulapi.io/tenantcloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
