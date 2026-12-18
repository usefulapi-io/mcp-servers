# JobNimbus MCP server

> Manage JobNimbus contacts, jobs, tasks, estimates and invoices from chat. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by JobNimbus).

- Server URL: https://jobnimbus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jobnimbus/

## Connect JobNimbus to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name JobNimbus by UsefulAPI, URL https://jobnimbus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=JobNimbus%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjobnimbus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jobnimbus https://jobnimbus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jobnimbus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'JobNimbus by UsefulAPI' https://jobnimbus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jobnimbus --url https://jobnimbus.usefulapi.io/mcp`, then `codex mcp login jobnimbus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name JobNimbus by UsefulAPI, URL https://jobnimbus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name JobNimbus by UsefulAPI, URL https://jobnimbus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jobnimbus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **JobNimbus API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in JobNimbus → **Settings → API → New API key**. The key carries the permissions of the Access Profile you pick. It is used only to call the JobNimbus API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which jobs are currently in the Approved status?
- Which tasks are due this week and for which customers?
- Show the first 25 invoices with their totals, payments and amounts still owed.
- Add a note to the Oak Street roofing job saying materials arrive Thursday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this JobNimbus server only.

## Tools (29)

### Read only (16)

- `jobnimbus_get_account_settings`: Get account settings. Fetch the account's configuration: contact and job workflows with their statuses, task types, activity (note) types, file types and lead sources. Use it to find the exact record\_type\_name / status\_name / source\_name values the create and update tools need. Pass field (e.g. groups) to get just one setting.
- `jobnimbus_list_users`: List users. List the account's JobNimbus users (team members) with name, email, id and whether they are active. The id is what owners, sales\_rep and owner\_ids take.
- `jobnimbus_list_contacts`: List or search contacts. List contacts (customers, leads, adjusters, subcontractors…), newest first by default, optionally filtered with an ElasticSearch-style query. Returns {count, results}.
- `jobnimbus_get_contact`: Get one contact. Fetch a single contact by jnid: name, company, phones, email, address, workflow status, lead source, sales rep and custom fields.
- `jobnimbus_list_jobs`: List or search jobs. List jobs (projects), newest first by default, optionally filtered — e.g. by status {"must":\[{"term":{"status\_name":"Lead"}}\]} or by the related contact via related\_id. Returns {count, results}.
- `jobnimbus_get_job`: Get one job. Fetch a single job by jnid: name, number, workflow and status, address, sales rep, owners, related contacts and custom fields.
- `jobnimbus_list_tasks`: List or search tasks. List tasks and appointments, optionally for one contact or job (related\_id) or filtered, e.g. open ones: {"must":\[{"term":{"is\_completed":false}}\]}. Returns {count, results}.
- `jobnimbus_get_task`: Get one task. Fetch a single task or appointment by jnid: title, type, start/end, priority, completion, owners and related records.
- `jobnimbus_list_activities`: List activity and notes. List activity entries — notes plus system events such as status changes and record creation — optionally for one contact or job (related\_id). Returns {count, activity}.
- `jobnimbus_list_files`: List file attachments. List file attachments (photos, documents) with filename, content type, size, file type and the contact/job they belong to — optionally for one record (related\_id). Metadata only; file bytes are not downloaded. Default size 25. Returns {count, files, pagination} with whole records within an output budget. Continue with pagination.next\_offset as from, keeping the same filters; null means finished. A returned page can be smaller than size: do not advance by size.
- `jobnimbus_list_estimates`: List estimates. List estimates with number, status, line items, subtotal, tax, total, margin, e-sign state and related job/contact. Returns {count, results}; count is the account total.
- `jobnimbus_list_invoices`: List invoices. List invoices with number, status, line items, total, total\_paid, amount due, due date and related job/contact. Returns {count, results}; count is the account total.
- `jobnimbus_get_invoice`: Get one invoice. Fetch a single invoice by jnid, including line items, payments applied, total, total\_paid and due.
- `jobnimbus_get_estimate`: Get one estimate. Fetch a single estimate by jnid: status and status\_name (Draft, ...), line items, totals, related job/contact, template\_id and e-sign state.
- `jobnimbus_receivables_report`: Receivables report: open invoices by age. Open invoices aged by due date, computed here in ONE call over every invoice of the account: per customer (default; the invoice's related contact; invoices without one are in the No customer row) or per job — open invoices, amount due, overdue amount, oldest days overdue, and the amount in each bucket (not yet due, 1-30, 31-60, 61-90, over 90 days past date\_due; date\_invoice when there is no due date; no\_due\_date when there is neither). Counts active invoices that are not Draft, Void or Cancelled and have an amount due above 0 (due, else total - total\_paid). Rows are sorted by overdue amount, then amount due. Amounts are in the account currency. Reads pages of 500, at most 20 pages (10,000 invoices, JobNimbus's search window); complete is false when the read was cut or the list changed during it. JobNimbus: GET /v2/invoices. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `jobnimbus_job_pipeline_report`: Job pipeline report: jobs per status and stale jobs. Active jobs per workflow status (default) or per sales rep, computed here in ONE call over every job of the account: jobs, stale jobs (more than stale\_after\_days in the current status), average and oldest days in the current status (from date\_status\_change, else date\_created; jobs with neither date count as jobs\_without\_date), plus the stalest jobs (name, number, status, sales rep, days). Counts active jobs that are not archived. Status rows follow the account's workflow order (account settings, read only for status rows); sales reps are sorted by stale jobs, then jobs. Reads pages of 500 jobs (oldest first), at most 20 pages (10,000 jobs, JobNimbus's search window); complete is false when the read was cut or the list changed during it. JobNimbus: GET /account/settings, /jobs. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (9)

- `jobnimbus_create_draft_estimate`: Create a draft estimate. Save a new DRAFT estimate on an existing job, linked to the job's customer, with catalog or free-form lines. It is only saved: nothing is sent, no signature is requested, and JobNimbus automations and notifications are skipped for this save. external\_id is your duplicate key: if an active estimate with it exists on this job, that one is returned and nothing is created, so a retry is safe (create estimates one at a time, not in parallel). The Draft status code is learned from the account's existing estimates (at least one Draft estimate must exist). The result is read back.
- `jobnimbus_update_draft_estimate`: Update a draft estimate. Change a DRAFT estimate that was not sent for signature: replace its line items and/or set number, date, internal note or template. Refused for any other status. Only the fields you pass are sent; nothing goes to the customer (automations and notifications are skipped). The result is read back.
- `jobnimbus_create_contact`: Create a contact. Create a contact. Give at least one of first\_name, last\_name, display\_name or company. record\_type\_name (a contact workflow, e.g. Customer) and status\_name (a status in that workflow, e.g. Lead) are required and must match the account settings (jobnimbus\_get\_account\_settings). Workflow automations may fire.
- `jobnimbus_update_contact`: Update a contact. Edit fields on an existing contact — only the fields you pass change. Changing status\_name moves it along its workflow (automations may fire). Cannot delete or archive.
- `jobnimbus_create_job`: Create a job. Create a job (project). name, record\_type\_name (a job workflow, e.g. Residential) and status\_name (a status in it, e.g. Lead) are required and must match the account settings. Link the homeowner with primary\_contact\_id. Workflow automations may fire.
- `jobnimbus_update_job`: Update a job. Edit fields on an existing job — e.g. move it to a new status\_name, change the address, sales rep or dates. Only the fields you pass change; if JobNimbus rejects a status change, pass record\_type\_name alongside status\_name. Automations may fire. Cannot delete or archive.
- `jobnimbus_create_task`: Create a task. Create a task or appointment on a contact or job. title, date\_start (unix seconds) and record\_type\_name (a task type from the account settings, e.g. Task or Appointment) are required; related\_id links it to the contact/job.
- `jobnimbus_update_task`: Update a task. Edit an existing task — reschedule it, change the title or priority, reassign it, or mark it complete with is\_completed=true (reopen with false). Only the fields you pass change. Cannot delete.
- `jobnimbus_create_note`: Add a note. Add a note (activity entry) to a contact or job's activity feed. record\_type\_name defaults to Note; use another activity type from the account settings if needed.

### Your UsefulAPI plan (4)

- `jobnimbus_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jobnimbus_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the JobNimbus tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jobnimbus_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for JobNimbus (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jobnimbus_cancel_subscription`: Cancel the paid plan. Cancel every paid JobNimbus subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jobnimbus\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with JobNimbus in Claude or ChatGPT?

List jobs by status. Check invoices and estimates with their totals. Check open tasks, or create and complete a task. Add a note to a job or contact. Create a job or update its details. Look up, add or update a contact. See [what you can do](https://usefulapi.io/jobnimbus/#uses) for the details.

### Is this an official JobNimbus product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by JobNimbus. The server calls the JobNimbus API with your own JobNimbus access, so it sees only the data that your account can see.

### How do I connect JobNimbus to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **JobNimbus by UsefulAPI** and the URL `https://jobnimbus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **JobNimbus API key**. Then turn on **JobNimbus by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jobnimbus https://jobnimbus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jobnimbus/#connect).

### How do I connect JobNimbus to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **JobNimbus by UsefulAPI** and the URL `https://jobnimbus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **JobNimbus API key**. Then install **JobNimbus by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted JobNimbus MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **JobNimbus API key**. See [Before you connect](https://usefulapi.io/jobnimbus/#setup) for where to find it.

### Do I put my JobNimbus key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **JobNimbus API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my JobNimbus credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the JobNimbus API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in JobNimbus.

### Can the AI change my JobNimbus data?

Yes, if you approve it. 9 of the 25 JobNimbus tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jobnimbus_usage_status` is free). They do not change the limits of the JobNimbus API, which still apply. Each subscription covers this JobNimbus server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jobnimbus_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jobnimbus_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jobnimbus_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a JobNimbus tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jobnimbus_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [JobNimbus MCP server page](https://usefulapi.io/jobnimbus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
