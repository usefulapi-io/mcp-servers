# Streamtime MCP server

> Read jobs, quotes, invoices, time and reports; add job comments and set job status in Streamtime. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Streamtime).

- Server URL: https://streamtime.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/streamtime/

## Connect Streamtime to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Streamtime by UsefulAPI, URL https://streamtime.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Streamtime%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstreamtime.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http streamtime https://streamtime.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install streamtime@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Streamtime by UsefulAPI' https://streamtime.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add streamtime --url https://streamtime.usefulapi.io/mcp`, then `codex mcp login streamtime`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Streamtime by UsefulAPI, URL https://streamtime.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Streamtime by UsefulAPI, URL https://streamtime.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://streamtime.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Streamtime API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Streamtime → **Settings → Integrations → API** (Connect). Only the account subscriber can see this key. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which jobs are still open for our biggest client, and what is left to invoice?
- How many hours did each user log last month, grouped by branch?
- List the unpaid invoices older than 30 days with their companies.
- Add a comment to job 1042 saying the client approved the quote.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Streamtime server only.

## Tools (29)

### Read only (23)

- `streamtime_get_organisation`: Get organisation. Get the Streamtime organisation this key belongs to: name, domain, currency and address. Good first call to confirm the connection.
- `streamtime_list_users`: List users. List every user in the organisation with role, branch, job title, cost and billable rates.
- `streamtime_get_user`: Get user. Get one user in the organisation by id.
- `streamtime_list_branches`: List branches. List the branches (offices or teams) of the organisation.
- `streamtime_list_rate_cards`: List rate cards. List the rate cards that price time and items for the organisation.
- `streamtime_list_roles`: List roles. List the roles that job item roles can use in the organisation.
- `streamtime_get_company`: Get company. Get one company (client) by id: status, lead user, rate card, tax number, phones, website and addresses.
- `streamtime_list_company_contacts`: List company contacts. List the contacts that belong to one company.
- `streamtime_get_contact`: Get contact. Get one contact by id: name, email, phone, position, status and labels.
- `streamtime_get_job`: Get job. Get one job by id: company, status, dates, budget, and logged, invoiced and quoted totals.
- `streamtime_list_job_phases`: List job phases. List the phases of one job.
- `streamtime_list_job_items`: List job items. List the items (tasks or line work) of one job, with status, dates and estimates.
- `streamtime_list_job_activity_entries`: List job activity. List the activity feed of one job: comments and system entries. Optionally filter by activity entry type id.
- `streamtime_get_quote`: Get quote. Get one quote by id: status, approval, currency, totals and the job it belongs to.
- `streamtime_list_quote_line_items`: List quote line items. List the line items of one quote.
- `streamtime_get_invoice`: Get invoice. Get one invoice by id: company, status, number, dates, currency, totals, balance and external accounting id.
- `streamtime_list_invoice_line_items`: List invoice line items. List the line items of one invoice.
- `streamtime_list_invoice_payments`: List invoice payments. List the payments and payouts recorded against one invoice.
- `streamtime_get_logged_time`: Get logged time. Get one logged time entry by id: user, job, date, minutes, cost and status.
- `streamtime_get_search_setup`: Get search setup. Get the filters, additional data and sort columns for one search view. Call this first, then use the selectors in streamtime\_search\_records.
- `streamtime_search_records`: Search records. Find individual records in one search view that match a filter string, such as job\_status = "complete" and billable = "true". Use selectors from streamtime\_get\_search\_setup. Returns one page, up to 1000 records.
- `streamtime_get_report_setup`: Get report setup. Get the grouping options and statistics for one report view. Call this first, then use its names in streamtime\_run\_report.
- `streamtime_run_report`: Run report. Get totals or grouped totals for one report view, such as the count and sum of invoices by company in a date range. Use names from streamtime\_get\_report\_setup.

### Changes data (2)

- `streamtime_add_job_comment`: Add job comment. Write a comment into the activity feed of one job. Visible to everyone with access to the job, and cannot be undone through this server.
- `streamtime_update_job_status`: Update job status. Replace the status of one job with a status id (get the ids from streamtime\_get\_search\_setup or the job record). The previous status is overwritten and the change is visible to everyone with access to the job.

### Your UsefulAPI plan (4)

- `streamtime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `streamtime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Streamtime tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `streamtime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Streamtime (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `streamtime_cancel_subscription`: Cancel the paid plan. Cancel every paid Streamtime subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run streamtime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Streamtime in Claude or ChatGPT?

Find open jobs and unpaid invoices for a client. Read a job with its phases, items and activity. Report totals by group for a date range. Check team roles and billable rates. Post a comment to a job's activity feed. Change the status of a job. See [what you can do](https://usefulapi.io/streamtime/#uses) for the details.

### Is this an official Streamtime product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Streamtime. The server calls the Streamtime API with your own Streamtime access, so it sees only the data that your account can see.

### How do I connect Streamtime to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Streamtime by UsefulAPI** and the URL `https://streamtime.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Streamtime API key**. Then turn on **Streamtime by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http streamtime https://streamtime.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/streamtime/#connect).

### How do I connect Streamtime to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Streamtime by UsefulAPI** and the URL `https://streamtime.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Streamtime API key**. Then install **Streamtime by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Streamtime MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Streamtime API key**. See [Before you connect](https://usefulapi.io/streamtime/#setup) for where to find it.

### Do I put my Streamtime key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Streamtime API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Streamtime credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Streamtime API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Streamtime.

### Can the AI change my Streamtime data?

Yes, if you approve it. 2 of the 25 Streamtime tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`streamtime_usage_status` is free). They do not change the limits of the Streamtime API, which still apply. Each subscription covers this Streamtime server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `streamtime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `streamtime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `streamtime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Streamtime tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `streamtime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Streamtime MCP server page](https://usefulapi.io/streamtime/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
