# Zuper MCP server

> Read jobs, customers, invoices and assets; create and update jobs and customers in Zuper. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zuper).

- Server URL: https://zuper.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zuper/

## Connect Zuper to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zuper by UsefulAPI, URL https://zuper.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zuper%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzuper.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zuper https://zuper.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zuper@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zuper by UsefulAPI' https://zuper.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zuper --url https://zuper.usefulapi.io/mcp`, then `codex mcp login zuper`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zuper by UsefulAPI, URL https://zuper.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zuper by UsefulAPI, URL https://zuper.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zuper.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zuper company login name** and **Zuper API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The company login name is the name you sign in to Zuper with. Create the API key in Zuper → **Settings → Account → API Keys** (New API Key). Your key is used only to call the Zuper API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which jobs are scheduled for tomorrow, and who is assigned to each?
- List the open service requests from customers this week.
- Show the invoices that are still unpaid, with their customers.
- What is the logged time on job 123 so far?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zuper server only.

## Tools (40)

### Read only (31)

- `zuper_list_jobs`: List jobs. List jobs with status, schedule, customer and assignment. Good first call.
- `zuper_get_job`: Get a job. Get one job by job\_uid, with its details and line items.
- `zuper_get_job_timelog_summary`: Get job time summary. Get the logged time summary for one job.
- `zuper_list_recurring_jobs`: List recurring jobs. List recurring job schedules.
- `zuper_list_customers`: List customers. List customers with contact details and addresses.
- `zuper_get_customer`: Get a customer. Get one customer by customer\_uid.
- `zuper_list_properties`: List properties. List customer properties (service locations).
- `zuper_get_property`: Get a property. Get one property by property\_uid.
- `zuper_list_organizations`: List organizations. List organizations (commercial customers and accounts).
- `zuper_get_organization`: Get an organization. Get one organization by organization\_uid.
- `zuper_list_users`: List users. List users (field staff and office users) with roles.
- `zuper_get_user`: Get a user. Get one user by user\_uid.
- `zuper_get_user_work_hours`: Get user work hours. Get the work hours of one user.
- `zuper_get_user_teams`: Get user teams. List the teams one user belongs to.
- `zuper_list_assets`: List assets. List assets (equipment) that Zuper tracks.
- `zuper_get_asset`: Get an asset. Get one asset by asset\_uid.
- `zuper_get_asset_history`: Get asset history. List the history of one asset.
- `zuper_list_quotes`: List quotes. List quotes (estimates) with status and totals.
- `zuper_get_quote`: Get a quote. Get one quote (estimate) by estimate\_uid.
- `zuper_list_invoices`: List invoices. List invoices with status and totals.
- `zuper_get_invoice`: Get an invoice. Get one invoice by invoice\_uid.
- `zuper_list_parts`: List parts and products. List parts and services in the catalog with prices and stock.
- `zuper_get_part`: Get a part. Get one part or service by product\_uid.
- `zuper_list_part_transactions`: List part transactions. List stock transactions for parts.
- `zuper_list_service_tasks`: List service tasks. List service tasks of one module. Filters module (e.g. job) and module\_uid are required.
- `zuper_get_service_task`: Get a service task. Get one service task by service\_task\_uid.
- `zuper_list_requests`: List requests. List service requests from customers, with status and assignment.
- `zuper_get_request`: Get a request. Get one service request by request\_uid.
- `zuper_list_projects`: List projects. List projects that group jobs, milestones and phases.
- `zuper_get_project`: Get a project. Get one project by project\_uid.
- `zuper_list_project_phases`: List project phases. List the phases of one project.

### Changes data (5)

- `zuper_create_job`: Create a job. Create a job from the job fields. Sent as {job: {...}}.
- `zuper_update_job`: Update a job. Update a job. The job fields must include job\_uid. Sent as {job: {...}}.
- `zuper_update_job_status`: Update job status. Change the status of one job by job\_uid.
- `zuper_create_customer`: Create a customer. Create a customer from the customer fields. Sent as {customer: {...}}.
- `zuper_update_customer`: Update a customer. Update one customer by customer\_uid. Sent as {customer: {...}}.

### Your UsefulAPI plan (4)

- `zuper_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zuper_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zuper tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zuper_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zuper (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zuper_cancel_subscription`: Cancel the paid plan. Cancel every paid Zuper subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zuper\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zuper in Claude or ChatGPT?

Check the job schedule and assignments. Review open service requests. Review quotes and invoices with their totals. Check the time logged on a job. Create a job or change its status. See [what you can do](https://usefulapi.io/zuper/#uses) for the details.

### Is this an official Zuper product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zuper. The server calls the Zuper API with your own Zuper access, so it sees only the data that your account can see.

### How do I connect Zuper to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zuper by UsefulAPI** and the URL `https://zuper.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zuper company login name** and **Zuper API key**. Then turn on **Zuper by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zuper https://zuper.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zuper/#connect).

### How do I connect Zuper to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zuper by UsefulAPI** and the URL `https://zuper.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zuper company login name** and **Zuper API key**. Then install **Zuper by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zuper MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zuper company login name** and **Zuper API key**. See [Before you connect](https://usefulapi.io/zuper/#setup) for where to find them.

### Do I put my Zuper key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zuper company login name** and **Zuper API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zuper credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zuper API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zuper.

### Can the AI change my Zuper data?

Yes, if you approve it. 5 of the 36 Zuper tools can create or change data. The other 31 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zuper_usage_status` is free). They do not change the limits of the Zuper API, which still apply. Each subscription covers this Zuper server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zuper_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zuper_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zuper_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zuper tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zuper_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zuper MCP server page](https://usefulapi.io/zuper/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
