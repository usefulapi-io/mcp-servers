# FieldPulse MCP server

> Read FieldPulse customers, jobs, estimates, invoices, assets and projects; create and update jobs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FieldPulse).

- Server URL: https://fieldpulse.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fieldpulse/

## Connect FieldPulse to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FieldPulse by UsefulAPI, URL https://fieldpulse.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FieldPulse%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffieldpulse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fieldpulse https://fieldpulse.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fieldpulse@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FieldPulse by UsefulAPI' https://fieldpulse.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fieldpulse --url https://fieldpulse.usefulapi.io/mcp`, then `codex mcp login fieldpulse`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FieldPulse by UsefulAPI, URL https://fieldpulse.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FieldPulse by UsefulAPI, URL https://fieldpulse.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fieldpulse.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FieldPulse API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

FieldPulse issues API tokens through support: email **support@fieldpulse.com** (or use the chat in the app) to have a token registered and activated for your account. The token is sent only to the FieldPulse API on your behalf; it is never shown to anyone.

## Example requests

- List the jobs created this week with their status and who is assigned to them.
- Show the details and the balance due of invoice 1234.
- Create a customer lead for Maria Lopez, phone 555-0142, with a service address on Oak Street.
- Mark job 9876 as completed and add a note that the part was replaced.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this FieldPulse server only.

## Tools (47)

### Read only (39)

- `fieldpulse_list_customers`: List customers. List or search customers (name, email, phone, address, status, assigned user).
- `fieldpulse_get_customer`: Get customer. One customer by id.
- `fieldpulse_list_customer_contacts`: List customer contacts. The contacts (people) of one customer.
- `fieldpulse_get_customer_contact`: Get customer contact. One contact of a customer.
- `fieldpulse_list_jobs`: List jobs. List or search jobs (type, status, customer, schedule, assignments), optionally within a created-at range or by custom status ids.
- `fieldpulse_get_job`: Get job. One job by id, optionally with its custom field values.
- `fieldpulse_list_job_status_workflows`: List job status workflows. The job status workflows (use their ids with fieldpulse\_list\_job\_workflow\_statuses and when setting a custom job status).
- `fieldpulse_list_job_workflow_statuses`: List job workflow statuses. The custom job statuses of all workflows, with their ids (for filtering jobs or setting a status).
- `fieldpulse_list_estimates`: List estimates. List or search estimates (customer, status, totals, line items).
- `fieldpulse_get_estimate`: Get estimate. One estimate by id.
- `fieldpulse_list_invoices`: List invoices. List or search invoices (customer, status, totals, due dates).
- `fieldpulse_get_invoice`: Get invoice. One invoice by id.
- `fieldpulse_list_payments`: List payments. List or search payments (amount, method, date, invoice).
- `fieldpulse_get_payment`: Get payment. One payment by id.
- `fieldpulse_list_assets`: List assets. List or search customer assets (equipment) by install status.
- `fieldpulse_get_asset`: Get asset. One asset by id.
- `fieldpulse_list_asset_categories`: List asset categories. List asset categories.
- `fieldpulse_list_locations`: List locations. List locations (service addresses) of a customer or a job.
- `fieldpulse_get_location`: Get location. One location by id.
- `fieldpulse_list_projects`: List projects. List or search projects (status, completion).
- `fieldpulse_get_project`: Get project. One project by id.
- `fieldpulse_list_contracts`: List contracts. List contracts (maintenance agreements).
- `fieldpulse_get_contract`: Get contract. One contract by id.
- `fieldpulse_list_items`: List items. List the invoice item catalog (products and services with prices).
- `fieldpulse_get_item`: Get item. One invoice item by id.
- `fieldpulse_list_purchase_orders`: List purchase orders. List purchase orders.
- `fieldpulse_get_purchase_order`: Get purchase order. One purchase order by id.
- `fieldpulse_list_vendors`: List vendors. List vendors (suppliers).
- `fieldpulse_get_vendor`: Get vendor. One vendor by id.
- `fieldpulse_list_company_profiles`: List company profiles. The company profile(s) of this FieldPulse account (name, address, contact details, settings).
- `fieldpulse_list_users`: List users. List the account's users (team members) with ids for assignments.
- `fieldpulse_list_teams`: List teams. List the account's teams.
- `fieldpulse_list_tags`: List tags. List tags for customers or jobs.
- `fieldpulse_list_lead_sources`: List lead sources. List customer lead sources.
- `fieldpulse_list_pipeline_statuses`: List pipeline statuses. List customer pipeline statuses.
- `fieldpulse_list_custom_fields`: List custom fields. List custom field definitions, optionally for one object type.
- `fieldpulse_list_comments`: List comments. List comments on a record (customer, job, project, subtasks, invoice).
- `fieldpulse_list_subtasks`: List subtasks. List subtasks (job checklist items) by status or assigned user.
- `fieldpulse_list_timesheets`: List timesheets. List timesheet entries (clock in/out), optionally for one user or a time window.

### Changes data (4)

- `fieldpulse_create_customer`: Create customer. WRITE: create a customer (lead or account). Give first\_name and/or last\_name, or a unique display\_name. Creates a new record every call; check fieldpulse\_list\_customers first to avoid duplicates.
- `fieldpulse_update_customer`: Update customer. WRITE: change fields of one customer (only the fields you pass). If FieldPulse asks for a name, include first\_name/last\_name or display\_name.
- `fieldpulse_create_job`: Create job. WRITE: create a job for an existing customer. Needs customer\_id, job\_type and the numeric billing value FieldPulse requires; set a status (1-6) or a custom status\_id + status\_workflow\_id. Creates a new job every call.
- `fieldpulse_update_job`: Update job. WRITE: change a job: status, schedule, notes, assignments, location. FieldPulse requires customer\_id, job\_type and billing on every update, so this reads the job first and keeps those (and its current status) unless you pass new values. The read and the write are two requests; FieldPulse offers no version check.

### Your UsefulAPI plan (4)

- `fieldpulse_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fieldpulse_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FieldPulse tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fieldpulse_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FieldPulse (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fieldpulse_cancel_subscription`: Cancel the paid plan. Cancel every paid FieldPulse subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fieldpulse\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FieldPulse in Claude or ChatGPT?

List jobs with their status and assignments. Check invoices, estimates and payments. Look up a customer with contacts and service addresses. Check team timesheets and users. Create or update a customer or a job. See [what you can do](https://usefulapi.io/fieldpulse/#uses) for the details.

### Is this an official FieldPulse product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FieldPulse. The server calls the FieldPulse API with your own FieldPulse access, so it sees only the data that your account can see.

### How do I connect FieldPulse to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FieldPulse by UsefulAPI** and the URL `https://fieldpulse.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **FieldPulse API token**. Then turn on **FieldPulse by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fieldpulse https://fieldpulse.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fieldpulse/#connect).

### How do I connect FieldPulse to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FieldPulse by UsefulAPI** and the URL `https://fieldpulse.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **FieldPulse API token**. Then install **FieldPulse by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FieldPulse MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **FieldPulse API token**. See [Before you connect](https://usefulapi.io/fieldpulse/#setup) for where to find it.

### Do I put my FieldPulse key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FieldPulse API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FieldPulse credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FieldPulse API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FieldPulse.

### Can the AI change my FieldPulse data?

Yes, if you approve it. 4 of the 43 FieldPulse tools can create or change data. The other 39 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fieldpulse_usage_status` is free). They do not change the limits of the FieldPulse API, which still apply. Each subscription covers this FieldPulse server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fieldpulse_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fieldpulse_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fieldpulse_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FieldPulse tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fieldpulse_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FieldPulse MCP server page](https://usefulapi.io/fieldpulse/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
