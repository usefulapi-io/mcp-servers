# Arthur Online MCP server

> Read Arthur properties, units and tenancies; track maintenance and add tasks or notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Arthur Online).

- Server URL: https://arthur-online.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/arthur-online/

## Connect Arthur Online to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Arthur Online by UsefulAPI, URL https://arthur-online.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Arthur%20Online%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Farthur-online.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http arthur-online https://arthur-online.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install arthur-online@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Arthur Online by UsefulAPI' https://arthur-online.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add arthur-online --url https://arthur-online.usefulapi.io/mcp`, then `codex mcp login arthur-online`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Arthur Online by UsefulAPI, URL https://arthur-online.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Arthur Online by UsefulAPI, URL https://arthur-online.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://arthur-online.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Arthur Entity ID**, then sign in with your Arthur Online account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Arthur, open **Settings → Your Account → OAuth Applications** and find the numeric Entity ID in the banner at the top. This server reads properties, units, tenancies, tenants, maintenance, transactions, invoices and certificates. It can create maintenance tasks and task notes when requested; it never deletes records or posts payments. Revoke access in Arthur's OAuth Applications settings.

## Example requests

- Which units are vacant or available to let?
- Show overdue rent transactions for this month.
- Which property certificates have expired?
- Create a maintenance task for the boiler in unit 123.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per property-management account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per property-management account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per property-management account, 1,000,000 tool calls / month

Each paid plan covers this Arthur Online server only.

## Tools (24)

### Read only (18)

- `arthur_list_properties`: List properties. Properties, their addresses, type, owner and managing agent. GET /v2/properties. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_property`: Get property. Properties, their addresses, type, owner and managing agent.
- `arthur_list_units`: List units. Units, vacancy, availability, unit type, market rent and location. GET /v2/units. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_unit`: Get unit. Units, vacancy, availability, unit type, market rent and location.
- `arthur_list_tenancies`: List tenancies. Tenancies, their status, dates, unit and rent details. GET /v2/tenancies. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_tenancy`: Get tenancy. Tenancies, their status, dates, unit and rent details.
- `arthur_list_tenants`: List tenants. Tenant contact details and their linked tenancy; invitation codes are removed. GET /v2/tenants. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_tenant`: Get tenant. Tenant contact details and their linked tenancy; invitation codes are removed.
- `arthur_list_tasks`: List tasks. Maintenance tasks, status, descriptions, due dates, assigned managers and tags. GET /v2/tasks. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_task`: Get task. Maintenance tasks, status, descriptions, due dates, assigned managers and tags.
- `arthur_list_workorders`: List workorders. Contractor work orders, status, title, costs, dates and linked maintenance task. GET /v2/workorders. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_workorder`: Get workorder. Contractor work orders, status, title, costs, dates and linked maintenance task.
- `arthur_list_transactions`: List transactions. Read financial transactions and rent charges, with payment status and dates; never posts money. GET /v2/transactions. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_transaction`: Get transaction. Read financial transactions and rent charges, with payment status and dates; never posts money.
- `arthur_list_invoices`: List invoices. Read contractor invoices, amounts, outstanding balances and payment status; never pays or changes an invoice. GET /v2/invoices. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_invoice`: Get invoice. Read contractor invoices, amounts, outstanding balances and payment status; never pays or changes an invoice.
- `arthur_list_certificates`: List certificates. Property and unit certificates, type, expiry date and status. GET /v2/certificates. Returns data plus the vendor pagination; this is one page, not the whole portfolio.
- `arthur_get_certificate`: Get certificate. Property and unit certificates, type, expiry date and status.

### Changes data (2)

- `arthur_create_unit_task`: Create maintenance task on a unit. WRITE: create a maintenance task associated with a unit when the user requests it. Confirm the intended unit and task details first. POST /v2/units/{unit\_id}/tasks. No files, tenant invitations or financial changes; creates once and is never retried automatically.
- `arthur_add_task_note`: Add note to maintenance task. WRITE: add a note to an existing maintenance task when the user requests it. Confirm the intended task and note first. POST /v2/tasks/{task\_id}/notes. This creates a note once; it is not a tenant message and is never retried automatically.

### Your UsefulAPI plan (4)

- `arthur_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `arthur_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Arthur Online tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `arthur_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Arthur Online (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `arthur_cancel_subscription`: Cancel the paid plan. Cancel every paid Arthur Online subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run arthur\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Arthur Online in Claude or ChatGPT?

Review vacant units and upcoming availability. Review overdue rent transactions. Check property certificate expiry dates. Create a maintenance task for a selected unit. See [what you can do](https://usefulapi.io/arthur-online/#uses) for the details.

### Is this an official Arthur Online product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Arthur Online. The server calls the Arthur Online API with your own Arthur Online access, so it sees only the data that your account can see.

### How do I connect Arthur Online to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Arthur Online by UsefulAPI** and the URL `https://arthur-online.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Arthur Entity ID**, then sign in to **Arthur Online** and approve the access. Then turn on **Arthur Online by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http arthur-online https://arthur-online.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/arthur-online/#connect).

### How do I connect Arthur Online to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Arthur Online by UsefulAPI** and the URL `https://arthur-online.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Arthur Entity ID**, then sign in to **Arthur Online** and approve the access. Then install **Arthur Online by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Arthur Online MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An Arthur Online account. You sign in to Arthur Online and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Arthur Entity ID**, then sign in with your Arthur Online account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Arthur Online credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Arthur Online API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Arthur Online at any time.

### Can the AI change my Arthur Online data?

Yes, if you approve it. 2 of the 20 Arthur Online tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`arthur_usage_status` is free). They do not change the limits of the Arthur Online API, which still apply. Each subscription covers this Arthur Online server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `arthur_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `arthur_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `arthur_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Arthur Online tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `arthur_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Arthur Online MCP server page](https://usefulapi.io/arthur-online/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
