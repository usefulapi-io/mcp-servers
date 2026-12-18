# Avaza MCP server

> Read projects, tasks, timesheets and invoices; log time and add companies in Avaza. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Avaza).

- Server URL: https://avaza.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/avaza/

## Connect Avaza to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Avaza by UsefulAPI, URL https://avaza.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Avaza%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Favaza.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http avaza https://avaza.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install avaza@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Avaza by UsefulAPI' https://avaza.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add avaza --url https://avaza.usefulapi.io/mcp`, then `codex mcp login avaza`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Avaza by UsefulAPI, URL https://avaza.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Avaza by UsefulAPI, URL https://avaza.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://avaza.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Avaza personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Avaza → **Settings → Manage Developer Apps → Add Personal Access Token**. An account administrator must create it. Choose the scopes the tools need (for example read_projects, read_timesheets, read_financials). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which projects are over budget this month?
- Show me all invoices that are still unpaid and past their due date.
- How many billable hours did each team member log last week?
- Log 1.5 hours on the website redesign project for today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Avaza server only.

## Tools (25)

### Read only (19)

- `avaza_get_account`: Get account details. Get the Avaza account this token belongs to: company name, subdomain, currency, timesheet settings and branding. Good first call to confirm the connection.
- `avaza_list_users`: List users. List team members and users who have roles in the account, with their roles and tags. Use it to find a UserID for timesheets and projects.
- `avaza_list_companies`: List customer companies. List customer companies with billing details, currency and tax number. Paged.
- `avaza_get_company`: Get a customer company. Get one customer company by its Company ID, including its contacts.
- `avaza_list_contacts`: List contacts. List external (customer) contacts, optionally for one company. Paged.
- `avaza_get_contact`: Get a contact. Get one external contact by its Contact ID.
- `avaza_list_projects`: List projects. List projects with status, billing type, budget type and owner. Filter by company or status. Paged.
- `avaza_get_project`: Get a project. Get full project details by Project ID, including sections, team and budget.
- `avaza_list_tasks`: List tasks. List tasks with assignees, status, priority and due dates. Filter by project, completion or due window. Paged.
- `avaza_get_task`: Get a task. Get full task details by Task ID, including project, section, assignees and dependencies.
- `avaza_list_timesheets`: List timesheet entries. List timesheet entries (time logged) with user, project, task, hours and billing flags. Filter by date range, user, project or customer. Paged.
- `avaza_get_timesheet`: Get a timesheet entry. Get one timesheet entry by its Timesheet Entry ID, including rates, costs and invoice links.
- `avaza_get_uninvoiced_summary`: Get uninvoiced work summary. Show what is ready to bill: uninvoiced billable hours and amounts, grouped by the given level, for a customer or project. Read only.
- `avaza_list_invoices`: List invoices. List customer invoices with status, totals, balance and due dates. Filter by status, customer or issue/due window. Paged.
- `avaza_get_invoice`: Get an invoice. Get one invoice by its Transaction ID, including line items, totals, issuer and recipient.
- `avaza_list_payments`: List customer payments. List customer payments with their allocations to invoices. Filter by invoice to see what paid it. Paged.
- `avaza_list_estimates`: List estimates. List estimates (quotes) with status, customer, issue and expiry dates. Paged.
- `avaza_list_expenses`: List expenses. List expense entries with category, merchant, amount, approval status and billing flags. Filter by date, user, project or customer. Paged.
- `avaza_list_bills`: List supplier bills. List supplier bills (purchase invoices) with status, supplier, totals, balance and due dates. Paged.

### Changes data (2)

- `avaza_create_company`: Create a customer company. Create a new customer company in Avaza. Creates a record only: it does not change or delete existing companies.
- `avaza_create_timesheet_entry`: Log time. Log time for a user on a project as a new timesheet entry. The duration must be above zero: Avaza starts a timer when it is zero or missing. Creates a record only.

### Your UsefulAPI plan (4)

- `avaza_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `avaza_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Avaza tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `avaza_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Avaza (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `avaza_cancel_subscription`: Cancel the paid plan. Cancel every paid Avaza subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run avaza\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Avaza in Claude or ChatGPT?

Check project progress and tasks. Review billable hours before invoicing. Check invoice balances and the payments made against them. Review expenses and supplier bills. Log time on a project. See [what you can do](https://usefulapi.io/avaza/#uses) for the details.

### Is this an official Avaza product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Avaza. The server calls the Avaza API with your own Avaza access, so it sees only the data that your account can see.

### How do I connect Avaza to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Avaza by UsefulAPI** and the URL `https://avaza.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Avaza personal access token**. Then turn on **Avaza by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http avaza https://avaza.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/avaza/#connect).

### How do I connect Avaza to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Avaza by UsefulAPI** and the URL `https://avaza.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Avaza personal access token**. Then install **Avaza by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Avaza MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Avaza personal access token**. See [Before you connect](https://usefulapi.io/avaza/#setup) for where to find it.

### Do I put my Avaza key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Avaza personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Avaza credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Avaza API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Avaza.

### Can the AI change my Avaza data?

Yes, if you approve it. 2 of the 21 Avaza tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`avaza_usage_status` is free). They do not change the limits of the Avaza API, which still apply. Each subscription covers this Avaza server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `avaza_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `avaza_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `avaza_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Avaza tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `avaza_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Avaza MCP server page](https://usefulapi.io/avaza/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
