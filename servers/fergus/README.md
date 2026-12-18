# Fergus MCP server

> Read jobs, quotes, customer invoices and enquiries; create customers, tasks and notes in Fergus. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fergus).

- Server URL: https://fergus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fergus/

## Connect Fergus to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fergus by UsefulAPI, URL https://fergus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fergus%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffergus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fergus https://fergus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fergus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fergus by UsefulAPI' https://fergus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fergus --url https://fergus.usefulapi.io/mcp`, then `codex mcp login fergus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fergus by UsefulAPI, URL https://fergus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fergus by UsefulAPI, URL https://fergus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fergus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fergus Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Fergus **product settings → Personal Access Tokens**. The token is used only to call the Fergus API for you and to derive a private account id; it is never shown to anyone. The job, customer and invoice data the tools return goes to the AI client you connect.

## Example requests

- Which jobs are still waiting for a quote, and who is the customer on each?
- Show the financial summary for job 1042 and tell me the margin.
- List the pending tasks assigned to Sam and their due dates.
- Find the customer named Harbour Plumbing and show their latest invoices.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fergus server only.

## Tools (30)

### Read only (22)

- `fergus_get_company`: Get company. Get the Fergus company this token belongs to (name and settings). Good first call to confirm the account.
- `fergus_get_current_user`: Get current user. Get the Fergus user who owns this token (id, name, role).
- `fergus_list_users`: List users. List staff accounts with their type and status. Use this to find an employee id for tasks or time entries.
- `fergus_list_jobs`: List jobs. List jobs (work orders) with status, customer and site. Filter by job number, status or type. Use the cursor to read further pages.
- `fergus_get_job`: Get job. Get one job by id: description, status, customer, site address, active quote and variants.
- `fergus_list_job_phases`: List job phases. List the phases (stages of work) of one job, optionally filtered by status or by update time.
- `fergus_get_job_financial_summary`: Get job financial summary. Get the cost, invoiced and margin totals of one job. Read only; it does not change any invoice.
- `fergus_list_quotes`: List quotes. List quotes across all jobs, filtered by status or creation date. Use the cursor for further pages.
- `fergus_get_quote`: Get quote. Get one quote by id: its line items, totals and status.
- `fergus_list_customers`: List customers. List customers. Use filterSearchText to search by name or other searchable fields (substring match).
- `fergus_get_customer`: Get customer. Get one customer by id: name, main contact and addresses.
- `fergus_list_customer_invoices`: List customer invoices. List invoices that Fergus issued to customers, optionally for one customer or job. Read only.
- `fergus_get_customer_invoice`: Get customer invoice. Get one customer invoice by id: lines, totals and payment status. Read only.
- `fergus_list_sites`: List sites. List sites (job addresses), optionally filtered by name, city or postcode.
- `fergus_list_contacts`: List contacts. List contacts of customers or sites.
- `fergus_list_enquiries`: List enquiries. List enquiries (incoming leads). Filter by status (TODO, CONTACTED, JOBCREATED, REJECTED) or source.
- `fergus_get_enquiry`: Get enquiry. Get one enquiry (incoming lead) by id.
- `fergus_list_tasks`: List tasks. List tasks, filtered by status (pending or completed) or assigned employee.
- `fergus_list_time_entries`: List time entries. List logged time entries. Filter by text or locked state. Sort by timeEntryDate, jobNo or user.
- `fergus_list_calendar_events`: List calendar events. List calendar events (job phases, quotes, estimates or other). Filter by user, job or type.
- `fergus_list_notes`: List notes. List notes, optionally for one entity (for example a job or a customer).
- `fergus_list_pricebooks`: List pricebooks. List pricebooks (supplier price lists), optionally filtered by supplier name.

### Changes data (4)

- `fergus_create_customer`: Create customer. Create a customer with a name, a main contact and an optional physical address. Writes to the Fergus account; it does not send any email. If Fergus answers with a redirect, the result holds its location instead of the record.
- `fergus_create_task`: Create task. Create a task, optionally linked to a job and assigned to employees.
- `fergus_complete_task`: Complete task. Mark one task as completed.
- `fergus_create_note`: Create note. Add a note to a job, customer, site, quote, task or enquiry.

### Your UsefulAPI plan (4)

- `fergus_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fergus_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fergus tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fergus_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fergus (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fergus_cancel_subscription`: Cancel the paid plan. Cancel every paid Fergus subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fergus\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fergus in Claude or ChatGPT?

Find the quotes that are still open. Review the margin of a job. Check the invoices of one customer. Follow up on incoming enquiries. Assign a follow-up task to an employee. Create a customer and add a job note. See [what you can do](https://usefulapi.io/fergus/#uses) for the details.

### Is this an official Fergus product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fergus. The server calls the Fergus API with your own Fergus access, so it sees only the data that your account can see.

### How do I connect Fergus to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fergus by UsefulAPI** and the URL `https://fergus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fergus Personal Access Token**. Then turn on **Fergus by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fergus https://fergus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fergus/#connect).

### How do I connect Fergus to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fergus by UsefulAPI** and the URL `https://fergus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fergus Personal Access Token**. Then install **Fergus by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fergus MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fergus Personal Access Token**. See [Before you connect](https://usefulapi.io/fergus/#setup) for where to find it.

### Do I put my Fergus key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fergus Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fergus credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fergus API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fergus.

### Can the AI change my Fergus data?

Yes, if you approve it. 4 of the 26 Fergus tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fergus_usage_status` is free). They do not change the limits of the Fergus API, which still apply. Each subscription covers this Fergus server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fergus_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fergus_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fergus_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fergus tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fergus_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fergus MCP server page](https://usefulapi.io/fergus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
