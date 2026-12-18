# Gripp MCP server

> Read projects, invoices, hours and contacts; register hours, create tasks in Gripp. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gripp).

- Server URL: https://gripp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gripp/

## Connect Gripp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gripp by UsefulAPI, URL https://gripp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gripp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgripp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gripp https://gripp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gripp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gripp by UsefulAPI' https://gripp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gripp --url https://gripp.usefulapi.io/mcp`, then `codex mcp login gripp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gripp by UsefulAPI, URL https://gripp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gripp by UsefulAPI, URL https://gripp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gripp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gripp API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Gripp → **Settings → API keys** (you need to be an application administrator). The API role of the key sets what this server can read or write. Your key is used only to call the Gripp API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which projects are not archived yet, and who is the account manager of each?
- List all unpaid invoices and the open amount per company.
- How many hours did we register on the Acme website project this month?
- Register 2.5 hours for employee 12 on project 345 for today: client call.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Gripp server only.

## Tools (18)

### Read only (11)

- `gripp_list_companies`: List companies. List companies in Gripp. Companies (customers, suppliers, prospects) with address, VAT/COC numbers, customer number and active flag. Supports filters, paging (max 250 per call) and ordering. Gripp API: company.get.
- `gripp_list_contacts`: List contacts. List contacts in Gripp. Contact persons with name, e-mail, phone, function and the company id. Supports filters, paging (max 250 per call) and ordering. Gripp API: contact.get.
- `gripp_list_projects`: List projects. List projects in Gripp. Projects with name, number, phase, company, account manager, dates, totals and archived flag. Supports filters, paging (max 250 per call) and ordering. Gripp API: project.get.
- `gripp_list_tasks`: List tasks. List tasks in Gripp. Tasks with description, phase, deadline, estimated hours, company and completion state. Supports filters, paging (max 250 per call) and ordering. Gripp API: task.get.
- `gripp_list_hours`: List hours. List hours in Gripp. Time registrations (hours) with date, amount, employee, task, status and description. Supports filters, paging (max 250 per call) and ordering. Gripp API: hour.get.
- `gripp_list_invoices`: List invoices. List invoices in Gripp. Sales invoices with number, date, status, company, totals, amount paid and open amount. Supports filters, paging (max 250 per call) and ordering. Gripp API: invoice.get.
- `gripp_list_offers`: List offers. List offers in Gripp. Quotes (offers) with number, name, date, phase, company, totals and acceptance status. Supports filters, paging (max 250 per call) and ordering. Gripp API: offer.get.
- `gripp_list_employees`: List employees. List employees in Gripp. Employees with name, e-mail, function, department, role and active flag. Supports filters, paging (max 250 per call) and ordering. Gripp API: employee.get.
- `gripp_list_tags`: List tags. List tags in Gripp. Tags that Gripp uses to label companies, contacts, projects and invoices. Supports filters, paging (max 250 per call) and ordering. Gripp API: tag.get.
- `gripp_get_record`: Get one record. Get one Gripp record by its numeric id, for companies, contacts, projects, tasks, hours, invoices, offers, employees or invoice lines. Gripp API: \<entity\>.getone.
- `gripp_list_invoice_lines`: List invoice lines. List invoice lines (description, amount, price, VAT) for one invoice id. Use this to see what an invoice contains. Gripp API: invoiceline.get.

### Changes data (3)

- `gripp_create_hour`: Register hours. WRITE: register hours on a project (and optionally a task) in Gripp. Creates a new time registration each call; a repeat creates a duplicate. Status CONCEPT keeps it editable. Gripp API: hour.create.
- `gripp_create_task`: Create a task. WRITE: create a task in Gripp. Creates a new task each call; a repeat creates a duplicate. Gripp API: task.create.
- `gripp_create_contact`: Create a contact. WRITE: create a contact person on a company in Gripp. Creates a new contact each call; a repeat creates a duplicate. Gripp API: contact.create.

### Your UsefulAPI plan (4)

- `gripp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gripp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gripp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gripp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gripp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gripp_cancel_subscription`: Cancel the paid plan. Cancel every paid Gripp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gripp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gripp in Claude or ChatGPT?

Review the active projects and their managers. Find unpaid invoices per company. Report hours on a project for a period. Register hours after a client call. Create a follow-up task from a meeting. Add a contact person to a company. See [what you can do](https://usefulapi.io/gripp/#uses) for the details.

### Is this an official Gripp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gripp. The server calls the Gripp API with your own Gripp access, so it sees only the data that your account can see.

### How do I connect Gripp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gripp by UsefulAPI** and the URL `https://gripp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gripp API key**. Then turn on **Gripp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gripp https://gripp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gripp/#connect).

### How do I connect Gripp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gripp by UsefulAPI** and the URL `https://gripp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gripp API key**. Then install **Gripp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gripp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gripp API key**. See [Before you connect](https://usefulapi.io/gripp/#setup) for where to find it.

### Do I put my Gripp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gripp API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gripp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gripp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gripp.

### Can the AI change my Gripp data?

Yes, if you approve it. 3 of the 14 Gripp tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gripp_usage_status` is free). They do not change the limits of the Gripp API, which still apply. Each subscription covers this Gripp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gripp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gripp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gripp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gripp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gripp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gripp MCP server page](https://usefulapi.io/gripp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
