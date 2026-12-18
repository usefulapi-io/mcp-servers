# AgencyZoom MCP server

> Read leads, customers, policies and tasks; add notes, tasks and leads in AgencyZoom. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AgencyZoom).

- Server URL: https://agencyzoom.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/agencyzoom/

## Connect AgencyZoom to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AgencyZoom by UsefulAPI, URL https://agencyzoom.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AgencyZoom%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fagencyzoom.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http agencyzoom https://agencyzoom.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install agencyzoom@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AgencyZoom by UsefulAPI' https://agencyzoom.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add agencyzoom --url https://agencyzoom.usefulapi.io/mcp`, then `codex mcp login agencyzoom`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AgencyZoom by UsefulAPI, URL https://agencyzoom.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AgencyZoom by UsefulAPI, URL https://agencyzoom.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://agencyzoom.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AgencyZoom e-mail** and **AgencyZoom password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This uses AgencyZoom’s documented REST email/password login; its Zapier key/secret is a separate connector. Prefer a dedicated authorized user with only the access you need and employee-directory permission. Your credentials are encrypted in your connection. Leads, policy details, notes and tasks returned by tools are sent to your connected AI provider. Disable the user or change its password to stop new logins; an already issued JWT may remain valid until it expires or AgencyZoom revokes it. Disconnect UsefulAPI to stop this connection. The API allows 120 calls/minute. [API reference](https://api.agencyzoom.com/openapi/).

## Example requests

- Show the new leads from this week and who they are assigned to.
- Which tasks are past due and who owns them?
- Find the customer Maria Lopez and list her active policies.
- Add a note to lead 48213 that the quote was sent, and create a call task for Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AgencyZoom server only.

## Tools (32)

### Read only (20)

- `agencyzoom_search_leads`: Search leads. Search sales leads in AgencyZoom with filters; returns name, contact details, status, pipeline stage, source, assigned producer, quoted and sold premium (in cents) and dates, paged. Names, e-mail and phone match by prefix. Use agencyzoom\_list\_pipelines for workflow/stage ids and agencyzoom\_list\_employees for producer ids.
- `agencyzoom_get_lead`: Get lead. One lead by id with full details: contact data, address, status, stage, source, assigned producer and CSR, premiums (cents), dates and custom fields.
- `agencyzoom_get_lead_notes`: Get lead notes. The activity notes of a lead: type (note, e-mail, creation...), date, author, title and body.
- `agencyzoom_get_lead_tasks`: Get lead tasks. The tasks linked to a lead (open, done, cancelled) with due date, assignees and notes.
- `agencyzoom_get_lead_opportunities`: Get lead opportunities. The opportunities (quoted lines of business) of a lead: carrier, product line, premium, items, status and property address.
- `agencyzoom_search_customers`: Search customers. Search customers (clients with at least one written policy) with filters; returns contact details, address, source, agent and a policy summary, paged. First/last name match partially.
- `agencyzoom_get_customer`: Get customer. One customer by id with full details: contact data, address, source, agent, CSR, custom fields and policy summary.
- `agencyzoom_get_customer_policies`: Get customer policies. The policies written through AgencyZoom for a customer: type, carrier, policy number, premium (cents), items, sold/effective/expiry dates, agent, CSR and status (0 cancelled, 1 active, 3 upcoming, 4 renewed, 10-13 active variants).
- `agencyzoom_get_customer_tasks`: Get customer tasks. The tasks linked to a customer (open, done, cancelled) with due date, assignees and notes.
- `agencyzoom_search_tasks`: Search tasks. Search tasks across the agency: by status (open/completed), assignee, period (today, past due, next week...), type and creation date; returns title, due date, assignees, linked customer or lead and notes, paged.
- `agencyzoom_get_task`: Get task. One task by id: title, status, due date, assignees, notes and the customer or lead it belongs to.
- `agencyzoom_search_service_tickets`: Search service tickets. Search service tickets (client service requests) by household name, status, category, priority, policy number and created/completed dates, paged.
- `agencyzoom_get_sales_summary`: Get sales summary. The dashboard sales summary for the agency or one producer: goals, month-to-date and today's sales, trending, and daily premium/revenue/items/policies for the period. Amounts are in cents. Read-only (a POST in AgencyZoom).
- `agencyzoom_list_pipelines`: List pipelines and stages. The sales (lead) or service pipelines with their stages and ids. Needed to create leads or service tickets and to move a lead between stages.
- `agencyzoom_list_employees`: List employees. The agency's employees: id, name, e-mail, phone, whether producer, active or owner. Use the ids to assign leads and tasks. Pages with limit + offset (default 25 per page); total is the full count, next\_offset the offset of the next page (null when done). GET /v1/api/employees (the whole list is fetched, then sliced).
- `agencyzoom_list_lead_sources`: List lead sources. The lead sources (id, name, category, whether sales from it count as sales).
- `agencyzoom_list_carriers`: List carriers. The insurance carriers configured in the agency (id, name, standard carrier code).
- `agencyzoom_list_product_lines`: List product lines. The policy types / product lines (id, name, category, standard product line code), for policy filters.
- `agencyzoom_list_tags`: List tags. The tags defined in the agency (id, name).
- `agencyzoom_list_service_ticket_options`: List service ticket categories and priorities. The service ticket categories and priorities (id, name), needed to create a service ticket.

### Changes data (8)

- `agencyzoom_create_lead`: Create lead. WRITE: create a new sales lead in a pipeline stage. AgencyZoom requires the pipeline and stage (agencyzoom\_list\_pipelines), first name, e-mail, lead source, assigned producer and country. Creating a lead can trigger the agency's own automations (assignment, tasks, e-mails) in AgencyZoom. Not idempotent: calling twice creates two leads, so search first (agencyzoom\_search\_leads by e-mail or phone).
- `agencyzoom_add_lead_note`: Add lead note. WRITE: add a note to a lead's activity feed (visible to the agency's users; AgencyZoom does not send it to the customer). Not idempotent: calling twice adds two notes.
- `agencyzoom_add_customer_note`: Add customer note. WRITE: add a note to a customer's activity feed (visible to the agency's users; AgencyZoom does not send it to the customer). Not idempotent: calling twice adds two notes.
- `agencyzoom_create_task`: Create task. WRITE: create a task (to-do, call, e-mail or meeting) linked to a lead or customer, optionally assigned to an employee. The assignee may be notified by AgencyZoom. Link it with lead\_id or customer\_id (or contact\_email, which AgencyZoom matches to a lead or customer). Not idempotent: calling twice creates two tasks.
- `agencyzoom_complete_task`: Complete task. WRITE: mark a task as completed. Repeated calls may repeat notifications or automations; undo with agencyzoom\_reopen\_task.
- `agencyzoom_reopen_task`: Reopen task. WRITE: reopen a completed task, optionally with a comment. Repeated calls may repeat notifications or automations.
- `agencyzoom_move_lead_stage`: Move lead to a stage. WRITE: move an active lead (a status check refuses leads already won, lost or x-dated) to another stage of a lead pipeline (workflow\_id and workflow\_stage\_id from agencyzoom\_list\_pipelines). The lead stays active: it does not mark the lead won, lost or x-dated. Moving into a stage can trigger the agency's automations. The read and update are not atomic: a concurrent status change can be overwritten and reactivate a lead. Do not use while another process changes the same lead. Automations may repeat on repeated calls.
- `agencyzoom_create_service_ticket`: Create service ticket. WRITE: open a service ticket for a customer in a service pipeline stage. Needs the pipeline and stage (agencyzoom\_list\_pipelines with type 'service'), a priority and a category (agencyzoom\_list\_service\_ticket\_options). The assigned CSR may be notified, and the agency's service automations can run. Not idempotent: calling twice opens two tickets.

### Your UsefulAPI plan (4)

- `agencyzoom_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `agencyzoom_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AgencyZoom tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `agencyzoom_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AgencyZoom (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `agencyzoom_cancel_subscription`: Cancel the paid plan. Cancel every paid AgencyZoom subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run agencyzoom\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AgencyZoom in Claude or ChatGPT?

See the sales leads and their assigned producers. Find a customer and list the policies. Review the tasks that are past due. Log a call and create a follow-up task. Move a lead to the next pipeline stage. Check sales against the goals. See [what you can do](https://usefulapi.io/agencyzoom/#uses) for the details.

### Is this an official AgencyZoom product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AgencyZoom. The server calls the AgencyZoom API with your own AgencyZoom access, so it sees only the data that your account can see.

### How do I connect AgencyZoom to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AgencyZoom by UsefulAPI** and the URL `https://agencyzoom.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AgencyZoom e-mail** and **AgencyZoom password**. Then turn on **AgencyZoom by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http agencyzoom https://agencyzoom.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/agencyzoom/#connect).

### How do I connect AgencyZoom to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AgencyZoom by UsefulAPI** and the URL `https://agencyzoom.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AgencyZoom e-mail** and **AgencyZoom password**. Then install **AgencyZoom by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AgencyZoom MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AgencyZoom e-mail** and **AgencyZoom password**. See [Before you connect](https://usefulapi.io/agencyzoom/#setup) for where to find them.

### Do I put my AgencyZoom key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AgencyZoom e-mail** and **AgencyZoom password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AgencyZoom credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AgencyZoom API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AgencyZoom.

### Can the AI change my AgencyZoom data?

Yes, if you approve it. 8 of the 28 AgencyZoom tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`agencyzoom_usage_status` is free). They do not change the limits of the AgencyZoom API, which still apply. Each subscription covers this AgencyZoom server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `agencyzoom_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `agencyzoom_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `agencyzoom_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AgencyZoom tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `agencyzoom_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AgencyZoom MCP server page](https://usefulapi.io/agencyzoom/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
