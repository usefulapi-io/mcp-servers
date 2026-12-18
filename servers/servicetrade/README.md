# ServiceTrade MCP server

> Read jobs, appointments, deficiencies, invoices and assets, and add comments in ServiceTrade. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ServiceTrade).

- Server URL: https://servicetrade.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/servicetrade/

## Connect ServiceTrade to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ServiceTrade by UsefulAPI, URL https://servicetrade.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ServiceTrade%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fservicetrade.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http servicetrade https://servicetrade.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install servicetrade@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ServiceTrade by UsefulAPI' https://servicetrade.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add servicetrade --url https://servicetrade.usefulapi.io/mcp`, then `codex mcp login servicetrade`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ServiceTrade by UsefulAPI, URL https://servicetrade.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ServiceTrade by UsefulAPI, URL https://servicetrade.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://servicetrade.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ServiceTrade client id** and **ServiceTrade client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In ServiceTrade, an administrator creates API credentials (OAuth2 client credentials, type **customer**). The credentials act with the permissions of their user. We never ask for a ServiceTrade username or password. The secret is used only to call the API for you and to derive a private account id.

## Example requests

- Which jobs are overdue this week, and at which locations?
- List the open deficiencies at our biggest customer's sites, worst severity first.
- Which invoices from the last 30 days are still unpaid?
- Show the appointments for technician 123 tomorrow.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ServiceTrade server only.

## Tools (26)

### Read only (21)

- `servicetrade_list_jobs`: List jobs. List jobs (service calls, inspections, installs) with status, type, customer, location, owner, due date and estimated price. Filter by status, type, location, customer, technician, due or completion dates.
- `servicetrade_list_locations`: List locations. List customer service locations (sites) with address, company, status and tags.
- `servicetrade_list_companies`: List companies. List companies (customers, vendors, contractors) with city, state and status.
- `servicetrade_list_appointments`: List appointments. List scheduled appointments (technician visits) with time window, job, location and assigned technicians.
- `servicetrade_list_service_requests`: List service requests. List service requests (the work items to perform on a job, with description, service line and window).
- `servicetrade_list_deficiencies`: List deficiencies. List deficiencies (problems found during inspections, such as fire or life-safety defects) with severity, status and asset.
- `servicetrade_list_assets`: List assets. List assets (equipment such as extinguishers, panels, pumps) at customer locations with type, status and name.
- `servicetrade_list_quotes`: List quotes. List quotes with status, customer, location, total and expiry.
- `servicetrade_list_invoices`: List invoices. List invoices with status, customer, job, totals, due date and paid state.
- `servicetrade_list_contracts`: List contracts. List service contracts and agreements with customer, location, review date and active state.
- `servicetrade_list_users`: List users. List users (technicians, sales staff, office staff and customer contacts) with company and status.
- `servicetrade_list_comments`: List comments. List comments on one record. Pass the entity type number and the record id (Asset 2, Job 3, Invoice 6, Quote 9, Deficiency 10, Location 11).
- `servicetrade_get_job`: Get a job. Get one job by id with customer, location, owner, appointments summary, dates and price.
- `servicetrade_get_location`: Get a location. Get one customer location by id with address, contacts and status.
- `servicetrade_get_company`: Get a company. Get one company by id.
- `servicetrade_get_appointment`: Get an appointment. Get one appointment by id with window, technicians and job.
- `servicetrade_get_deficiency`: Get a deficiency. Get one deficiency by id with severity, status, asset and reporting job.
- `servicetrade_get_asset`: Get an asset. Get one asset by id with type, location and status.
- `servicetrade_get_quote`: Get a quote. Get one quote by id with status, line items and totals.
- `servicetrade_get_invoice`: Get an invoice. Get one invoice by id with status, items and totals.
- `servicetrade_whoami`: Show the connected credential. Show which ServiceTrade account, company, user and timezone the connected credential belongs to.

### Changes data (1)

- `servicetrade_add_comment`: Add a comment to a record. WRITE: add a new comment to a job, asset, invoice, quote, deficiency or location. Each call creates one more comment (not idempotent: do not retry blindly).

### Your UsefulAPI plan (4)

- `servicetrade_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `servicetrade_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ServiceTrade tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `servicetrade_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ServiceTrade (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `servicetrade_cancel_subscription`: Cancel the paid plan. Cancel every paid ServiceTrade subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run servicetrade\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ServiceTrade in Claude or ChatGPT?

Find overdue jobs and where they are. Review open deficiencies at a customer site. Check unpaid invoices of the last 30 days. Plan a technician day. Leave a note on a job or deficiency. See [what you can do](https://usefulapi.io/servicetrade/#uses) for the details.

### Is this an official ServiceTrade product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ServiceTrade. The server calls the ServiceTrade API with your own ServiceTrade access, so it sees only the data that your account can see.

### How do I connect ServiceTrade to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ServiceTrade by UsefulAPI** and the URL `https://servicetrade.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ServiceTrade client id** and **ServiceTrade client secret**. Then turn on **ServiceTrade by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http servicetrade https://servicetrade.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/servicetrade/#connect).

### How do I connect ServiceTrade to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ServiceTrade by UsefulAPI** and the URL `https://servicetrade.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ServiceTrade client id** and **ServiceTrade client secret**. Then install **ServiceTrade by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ServiceTrade MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ServiceTrade client id** and **ServiceTrade client secret**. See [Before you connect](https://usefulapi.io/servicetrade/#setup) for where to find them.

### Do I put my ServiceTrade key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ServiceTrade client id** and **ServiceTrade client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ServiceTrade credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ServiceTrade API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ServiceTrade.

### Can the AI change my ServiceTrade data?

Yes, if you approve it. 1 of the 22 ServiceTrade tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`servicetrade_usage_status` is free). They do not change the limits of the ServiceTrade API, which still apply. Each subscription covers this ServiceTrade server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `servicetrade_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `servicetrade_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `servicetrade_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ServiceTrade tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `servicetrade_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ServiceTrade MCP server page](https://usefulapi.io/servicetrade/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
