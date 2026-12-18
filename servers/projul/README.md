# Projul MCP server

> Read clients, projects, estimates, tasks and invoices; create clients, tasks and notes in Projul. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Projul).

- Server URL: https://projul.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/projul/

## Connect Projul to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Projul by UsefulAPI, URL https://projul.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Projul%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprojul.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http projul https://projul.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install projul@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Projul by UsefulAPI' https://projul.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add projul --url https://projul.usefulapi.io/mcp`, then `codex mcp login projul`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Projul by UsefulAPI, URL https://projul.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Projul by UsefulAPI, URL https://projul.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://projul.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Projul AI Connect API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Projul → **Settings → Projul AI Connect → Create API key**. Choose **Read** unless the assistant must add or change records; then choose **Read-Write**. Only an owner or administrator can create a key. The key is used only to call Projul for you and to derive a private account id; it is never shown to anyone.

## Example requests

- Which projects are sold but not started yet?
- Show me the open estimates for the Garcia kitchen remodel and their totals.
- What is on the crew schedule for next week?
- Which invoices are overdue, and how much is still owed on each?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Projul server only.

## Tools (24)

### Read only (16)

- `projul_whoami`: Check the API key. Show what the connected key can do: its name, access level (Read or ReadWrite), the company name, and the word the company uses for an estimate. Use it first to confirm the connection.
- `projul_list_clients`: List clients. List active clients, newest first. Filter by name, email, phone, company or external reference. Archived clients appear only with include\_archived.
- `projul_get_client`: Get a client. Get one active client by id (cus\_…), with addresses, emails, phones, contacts and assigned people.
- `projul_list_projects`: List projects and leads. List projects and leads (a lead is a project in a lead stage), newest first. Filter by status, stage, client, name or project number.
- `projul_get_project`: Get a project. Get one project or lead by id (prj\_…), including assigned people, dates, address and lead source.
- `projul_list_estimates`: List estimates. List estimates, newest first. Rows leave sections null: call projul\_get\_estimate for the line items. Filter by status, project or client.
- `projul_get_estimate`: Get an estimate. Get one estimate by id (est\_…) with its full tree: every version (the head and each change order), sections, line items and totals.
- `projul_list_tasks`: List tasks. List tasks and schedule items, newest first. Each row has its assignments (scheduled windows and people) and checklist steps. Filter by project, type, status, assignee or date window.
- `projul_get_task`: Get a task. Get one task by id (tsk\_…) with its assignments, steps and recurrence rule (the raw iCal string).
- `projul_list_people`: List people. List assignable people: active employees and subcontractors. Each id here can be assigned to a task. Filter by type, team or email.
- `projul_list_teams`: List teams. List teams (worker groups) with their member person ids.
- `projul_list_invoices`: List invoices. List invoices, newest first, with totals, balance due and status. Filter by number, client, project, estimate, status or overdue.
- `projul_get_invoice`: Get an invoice. Get one invoice by id with its line items, discounts and payments so far. The customer share link is never returned.
- `projul_list_messages`: List messages. List messages (notes, calls, site visits) on one record. Give parent\_type and parent\_id together.
- `projul_list_time_logs`: List time logs. List time logs (hours worked), newest first. Filter by person, project, task, date range, time type or approval.
- `projul_search`: Search Projul. Search clients, projects and leads, estimates, tasks and files for a text. Each match names its record type and id. Open a match with its get tool.

### Changes data (4)

- `projul_create_client`: Create a client. Create a client, or return the existing one when a client with the same two names and an email or phone already exists (no duplicates). Needs an idempotency\_key you make for this request.
- `projul_create_task`: Create a task. Create a task, deadline, meeting, time-off entry or repeating series. task\_type is required. Schedule it with assignments (people or teams and a start and end time). Needs an idempotency\_key you make for this request.
- `projul_complete_task`: Complete or reopen a task. Set a task's completion state. `completed` states the result you want, so repeating the call changes nothing. For a repeating task, pass recurrence\_date to complete one occurrence.
- `projul_add_message`: Add a message. Add a note to a project, task, client or estimate. The note is stored in Projul; it is not sent to the client. Needs an idempotency\_key you make for this request.

### Your UsefulAPI plan (4)

- `projul_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `projul_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Projul tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `projul_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Projul (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `projul_cancel_subscription`: Cancel the paid plan. Cancel every paid Projul subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run projul\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Projul in Claude or ChatGPT?

Review an estimate with its change orders. Check overdue invoices. Plan the crew schedule for next week. Add a client and schedule a site visit. Add a note to a project or task. Check hours worked on a job. See [what you can do](https://usefulapi.io/projul/#uses) for the details.

### Is this an official Projul product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Projul. The server calls the Projul API with your own Projul access, so it sees only the data that your account can see.

### How do I connect Projul to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Projul by UsefulAPI** and the URL `https://projul.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Projul AI Connect API key**. Then turn on **Projul by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http projul https://projul.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/projul/#connect).

### How do I connect Projul to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Projul by UsefulAPI** and the URL `https://projul.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Projul AI Connect API key**. Then install **Projul by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Projul MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Projul AI Connect API key**. See [Before you connect](https://usefulapi.io/projul/#setup) for where to find it.

### Do I put my Projul key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Projul AI Connect API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Projul credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Projul API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Projul.

### Can the AI change my Projul data?

Yes, if you approve it. 4 of the 20 Projul tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`projul_usage_status` is free). They do not change the limits of the Projul API, which still apply. Each subscription covers this Projul server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `projul_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `projul_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `projul_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Projul tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `projul_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Projul MCP server page](https://usefulapi.io/projul/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
