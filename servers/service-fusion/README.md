# Service Fusion MCP server

> Read Service Fusion customers, jobs, estimates, invoices and schedule; create customers and jobs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Service Fusion).

- Server URL: https://service-fusion.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/service-fusion/

## Connect Service Fusion to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Service Fusion by UsefulAPI, URL https://service-fusion.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Service%20Fusion%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fservice-fusion.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http service-fusion https://service-fusion.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install service-fusion@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Service Fusion by UsefulAPI' https://service-fusion.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add service-fusion --url https://service-fusion.usefulapi.io/mcp`, then `codex mcp login service-fusion`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Service Fusion by UsefulAPI, URL https://service-fusion.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Service Fusion by UsefulAPI, URL https://service-fusion.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://service-fusion.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Service Fusion open **Admin → Developer Settings → API Credentials** (OAuth Consumer) and copy the Client ID and Client Secret. API access is included with the PRO plan; on other plans ask Service Fusion support to enable it. The credentials act with your user's permissions and are used only to call the Service Fusion API on your behalf.

## Example requests

- Which jobs are scheduled for tomorrow and who is assigned to each?
- Show the unpaid invoices from the last 30 days.
- When is an HVAC technician free this week for a 2-hour visit?
- Create a customer called Acme Plumbing with a primary contact and a service address.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Service Fusion server only.

## Tools (30)

### Read only (23)

- `servicefusion_get_me`: Get current user. The Service Fusion user the API credentials belong to: id, name and email. Use it to check the connection.
- `servicefusion_list_customers`: List customers. List customers (newest id order unless sorted). Filter by name, contact, address, city, postal code, phone, email, tags or last-serviced date. Add expand=contacts,locations,custom\_fields to include them.
- `servicefusion_get_customer`: Get customer. One customer by id, optionally with contacts, phones, emails, locations and custom fields.
- `servicefusion_list_customer_equipment`: List customer equipment. List the equipment on file for a customer (type, make, model, serial number, warranty and install dates).
- `servicefusion_get_customer_equipment`: Get customer equipment. One piece of equipment of a customer.
- `servicefusion_list_jobs`: List jobs. List jobs (work orders). Filter by status, number, PO or invoice number, customer, contact, address, phone, email, category, source and start/end/updated/closed dates. Add expand (techs\_assigned, services, products, payments, invoices, visits, notes, ...) for detail.
- `servicefusion_get_job`: Get job. One job by id, optionally with technicians, line items, labor, expenses, payments, invoices, notes, visits and more.
- `servicefusion_list_estimates`: List estimates. List estimates (quotes). Filter by status, number, PO number, customer, contact, address, phone, email, category, source and start/end/requested dates.
- `servicefusion_get_estimate`: Get estimate. One estimate by id, optionally with line items, technicians, notes, tags and more.
- `servicefusion_list_invoices`: List invoices. List invoices with number, total, paid flag, dates and the customer. The API has no invoice filters: sort and page instead (for example sort=-date).
- `servicefusion_get_invoice`: Get invoice. One invoice by id.
- `servicefusion_list_calendar_tasks`: List calendar tasks. List calendar tasks (appointments and to-dos on the schedule) for one day (start\_date or end\_date alone), a date range (both) and/or given users. A task is returned when it overlaps the range.
- `servicefusion_get_calendar_task`: Get calendar task. One calendar task by id.
- `servicefusion_get_availability`: Get technician availability. Open time slots for technicians and/or crews over up to 8 days (end\_date at most 7 days after start\_date). Filter by technician, crew, department, experience level and slot length.
- `servicefusion_list_techs`: List technicians. List technicians and sales reps (name, contact details, department, title, color, field-worker and sales-rep flags).
- `servicefusion_get_tech`: Get technician. One technician by id.
- `servicefusion_list_tech_departments`: List technician departments. The technician department names configured in the account (useful for availability filters).
- `servicefusion_list_crews`: List crews. List crews (named groups of technicians), optionally with their members.
- `servicefusion_get_crew`: Get crew. One crew by id, optionally with its technicians.
- `servicefusion_list_job_categories`: List job categories. The job category names to use when creating or filtering jobs.
- `servicefusion_list_job_statuses`: List job statuses. The job status names (code, name, custom flag, category) to use when creating or filtering jobs.
- `servicefusion_list_payment_types`: List payment types. The payment types configured in the account.
- `servicefusion_list_sources`: List lead sources. The lead/referral sources (short and long names) to use when creating or filtering jobs and estimates.

### Changes data (3)

- `servicefusion_create_customer`: Create customer. WRITE: create a customer in Service Fusion, optionally with contacts (phones, emails) and service locations. It is visible to the whole team and cannot be deleted through this API; creating the same name twice makes two customers, so search with servicefusion\_list\_customers first.
- `servicefusion_create_job`: Create job. WRITE: create a job (work order) for a customer, optionally with address, category, source, assigned technicians, tasks, notes, products, services and other charges. It appears on the team's schedule and cannot be deleted through this API; creating twice makes two jobs. Look up category, source and status names with the list tools first.
- `servicefusion_create_estimate`: Create estimate. WRITE: create an estimate (quote) for a customer, optionally with address, category, source, technicians, tasks, notes, products, services, other charges and tags. It cannot be deleted through this API; creating twice makes two estimates.

### Your UsefulAPI plan (4)

- `servicefusion_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `servicefusion_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Service Fusion tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `servicefusion_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Service Fusion (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `servicefusion_cancel_subscription`: Cancel the paid plan. Cancel every paid Service Fusion subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run servicefusion\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Service Fusion in Claude or ChatGPT?

See which jobs are scheduled and who is assigned. Find an open technician slot. Check which invoices are unpaid. Review a customer and their equipment. Review estimates you sent. Create a customer, job or estimate. See [what you can do](https://usefulapi.io/service-fusion/#uses) for the details.

### Is this an official Service Fusion product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Service Fusion. The server calls the Service Fusion API with your own Service Fusion access, so it sees only the data that your account can see.

### How do I connect Service Fusion to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Service Fusion by UsefulAPI** and the URL `https://service-fusion.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client Secret**. Then turn on **Service Fusion by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http service-fusion https://service-fusion.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/service-fusion/#connect).

### How do I connect Service Fusion to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Service Fusion by UsefulAPI** and the URL `https://service-fusion.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client Secret**. Then install **Service Fusion by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Service Fusion MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/service-fusion/#setup) for where to find them.

### Do I put my Service Fusion key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Service Fusion credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Service Fusion API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Service Fusion.

### Can the AI change my Service Fusion data?

Yes, if you approve it. 3 of the 26 Service Fusion tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`servicefusion_usage_status` is free). They do not change the limits of the Service Fusion API, which still apply. Each subscription covers this Service Fusion server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `servicefusion_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `servicefusion_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `servicefusion_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Service Fusion tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `servicefusion_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Service Fusion MCP server page](https://usefulapi.io/service-fusion/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
