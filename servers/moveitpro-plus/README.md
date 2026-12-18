# MoveitPro+ MCP server

> Read leads, jobs, estimates and payments; create leads, add notes and tasks in MoveitPro+. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MoveitPro+).

- Server URL: https://moveitpro-plus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/moveitpro-plus/

## Connect MoveitPro+ to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MoveitPro+ by UsefulAPI, URL https://moveitpro-plus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MoveitPro%2B%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmoveitpro-plus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http moveitpro-plus https://moveitpro-plus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install moveitpro-plus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MoveitPro+ by UsefulAPI' https://moveitpro-plus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add moveitpro-plus --url https://moveitpro-plus.usefulapi.io/mcp`, then `codex mcp login moveitpro-plus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MoveitPro+ by UsefulAPI, URL https://moveitpro-plus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MoveitPro+ by UsefulAPI, URL https://moveitpro-plus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://moveitpro-plus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MoveitPro+ API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A company Owner (or an Admin with the **api_keys.manage** permission) creates keys in MoveitPro+; the key and its signing secret are shown once. **Use a key without an IP allowlist**: requests come from our cloud servers, so an IP-restricted key is refused. The signing secret (`mip_secret_…`) is only needed for writes (leads, notes, contact log, tasks); leave it empty for read-only use. The key's scopes decide what the AI can see and change.

## Example requests

- Which leads are due for a follow-up call today?
- Show the jobs booked for next Saturday and which crews are assigned.
- What was our completed move revenue for each month this year?
- Log that I called the Johnson lead and add a task to send them a revised quote on Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MoveitPro+ server only.

## Tools (31)

### Read only (22)

- `moveitpro_whoami`: Check the connected key. The connected API key's label, company, branch (null = company-wide), scopes, plan tier and rate limits. Use it to see which tools the key can use.
- `moveitpro_list_customers`: List customers. Customers, newest first, with search by name/email/phone and filters. Page with next\_cursor.
- `moveitpro_list_leads`: List leads. Leads (prospects), newest first, with search and filters. Page with next\_cursor.
- `moveitpro_get_record`: Get one record. Fetch one record by type and id: customer, lead, estimate, job, crew assignment, payment, invoice, storage account, inventory session, task, claim, note, contact-log entry, SMS, email, call, employee, crew, branch, partner and more.
- `moveitpro_list_estimates`: List estimates. Estimates (quotes), newest first. Filter by status, customer (prospect\_id), move date, booking date. Page with next\_cursor.
- `moveitpro_get_estimate_section`: Get an estimate's price breakdown, invoices or documents. For one estimate: line\_items = the saved price breakdown; invoices = per-phase invoices (Bill by Phase); documents = signed documents with download links.
- `moveitpro_list_jobs`: List jobs. Booked moves (jobs), newest first. Filter by status, crew status, move date, estimate or customer. Page with next\_cursor.
- `moveitpro_get_job_charges`: Get a job's bills. The job's bills (Bills of Lading), itemized line by line.
- `moveitpro_list_dispatch`: List crew assignments. Crew assignments (dispatch) by move date, job or crew. Page with next\_cursor.
- `moveitpro_list_payments`: List payments. Payment transactions, newest first. Filter by status, kind, customer, estimate or job. Page with next\_cursor.
- `moveitpro_list_move_invoices`: List move invoices. Move invoices, newest first, optionally for one estimate. Page with next\_cursor.
- `moveitpro_list_storage_invoices`: List storage invoices. Storage invoices, newest first. Filter by status or storage account. Page with next\_cursor.
- `moveitpro_list_storage_accounts`: List storage accounts. Storage accounts, newest first. Filter by status, customer or warehouse. Page with next\_cursor.
- `moveitpro_list_tasks`: List tasks. CRM tasks, newest first. Filter by status, customer, assignee or due date. Needs a company-wide key. Page with next\_cursor.
- `moveitpro_list_claims`: List damage claims. Damage claims, newest first. Filter by status, customer, job or source. Page with next\_cursor.
- `moveitpro_list_notes`: List notes. Staff notes, newest first, for a customer, estimate, claim, task, job and more. Page with next\_cursor.
- `moveitpro_list_activities`: List contact log. The contact log (calls, texts, emails, visits logged on customers and leads), newest first. Page with next\_cursor.
- `moveitpro_list_messages`: List texts, emails or calls. Message history, newest first: channel sms (filters: status, direction, branch\_id, account\_id), emails (same + estimate\_id) or calls (direction, prospect\_id). Needs the communications:read scope. Page with next\_cursor.
- `moveitpro_list_follow_ups`: List the follow-up queue. Who the office should contact next, as on the Follow-ups screen: queue leads or pending\_jobs; view due (default), scheduled, all or past\_move\_date. Longest-uncontacted first; pages by position.
- `moveitpro_completed_revenue_report`: Completed revenue by month. Each month's completed (closed-out) move revenue, tax and tips, from the Bills of Lading. At most 12 months.
- `moveitpro_list_team`: List employees, crews or branches. Company structure: employees (filters status, employee\_status), crews (include\_inactive) or branches. Page with next\_cursor.
- `moveitpro_list_lookup`: List a setup list. The company's configured values: lead\_statuses, lead\_interest\_statuses, lost\_reasons, cancellation\_reasons, job\_types, move\_sizes, tariffs, warehouses, lead\_sources. Use them to filter other lists with exact values.

### Changes data (5)

- `moveitpro_create_lead`: Create a lead. Create a new lead, as the website lead form does: it also starts a draft estimate with the move date and addresses, and lead workflows run. Every new lead alerts the office (in-app, plus email, push and SMS per each user's settings), and if the company uses Lead Lock it starts an automatic callback to the lead's phone. Use it only for real new leads, never to import old ones. Needs leads:write and the signing secret. Each call creates a new lead.
- `moveitpro_add_note`: Add a note. Add a plain-text note: customer\_note on a customer or lead, or an estimate note (estimate\_internal, estimate\_job, estimate\_invoice, estimate\_customer — estimate\_customer shows on the CUSTOMER PORTAL). Notes cannot be edited or deleted through the API. Needs notes:write, a company-wide key and the signing secret.
- `moveitpro_log_activity`: Log a contact. Add an entry to a customer's or lead's contact log. With a type it counts as a contact (last contacted is stamped, the person leaves the follow-up due list). run\_automations: true also sends the company's automatic contact emails. Needs notes:write, a company-wide key and the signing secret.
- `moveitpro_create_task`: Create a task. Create a CRM task, optionally for a customer and assigned to an employee. Needs tasks:write and the signing secret. Each call creates a new task.
- `moveitpro_update_task`: Update a task. Change a task's title, status, priority, due date, assignee and more. Pass updated\_at from the task you read (the version check); without it the tool reads the task first. Needs tasks:write and the signing secret.

### Your UsefulAPI plan (4)

- `moveitpro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `moveitpro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MoveitPro+ tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `moveitpro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MoveitPro+ (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `moveitpro_cancel_subscription`: Cancel the paid plan. Cancel every paid MoveitPro+ subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run moveitpro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MoveitPro+ in Claude or ChatGPT?

Work the follow-up call list. Check the crew plan for a move day. Review completed move revenue by month. Check the payments for an estimate. Log a call and create a follow-up task. Add a new lead from a real inquiry. See [what you can do](https://usefulapi.io/moveitpro-plus/#uses) for the details.

### Is this an official MoveitPro+ product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MoveitPro+. The server calls the MoveitPro+ API with your own MoveitPro+ access, so it sees only the data that your account can see.

### How do I connect MoveitPro+ to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MoveitPro+ by UsefulAPI** and the URL `https://moveitpro-plus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MoveitPro+ API key**. Then turn on **MoveitPro+ by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http moveitpro-plus https://moveitpro-plus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/moveitpro-plus/#connect).

### How do I connect MoveitPro+ to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MoveitPro+ by UsefulAPI** and the URL `https://moveitpro-plus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MoveitPro+ API key**. Then install **MoveitPro+ by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MoveitPro+ MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MoveitPro+ API key**. See [Before you connect](https://usefulapi.io/moveitpro-plus/#setup) for where to find it.

### Do I put my MoveitPro+ key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MoveitPro+ API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MoveitPro+ credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MoveitPro+ API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MoveitPro+.

### Can the AI change my MoveitPro+ data?

Yes, if you approve it. 5 of the 27 MoveitPro+ tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`moveitpro_usage_status` is free). They do not change the limits of the MoveitPro+ API, which still apply. Each subscription covers this MoveitPro+ server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `moveitpro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `moveitpro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `moveitpro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MoveitPro+ tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `moveitpro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MoveitPro+ MCP server page](https://usefulapi.io/moveitpro-plus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
