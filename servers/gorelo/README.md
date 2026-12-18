# Gorelo MCP server

> Read tickets, devices, alerts and invoices; create tickets, add comments, log time in Gorelo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gorelo).

- Server URL: https://gorelo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gorelo/

## Connect Gorelo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gorelo by UsefulAPI, URL https://gorelo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gorelo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgorelo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gorelo https://gorelo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gorelo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gorelo by UsefulAPI' https://gorelo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gorelo --url https://gorelo.usefulapi.io/mcp`, then `codex mcp login gorelo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gorelo by UsefulAPI, URL https://gorelo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gorelo by UsefulAPI, URL https://gorelo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gorelo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gorelo API key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Gorelo open **Settings → Integrations → Generate New Key**. A key can be scoped, so give it only the access you want. Your key is used only to call the Gorelo API for you and to derive a private account id.

## Example requests

- Which tickets are open and unassigned right now?
- Which managed devices are offline for the client Acme?
- Which invoices are overdue, and how much is owed per client?
- Add a private note to ticket 1042 and log 0.5 hours on it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Gorelo server only.

## Tools (35)

### Read only (26)

- `gorelo_list_clients`: List clients. List the MSP's clients (customers). Good first call to find a client id.
- `gorelo_get_client`: Get a client. Get one client by id with its details.
- `gorelo_list_client_locations`: List client locations. List the locations (sites) of one client.
- `gorelo_list_contacts`: List contacts. List client contacts (end users).
- `gorelo_get_contact`: Get a contact. Get one contact by id.
- `gorelo_list_tickets`: List tickets. List service tickets, newest activity first, with status, priority, client, assignees and SLA. Use the list\_ticket\_statuses/types/priorities tools to learn the ids for filters.
- `gorelo_get_ticket`: Get a ticket. Get one ticket by id (uuid).
- `gorelo_list_ticket_comments`: List ticket comments. List the comments (public replies, private notes) on a ticket.
- `gorelo_list_ticket_statuses`: List ticket statuses. List the ticket statuses (id and name) used to filter or update tickets.
- `gorelo_list_ticket_types`: List ticket types. List the ticket types.
- `gorelo_list_ticket_priorities`: List ticket priorities. List the ticket priorities.
- `gorelo_list_agent_assets`: List managed devices. List agent (RMM managed device) assets with status, OS and client.
- `gorelo_get_agent_asset`: Get a managed device. Get one managed device by id (guid).
- `gorelo_get_agent_hardware`: Get device hardware. Get a managed device's processors, memory and disks.
- `gorelo_list_agent_pending_updates`: List device pending updates. List the Windows updates pending on a managed device, from its last scan (no new scan starts).
- `gorelo_list_custom_assets`: List custom assets. List custom (non-agent) assets such as printers, switches and licences.
- `gorelo_list_alerts`: List alerts. List alerts (uptime, script, external, ...) newest first.
- `gorelo_get_alert`: Get an alert. Get one alert by id (guid).
- `gorelo_list_projects`: List projects. List projects with status, client and lead.
- `gorelo_list_project_tasks`: List project tasks. List the tasks of one project.
- `gorelo_list_time_entries`: List time entries. List logged time across tickets and tasks.
- `gorelo_list_invoices`: List invoices. List invoices with status, totals and client.
- `gorelo_get_invoice`: Get an invoice. Get one invoice with its line items and attachments.
- `gorelo_list_contracts`: List contracts. List billing contracts with their service lines.
- `gorelo_list_users`: List technicians. List users (technicians) with role and status; use their ids as assignee ids.
- `gorelo_list_groups`: List technician groups. List technician groups (ids are needed to create a ticket).

### Changes data (5)

- `gorelo_create_ticket`: Create a ticket. WRITE: create a service ticket. Needs status\_id, group\_id and type\_id (use gorelo\_list\_ticket\_statuses, gorelo\_list\_groups, gorelo\_list\_ticket\_types). Set send\_created\_email true only if the contact must get a 'ticket created' email.
- `gorelo_update_ticket`: Update a ticket. WRITE: change fields of a ticket (status, priority, assignee, title, tags). Only the fields you send change. Each change notifies and logs as in the app. Changing the client clears the ticket's contact and assets.
- `gorelo_add_ticket_comment`: Add a ticket comment. WRITE: add a comment to a ticket's main thread. A 'public' comment is a reply the client sees and may be emailed to them; a 'private' comment is an internal note. Do not retry after an unclear error: that can post twice.
- `gorelo_update_alert_status`: Update an alert status. WRITE: dismiss an alert, restore it to New, or link it to an open ticket (status 'ticketed' needs ticket\_id). The change applies to the alert's whole stack, as in the app.
- `gorelo_log_time_entry`: Log time on a ticket. WRITE: log work time against a ticket (or a project task). Give any two of started\_on, ended\_on and actual\_hours (the API derives the third). Billing role, work type and billable status default from the ticket. Do not retry after an unclear error: that can log twice.

### Your UsefulAPI plan (4)

- `gorelo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gorelo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gorelo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gorelo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gorelo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gorelo_cancel_subscription`: Cancel the paid plan. Cancel every paid Gorelo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gorelo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gorelo in Claude or ChatGPT?

Review the open and unassigned tickets. Find the managed devices that need attention. Check overdue invoices per client. Open a ticket for a client problem. Add a note to a ticket and log the time. Handle an alert. See [what you can do](https://usefulapi.io/gorelo/#uses) for the details.

### Is this an official Gorelo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gorelo. The server calls the Gorelo API with your own Gorelo access, so it sees only the data that your account can see.

### How do I connect Gorelo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gorelo by UsefulAPI** and the URL `https://gorelo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gorelo API key** and **Data region**. Then turn on **Gorelo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gorelo https://gorelo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gorelo/#connect).

### How do I connect Gorelo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gorelo by UsefulAPI** and the URL `https://gorelo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gorelo API key** and **Data region**. Then install **Gorelo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gorelo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gorelo API key** and **Data region**. See [Before you connect](https://usefulapi.io/gorelo/#setup) for where to find them.

### Do I put my Gorelo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gorelo API key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gorelo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gorelo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gorelo.

### Can the AI change my Gorelo data?

Yes, if you approve it. 5 of the 31 Gorelo tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gorelo_usage_status` is free). They do not change the limits of the Gorelo API, which still apply. Each subscription covers this Gorelo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gorelo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gorelo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gorelo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gorelo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gorelo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gorelo MCP server page](https://usefulapi.io/gorelo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
