# Teamleader Focus MCP server

> Read Teamleader Focus contacts, companies, deals, invoices, projects; create deals, tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Teamleader Focus).

- Server URL: https://teamleader-focus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teamleader-focus/

## Connect Teamleader Focus to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Teamleader Focus by UsefulAPI, URL https://teamleader-focus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Teamleader%20Focus%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteamleader-focus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teamleader-focus https://teamleader-focus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teamleader-focus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Teamleader Focus by UsefulAPI' https://teamleader-focus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teamleader-focus --url https://teamleader-focus.usefulapi.io/mcp`, then `codex mcp login teamleader-focus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Teamleader Focus by UsefulAPI, URL https://teamleader-focus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Teamleader Focus by UsefulAPI, URL https://teamleader-focus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teamleader-focus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Teamleader Focus account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your contacts, companies, deals and pipelines, quotations, invoices, subscriptions, products, projects, tasks, calendar events, tracked time, tickets, notes, users, departments and work types. It can create contacts, companies, deals, tasks, project tasks and project groups, notes, calendar events and tracked time, mark tasks complete, and create invoice drafts from selected quotation lines after preview and confirmation. Invoice drafts remain unbooked and unsent by this connection. It can do only what your Teamleader user is allowed to do. You can revoke access any time in Teamleader (Settings → Integrations).

## Example requests

- Which invoices are still outstanding and who owes me?
- Show my open deals and what they are worth by pipeline phase.
- Find the company with VAT number BE 0899.623.035 and its contacts.
- Create a task for tomorrow to call back our latest lead.
- Log 90 minutes of development for Pied Piper and put a follow-up meeting on my calendar for Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Teamleader Focus server only.

## Tools (50)

### Read only (34)

- `teamleader_invoice_draft_operation_status`: Check invoice draft operation. Read the persistent progress and known invoice IDs of a quotation draft batch (kind quotation\_batch, the default) or of a custom draft (kind custom). Uncertain writes are not replayed. This does not create, book or send invoices.
- `teamleader_get_current_user`: Get the current user. Fetch the Teamleader user the sign-in belongs to: name, email, account id, language, time zone and teams. A cheap way to confirm the connection works. Teamleader: users.me.
- `teamleader_list_users`: List users. List the users (colleagues) in the Teamleader account. Use it to find a user id to assign deals or tasks to. Teamleader: users.list.
- `teamleader_list_contacts`: List contacts. List or search contacts (people). Filter by search term, primary email, linked company, tags, status or last update. Teamleader: contacts.list.
- `teamleader_get_contact`: Get a contact. Fetch one contact in full: emails, telephones, addresses, linked companies (with position), tags, custom fields and remarks. Teamleader: contacts.info.
- `teamleader_list_companies`: List companies. List or search companies (organisations). Filter by search term, primary email, VAT number, tags, status or last update. Teamleader: companies.list.
- `teamleader_get_company`: Get a company. Fetch one company in full: addresses, VAT number, responsible user, related contacts and companies, tags, custom fields and remarks. Teamleader: companies.info.
- `teamleader_list_deals`: List deals. List or search deals (sales opportunities). Filter by customer, phase, pipeline, status, responsible user, expected closing date or last update. Teamleader: deals.list.
- `teamleader_get_deal`: Get a deal. Fetch one deal in full: lead (customer + contact person), value, probability, current phase, phase history, linked quotations, responsible users, lost reason and custom fields. Teamleader: deals.info.
- `teamleader_list_deal_pipelines`: List deal pipelines. List the sales pipelines; the reply's meta names the default pipeline. Use a pipeline id with teamleader\_list\_deal\_phases. Teamleader: dealPipelines.list.
- `teamleader_list_deal_phases`: List deal phases. List the phases (stages) of deal pipelines, in flow order, with their probability. Use a phase id when creating a deal. Teamleader: dealPhases.list.
- `teamleader_list_invoices`: List invoices. List or search outgoing invoices. Filter by term, invoice number, status (draft / outstanding / matched = paid), customer, deal, project, invoice date range or last update. Returns totals, due date and paid state. Teamleader: invoices.list.
- `teamleader_receivables_report`: Receivables aging report. Who owes money and for how long, computed here in ONE call from every outstanding invoice: per customer, the open amount (total.due, after partial payments) split into not yet due, 1-30, 31-60, 61-90 and over 90 days past the due date, the overdue total and the oldest overdue days; customers with the most money overdue first; plus totals and the 25 most overdue invoices (with their Teamleader link). One currency per report (others are counted apart, never added). Reads at most 3,000 invoices; complete is false when there were more. Teamleader: invoices.list with status outstanding. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `teamleader_pipeline_report`: Deal pipeline and win rate report. The sales pipeline, computed here in ONE call from the deal lists: per phase (flow order, also empty phases) or per responsible user, the open deals, their estimated and weighted value, open deals not updated for stale\_after\_days, and the deals won and lost with a closing date in \[from, to\] with won value and win rate (won / (won + lost), by count). One currency per report (others are counted apart). Reads at most 3,000 open and 5,000 won or lost deals; complete is false when there were more. Teamleader: dealPhases.list, users.list, deals.list (status open; status won and lost, filtered here by closed\_at). Deals without an estimated value count in deals\_without\_value. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `teamleader_get_invoice`: Get an invoice. Fetch one invoice in full: invoicee, grouped line items, discounts, totals and taxes, payment term, payments received, payment reference and Peppol status. Teamleader: invoices.info.
- `teamleader_list_projects`: List projects. List projects (the projects module). Filter by term, status, customer or deal. Returns budget, time tracked, billed/unbilled amounts, dates and owners. Teamleader: projects-v2/projects.list.
- `teamleader_get_project`: Get project. Open one project in the new Projects module. Returns the description, dates, owners, billing method and time budget. Project administrators can also see actuals and budget details. Get the project id from teamleader\_list\_projects. Teamleader: projects-v2/projects.info.
- `teamleader_list_project_groups`: List project groups. List the groups of one project. Returns their ids and titles; pass a group id as group\_id to teamleader\_create\_project\_task. Teamleader: projects-v2/projectGroups.list.
- `teamleader_list_tasks`: List tasks. List tasks (to-dos). Filter by assigned user, completed, scheduled, due date range, search term or customer. Teamleader: tasks.list.
- `teamleader_list_time_tracking`: List time tracking. List tracked time entries: who, when, duration (seconds), work type, subject, invoiceable flag and hourly rate. Filter by user, start range or subject. Teamleader: timeTracking.list.
- `teamleader_list_tickets`: List tickets. List support tickets: subject, status, assignee, customer, project and last message time. Filter by customer, project or assignee. Teamleader: tickets.list.
- `teamleader_list_work_types`: List work types. List work types (e.g. Design, Development), alphabetically. A work type id is REQUIRED to create a task. Teamleader: workTypes.list.
- `teamleader_list_departments`: List departments. List the account's departments (company entities that issue invoices and quotations). A department id is needed to filter subscriptions and product categories or to create a deal for a specific entity. Teamleader: departments.list.
- `teamleader_list_tax_rates`: List tax rates. List the account's tax (VAT) rates with id, description and rate, optionally for one department. A tax rate id is required for every line of teamleader\_create\_custom\_invoice\_draft. Teamleader: taxRates.list.
- `teamleader_list_products`: List products. List or search products (the price list) by name or code. Teamleader: products.list.
- `teamleader_get_product`: Get a product. Fetch one product in full: code, description, purchase and selling prices, tax rate, unit, stock and category. Teamleader: products.info.
- `teamleader_list_product_categories`: List product categories. List the product categories (each one is a ledger account), optionally for one department. Teamleader: productCategories.list.
- `teamleader_list_quotations`: List quotations. List quotations (offers) with their status, totals and deal. Teamleader filters quotations only by id: to find a deal's quotations, take the ids from teamleader\_get\_deal. Teamleader: quotations.list.
- `teamleader_get_quotation`: Get a quotation. Fetch one quotation in full: deal, grouped line items, discounts, totals, taxes, status and expiry. Teamleader: quotations.info.
- `teamleader_list_activity_types`: List activity types. List the activity types of calendar events (Teamleader has three: tasks, meetings and calls). An activity type id is REQUIRED to create a calendar event. Teamleader: activityTypes.list.
- `teamleader_list_events`: List calendar events. List calendar events (meetings, calls) in a time window. Filter by user, activity type, search term, an attending contact, a linked contact / company / deal, a task or done state. Teamleader: events.list.
- `teamleader_list_subscriptions`: List subscriptions. List subscriptions (recurring invoices): title, status, customer, billing cycle and next invoice date. Filter by customer, deal, department, status or the invoice a subscription generated. Teamleader: subscriptions.list.
- `teamleader_get_subscription`: Get a subscription. Fetch one subscription in full: invoicee, line items, totals, billing cycle, start and end dates and payment term. Teamleader: subscriptions.info.
- `teamleader_list_notes`: List notes. List the notes on one contact, company, deal, invoice, quotation, project and more, with their text and date. Teamleader: notes.list.

### Changes data (12)

- `teamleader_create_invoice_drafts`: Preview or create invoice drafts from quotation lines. WRITE: preview up to five invoice drafts from zero-based quotation group/line positions. Full lines only, no repeated lines or recurring items. After approval, confirm with preview\_hash and a stable operation\_id; creates up to batch\_size drafts per call with persistent duplicate protection. Preserves source prices, taxes, customer, currency and percentage discounts; shows vendor totals for review. Never books or sends invoices.
- `teamleader_create_custom_invoice_draft`: Preview or create a custom invoice draft. WRITE: preview one invoice draft with your own lines (description, quantity, unit price excluding tax, tax\_rate\_id from teamleader\_list\_tax\_rates, optional percentage discount) in optional sections, plus remarks, invoice date, PO number and project, without a source quotation. Preview first and show it to the user; then repeat with confirm:true, the preview\_hash and the same operation\_id. Persistent duplicate protection: one operation\_id creates at most one draft. Reads the draft back and checks its fields. Never books or sends invoices.
- `teamleader_create_contact`: Create a contact. WRITE: create a new contact (person) in Teamleader. Only last\_name is required. Returns the new contact's id. Teamleader: contacts.add.
- `teamleader_create_company`: Create a company. WRITE: create a new company in Teamleader. Only name is required. Returns the new company's id. Teamleader: companies.add.
- `teamleader_create_deal`: Create a deal. WRITE: create a new deal for an existing contact or company. Requires the customer and a title; optionally a phase (see teamleader\_list\_deal\_phases), value, probability and expected closing date. Returns the new deal's id. Teamleader: deals.create.
- `teamleader_create_task`: Create a task. WRITE: create a task (to-do). Requires a title, a due date and a work type id (see teamleader\_list\_work\_types). Optionally assign it to a user or team and link a customer, deal, project or ticket. Returns the new task's id. Teamleader: tasks.create.
- `teamleader_create_project_task`: Create a project task. WRITE: create a task inside a project (the projects module). Requires a project id and a title. Optionally put it in a group (teamleader\_list\_project\_groups), set a work type, dates and an estimate (value and unit). Teamleader: projects-v2/tasks.create.
- `teamleader_create_project_group`: Create a project group. WRITE: create a group inside a project. Teamleader's name for a project section that tasks can be placed in (the nearest match to a phase). Requires a project id and a title. Optionally set a description and dates. Teamleader: projects-v2/projectGroups.create.
- `teamleader_add_note`: Add a note. WRITE: add a note to a contact, company, deal, invoice, quotation, project and more, e.g. a call summary. Optionally notify colleagues. Returns the new note's id. Teamleader: notes.create.
- `teamleader_create_event`: Create a calendar event. WRITE: put a meeting or call on the Teamleader calendar. Requires a title, an activity type id (see teamleader\_list\_activity\_types), a start and an end. Attendees are firm users only; link the customer or deal with links. Returns the new event's id. Teamleader: events.create.
- `teamleader_complete_task`: Complete a task. WRITE: mark a task (to-do) as complete. It can be reopened in Teamleader. Teamleader: tasks.complete.
- `teamleader_add_time_tracking`: Add tracked time. WRITE: record time spent, e.g. 90 minutes of development for a company. Give started\_at plus duration\_minutes or ended\_at; optionally a work type, a description, the subject (customer, ticket, task, ...) and whether it is invoiceable. Teamleader splits an entry that passes midnight. Returns the new entry's id. Teamleader: timeTracking.add.

### Your UsefulAPI plan (4)

- `teamleader_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teamleader_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Teamleader Focus tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teamleader_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Teamleader Focus (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teamleader_cancel_subscription`: Cancel the paid plan. Cancel every paid Teamleader Focus subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teamleader\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Teamleader Focus in Claude or ChatGPT?

Find unpaid invoices and who owes you. Review open deals by pipeline phase. Look up a company and its contacts. Create a deal or task for a new lead. Log time, notes and meetings. See [what you can do](https://usefulapi.io/teamleader-focus/#uses) for the details.

### Is this an official Teamleader Focus product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Teamleader Focus. The server calls the Teamleader Focus API with your own Teamleader Focus access, so it sees only the data that your account can see.

### How do I connect Teamleader Focus to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Teamleader Focus by UsefulAPI** and the URL `https://teamleader-focus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Teamleader Focus** login page: sign in and approve the access. Then turn on **Teamleader Focus by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teamleader-focus https://teamleader-focus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teamleader-focus/#connect).

### How do I connect Teamleader Focus to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Teamleader Focus by UsefulAPI** and the URL `https://teamleader-focus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Teamleader Focus** login page: sign in and approve the access. Then install **Teamleader Focus by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Teamleader Focus MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Teamleader Focus account. You sign in to Teamleader Focus and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Teamleader Focus account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Teamleader Focus credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Teamleader Focus API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Teamleader Focus at any time.

### Can the AI change my Teamleader Focus data?

Yes, if you approve it. 12 of the 46 Teamleader Focus tools can create or change data. The other 34 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teamleader_usage_status` is free). They do not change the limits of the Teamleader Focus API, which still apply. Each subscription covers this Teamleader Focus server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teamleader_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teamleader_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teamleader_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Teamleader Focus tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teamleader_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Teamleader Focus MCP server page](https://usefulapi.io/teamleader-focus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
