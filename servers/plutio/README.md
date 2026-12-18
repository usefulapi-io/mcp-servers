# Plutio MCP server

> Manage Plutio clients, projects, tasks, time entries and invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Plutio).

- Server URL: https://plutio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/plutio/

## Connect Plutio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Plutio by UsefulAPI, URL https://plutio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Plutio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplutio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http plutio https://plutio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install plutio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Plutio by UsefulAPI' https://plutio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add plutio --url https://plutio.usefulapi.io/mcp`, then `codex mcp login plutio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Plutio by UsefulAPI, URL https://plutio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Plutio by UsefulAPI, URL https://plutio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://plutio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace subdomain**, **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Plutio open **Settings → API** and create an API client; copy its **Client ID** and **Client Secret**. The workspace is the first part of your Plutio address (`acme` for acme.plutio.com). The client acts with the access of the person who created it, and your secret is used only to call the Plutio API on your behalf.

## Example requests

- Which projects do I have open for my clients, and which tasks are overdue?
- List my unpaid invoices and what each client owes.
- Log 90 minutes on the 'Website redesign' task for me today.
- Create a client called Jane Cooper and a project 'Brand refresh' for her.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per workspace, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per workspace, 100,000 tool calls / month
- Max: $95/mo · $950/yr per workspace, 1,000,000 tool calls / month

Each paid plan covers this Plutio server only.

## Tools (41)

### Read only (27)

- `plutio_get_workspace`: Get workspace. The Plutio workspace this API client is connected to: name, domain, currency, locale, timezone and settings.
- `plutio_list_people`: List people. People: clients and your own team members (name, role, contactEmails, contactPhones, companies). Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_companies`: List companies. Companies (clients that group people): title, industry, people, contact details. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_projects`: List projects. Projects: name, client, status, dates, budget, billing rate. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_task_boards`: List task boards. Task boards of projects. A project has one or more boards that hold tasks. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_task_groups`: List task groups. Task groups (columns/lists on a task board). Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_tasks`: List tasks. Tasks: title, status (incomplete, completed, overdue), dueDate, assignedTo, projectId, taskBoardId. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_statuses`: List statuses. Custom statuses (for projects and similar records): title, type, entityType. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_time_entries`: List time entries. Time entries: personId, projectId, taskId, startedAt, stoppedAt, time in seconds, billing amount and rate. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_categories`: List categories. Categories used to organize records such as time entries and transactions. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_events`: List events. Calendar events: title, startDate, endDate, location, participants. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_schedulers`: List schedulers. Scheduling pages (booking links) and their settings. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_invoices`: List invoices. Invoices: name, client, status (draft, pending, paid and so on), amount, amountPaid, currency, dueDate, issueDate. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_invoice_subscriptions`: List recurring invoices. Recurring invoice subscriptions: client, schedule, amount. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_transactions`: List transactions. Payments and expenses: amount, currency, client, invoiceId, status, type, issueDate. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_proposals`: List proposals. Proposals: name, client, status, amount. The text is in blocks: see plutio\_get\_document\_blocks. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_contracts`: List contracts. Contracts: name, client, status, signatures. The text is in blocks: see plutio\_get\_document\_blocks. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_forms`: List forms. Forms (intake forms, questionnaires): name and status. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_form_responses`: List form responses. Submitted responses to forms. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_notes`: List notes. Notes: title, descriptionHTML, entityType and entityId of the record they belong to. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_comments`: List comments. Comments on tasks, files and conversations: bodyHTML, createdBy, entityType, entityId. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_conversations`: List conversations. Inbox conversations: subject, participants, last message. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_wiki_pages`: List wiki pages. Pages of the Plutio wiki / knowledge base. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_files`: List files. File records (name, size, folder, sharing). File contents are not downloaded. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_folders`: List folders. File folders. Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_list_custom_fields`: List custom fields. Custom field definitions (label, type, which records they apply to). Returns { count, next\_skip, items }; pass next\_skip as skip for the next page. Pass id to read one record. Filter with exact-match fields or a MongoDB-style query.
- `plutio_get_document_blocks`: Get document blocks. The content blocks of a contract, proposal or invoice: the written text (textHTML) and, for invoices, the line items. A document record only holds block ids. GET /blocks (entityType and entityId are both required).

### Changes data (10)

- `plutio_create_person`: Create person. WRITE: add a person (a client by default) to the workspace. Returns the new record with its \_id.
- `plutio_create_company`: Create company. WRITE: add a company, optionally linking existing people to it. Returns the new record.
- `plutio_create_project`: Create project. WRITE: create a project. Plutio gives it a default status and a first task board (find it with plutio\_list\_task\_boards). Returns the new record.
- `plutio_create_task`: Create task. WRITE: add a task to a project's task board. Get taskBoardId from plutio\_list\_task\_boards (projectId filter). New tasks start as incomplete. Returns the new record.
- `plutio_update_task`: Update task. WRITE: change a task's title, status (incomplete, completed, overdue), due date or description. Only the fields you pass change. Returns the updated record.
- `plutio_log_time`: Log time. WRITE: record a time entry against a task. projectId must be the task's own project (read the task first). time is the length in seconds (5400 = 1.5 hours).
- `plutio_create_comment`: Comment on a task. WRITE: post a comment on a task, file or conversation. Visible to everyone who can see that record. Returns the new record.
- `plutio_create_event`: Create event. WRITE: add a calendar event. No invitations are sent. Returns the new record.
- `plutio_create_invoice`: Create draft invoice. WRITE: create a DRAFT invoice for a person or company. The client cannot pay it and nothing is emailed. Add line items with plutio\_add\_invoice\_items. Returns the new record.
- `plutio_add_invoice_items`: Add invoice line items. WRITE: put line items on an invoice that has none yet (an invoice made with plutio\_create\_invoice). Refuses an invoice that already has an items block. Plutio works out line totals, subtotal and total.

### Your UsefulAPI plan (4)

- `plutio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `plutio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Plutio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `plutio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Plutio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `plutio_cancel_subscription`: Cancel the paid plan. Cancel every paid Plutio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run plutio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Plutio in Claude or ChatGPT?

Review project progress and overdue tasks. Review outstanding invoices. Create a client and a project. Record time against a task. Prepare a draft invoice with line items. Read a proposal or contract. See [what you can do](https://usefulapi.io/plutio/#uses) for the details.

### Is this an official Plutio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Plutio. The server calls the Plutio API with your own Plutio access, so it sees only the data that your account can see.

### How do I connect Plutio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Plutio by UsefulAPI** and the URL `https://plutio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Workspace subdomain**, **Client ID** and **Client Secret**. Then turn on **Plutio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http plutio https://plutio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/plutio/#connect).

### How do I connect Plutio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Plutio by UsefulAPI** and the URL `https://plutio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Workspace subdomain**, **Client ID** and **Client Secret**. Then install **Plutio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Plutio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Workspace subdomain**, **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/plutio/#setup) for where to find them.

### Do I put my Plutio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace subdomain**, **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Plutio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Plutio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Plutio.

### Can the AI change my Plutio data?

Yes, if you approve it. 10 of the 37 Plutio tools can create or change data. The other 27 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`plutio_usage_status` is free). They do not change the limits of the Plutio API, which still apply. Each subscription covers this Plutio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `plutio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `plutio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `plutio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Plutio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `plutio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Plutio MCP server page](https://usefulapi.io/plutio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
