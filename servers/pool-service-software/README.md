# Pool Service Software MCP server

> Read clients, routes, jobs and invoices; create and schedule jobs in Pool Service Software. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pool Service Software).

- Server URL: https://pool-service-software.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pool-service-software/

## Connect Pool Service Software to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pool Service Software by UsefulAPI, URL https://pool-service-software.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pool%20Service%20Software%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpool-service-software.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pool-service-software https://pool-service-software.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pool-service-software@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pool Service Software by UsefulAPI' https://pool-service-software.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pool-service-software --url https://pool-service-software.usefulapi.io/mcp`, then `codex mcp login pool-service-software`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pool Service Software by UsefulAPI, URL https://pool-service-software.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pool Service Software by UsefulAPI, URL https://pool-service-software.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pool-service-software.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pool Service Software API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in PSS → **Settings → API Keys**. Your company needs the API Access add-on. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which pools are scheduled for service on Thursday, and which technician has each route?
- Show me all overdue invoices and the total still owed by each client.
- What chemical readings did the team record at the Bayview property this month?
- Add a new monthly service property for an existing client, starting next Monday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Pool Service Software server only.

## Tools (36)

### Read only (21)

- `pss_list_clients`: List clients. List clients (customers) with contact details, client type and status. Search by name, email or phone.
- `pss_get_client`: Get a client. Get one client by UUID.
- `pss_list_members`: List team members. List company members (office staff and technicians) with roles and technician details.
- `pss_get_member`: Get a team member. Get one company member by UUID, including roles and technician details.
- `pss_list_properties`: List properties. List properties (the pools and sites serviced for clients), with address, pool volume and service frequency.
- `pss_get_property`: Get a property. Get one property by UUID, including pool volume, surface type, tech notes and flags.
- `pss_list_routes`: List routes. List service routes: which technician services which property, on which weekday, in which stop order.
- `pss_get_route`: Get a route. Get one service route by UUID.
- `pss_list_job_types`: List job types. List job types (for example repair or chemical service) with their ids.
- `pss_get_job_type`: Get a job type. Get one job type by UUID.
- `pss_list_item_types`: List item types. List item types (the categories line items and catalog items belong to).
- `pss_get_item_type`: Get an item type. Get one item type by UUID.
- `pss_list_jobs`: List jobs. List jobs (work orders) with status and dates. Filter by client, property, technician, status or start-date range.
- `pss_get_job`: Get a job. Get one job by UUID, with totals, notes and its scheduled instances.
- `pss_list_job_line_items`: List job line items. List the line items (parts, labour, charges) on one job.
- `pss_list_invoices`: List invoices. List invoices with status, amounts and balance. Filter by client, status or issue-date range.
- `pss_get_invoice`: Get an invoice. Get one invoice by UUID, with its line items and payments.
- `pss_list_visits`: List visits. List service visits in one list: route visits and completed job visits, sorted by service time. Good for 'what did the team do on this day'.
- `pss_get_visit`: Get a visit. Get one visit by UUID, with pool readings (pH, chlorine and so on), checklist items and chemical dosages.
- `pss_list_catalog_items`: List catalog items. List catalog items (the company's price list of parts and services) with rate and stock.
- `pss_get_catalog_item`: Get a catalog item. Get one catalog item by UUID.

### Changes data (11)

- `pss_create_client`: Create a client. Create a client (customer). Requires first name and client type. Creates a record in the company's PSS account.
- `pss_update_client`: Update a client. Change some fields of one client (partial update; only the fields you pass change).
- `pss_create_property`: Create a property. Create a property (pool or site) for an existing client. Requires client id, property type, address and start date.
- `pss_update_property`: Update a property. Change some fields of one property (partial update; only the fields you pass change).
- `pss_create_job`: Create a job. Create a job (work order) for a client. Requires client id, subject and duration type (SingleDay or MultipleDay). Optional line items.
- `pss_update_job`: Update a job. Change some fields of one job (partial update; only the fields you pass change).
- `pss_schedule_job`: Schedule a job. Put a job on a day's route. stopPreference sets where it goes in the day: optimized, first or last.
- `pss_unschedule_job`: Unschedule a job. Take a job off a day's route.
- `pss_reopen_job`: Reopen a completed job. Reopen a job that is marked done so the team can change it.
- `pss_create_catalog_item`: Create a catalog item. Add an item to the company's price list. Requires item type id, name, quantity and rate.
- `pss_update_catalog_item`: Update a catalog item. Change some fields of one catalog item (partial update; only the fields you pass change).

### Your UsefulAPI plan (4)

- `pss_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pss_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pool Service Software tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pss_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pool Service Software (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pss_cancel_subscription`: Cancel the paid plan. Cancel every paid Pool Service Software subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pss\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pool Service Software in Claude or ChatGPT?

See which technician services which pool and when. Review open invoices and their balances. Check what the team recorded on a service day. Add a new client with a pool property. Create a job and put it on a route. Update the price list of parts and services. See [what you can do](https://usefulapi.io/pool-service-software/#uses) for the details.

### Is this an official Pool Service Software product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pool Service Software. The server calls the Pool Service Software API with your own Pool Service Software access, so it sees only the data that your account can see.

### How do I connect Pool Service Software to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pool Service Software by UsefulAPI** and the URL `https://pool-service-software.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Pool Service Software API key**. Then turn on **Pool Service Software by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pool-service-software https://pool-service-software.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pool-service-software/#connect).

### How do I connect Pool Service Software to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pool Service Software by UsefulAPI** and the URL `https://pool-service-software.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Pool Service Software API key**. Then install **Pool Service Software by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pool Service Software MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Pool Service Software API key**. See [Before you connect](https://usefulapi.io/pool-service-software/#setup) for where to find it.

### Do I put my Pool Service Software key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pool Service Software API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pool Service Software credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pool Service Software API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pool Service Software.

### Can the AI change my Pool Service Software data?

Yes, if you approve it. 11 of the 32 Pool Service Software tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pss_usage_status` is free). They do not change the limits of the Pool Service Software API, which still apply. Each subscription covers this Pool Service Software server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pss_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pss_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pss_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pool Service Software tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pss_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pool Service Software MCP server page](https://usefulapi.io/pool-service-software/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
