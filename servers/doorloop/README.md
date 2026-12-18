# DoorLoop MCP server

> Read DoorLoop properties, units, leases, tenants and payments; create tasks and task updates. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DoorLoop).

- Server URL: https://doorloop.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/doorloop/

## Connect DoorLoop to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DoorLoop by UsefulAPI, URL https://doorloop.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DoorLoop%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdoorloop.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http doorloop https://doorloop.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install doorloop@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DoorLoop by UsefulAPI' https://doorloop.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add doorloop --url https://doorloop.usefulapi.io/mcp`, then `codex mcp login doorloop`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DoorLoop by UsefulAPI, URL https://doorloop.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DoorLoop by UsefulAPI, URL https://doorloop.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://doorloop.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DoorLoop API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in DoorLoop → company **Settings → Zapier & API Keys**. The key's role decides what this server can read or change. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which tenants have an outstanding balance above $500, and on which leases?
- List all leases that end in the next 60 days.
- Show open work orders for our Maple Street property.
- Create a task for the maintenance team to inspect unit 4B.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this DoorLoop server only.

## Tools (25)

### Read only (19)

- `doorloop_get_current_user`: Get current user. Get the DoorLoop user that created this API key. Good first call to confirm the connection.
- `doorloop_list_properties`: List properties. List properties (buildings) with address, class and portfolio.
- `doorloop_get_property`: Get a property. Get one property by id.
- `doorloop_list_units`: List units. List rental units with rent, bedrooms and status. Without filter\_active the API returns active units only.
- `doorloop_get_unit`: Get a unit. Get one unit by id.
- `doorloop_list_leases`: List leases. List leases with dates, rent, status and outstanding balance. Use calculatedStatus or situation to find at-risk or late leases.
- `doorloop_get_lease`: Get a lease. Get one lease by id.
- `doorloop_list_lease_tenants`: List lease tenants. List tenants joined to their leases, with move-in and move-out dates. Best way to map tenants to leases.
- `doorloop_list_tenants`: List tenants. List tenants and prospects with contact details.
- `doorloop_get_tenant`: Get a tenant. Get one tenant by id.
- `doorloop_list_lease_payments`: List lease payments. List rent payments received on leases.
- `doorloop_list_lease_charges`: List lease charges. List charges (rent, fees, late fees) billed on leases. Use totalBalanceGreaterThan to find unpaid charges.
- `doorloop_list_tasks`: List tasks. List tasks, work orders, tenant requests and owner requests.
- `doorloop_get_task`: Get a task. Get one task by id.
- `doorloop_list_owners`: List owners. List property owners.
- `doorloop_list_vendors`: List vendors. List maintenance vendors.
- `doorloop_list_portfolios`: List portfolios. List portfolios (property groups).
- `doorloop_list_users`: List users. List DoorLoop users of the company.
- `doorloop_list_accounts`: List accounts. List chart-of-accounts entries.

### Changes data (2)

- `doorloop_create_task`: Create a task. WRITE: create a task in DoorLoop. INTERNAL\_TASK needs requested\_by\_user, TENANT\_REQUEST needs requested\_by\_tenant, OWNER\_REQUEST needs requested\_by\_owner, WORK\_ORDER needs assigned\_to\_vendor. Notifications are off unless you set them. Each call creates a new task.
- `doorloop_post_task_update`: Post an update on a task. WRITE: post a message on an existing task and optionally change its status, priority, due date or assignees. Each call adds a new update. Notifications are off unless you set them.

### Your UsefulAPI plan (4)

- `doorloop_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `doorloop_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DoorLoop tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `doorloop_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DoorLoop (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `doorloop_cancel_subscription`: Cancel the paid plan. Cancel every paid DoorLoop subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run doorloop\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DoorLoop in Claude or ChatGPT?

Find tenants with unpaid balances. Review leases that end soon. Check rent payments received. See open work orders for a property. Create a task for the maintenance team. Update the status of a task. See [what you can do](https://usefulapi.io/doorloop/#uses) for the details.

### Is this an official DoorLoop product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DoorLoop. The server calls the DoorLoop API with your own DoorLoop access, so it sees only the data that your account can see.

### How do I connect DoorLoop to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DoorLoop by UsefulAPI** and the URL `https://doorloop.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DoorLoop API key**. Then turn on **DoorLoop by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http doorloop https://doorloop.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/doorloop/#connect).

### How do I connect DoorLoop to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DoorLoop by UsefulAPI** and the URL `https://doorloop.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DoorLoop API key**. Then install **DoorLoop by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DoorLoop MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DoorLoop API key**. See [Before you connect](https://usefulapi.io/doorloop/#setup) for where to find it.

### Do I put my DoorLoop key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DoorLoop API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DoorLoop credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DoorLoop API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DoorLoop.

### Can the AI change my DoorLoop data?

Yes, if you approve it. 2 of the 21 DoorLoop tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`doorloop_usage_status` is free). They do not change the limits of the DoorLoop API, which still apply. Each subscription covers this DoorLoop server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `doorloop_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `doorloop_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `doorloop_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DoorLoop tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `doorloop_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DoorLoop MCP server page](https://usefulapi.io/doorloop/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
