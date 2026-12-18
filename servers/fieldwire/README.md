# Fieldwire MCP server

> Read Fieldwire projects, tasks, plans, forms, RFIs and submittals; create and update tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fieldwire).

- Server URL: https://fieldwire.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fieldwire/

## Connect Fieldwire to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fieldwire by UsefulAPI, URL https://fieldwire.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fieldwire%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffieldwire.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fieldwire https://fieldwire.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fieldwire@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fieldwire by UsefulAPI' https://fieldwire.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fieldwire --url https://fieldwire.usefulapi.io/mcp`, then `codex mcp login fieldwire`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fieldwire by UsefulAPI, URL https://fieldwire.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fieldwire by UsefulAPI, URL https://fieldwire.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fieldwire.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fieldwire API token** and **Project data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Account Owners and Managers create the token in Fieldwire under **Account → API Settings**. API access is not on every plan: Fieldwire sells it with the Premier plan or as an add-on to Pro and Business, so ask Fieldwire sales if the section is missing. The token acts as its user. The region is the one your projects live in (US, EU or Canada). Your token is used only to call the Fieldwire API on your behalf; it is never shown to anyone.

## Example requests

- List my construction projects and where each one is located.
- Show all open tasks on the Maple Street project.
- Which RFIs on the Maple Street project are still waiting for an answer?
- Create a task on the Maple Street project: patch drywall in unit 4.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Fieldwire server only.

## Tools (26)

### Read only (20)

- `fieldwire_get_account`: Get account. The Fieldwire account this API token belongs to: id, company name and address, enabled modules (submittals, change orders, RFIs, specs, BIM) and the owner. GET /account on the account host.
- `fieldwire_list_account_users`: List account users. All users on the account (and users invited to its projects) with name, company, email, account role and the number of projects each is in. User ids are what tasks use for owner and assignees. GET /account/users on the account host.
- `fieldwire_list_projects`: List projects. Projects the token's user can access in the region chosen at login: id, name, code, address, time zone, plan and archive state. Filter by name, code, archive state or update time. Use the id in every other tool.
- `fieldwire_get_project`: Get project. One project by id: name, code, address, time zone, currency, plan, enabled features and owner email.
- `fieldwire_list_project_users`: List project users. Users on one project with name, company, job title, email and phone. The integer id is what tasks use for owner\_user\_id and user\_ids. Filter by email, name or company.
- `fieldwire_list_tasks`: List tasks. Tasks (punch items, issues) in a project: name, status\_id, team\_id, location\_id, floorplan\_id, owner and assignee user ids, priority, dates and cost. Filter by status, team, location, plan, owner, name, tag and dates. Resolve ids with fieldwire\_list\_task\_statuses, \_list\_teams, \_list\_locations and \_list\_project\_users.
- `fieldwire_get_task`: Get task. One task by id with all its fields.
- `fieldwire_list_task_statuses`: List task statuses. The task statuses of a project (id, name, order, kind open/tracked/verified, default flag). Use the id as status\_id on tasks.
- `fieldwire_list_teams`: List teams (task categories). Teams of a project (id, name, handle). The Fieldwire app calls them 'categories' on tasks; tasks carry a team\_id.
- `fieldwire_list_locations`: List locations. Locations of a project (id, name, parent location\_id). Tasks carry a location\_id.
- `fieldwire_list_task_check_items`: List task checklist items. Checklist items of all tasks in a project: name, checked flag, state (empty/yes/no/not\_applicable) and task\_id (match it to the task).
- `fieldwire_list_floorplans`: List plans (floorplans). Plans (floorplans) of a project: id, name, description, folder and sheet count. Filter by name, tag or dates. Set with\_current\_sheet to include each plan's current sheet.
- `fieldwire_list_sheets`: List sheets. Sheets (plan versions) of a project: id, name, file name, version, floorplan\_id and file URLs. Filter by plan, folder, name or dates.
- `fieldwire_list_attachments`: List attachments. Files, photos, videos and 360 photos attached in a project: id, name, kind, size, capture time and file URLs. Filter by kind.
- `fieldwire_list_forms`: List forms. Forms (inspections, daily reports, checklists) of a project: id, name, template, status, owner, dates. Forms need a Business plan. Use fieldwire\_get\_form\_full for the filled-in values.
- `fieldwire_get_form`: Get form. One form by id (header data only, not the filled-in values).
- `fieldwire_get_form_full`: Get form with all values. A form with its sections, inputs and filled-in values. Two steps: call without jid to start the job (Fieldwire answers with a jid); then call again with that jid until the form comes back (answer 'pending' means not ready, retry).
- `fieldwire_list_form_templates`: List form templates. Form templates of a project: id, name, version, publish state. Use the id to filter forms.
- `fieldwire_list_rfis`: List RFIs. RFIs (requests for information) of a project: number, name, question, answer, status, assignee, due date. Needs the RFI module. Filter by status, assignee, text, overdue or dates.
- `fieldwire_list_submittals`: List submittals. Submittals of a project: number, name, status, revision, key dates. Needs the submittals module. Filter by status, assignee, text, overdue or dates.

### Changes data (2)

- `fieldwire_create_task`: Create task. WRITE: creates a new task in a project. It is sent once and never retried; if the reply is an error, check fieldwire\_list\_tasks before creating it again, or you may get a duplicate. owner\_user\_id and priority are required; creator\_user\_id defaults to the owner. Find user ids with fieldwire\_list\_project\_users.
- `fieldwire_update_task`: Update task. WRITE: changes fields of one task (only the fields you pass; user\_ids replaces the whole assignee list; null clears a field that allows it). Use it to set the status, owner, assignees, priority or dates. It does not delete the task. Sent once, never retried.

### Your UsefulAPI plan (4)

- `fieldwire_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fieldwire_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fieldwire tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fieldwire_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fieldwire (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fieldwire_cancel_subscription`: Cancel the paid plan. Cancel every paid Fieldwire subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fieldwire\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fieldwire in Claude or ChatGPT?

List open tasks on a project. Review RFIs and submittals. Read inspection and daily report forms. Look up plans, sheets and attachments. Create a task on a project. Update a task's status, assignees or dates. See [what you can do](https://usefulapi.io/fieldwire/#uses) for the details.

### Is this an official Fieldwire product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fieldwire. The server calls the Fieldwire API with your own Fieldwire access, so it sees only the data that your account can see.

### How do I connect Fieldwire to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fieldwire by UsefulAPI** and the URL `https://fieldwire.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fieldwire API token** and **Project data region**. Then turn on **Fieldwire by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fieldwire https://fieldwire.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fieldwire/#connect).

### How do I connect Fieldwire to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fieldwire by UsefulAPI** and the URL `https://fieldwire.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fieldwire API token** and **Project data region**. Then install **Fieldwire by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fieldwire MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fieldwire API token** and **Project data region**. See [Before you connect](https://usefulapi.io/fieldwire/#setup) for where to find them.

### Do I put my Fieldwire key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fieldwire API token** and **Project data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fieldwire credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fieldwire API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fieldwire.

### Can the AI change my Fieldwire data?

Yes, if you approve it. 2 of the 22 Fieldwire tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fieldwire_usage_status` is free). They do not change the limits of the Fieldwire API, which still apply. Each subscription covers this Fieldwire server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fieldwire_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fieldwire_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fieldwire_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fieldwire tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fieldwire_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fieldwire MCP server page](https://usefulapi.io/fieldwire/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
