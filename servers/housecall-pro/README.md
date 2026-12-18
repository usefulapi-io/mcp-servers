# Housecall Pro MCP server

> Manage Housecall Pro customers, jobs, estimates and leads; schedule and dispatch jobs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Housecall Pro).

- Server URL: https://housecall-pro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/housecall-pro/

## Connect Housecall Pro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Housecall Pro by UsefulAPI, URL https://housecall-pro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Housecall%20Pro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhousecall-pro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http housecall-pro https://housecall-pro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install housecall-pro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Housecall Pro by UsefulAPI' https://housecall-pro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add housecall-pro --url https://housecall-pro.usefulapi.io/mcp`, then `codex mcp login housecall-pro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Housecall Pro by UsefulAPI, URL https://housecall-pro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Housecall Pro by UsefulAPI, URL https://housecall-pro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://housecall-pro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Housecall Pro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in Housecall Pro → **My Apps → All Apps → API Key Management → Generate API Key** (account admins only; API access requires the **MAX plan**). The company ID is only for multi-location accounts, to pin one location (sent as `X-Company-Id`); leave it blank otherwise. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What jobs are scheduled for this week and who are they dispatched to?
- Which invoices are still unpaid and how old are they?
- Show my newest estimates with each option's approval status.
- Add a note to Jane Smith's latest job saying the gate code is 4521.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Housecall Pro server only.

## Tools (41)

### Read only (26)

- `housecall_get_company`: Get the company. Fetch the Housecall Pro company this key belongs to — name, contact details, address, time zone, service-area zip codes and (multi-location) its locations. A cheap way to confirm the key works.
- `housecall_list_customers`: List customers. List or search customers, with their phone numbers, tags and addresses. `q` searches name, email, mobile number and address.
- `housecall_get_customer`: Get one customer. Fetch a single customer by id, including their addresses (whose ids you need to create a job or estimate).
- `housecall_list_jobs`: List jobs. List jobs, filterable by scheduled window, customer, assigned employees and work status. Each job carries its customer, address, notes, schedule, assigned employees and totals.
- `housecall_get_job`: Get one job. Fetch a single job by id — customer, address, work status and timestamps, schedule, assigned employees, notes and totals.
- `housecall_list_job_line_items`: List a job's line items. List the line items (services, materials, labor, discounts) on one job, with unit price, cost, quantity and amount in cents.
- `housecall_list_job_invoices`: List a job's invoices. List the invoices raised for one job, with status, amounts, due and paid dates, items, taxes, discounts and payments.
- `housecall_list_invoices`: List invoices. List invoices across the company, filterable by status, customer, and created / due / paid date ranges — e.g. everything open and overdue. Amounts are in cents.
- `housecall_list_estimates`: List estimates. List estimates, filterable by scheduled window, customer, assigned employees and work status. Each carries its customer, address, schedule and options.
- `housecall_get_estimate`: Get one estimate. Fetch a single estimate by id, including its options and each option's approval status. Use the top-level id from housecall\_list\_estimates: ids that start with csr\_ work here, ids that start with est\_ were not found.
- `housecall_list_employees`: List employees. List the company's active employees with their role, contact details and permissions. Use their ids to assign or dispatch jobs.
- `housecall_list_leads`: List leads. List leads, filterable by status (open / won / lost), customer, assigned employees, tags and lead source.
- `housecall_get_lead`: Get one lead. Fetch a single lead by id — its customer, address, lead source, tags, assigned employee, status and pipeline status.
- `housecall_list_job_types`: List job types. List the company's job types (e.g. Repair, Install, Maintenance). Use an id as job\_type\_id when creating a job or estimate.
- `housecall_revenue_report`: Revenue and estimate report. Revenue by employee, job type, lead source or month, computed here in ONE call from the jobs and estimates scheduled in \[from, to\]: jobs, completed and canceled jobs, revenue (job totals, canceled jobs left out), collected and outstanding, average job; estimates, decided, won (an option approved), win rate and approved value. Per employee, a job's amount is split evenly between its assigned employees. Rows with the most revenue first; months in date order. Reads at most 5,000 jobs and 3,000 estimates; complete is false when there were more. Housecall Pro: GET /jobs and GET /estimates (scheduled\_start in the period). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `housecall_invoice_report`: Invoice aging and weekly invoice report. Who owes money and for how long, computed here in ONE call: every open or pending\_payment invoice aged by days past due\_at (not yet due, 1-30, 31-60, 61-90, over 90 days) per customer (the customer of the invoice's job), customers with the most money overdue first, plus the 25 most overdue invoices. With from and to, also per week (Monday start, UTC): invoices issued (by invoice\_date, voided and canceled left out; Housecall Pro filters invoices only by creation, so invoices created up to 31 days before or after the period are read) and money received (payments with paid\_at in the week, on invoices still open, paid since from, or issued around the period; a payment on an invoice that was later voided and issued outside that window is not seen). Reads at most 3,000 invoices per list and looks up at most 100 jobs for customer names; complete is false when there were more. Housecall Pro: GET /invoices, GET /jobs/{id}. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `housecall_list_tags`: List tags. List the tags defined in the company.
- `housecall_list_price_book_services`: List price book services. List or search the price book's services — name, task number, price and cost (cents), taxable and online-booking flags; optionally with their materials and labor rates.
- `housecall_list_job_appointments`: List a job's appointments. List the appointments of one job: start and end time, arrival window, anytime flag and dispatched pros.
- `housecall_get_schedule_windows`: Get schedule windows. Read the company's business hours: the schedule windows for each weekday and the availability buffer in days.
- `housecall_list_booking_windows`: List booking windows. List the free windows a customer can book for a job or estimate, each with start and end time (UTC) and an available flag. Based on the Online Booking settings.
- `housecall_list_price_book_material_categories`: List price book material categories. List the price book's material categories: the root categories, or the children of parent\_uuid.
- `housecall_list_price_book_materials`: List price book materials. List the price book materials under one material category: name, part number, unit of measure, cost, price and taxable flag. Get category uuids from housecall\_list\_price\_book\_material\_categories.
- `housecall_list_estimate_option_line_items`: List an estimate option's line items. List the line items of one estimate option: name, kind, quantity, unit price, cost and amount (cents). Use the estimate id from housecall\_list\_estimates and the option id from housecall\_get\_estimate.
- `housecall_list_lead_sources`: List lead sources. List the company's lead sources, optionally searched by name.
- `housecall_list_customer_addresses`: List a customer's addresses. List a customer's addresses, with the address id to use for a job or estimate.

### Changes data (11)

- `housecall_create_customer`: Create a customer. Create a new customer, optionally with one or more addresses.
- `housecall_update_customer`: Update a customer. Change a customer's name, contact details, tags, lead source, notes or notification setting. Only the fields you pass are sent.
- `housecall_create_customer_address`: Add an address to a customer. Add a service address to an existing customer. Returns the address id to use when creating a job or estimate.
- `housecall_create_job`: Create a job. Create a job for an existing customer at one of their existing addresses, optionally scheduled, assigned, tagged and with line items (prices in cents). Get address ids from housecall\_get\_customer.
- `housecall_update_job_schedule`: Reschedule a job. Set or change a job's scheduled start/end and arrival window, optionally dispatching employees and notifying the customer and/or the pro. Jobs with more than one appointment (multi-day) cannot be rescheduled here.
- `housecall_dispatch_job`: Dispatch a job to employees. Set which employees a job is dispatched to. This REPLACES the current dispatch list — pass everyone who should be on the job.
- `housecall_add_job_note`: Add a note to a job. Add a text note to a job.
- `housecall_add_job_line_item`: Add a line item to a job. WRITE: add one line item (service, material, labor or discount) to an existing job. Money is in CENTS. Ask the user before adding a line item. Housecall Pro: POST /jobs/{job\_id}/line\_items (rate limited).
- `housecall_add_job_appointment`: Add an appointment to a job. WRITE: add one appointment (a scheduled visit with a start, an end and dispatched pros) to an existing job. Ask the user before adding an appointment. The API docs do not say whether it notifies the customer or the pros.
- `housecall_create_estimate`: Create an estimate. Create an estimate for a customer with one or more options (e.g. Good / Better / Best), each with line items priced in cents. Give an existing address\_id or a new address.
- `housecall_create_lead`: Create a lead. Create a lead, either for an existing customer (customer\_id) or with a new customer inline (customer). Optionally with an address, lead source, assigned employee, tags, note and line items priced in cents.

### Your UsefulAPI plan (4)

- `housecall_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `housecall_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Housecall Pro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `housecall_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Housecall Pro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `housecall_cancel_subscription`: Cancel the paid plan. Cancel every paid Housecall Pro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run housecall\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Housecall Pro in Claude or ChatGPT?

See this week's jobs and who they are dispatched to. Find open and overdue invoices. Review estimates and which options were approved. Look up, add or update a customer. Create a job or an estimate for a customer. Reschedule or dispatch a job, or add a note. See [what you can do](https://usefulapi.io/housecall-pro/#uses) for the details.

### Is this an official Housecall Pro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Housecall Pro. The server calls the Housecall Pro API with your own Housecall Pro access, so it sees only the data that your account can see.

### How do I connect Housecall Pro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Housecall Pro by UsefulAPI** and the URL `https://housecall-pro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Housecall Pro API key**. Then turn on **Housecall Pro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http housecall-pro https://housecall-pro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/housecall-pro/#connect).

### How do I connect Housecall Pro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Housecall Pro by UsefulAPI** and the URL `https://housecall-pro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Housecall Pro API key**. Then install **Housecall Pro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Housecall Pro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Housecall Pro API key**. See [Before you connect](https://usefulapi.io/housecall-pro/#setup) for where to find it.

### Do I put my Housecall Pro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Housecall Pro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Housecall Pro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Housecall Pro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Housecall Pro.

### Can the AI change my Housecall Pro data?

Yes, if you approve it. 11 of the 37 Housecall Pro tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`housecall_usage_status` is free). They do not change the limits of the Housecall Pro API, which still apply. Each subscription covers this Housecall Pro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `housecall_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `housecall_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `housecall_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Housecall Pro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `housecall_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Housecall Pro MCP server page](https://usefulapi.io/housecall-pro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
